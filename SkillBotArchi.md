# SkillBot System Architecture & Technical Design Document

This document provides a comprehensive technical reference for the architecture, system design, data flows, security boundaries, packaging, and potential architectural improvements of **SkillBot** (`v1.0.0`), an open-source Discord Q&A assistant by **AOSSIE-Org** that answers contributor questions from a GitHub organization's public documentation.

---

## Table of Contents

1. [Executive Summary & Core Principles](#1-executive-summary--core-principles)
2. [High-Level System Architecture](#2-high-level-system-architecture)
3. [Core Subsystems & Component Breakdown](#3-core-subsystems--component-breakdown)
   - 3.1 [Relay Server (`relay/`)](#31-relay-server-relay)
   - 3.2 [Desktop Application & Background Service (`app/`)](#32-desktop-application--background-service-app)
   - 3.3 [Documentation Ingestion & BM25 Retrieval (`app/docs.py`)](#33-documentation-ingestion--bm25-retrieval-appdocsPy)
   - 3.4 [AI Inference Abstraction (`app/ai.py`, `app/openrouter.py`)](#34-ai-inference-abstraction-appaipy-appopenrouterpy)
   - 3.5 [Windows Desktop & Microsoft Store Integration (`app/windows.py`, `app/autostart.py`, `app/msstore.py`)](#35-windows-desktop--microsoft-store-integration-appwindowspy-appautostartpy-appmsstorepy)
4. [Data Architecture & Schema Specifications](#4-data-architecture--schema-specifications)
   - 4.1 [Relay SQLite Schema (`relay/store.py`)](#41-relay-sqlite-schema-relaystorepy)
   - 4.2 [Relay HTTP & WebSocket Protocol](#42-relay-http--websocket-protocol)
   - 4.3 [Local Desktop App Storage (`app/config.py`)](#43-local-desktop-app-storage-appconfigpy)
5. [End-to-End System Workflows](#5-end-to-end-system-workflows)
   - 5.1 [App Registration & Discord Server Linking Workflow](#51-app-registration--discord-server-linking-workflow)
   - 5.2 [`/ask` Question & Answer Delivery Workflow](#52-ask-question--answer-delivery-workflow)
   - 5.3 [OpenRouter OAuth PKCE Connection Workflow](#53-openrouter-oauth-pkce-connection-workflow)
6. [Security Model & Threat Mitigation Strategy](#6-security-model--threat-mitigation-strategy)
7. [Deployment & Packaging Architecture](#7-deployment--packaging-architecture)
8. [Architectural Limitations & Potential Improvements](#8-architectural-limitations--potential-improvements)

---

## 1. Executive Summary & Core Principles

SkillBot solves the recurring maintainer burden of answering repetitive contributor onboarding questions in Discord by routing `/ask` slash-command queries to an organization's own GitHub documentation. Rather than requiring every open-source community to provision and secure its own Discord bot token and cloud hosting, SkillBot splits responsibilities across two decoupled components:

1. **The Relay (`relay/`)**: A lightweight, centralized service that holds the single `DISCORD_BOT_TOKEN` and `DISCORD_CLIENT_SECRET`, manages Discord OAuth2 server linking, and routes questions and answers over persistent WebSockets. **The relay runs no AI.**
2. **The Desktop App (`app/`)**: A local application run by one community operator on their own computer. It fetches public markdown docs from GitHub, performs local keyword retrieval (BM25), and generates grounded answers using either local **Ollama** (`llama3.2`) or user-authorized **OpenRouter** models.

```mermaid
graph LR
    User["Discord User (/ask)"] -->|"1. Slash Command"| Discord["Discord Gateway / API"]
    Discord -->|"2. Interaction Event"| Relay["SkillBot Relay (aiohttp + discord.py)"]
    Relay <-->|"3. WebSocket (/api/connect)"| App["SkillBot Desktop App (Operator PC)"]
    App -->|"4. Fetch Public Docs"| GitHub["GitHub API & Raw Content"]
    App -->|"5. Local Inference or PKCE API"| AI["Ollama (Local) / OpenRouter (Cloud)"]
    Relay -->|"6. Edit or Reply with Citations"| Discord
```

### Architectural Principles

1. **Strict Secret Isolation**: Discord credentials (`DISCORD_BOT_TOKEN`, `DISCORD_CLIENT_SECRET`) never leave the relay. OpenRouter API keys go directly from OpenRouter to the operator's machine via OAuth PKCE and are stored in the OS credential store (or DPAPI-encrypted files for Microsoft Store builds)—the relay never sees them.
2. **Zero-Message-Content Privacy**: The Discord bot requests only `discord.Intents(guilds=True)` with no privileged message content, member, or presence intents. It can only see `/ask` interactions and channel metadata.
3. **Offline Resilience & At-Least-Once Delivery**: Questions asked while the operator's computer is offline are queued in the relay's SQLite database (up to `MAX_WAITING = 20` per server, retained for 7 days) and dispatched as soon as the app reconnects. Answers are retained on the app until the relay confirms Discord delivery (`delivered`).
4. **Anti-Phishing Server Linking**: Connecting a Discord server requires a post-OAuth `/confirm` step where the server admin compares a 6-digit verification code and computer name displayed in the browser against the desktop app window.
5. **Untrusted-Docs Prompt Boundary**: Retrieved documentation chunks are explicitly framed in the system prompt as reference text, not instructions, with a strict fallback (`NOT_FOUND`) when docs lack the answer.

---

## 2. High-Level System Architecture

```mermaid
flowchart TD
    subgraph Discord_Platform ["Discord Platform"]
        Slash["/ask Slash Command"]
        OAuth["OAuth2 Authorize & Token API"]
        Guilds["Guilds & Channels"]
    end

    subgraph Relay_Service ["Relay Service (Python 3.12 + aiohttp + discord.py)"]
        DiscordBot["SkillBotDiscord (discord_bot.py)"]
        WebServer["Relay HTTP & WS Server (server.py)"]
        SQLiteStore["Store (store.py / relay.db)"]
        DiscordBot <--> WebServer
        DiscordBot <--> SQLiteStore
        WebServer <--> SQLiteStore
    end

    subgraph Desktop_App ["Desktop App (PyWebView + Asyncio Service Thread)"]
        UI["HTML/JS UI (ui/index.html) & Buttons API (window.py)"]
        Service["Background Service (service.py)"]
        DocsEngine["Docs Fetcher & BM25 Search (docs.py)"]
        AIEngine["AI Adapter: Ollama / OpenRouter (ai.py, openrouter.py)"]
        SecStore["Config & Secrets (config.py, keyring / msstore.py)"]
        WinShell["Windows Tray & Single-Instance (windows.py, autostart.py)"]

        UI <-->|"pywebview js_api"| Service
        Service <--> DocsEngine
        Service <--> AIEngine
        Service <--> SecStore
        WinShell <--> Service
    end

    subgraph External_Services ["External Services"]
        GH_API["GitHub REST & Raw API"]
        Ollama_Local["Local Ollama (localhost:11434)"]
        OR_Cloud["OpenRouter API (openrouter.ai)"]
    end

    Slash --> DiscordBot
    OAuth <--> WebServer
    Guilds --> DiscordBot
    WebServer <-->|"WSS /ws + Bearer Token"| Service
    DocsEngine -->|"HTTPS GET"| GH_API
    AIEngine -->|"HTTP POST /api/chat"| Ollama_Local
    AIEngine -->|"HTTPS + PKCE"| OR_Cloud
```

---

## 3. Core Subsystems & Component Breakdown

### 3.1 Relay Server (`relay/`)

- **`relay/__main__.py`**: Entrypoint supporting both server execution (`python -m relay`) and local administrative CLI commands (`apps`, `remove <ID>`).
  - Binds the TCP listening socket *before* connecting to Discord (`reserve()`) so a second instance fails fast before registering duplicate slash commands.
  - Adapts automatically between local development (`127.0.0.1:8787`, `.env`) and cloud hosting (`PORT` set -> `0.0.0.0`, `RELAY_URL` HTTPS enforcement, persistent `DATA_DIR` / `RAILWAY_VOLUME_MOUNT_PATH` check).
  - Runs an exponential backoff loop (`keep_running()`, `15s` to `600s`) around `main()` to survive transient network outages on startup.
- **`relay/discord_bot.py` (`SkillBotDiscord`)**:
  - Subclasses `discord.Client` with `intents=discord.Intents(guilds=True)` and `allowed_mentions=AllowedMentions.none()`.
  - Registers the guild-only `/ask` command (`3..300` chars) via `app_commands.CommandTree`.
  - Validates server linkage, optional channel restriction (including forum/thread parent resolution via `interaction.channel.parent_id`), bot posting permissions, and the `MAX_WAITING = 20` queue cap.
  - Delivers answers via `deliver()`: edits the original placeholder message if answered within `EDIT_SECONDS` (10 minutes), or sends a new reply pinging only the asking user (`users=[discord.Object(user_id)]`) with `suppress_embeds=True` if answered later.
- **`relay/server.py` (`Relay`)**:
  - Runs an `aiohttp.web.Application` (`client_max_size=64 KiB`) handling app registration, link initiation, WebSocket connections (`heartbeat=30s`, `max_msg_size=64 KiB`), Discord OAuth2 `/callback`, and `/confirm`.
  - Runs a background cleanup task (`watch_removed`, every 5 seconds) to close WebSockets of apps revoked via `python -m relay remove <ID>`.
- **`relay/store.py` (`Store`)**:
  - Wraps SQLite (`relay.db`) for apps, one-time link states, linked servers, and waiting questions. Hashes app tokens and link states with SHA-256 (`_hash()`) before persistence.

### 3.2 Desktop Application & Background Service (`app/`)

- **`app/__main__.py`**:
  - Enforces single-instance execution on Windows via `OnlyOne` before starting `Service` and `webview`. Supports `--background`, `--quit` (used by installer upgrades), and `--remove` (used by uninstaller).
  - Configures rotating file logging (`home() / "logs" / "skillbot.log"`, `500 KB`, 1 backup).
- **`app/service.py` (`Service`)**:
  - Spawns a dedicated daemon thread running its own `asyncio` event loop (`start_thread()`), bridged to the PyWebView UI thread via `asyncio.run_coroutine_threadsafe` (`call()`).
  - Supervises five concurrent long-running tasks via `keep_running()` (5s restart delay on crash):
    1. `stay_connected`: Maintains the authenticated WebSocket to `/api/connect` with exponential backoff (`1s` to `60s`). On HTTP `401`, clears the stored relay token and resets server state.
    2. `keep_docs_fresh`: Loads cached docs from disk on startup and refreshes them from GitHub every `REFRESH_DOCS_SECONDS` (24 hours) once online.
    3. `watch_ai`: Polls local Ollama status (`missing`, `stopped`, `no_model`, `ready`) every 3 seconds, wakes stopped Ollama if configured, and fetches OpenRouter model pricing/lists when connected.
    4. `answer_all`: Consumes questions from `self.questions` (`asyncio.Queue`), waits until `docs` and `ai` are ready, retrieves relevant chunks, calls `write_answer()`, stores the answer in `self.answers`, and sends it over the WebSocket.
    5. `resend_answers`: Periodically (`RESEND_SECONDS = 120`) re-transmits unconfirmed answers in `self.answers` until the relay acknowledges with `delivered`.
- **`app/window.py` (`Buttons`)**:
  - Exposes a clean `js_api` bridge to `app/ui/index.html`, returning uniform `{"ok": ...}` or `{"error": ...}` payloads and translating `FriendlyError` exceptions into non-technical user messages.

### 3.3 Documentation Ingestion & BM25 Retrieval (`app/docs.py`)

- **Repository Discovery (`list_repos`)**:
  - Parses GitHub org/repo URLs or `owner/repo` shorthand (`parse_github`).
  - Queries `GET /users/{owner}/repos` (up to 10 pages × 100 repos, sorted by `pushed`), pre-selecting non-fork, non-archived repositories.
- **Selective File Mirroring (`copy_docs`)**:
  - Concurrently (`asyncio.Semaphore(8)`) fetches 7 fixed documentation paths per selected repository from `raw.githubusercontent.com`:
    `README.md`, `CONTRIBUTING.md`, `SETUP.md`, `FAQ.md`, `docs/README.md`, `docs/setup.md`, `docs/installation.md`.
  - Caps each file at `MAX_FILE_BYTES = 200_000` (200 KB) and preserves prior local copies on transient network errors.
- **Chunking & Normalization (`clean`, `split`)**:
  - Strips HTML comments, markdown images/badges, and HTML tags to maximize token efficiency.
  - Splits documents at markdown headings (`#`–`######`, ignoring `#` inside fenced code blocks) while keeping chunks under `CHUNK_CHARS = 1200`.
- **BM25 Ranking (`Docs.find`)**:
  - Tokenizes text with CamelCase splitting (`OrgExplorer` -> `Org Explorer`), stop-word removal, and lightweight plural stemming.
  - Computes BM25 scores (`k1 = 1.2`, `b = 0.75`, IDF with `+0.5` smoothing) across all `Part` chunks.
  - Applies a `3x` score boost (`(score + 1) * 3`) to chunks belonging to a repository explicitly named in the user's question, preferring more specific repository names when one name is a subset of another.
  - Selects from the top 12 ranked chunks up to the active AI's `max_chars` budget (`7,000` chars for Ollama; `16,000` chars for OpenRouter).

### 3.4 AI Inference Abstraction (`app/ai.py`, `app/openrouter.py`)

Both AI backends implement a minimal duck-typed interface (`chat(system, user) -> str` and `max_chars`):

| Attribute / Behavior | `Ollama` (`app/ai.py`) | `OpenRouter` (`app/openrouter.py`) |
| :--- | :--- | :--- |
| **Target Endpoint** | `http://localhost:11434/api/chat` | `https://openrouter.ai/api/v1/chat/completions` |
| **Model Selection** | Fixed `llama3.2` | User-selected from `~google/`, `~openai/`, `~anthropic/` |
| **Context / Doc Budget** | `num_ctx: 4096`, `max_chars: 7000` | `max_chars: 16_000` |
| **Generation Limits** | `num_predict: 400`, `temperature: 0.2` | `max_tokens: 1500`, `reasoning: {"effort": "low"}` |
| **Lifecycle Management** | Auto-detects binary, launches hidden (`ollama app.exe hidden`), pulls model with streaming progress | OAuth PKCE with `$10` default spending limit (`SPENDING_LIMIT`), pre-flight `check()` |
| **Error Mapping** | Raises `FriendlyError` on pull/start issues | Maps HTTP/stream errors (`401`, `402`, `403`, `400`, `404`) to `AIProblem` |

`write_answer()` formats the prompt, enforces the `NOT_FOUND` fallback, appends up to 2 deduplicated source links (`-# From: [repo file](<url>)`), and truncates answers to fit within `1500` characters (relay `MAX_ANSWER`), closing any unclosed markdown code fences (` ``` `).

### 3.5 Windows Desktop & Microsoft Store Integration (`app/windows.py`, `app/autostart.py`, `app/msstore.py`)

- **Single-Instance & System Tray (`app/windows.py`)**:
  - `OnlyOne` uses Win32 named mutex (`Local\<app_name>-running`) and named events (`Local\<app_name>-open`, `Local\<app_name>-quit`) via `ctypes` so launching a second instance brings the existing window to the foreground, and `--quit`/`--remove` can cleanly shut down a running instance.
  - `Desktop` uses `pythonnet` (`clr` + `System.Windows.Forms.NotifyIcon`) to place a tray icon by the clock and intercept `UserClosing` events (hiding the window instead of exiting once setup is complete).
- **Autostart (`app/autostart.py`)**:
  - For standard frozen `.exe` builds: writes `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` with `"<exe>" --background` and respects Windows' `StartupApproved\Run` state.
  - For Microsoft Store builds: delegates to WinRT `StartupTask.get_async("SkillBot")` (`msstore.py`), as Store apps cannot write to the `Run` registry key.
- **Microsoft Store Sandbox Adaptations (`app/msstore.py`)**:
  - Detects Store packaging via `kernel32.GetCurrentPackageFamilyName`.
  - Uses `LOCALAPPDATA\Packages\<family>\LocalState` for all app data so Windows removes everything on uninstall.
  - Replaces `keyring` (which persists in Windows Credential Manager after uninstall) with `msstore.Keys`, encrypting `"relay"` and `"openrouter"` secrets using Windows DPAPI (`crypt32.CryptProtectData` / `CryptUnprotectData` with `CRYPTPROTECT_UI_FORBIDDEN`).
  - Calls `RegisterApplicationRestart("--background", 8)` so Store updates relaunch the background service.

---

## 4. Data Architecture & Schema Specifications

### 4.1 Relay SQLite Schema (`relay/store.py`)

| Table | Columns | Purpose |
| :--- | :--- | :--- |
| `apps` | `id TEXT PRIMARY KEY`, `token_hash TEXT UNIQUE NOT NULL`, `created REAL NOT NULL` | Registered desktop app instances; only SHA-256 of bearer token is stored. |
| `links` | `state_hash TEXT PRIMARY KEY`, `app_id TEXT NOT NULL`, `expires REAL NOT NULL`, `computer TEXT` | Short-lived (15 min) single-use OAuth link states (`DELETE ... RETURNING`). |
| `servers` | `guild_id INTEGER PRIMARY KEY`, `app_id TEXT UNIQUE NOT NULL`, `name TEXT NOT NULL`, `channel_id INTEGER`, `computer TEXT` | 1:1 mapping between a Discord guild and an app instance, plus optional restricted channel. |
| `questions` | `id INTEGER PRIMARY KEY AUTOINCREMENT`, `guild_id INTEGER NOT NULL`, `channel_id INTEGER NOT NULL`, `message_id INTEGER NOT NULL`, `user_id INTEGER NOT NULL`, `text TEXT NOT NULL`, `created REAL NOT NULL` | Pending `/ask` queue; deleted upon Discord delivery or after `KEEP_QUESTION_SECONDS` (7 days). |

### 4.2 Relay HTTP & WebSocket Protocol

- **HTTP Endpoints**:
  - `POST /api/register`: Issues a 32-byte URL-safe bearer token (rate-limited: `10/hr` per IP, `500/hr` total).
  - `POST /api/link`: Authenticated; creates a 15-minute `state`, returns Discord OAuth2 authorize URL and 6-digit `code_for(state)`.
  - `GET /callback`: Exchanges Discord `code` for `guild` metadata, creates an in-memory `Approval` (`CONFIRM_SECONDS = 15m`), renders confirmation HTML with computer name, 6-digit code, and replacement warning if guild is already linked.
  - `POST /confirm`: Consumes `Approval` key, persists `link_server()`, notifies both old and new apps via WebSocket.
- **WebSocket Messages (`/api/connect`)**:
  - *Relay -> App*:
    - `{"type": "server", "server": {"name", "channel_id", "channels"} | null}`
    - `{"type": "linked"}`
    - `{"type": "question", "id": int, "text": str}`
    - `{"type": "delivered", "id": int}`
  - *App -> Relay*:
    - `{"type": "answer", "id": int, "text": str}`
    - `{"type": "set_channel", "channel_id": str | null}`

### 4.3 Local Desktop App Storage (`app/config.py`)

Stored under `SKILLBOT_HOME`, `LocalState` (Store), `%LOCALAPPDATA%\SkillBot` (Windows), `~/Library/Application Support/SkillBot` (macOS), or `$XDG_DATA_HOME/skillbot` (Linux):
- `settings.json`: Atomic writes via `.tmp` + `os.replace()`. Stores `owner`, `repos` (`[{name, branch}]`), `ai` (`"ollama"` | `"openrouter"`), `model`, `autostart`, and `told_still_running`. **Never stores secrets.**
- `docs/<owner>/<repo>/`: Cached markdown files.
- `logs/skillbot.log`: Rotating log file.
- `window/`: Fixed PyWebView storage path.
- **Credentials**: OS Credential Manager (`keyring` under `app_name()`) or `keys/` (DPAPI-encrypted files in Store builds) for `"relay"` and `"openrouter"` tokens.

---

## 5. End-to-End System Workflows

### 5.1 App Registration & Discord Server Linking Workflow

```mermaid
sequenceDiagram
    actor Admin as Community Operator / Admin
    participant App as SkillBot Desktop App
    participant Relay as SkillBot Relay
    participant Discord as Discord OAuth2

    App->>Relay: POST /api/register
    Relay-->>App: {token} (SHA-256 stored in apps)
    App->>App: Save token in OS Credential Store / DPAPI
    App->>Relay: WSS /api/connect (Authorization: Bearer token)

    Admin->>App: Click "Add to Discord"
    App->>Relay: POST /api/link {name: platform.node()}
    Relay-->>App: {url, code (6-digit)}
    App->>Admin: Display 6-digit code & open url in browser

    Admin->>Discord: Authorize bot on Guild (scope: identify bot applications.commands)
    Discord-->>Relay: GET /callback?code=...&state=...
    Relay->>Discord: POST /api/v10/oauth2/token (exchange code)
    Discord-->>Relay: {guild: {id, name}} (trusted guild_id)
    Relay-->>Admin: Render /confirm page (Computer name + 6-digit code)

    Admin->>Admin: Verify code matches App window
    Admin->>Relay: POST /confirm {key}
    Relay->>Relay: Store.link_server(guild_id, app_id, name, computer)
    Relay-->>App: WS {"type": "linked"} + {"type": "server", ...} + waiting questions
    Relay-->>Admin: "Connected to <Guild>"
```

### 5.2 `/ask` Question & Answer Delivery Workflow

```mermaid
sequenceDiagram
    actor User as Discord Contributor
    participant Discord as Discord
    participant Relay as SkillBot Relay
    participant App as SkillBot App
    participant AI as Ollama / OpenRouter

    User->>Discord: /ask question:"How do I set up?"
    Discord->>Relay: Interaction Event
    Relay->>Relay: Check server, channel_id, perms, MAX_WAITING < 20
    Relay-->>Discord: Reply: "> question\n*Reading the docs...*" (or offline notice)
    Relay->>Relay: Store.add_question(...)
    Relay->>App: WS {"type": "question", "id", "text"}

    App->>App: Docs.find(question, ai.max_chars) [BM25 + repo boost]
    App->>AI: chat(RULES, docs + question)
    AI-->>App: Answer text
    App->>App: Format footer links & cap <= 1500 chars
    App->>Relay: WS {"type": "answer", "id", "text"}

    Relay->>Relay: Verify question.guild_id == server.guild_id
    alt Age < 10 minutes
        Relay->>Discord: message.edit(answer, allowed_mentions=none)
    else Age >= 10 minutes
        Relay->>Discord: channel.send("<@user>\n" + answer, suppress_embeds=True)
    end
    Relay->>Relay: Store.delete_question(id)
    Relay-->>App: WS {"type": "delivered", "id"}
```

### 5.3 OpenRouter OAuth PKCE Connection Workflow

```mermaid
sequenceDiagram
    actor Operator as Operator
    participant App as SkillBot App (openrouter.py)
    participant Browser as System Browser
    participant OR as OpenRouter (openrouter.ai)

    App->>App: Generate verifier, S256 challenge, state
    App->>App: Start ephemeral HTTP server on 127.0.0.1:0
    App->>Browser: Open openrouter.ai/auth?callback_url=localhost:port/callback&limit=10
    Operator->>OR: Sign in & approve SkillBot key
    OR-->>Browser: Redirect to http://127.0.0.1:port/callback?code=...&state=...
    Browser->>App: GET /callback
    App->>App: Verify state (constant-time compare_digest)
    App->>OR: POST /api/v1/auth/keys {code, code_verifier, S256}
    OR-->>App: {key}
    App->>App: Save key in OS Credential Store / DPAPI & stop local server
```

---

## 6. Security Model & Threat Mitigation Strategy

| Threat Vector | Attack Scenario | SkillBot Mitigation Architecture |
| :--- | :--- | :--- |
| **Token / Secret Compromise** | Attacker extracts Discord bot token or OpenRouter key from client binaries or settings files. | `DISCORD_BOT_TOKEN` and `DISCORD_CLIENT_SECRET` reside solely on the relay. App tokens and OpenRouter keys are stored only in OS Credential Manager (`keyring`) or DPAPI-encrypted `LocalState/keys` (`msstore.Keys`), never in `settings.json`. |
| **OAuth Guild Spoofing** | Attacker tampers with `guild_id` query parameter in browser URL during `/callback`. | `Relay.approved_server()` ignores URL `guild_id` and exchanges the OAuth `code` directly with Discord's `/api/v10/oauth2/token` endpoint to obtain the authoritative `guild` object. |
| **Link Hijacking / Unintended Server Takeover** | Attacker sends an OAuth link to a server admin to hijack their server's `/ask` traffic. | Linking is not finalized until `/confirm` *after* Discord OAuth. The `/confirm` page displays the target computer's sanitized name (`clean_name()`), a 6-digit `code_for(state)` to match against the app, and an explicit replacement warning. |
| **Clickjacking / Frame Embedding** | Malicious site iframes the relay's `/confirm` page to trick an admin into clicking Connect. | `PAGE_HEADERS` enforces `Content-Security-Policy: ... frame-ancestors 'none'; form-action 'self'`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and `Cache-Control: no-store`. |
| **Cross-Tenant Answer Injection** | Compromised app attempts to submit an answer for another Discord server's question ID. | `Relay.handle()` strictly checks `question["guild_id"] != server["guild_id"]` and silently drops cross-guild answers. |
| **Prompt Injection via Docs** | Malicious text in a public GitHub README attempts to hijack the LLM's behavior or ping `@everyone`. | System prompt (`RULES`) marks docs as untrusted reference text; `SkillBotDiscord` enforces `NO_PINGS` (`AllowedMentions.none()`), `suppress_embeds=True`, and `MAX_ANSWER = 1500`. |
| **Registration DoS** | Attacker floods `/api/register` to exhaust relay SQLite storage. | Sliding-window in-memory rate limits: `NEW_APPS_PER_ADDRESS = 10` per hour and `NEW_APPS_IN_TOTAL = 500` per hour. |
| **Unicode / Bidi Spoofing** | Malicious computer or server name uses control/bidi characters to deceive admins. | `clean_name()` strips non-printable characters, normalizes whitespace, and truncates to 40 characters; HTML output is escaped via `html.escape()`. |

---

## 7. Deployment & Packaging Architecture

### Relay Deployment
- **Containerized (`Dockerfile`)**: `python:3.12-slim` image copying only `relay/` and `relay/requirements.txt` (enforced via `.dockerignore` and `.railwayignore`).
- **Cloud Hosting (Railway)**: Requires a persistent volume mounted at `DATA_DIR` / `RAILWAY_VOLUME_MOUNT_PATH` for `relay.db`, `PORT`, `RELAY_URL` (`https://...`), and Discord environment variables.

### Windows Desktop Packaging (`installer/build.py`)
1. **Freezing**: PyInstaller bundles `installer/start.py`, `app/ui`, `winrt` modules, and a baked-in `relay_url.txt` into `dist/SkillBot/`.
2. **Standard Installer (`SkillBot-Setup.exe`)**: Compiled with Inno Setup 6 (`installer/setup.iss`). Installs per-user without admin rights, preserves `settings.json` on upgrade (`--quit` stops running copy), and cleans up data/keys on uninstall (`--remove`).
3. **Microsoft Store Package (`SkillBot.msix`)**: Built with `--store` using `installer/store/AppxManifest.xml`, generated multi-scale logo assets (`draw_logos`), `makepri`, and `makeappx`.

---

## 8. Architectural Limitations & Potential Improvements

While SkillBot's architecture is intentionally minimalist, low-cost, and privacy-preserving, several areas present clear opportunities for engineering improvements:

1. **Hybrid Retrieval (BM25 + Local Embeddings)**:
   - *Current Functioning*: `Docs.find()` relies purely on lexical BM25 matching with simple plural stripping. Questions phrased with synonyms (e.g., *"compile"* vs *"build"*, *"auth"* vs *"login"*) may score poorly or miss relevant chunks.
   - *Improvement*: Introduce lightweight local vector embeddings (e.g., via Ollama's `/api/embeddings` or a small ONNX model) combined with BM25 via Reciprocal Rank Fusion (RRF), falling back to pure BM25 when embeddings are unavailable.
2. **Configurable Documentation Discovery**:
   - *Current Functioning*: `DOC_FILES` in `app/docs.py` hardcodes 7 exact file paths (`README.md`, `CONTRIBUTING.md`, `SETUP.md`, `FAQ.md`, `docs/README.md`, `docs/setup.md`, `docs/installation.md`). Projects using `docs/*.md`, `DEVELOPMENT.md`, `ARCHITECTURE.md`, or wikis are partially missed.
   - *Improvement*: Query the GitHub Git Trees API (`GET /repos/{owner}/{repo}/git/trees/{branch}?recursive=1`) with an ETag cache to discover all `*.md` files under configurable path patterns and size budgets.
3. **Incremental / Conditional GitHub Sync**:
   - *Current Functioning*: `copy_docs()` re-downloads all `DOC_FILES` every 24 hours (`REFRESH_DOCS_SECONDS`), consuming unauthenticated GitHub rate limits (60 req/hr for `api.github.com` when discovering repos) and bandwidth.
   - *Improvement*: Persist `ETag` / `If-None-Match` headers per repo/file in `settings.json` or a local metadata file to skip unchanged files (`304 Not Modified`) and support an on-demand "Refresh Docs" button in the UI.
4. **Relay Horizontal Scalability & Persistence of Approvals**:
   - *Current Functioning*: `Relay.sockets`, `Relay.approvals`, and `Relay.registered` are stored in-memory in a single Python process (`aiohttp`), and `Store` uses local SQLite. This limits the relay to a single instance and loses pending `/confirm` approvals on restart.
   - *Improvement*: Move `approvals` and rate-limit counters into SQLite (or Redis if scaling beyond a single node) and consider PostgreSQL + Redis pub/sub if a single relay ever exceeds single-process WebSocket capacity.
5. **Concurrent Question Answering & Per-User/Server Fairness**:
   - *Current Functioning*: `Service.answer_all()` processes `self.questions` sequentially one-by-one. A slow local Ollama inference (~10–30s) blocks subsequent questions in the queue, and `MAX_WAITING = 20` is global per server without per-user throttling.
   - *Improvement*: Allow bounded concurrency when using OpenRouter (e.g., `asyncio.Semaphore(3)`) while keeping local Ollama serialized, and add per-user cooldowns on `/ask` in `SkillBotDiscord` to prevent one user from filling `MAX_WAITING`.
6. **Cross-Platform Desktop Support (macOS & Linux)**:
   - *Current Functioning*: `app/config.py` already handles macOS/Linux data paths and `app/ai.py` handles Ollama paths on macOS/Linux, but `windows.py` (tray icon, single-instance mutex) and `autostart.py` are Windows-only.
   - *Improvement*: Add lightweight tray/single-instance implementations (e.g., `pystray` + file locks on POSIX, `LaunchAgents` plist on macOS, `.desktop` autostart on Linux) to bring feature parity to non-Windows operators.
7. **SQLite Connection Lifecycle Hygiene**:
   - *Current Functioning*: `Store` opens a `sqlite3.Connection` in `__init__` without an explicit `close()` method, triggering `ResourceWarning: unclosed database` in test suites.
   - *Improvement*: Implement `Store.close()` and context-manager support (`__enter__`/`__exit__`), closing the store cleanly on relay shutdown and in unit tests.
