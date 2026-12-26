# Gitcord Architecture

Gitcord connects **GitHub** (issues, pull requests, reviews, comments) with **Discord** (slash commands, channel announcements, DMs, and role updates).

It is designed around **one isolated instance per GitHub organisation** (for example, one instance for **AOSSIE** and a separate instance for **Stability Nexus**). Each instance has its own config file, secrets, Discord bot application, and SQLite database.

---

## Overall System (Two Isolated Instances)

```mermaid
flowchart LR
    subgraph Host["Single Host (or Separate Hosts)"]
        subgraph Aossie["AOSSIE Instance (Isolated)"]
            A_ENV[".env (AOSSIE secrets)"] --> A_BOT["ghdcbot bot + run-once"]
            A_CFG["config/aossie.local.yaml"] --> A_BOT
            A_BOT <--> A_DB[("SQLite /data/state.db<br/>(AOSSIE volume)")]
        end

        subgraph Stability["Stability Nexus Instance (Isolated)"]
            S_ENV[".env.stability (SN secrets)"] --> S_BOT["ghdcbot bot + run-once"]
            S_CFG["config/stability.local.yaml"] --> S_BOT
            S_BOT <--> S_DB[("SQLite /data/state.db<br/>(SN volume)")]
        end
    end

    A_BOT <-->|"GitHub REST / GraphQL"| GH_A["GitHub: AOSSIE-Org (25+ repos)<br/>+ AOSSIE-Org/.github/gitcord.yaml"]
    A_BOT <-->|"Discord Gateway + REST"| DC_A["AOSSIE Discord Server"]

    S_BOT <-->|"GitHub REST / GraphQL"| GH_S["GitHub: StabilityNexus<br/>+ StabilityNexus/.github/gitcord.yaml"]
    S_BOT <-->|"Discord Gateway + REST"| DC_S["Stability Nexus Discord Server"]
```

---

## 1. Main Parts of Gitcord

1. **Discord Bot (`src/ghdcbot/bot.py`)**
   - `run_bot()` starts a `discord.Client` with `app_commands.CommandTree`, registers slash commands (`/link`, `/verify-link`, `/unlink`, `/profile`, `/open-prs`, `/pr`, `/issue`, `/who-is`, `/pr-status`, `/repo-health`, `/sync`, `/pr-channel`, `/assign-issue`, `/create-issue`, plus social commands via `register_social_commands()`), and listens to `on_message` for passive PR URL previews and `on_member_join` for welcome DMs.
2. **Sync Engine (`src/ghdcbot/engine/orchestrator.py`)**
   - `Orchestrator.run_once()` / `_run_once_body()` drives a full sync cycle: loads config routes, fetches GitHub events since the last cursor, saves contributions, evaluates role assignments, dispatches Discord notifications and timeline/inactivity updates, writes audit reports, and advances the cursor.
3. **GitHub & Discord Adapters (`src/ghdcbot/adapters/`)**
   - **GitHub REST/GraphQL (`src/ghdcbot/adapters/github/rest.py`):** `GitHubRestAdapter` lists org repos, ingests issues/PRs/reviews/comments, and writes comments/assignments/issues. Auth is resolved by `resolve_github_token()` in `src/ghdcbot/adapters/github/app_auth.py` (PAT or GitHub App).
   - **GitHub Identity (`src/ghdcbot/adapters/github/identity.py`):** `GitHubIdentityReader` checks a user's GitHub profile bio for verification codes.
   - **Discord (`src/ghdcbot/adapters/discord/api.py`, `writer.py`):** `DiscordApiAdapter` reads guild member roles and sends/edits channel messages and DMs.
   - Adapters are instantiated dynamically via `build_adapter()` in `src/ghdcbot/plugins/registry.py`.
4. **Storage (`src/ghdcbot/adapters/storage/sqlite.py`)**
   - `SqliteStorage` stores all persistent state in `<data_dir>/state.db` using SQLite WAL mode (`_configure_wal()`).
   - Key tables created in `SqliteStorage.init_schema()`: `contributions`, `scores`, `cursors`, `identity_links`, `issue_requests`, `notifications_sent`, `social_profiles`, `pr_channel_announcements`, `issue_channel_announcements`, `issue_inactivity_tracking`, `repo_channel_routes`, and `pr_head_observations`.
5. **Config & Remote `.github/gitcord.yaml` (`src/ghdcbot/config/`)**
   - `load_config()` (`src/ghdcbot/config/loader.py`) loads `.env` (`load_dotenv()`), parses the local YAML (supporting relative `!include` via `_construct_include()`), and expands `${VAR}` placeholders via `_expand_env_vars()`.
   - If `remote_config.enabled` is `true`, `_merge_remote_into_bootstrap()` calls `fetch_remote_config_yaml()` (`src/ghdcbot/config/remote.py`) to fetch `gitcord.yaml` from `<owner>/<repo>` (usually `<org>/.github`) via the GitHub Contents API, caches it to `<data_dir>/remote_config_cache.yaml` (if `write_remote_cache=True`), and merges it with `apply_bootstrap_overlays()`.
   - **Overlay precedence (`apply_bootstrap_overlays()`):** remote YAML wins for shared org settings, while local bootstrap keeps `remote_config`, `runtime.data_dir`, `github.token`, and `discord.token` (so secrets and host paths never live in the public `.github` repo). If GitHub is unreachable, `_read_remote_cache()` falls back to the cached YAML.

---

## 2. How an Instance Knows Its Organisation and Repos

- **Organisation:** Configured in `github.org` (`GitHubConfig` in `src/ghdcbot/config/models.py`) and passed to `GitHubRestAdapter` in `build_orchestrator()` (`src/ghdcbot/cli.py`) and `run_bot()` (`src/ghdcbot/bot.py`).
- **Repository discovery:** `GitHubRestAdapter._list_repos()` / `_list_repos_from_path()` queries `GET /orgs/{self._org}/repos` (with pagination and `user_fallback` support if `github.user_fallback` is enabled).
- **Allow / Deny filtering:** `github.repos` (`RepoFilterConfig` in `src/ghdcbot/config/models.py`) supports `mode: "allow"` or `mode: "deny"` with a list of `names`.
  - When Discord `/pr-channel set` routes are loaded by `apply_stored_channel_routes()` (`src/ghdcbot/engine/channel_routes.py`), `apply_channel_routes()` appends any Discord-routed repo to `repos.names` when in `allow` mode so it gets scanned.
  - Note: `GitHubRestAdapter.list_all_org_repo_names()` intentionally bypasses the allow/deny filter so `/pr-channel` autocomplete can discover unrouted org repos.

---

## 3. How Gitcord Tells Repos, PRs, and Issues Apart

Even if two repositories in the same org both have **PR #205** or **Issue #205**, Gitcord keeps them separate by keying on `(repo, number)`:

- **Contribution events:** Every `ContributionEvent` carries `repo` and `payload` (which includes `pr_number` or `issue_number`). `SqliteStorage.record_contributions()` (`src/ghdcbot/adapters/storage/sqlite.py`) deduplicates using `_contribution_event_already_stored()` and `_contribution_dedupe_key()`.
- **Tracked channel announcements (`SqliteStorage.init_schema()`):**
  - `pr_channel_announcements` uses `PRIMARY KEY (repo, pr_number)`.
  - `issue_channel_announcements` uses `PRIMARY KEY (repo, issue_number)`.
  - `issue_inactivity_tracking` uses `PRIMARY KEY (repo, issue_number, github_user)`.
  - `pr_head_observations` uses `PRIMARY KEY (repo, pr_number, head_sha)`.
- **Notification deduplication (`src/ghdcbot/engine/notifications.py`):**
  - Channel and DM dedupe keys stored in `notifications_sent` include `event.repo` and the PR/issue number (for example, `f"pr_opened_channel:{event.repo}:{pr_number}:{channel_id}"` in `send_pr_opened_channel_notification()` and `f"issue_channel_lifecycle:{event.repo}:{issue_number}:closed"` in `update_issue_channel_announcement_for_event()`).

---

## 4. How Events Flow from GitHub to Discord Channels and DMs

### Sync Run Flow

```mermaid
sequenceDiagram
    participant Sched as CLI / Scheduler / /sync
    participant Orch as Orchestrator._run_once_body
    participant GH as GitHubRestAdapter
    participant DB as SqliteStorage
    participant Notif as notifications.py
    participant DC as DiscordApiAdapter

    Sched->>Orch: run_once()
    Orch->>DB: init_schema() + apply_stored_channel_routes()
    Orch->>DB: get_cursor("github") + _load_repo_retry_cursors()
    Orch->>GH: list_contributions(prior_cursor, repo_since)
    GH-->>Orch: ContributionEvent stream (across org repos)
    Orch->>DB: record_contributions(contributions)
    Orch->>DC: list_member_roles()
    Orch->>GH: list_open_issues() & list_open_pull_requests()
    Orch->>Notif: _send_notifications_for_new_events() (sorted by created_at)
    Notif->>DB: _claim_notification_sent()
    Notif->>DC: create_message / edit_message / send_dm
    Orch->>Orch: refresh_pr_channel_timelines / coderabbit / inactivity
    Orch->>DB: set_cursor("github", cursor_after) (active mode only)
```

### "PR Opened" Event Flow (GitHub → Discord)

```mermaid
flowchart TD
    A["GitHub: PR #205 opened in repo X"] --> B["GitHubRestAdapter._ingest_repo() yields ContributionEvent(pr_opened)"]
    B --> C["_send_notifications_for_new_events() in orchestrator.py"]
    C --> D["send_pr_opened_channel_notification() in notifications.py"]
    D --> E{"_channel_for_repo(pr_open_channels, repo)?"}
    E -- "No route" --> F["Skip channel post (returns False)"]
    E -- "Channel ID found" --> G{"_claim_notification_sent() in SQLite?"}
    G -- "Already claimed" --> H["Skip duplicate"]
    G -- "Claimed" --> I["Discord create_message(channel_id, ...)"]
    I -- "Success" --> J["save_pr_channel_announcement(repo, pr_number, channel_id, message_id)"]
    I -- "Failure" --> K["_release_notification_claim() so next sync can retry"]
    C --> L["If unverified author & pr_opened_github_comment=true: send_pr_opened_github_link_comment()"]
```

- **Chronological ordering:** `_send_notifications_for_new_events()` (`src/ghdcbot/engine/orchestrator.py`) sorts all fetched events by `_notification_event_sort_key` (`event.created_at`) before dispatching.
- **Channel vs. DM:**
  - `pr_opened` and `issue_opened` go to repo-mapped Discord channels (`send_pr_opened_channel_notification()` / `send_issue_opened_channel_notification()` in `src/ghdcbot/engine/notifications.py`). Subsequent lifecycle updates (`pr_merged`, `pr_closed`, `pr_reopened`, `issue_assigned`, `issue_unassigned`, `issue_closed`, `issue_reopened`) edit those tracked messages in place.
  - `pr_review_result`, `pr_merged`, `pr_closed`, `pr_reopened`, `issue_assigned`, and `issue_reopened` send DMs to **verified** linked users via `send_notification_for_event()` (unless `notifications.channel_id` overrides DMs to a channel). *(Note: `pr_review_requested` exists in `NotificationConfig` and `notifications.py`, but `GitHubRestAdapter` in `src/ghdcbot/adapters/github/rest.py` does not currently emit `pr_review_requested` events, so review-requested DMs are not sent today.)*
- **Dry-run / Observer safety:** In `RunMode.DRY_RUN` or `RunMode.OBSERVER`, `MutationPolicy.allow_discord_mutations` is `False`, no Discord messages are sent, and `_run_once_body()` leaves the `github` cursor unchanged.

---

## 5. How Repos Are Routed to Channels (and What Happens With No Route)

- **Two sources of routes:**
  1. Static YAML mapping in `discord.pr_open_channels` (`repo_name -> channel_id`).
  2. Dynamic Discord routes set via `/pr-channel set` (`bot.py`) and persisted in SQLite table `repo_channel_routes`.
- **Merging routes:** On startup and before each sync, `apply_stored_channel_routes()` (`src/ghdcbot/engine/channel_routes.py`) layers SQLite routes on top of the YAML base (`apply_channel_routes()`), with Discord routes overriding YAML for the same repo.
- **Case-insensitive lookup:** `_channel_for_repo()` (`src/ghdcbot/engine/notifications.py`) checks exact match first and falls back to case-insensitive matching (`name.lower() == wanted`).
- **What happens when there is NO route:**
  - `send_pr_opened_channel_notification()` and `send_issue_opened_channel_notification()` see `channel_id is None` and immediately return `False` — **no channel announcement is posted** (and nothing is saved to `pr_channel_announcements` / `issue_channel_announcements`, so later lifecycle edits also skip that PR/issue).
  - Personal DMs (for verified users) and `discord.activity_channel_id` / weekly `discord.digest` still work independently of `pr_open_channels`.

---

## 6. How User Linking, Roles, and Command Permissions Work Per Org

- **User linking (`src/ghdcbot/engine/identity_linking.py`):**
  - Users run `/link <github_username>` in Discord (`bot.py`). `IdentityLinkService.create_claim()` generates a short-lived verification code (`ttl_minutes=10`) and stores it in `identity_links`.
  - The user puts that code in their GitHub profile bio and runs `/verify-link` (or clicks Verify). `IdentityLinkService.verify_claim()` calls `GitHubIdentityReader` (`src/ghdcbot/adapters/github/identity.py`) to verify the code and marks `verified = 1` in SQLite.
  - Because each instance has its own `state.db`, verification links are **per-instance (per-org)** unless a user links separately in each Discord server.
- **Role updates (`src/ghdcbot/engine/orchestrator.py`):**
  - `_run_once_body()` fetches guild member roles via `discord_reader.list_member_roles()` and evaluates `merge_role_rules` and `repo_contributor_roles` against the verified user's merged PRs in `recent = self.storage.list_contributions(period_start)`.
  - If `list_member_roles()` returns `None` (API error/rate limit), role updates are skipped to prevent false grants/removals.
- **Command permissions (`src/ghdcbot/discord_command_permissions.py`):**
  - `slash_command_allowed()` checks `discord.unrestricted_slash_commands` (testing only), then looks up `discord.command_permissions[command_name]` (`SlashCommandPermissionRule`: `role_ids`, `role_names`, `allow_discord_administrators`).
  - If no rule is set for a command: commands with `allow_all_by_default=True` (such as `/pr-status`, `/create-issue` when unconfigured) are open; restricted commands fall back to `_legacy_issue_assignee_allowed()` (`assignments.issue_assignees` role names), and `/pr-channel` falls back to the `sync` rule via `permission_rule_name()`.

---

## 7. What Happens With 25+ Repos (Scale, Rate Limits, Failures, DB Growth)

- **API calls per sync (`src/ghdcbot/adapters/github/rest.py`):**
  - Ingestion is **sequential** (`for repo in repos:` in `GitHubRestAdapter.list_contributions()`).
  - For each repo, `_ingest_repo()` fetches: issues (`_collect_issue_events`), PRs (`_collect_pull_request_events`), issue comments (`_ingest_issue_comments`), PR comments (`_ingest_pr_comments`), plus per-PR reviews/commits and per-issue timeline events for items updated since `since`.
  - Additionally, `_run_once_body()` calls `list_open_issues()` and `list_open_pull_requests()` across all included repos, plus optional CodeRabbit reminder and issue-inactivity checks.
  - Across 25+ active repos, a sync can easily make **hundreds to thousands of REST requests**, especially on a cold cursor or high-activity window.
- **Rate limits & retries (`src/ghdcbot/adapters/github/rest.py`):**
  - `_is_rate_limit_exhausted()` detects HTTP `429` or `403` with `X-RateLimit-Remaining: 0` or `Retry-After`.
  - `_rate_limit_sleep_seconds()` sleeps until `Retry-After` or `X-RateLimit-Reset` (up to `_GITHUB_MAX_RATE_LIMIT_RECOVERIES = 10` recoveries), and transient `502`/`503`/`504` responses retry with exponential backoff (`_GITHUB_RETRY_BACKOFF_SECONDS = (1.0, 2.0, 4.0)`).
  - **Sync time:** Because repos are processed one by one and rate-limit recovery sleeps in-process, a rate-limited sync across 25+ repos can take minutes.
- **Failures in one repo:**
  - `GitHubRestAdapter` tracks incomplete repos in `sync_incomplete_repos` and `sync_repo_listing_incomplete`.
  - In `_run_once_body()` (`src/ghdcbot/engine/orchestrator.py`), `_save_repo_retry_cursors()` saves per-repo restart cursors (`github:retry:<repo>`) so **only the failed repo** is re-read from its earlier timestamp on the next sync, while the global `github` cursor still advances for healthy repos (unless `repo_listing_incomplete` is true or storage lacks retry cursor support).
- **Database growth:**
  - `contributions` and `notifications_sent` are append/insert tables and grow monotonically over time. `SqliteStorage` does not automatically prune old `contributions` or `notifications_sent` rows during `run_once()` (only retention/export helpers exist outside the sync loop — confirm `audit_events.jsonl` and `state.db` size periodically).

---

## 8. How to Add a New Repo or Organisation (Step by Step)

### Adding a New Repository to an Existing Organisation
1. **If `github.repos` is omitted or `mode: "deny"` (and repo is not denied):**
   - Nothing to change for ingestion — `GitHubRestAdapter._list_repos()` discovers new non-archived org repos automatically on the next sync.
   - To announce PRs/issues in Discord, either run `/pr-channel set repo:<name> channel:#channel` in Discord or add it to `discord.pr_open_channels` in YAML (or `<org>/.github/gitcord.yaml`).
2. **If `github.repos.mode: "allow"`:**
   - Either add the repo name to `github.repos.names` in config (and `discord.pr_open_channels` if desired), **or** run `/pr-channel set` in Discord (`apply_channel_routes()` automatically adds Discord-routed repos to `repos.names` in `allow` mode).
3. Verify with `ghdcbot --config <path> validate`.

### Adding a New Organisation (Isolated Instance)
Follow `docs/DOCKER.md` ("Multiple organizations") and `docker-compose.instance.example.yml`:
1. Create a **separate Discord application & bot token** in the Discord Developer Portal (enable **Server Members Intent**, and **Message Content Intent** if using `pr_preview_channels`).
2. Create a **separate GitHub PAT or GitHub App installation** scoped to the new org.
3. Create isolated files:
   - `.env.<org>` (tokens)
   - `config/<org>.local.yaml` (`github.org`, `discord.guild_id`, `runtime.data_dir: "/data"`, channels, or `remote_config` pointing to `<org>/.github/gitcord.yaml`)
   - `docker-compose.<org>.local.yml` (copied from `docker-compose.instance.example.yml`, updating `env_file`, config mount/command, and volume)
4. Validate before starting:
   `docker compose -p gitcord-<org> -f docker-compose.<org>.local.yml --env-file .env.<org> run --rm bot --config /app/config/<org>.local.yaml validate`
5. Start with a unique Compose project name (`-p gitcord-<org>`) so Docker volumes stay isolated:
   `docker compose -p gitcord-<org> -f docker-compose.<org>.local.yml --env-file .env.<org> up -d --build`
   `docker compose -p gitcord-<org> -f docker-compose.<org>.local.yml --env-file .env.<org> --profile scheduler up -d`

---

## Verification: `docs/DOCKER.md` vs. Code & Compose Files

Checked `docs/DOCKER.md`, `docker-compose.yml`, and `docker-compose.instance.example.yml` against `src/ghdcbot/`:

1. **GitHub App PEM mount mismatch:**
   - `docker-compose.yml` requires `GITCORD_PEM_HOST` and mounts `${GITCORD_PEM_HOST}:/secrets/gitcordapp.pem:ro` for GitHub App auth (`resolve_github_token()` in `src/ghdcbot/adapters/github/app_auth.py`).
   - `docker-compose.instance.example.yml` and the "Multiple organizations" section of `docs/DOCKER.md` still only document `GITHUB_TOKEN` (PAT) and omit the `GITCORD_PEM_HOST` volume mount. Multi-org deployments using GitHub App auth must add that volume mount manually.
2. **Volume isolation depends on `-p <project_name>`:**
   - `docker-compose.instance.example.yml` defines `volumes: gitcord_instance_data:`. Isolation between two extra instances relies on passing a unique `-p gitcord-<org>` flag to `docker compose` (otherwise Compose reuses the same project prefix and shares `state.db`).
3. **Host networking (`network_mode: host`):**
   - Both `docker-compose.yml` and `docker-compose.instance.example.yml` use `network_mode: host` (for DNS stability). Since `bot` and `sync-scheduler` do not bind HTTP ports by default, two instances on the same host do not conflict on ports (unless a future health/webhook port is enabled without unique port config).

---

## Risk Check: Where Data from Two Repos or Two Orgs Could Mix

1. **Sharing `data_dir` / `state.db` across two orgs (CRITICAL):**
   - `SqliteStorage` tables (`contributions`, `pr_channel_announcements`, `issue_channel_announcements`, `issue_inactivity_tracking`, `repo_channel_routes`, `pr_head_observations`) store **only the short `repo` name**, not `org/repo`.
   - `cursors` stores a single global key `source = "github"` (not `github:<org>`).
   - If two orgs ever share a `state.db` (or if an existing instance's `github.org` is changed in place without wiping `state.db`), cursors, repo names, PR/issue numbers, and channel routes will collide and mix.
2. **Two repos in the same org:**
   - **Safe** for announcements, tracking, and notification dedupe because primary keys and `dedupe_key` strings include `repo` (e.g. `(repo, pr_number)`, `(repo, issue_number)`).
   - **Intentional org-wide aggregation:** `scores` (`PRIMARY KEY (github_user, period_start, period_end)`) and `merge_role_rules` aggregate across all included repos in the org.
   - **Cannot be confirmed without runtime DB inspection:** If a repo is renamed on GitHub, historical rows in `state.db` under the old `repo` string are not automatically migrated to the new name.

---

## How It Works Today vs. Suggested Improvements

### How It Works Today (Verified in Code)
- One process/container stack per org (`github.org` + `discord.guild_id`), isolated via separate `.env`, YAML config, and `/data/state.db`.
- Sequential REST/GraphQL polling (`GitHubRestAdapter.list_contributions()`) with per-repo retry cursors (`_save_repo_retry_cursors()`).
- Optional remote non-secret config in `<org>/.github/gitcord.yaml` with local cache fallback (`_merge_remote_into_bootstrap()`).

### Suggested Improvements (Not Yet Implemented)
1. **Namespace SQLite rows & cursors by `org`:** Include `org` in `cursors.source` (e.g. `github:<org>`) and repo keys (`<org>/<repo>`) so misconfigured shared volumes or org renames fail safely instead of silently mixing data.
2. **Update `docker-compose.instance.example.yml` & `docs/DOCKER.md`:** Add the optional `GITCORD_PEM_HOST` mount so multi-org instances can use GitHub App auth just like `docker-compose.yml`.
3. **Cap mid-sync cursor (`#362`) & fix same-second `reopen -> close` ordering:** Cap `cursor_after` at `period_end` (sync start time) in `Orchestrator._run_once_body()` so mid-sync events in already-read repos aren't skipped, and break same-second ties between `issue_closed` and `issue_reopened` in `_notification_event_sort_key()`.
4. **Automatic DB pruning:** Add periodic pruning/archival for old `contributions` and `notifications_sent` rows beyond `activity_period_days` so `state.db` doesn't grow indefinitely on 25+ repo orgs.
