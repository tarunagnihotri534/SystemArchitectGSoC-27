# PictoPy System Architecture & CI/CD

PictoPy is an offline, privacy-first desktop photo and video manager. All media indexing, AI inference, and storage run locally on-device using ONNX Runtime and SQLite.

---

## 1. High-Level System Architecture

PictoPy is composed of four runtime components orchestrated by a **Tauri v2** Rust desktop shell:

1. **Frontend UI (`frontend/src`)** — React 19 + TypeScript + Vite application using Redux Toolkit, TanStack Query, Tailwind CSS v4, and shadcn/ui.
2. **Desktop Shell (`frontend/src-tauri`)** — Rust process managing the application window, system tray, autostart, auto-updater, local asset protocol, SSH share tunnel, and sidecar lifecycle.
3. **Main Backend (`backend/`)** — Python FastAPI + Uvicorn server on `http://localhost:52123` handling media indexing, AI inference, database persistence, XMP export, and an embedded album-sharing listener.
4. **Sync Microservice (`sync-microservice/`)** — Python FastAPI + Uvicorn service on `http://localhost:52124` running a `watchfiles` filesystem watcher that notifies the main backend when watched folders change.

```mermaid
flowchart TB
    subgraph Desktop["Tauri v2 Desktop App (frontend/src-tauri)"]
        UI["React 19 + TypeScript UI (Vite / Redux Toolkit)"]
        Rust["Rust Shell (main.rs, commands.rs, services/tunnel.rs)"]
        Tray["System Tray, Updater & Autostart"]
        UI <-->|"Tauri IPC / asset://"| Rust
        Rust --- Tray
    end

    subgraph Sidecars["Local Python Sidecars (PyInstaller)"]
        Backend["PictoPy_Server — FastAPI (:52123)"]
        Sync["PictoPy_Sync — FastAPI (:52124)"]
        ShareSrv["Embedded Share Server (0.0.0.0:52125-52129)"]
        Backend --- ShareSrv
    end

    subgraph Storage["Local Data Directory (user_data_dir/PictoPy)"]
        DB[("SQLite: PictoPy.db")]
        Thumbs["Thumbnails & Video Frames"]
        Models["ONNX Models (downloaded at runtime)"]
    end

    subgraph External["Optional External Interactions"]
        GH["GitHub Releases (ONNX Models & App Updates)"]
        SSH["SSH Tunnel (nokey@localhost.run -> .lhr.life)"]
    end

    UI -->|"HTTP / WebSocket (:52123)"| Backend
    UI -->|"HTTP (:52124)"| Sync
    Rust -->|"Spawn & Health/Shutdown (:52123, :52124)"| Backend
    Rust -->|"Spawn & Health/Shutdown (:52123, :52124)"| Sync
    Sync -->|"watchfiles events -> HTTP (:52123)"| Backend

    Backend <--> DB
    Backend <--> Thumbs
    Backend <--> Models
    Sync -->|"Read watched folders"| DB

    Backend -.->|"Model bootstrap / download"| GH
    Rust -.->|"Tauri Updater check"| GH
    Rust -.->|"ssh -R remote port forwarding"| SSH
    ShareSrv -.->|"Exposed via SSH tunnel"| SSH
```

### Runtime Ports & Protocols

| Service | Bind Address | Port | Purpose |
| --- | --- | --- | --- |
| Vite Dev Server (dev only) | `localhost` | `1420` | Serves frontend during development (`tauri.conf.json`) |
| Main Backend (`PictoPy_Server`) | `localhost` | `52123` | Primary REST API, SSE/WS progress, AI & DB operations |
| Sync Microservice (`PictoPy_Sync`) | `localhost` | `52124` | Filesystem watcher (`watchfiles`) & folder sync |
| Embedded Share Server | `0.0.0.0` | `52125`–`52129` | Serves shared albums over LAN or SSH tunnel |

---

## 2. Backend 4-Layer Architecture & AI Pipeline

The FastAPI backend (`backend/main.py`) follows a strict four-layer separation:

- **`app/routes/`**: HTTP/SSE endpoints and request routing.
- **`app/schemas/`**: Pydantic request/response contracts (source of truth for frontend TypeScript types).
- **`app/utils/`**: Business logic, AI pipelines, metadata extraction, memory curation, and XMP export.
- **`app/database/`**: SQLite data access with `TypedDict` row models.

To prevent heavy AI inference from blocking folder indexing, `lifespan` initializes **two separate `ProcessPoolExecutor` pools**:
- `app.state.indexing_executor` (`INDEXING_MAX_WORKERS`): Dedicated to folder scanning, thumbnail generation, and metadata extraction.
- `app.state.executor` (`max_workers=1`): Serializes AI tagging, SigLIP2 label embedding & scoring sweeps, and debounced XMP exports.

```mermaid
flowchart LR
    subgraph Routes["1. Routes (app/routes/)"]
        R1["folders, images, videos"]
        R2["albums, face_clusters, memories"]
        R3["models, config, share, metadata_export"]
    end

    subgraph Logic["2. Business Logic & Pools (app/utils/)"]
        IdxPool["indexing_executor (ProcessPoolExecutor)"]
        AIPool["executor (Single-Worker ProcessPoolExecutor)"]
        Debounce["ExportDebouncer -> XMP Exporter"]
    end

    subgraph AI["3. On-Device ONNX Models (app/models/)"]
        YOLOObj["YOLOv11 (Nano / Small / Medium) — Object Detection"]
        YOLOFace["YOLOv11 Face (Nano / Small / Medium) — Face Detection"]
        FaceNet["FaceNet_128D — Face Embeddings & Clustering"]
        SigLIP["SigLIP2 Base (Vision + Text + Tokenizer) — Semantic Search"]
    end

    subgraph Data["4. Persistence (app/database/)"]
        SQLite[("PictoPy.db (SQLite)")]
        FS["Thumbnails, Video Frames & XMP Sidecars"]
    end

    R1 & R2 & R3 --> IdxPool
    R1 & R2 & R3 --> AIPool
    R3 --> Debounce --> AIPool

    IdxPool --> FS
    IdxPool --> SQLite
    AIPool --> YOLOObj & YOLOFace & FaceNet & SigLIP
    YOLOObj & YOLOFace & FaceNet & SigLIP --> SQLite
```

### ONNX Model Registry (`backend/app/models/model_registry.py`)

Models are **not** bundled in the installer (verified by CI). They are downloaded on demand from GitHub Releases (`models-v1.0`) into `user_data_dir("PictoPy")/models` with SHA-256 verification:

- **Object Detection (`YOLOv11`)**: `YOLOv11_Nano.onnx`, `YOLOv11_Small.onnx`, `YOLOv11_Medium.onnx`
- **Face Detection (`YOLOv11 Face`)**: `YOLOv11_Nano_Face.onnx`, `YOLOv11_Small_Face.onnx`, `YOLOv11_Medium_Face.onnx`
- **Face Embedding (Required)**: `FaceNet_128D.onnx`
- **Semantic Search (`SigLIP2`)**: `SigLIP2_Base_Vision.onnx`, `SigLIP2_Base_Text.onnx`, `SigLIP2_Base_Tokenizer.json`

---

## 3. SQLite Database Schema (`backend/main.py`)

Tables are initialized in dependency order during FastAPI `lifespan` startup, with `image_xmp_state` triggers attached last to track metadata changes for XMP export:

```mermaid
erDiagram
    folders ||--o{ images : "contains"
    folders ||--o{ videos : "contains"
    images ||--o{ faces : "has"
    images ||--o| image_embeddings : "has"
    images ||--o| image_xmp_state : "tracks"
    images ||--o{ album_images : "in"
    albums ||--o{ album_images : "contains"
    videos ||--o{ video_frames : "extracts"
    video_frames ||--o{ faces : "has"
    face_clusters ||--o{ faces : "groups"
    yolo_classes ||--o{ semantic_labels : "maps"
    memories }o--o{ images : "curates"
    memories }o--o{ videos : "curates"

    folders {
        int id PK
        string path
        bool is_processing
    }
    images {
        int id PK
        int folder_id FK
        string path
        string thumbnail_path
    }
    videos {
        int id PK
        int folder_id FK
        string path
    }
    face_clusters {
        int id PK
        string name
    }
    faces {
        int id PK
        int image_id FK
        int cluster_id FK
        blob embedding
    }
    albums {
        int id PK
        string name
    }
```

---

## 4. Album Sharing & SSH Tunnel Workflow

PictoPy lets users share albums outside their LAN without bundling a heavy tunnel binary. The Rust shell (`frontend/src-tauri/src/services/tunnel.rs`) spawns the system `ssh` client and ties its lifetime to the application window so no orphaned tunnel can leave an album exposed.

```mermaid
sequenceDiagram
    actor User
    participant UI as React Frontend
    participant Tauri as Rust Shell (tunnel.rs)
    participant Backend as FastAPI Backend (:52123)
    participant Share as Embedded Share Server (:52125)
    participant SSH as System ssh (nokey@localhost.run)

    User->>UI: Click Share Album
    UI->>Backend: POST /share (register album)
    Backend->>Share: Start _EmbeddedServer on 0.0.0.0:52125 (fallback 52125-52129)
    Share-->>Backend: Listening on port
    Backend-->>UI: Share token & local port

    UI->>Tauri: Invoke start_tunnel(port)
    Tauri->>SSH: Spawn ssh -R 80:localhost:52125 nokey@localhost.run
    SSH-->>Tauri: Banner stdout with https://*.lhr.life URL (30s timeout)
    Tauri-->>UI: Public share URL

    Note over User,SSH: On window close or share revoke:
    Tauri->>SSH: Kill child process (TunnelStateOf lock)
    Backend->>Share: share_server_stop()
```

---

## 5. CI/CD Workflows (`.github/workflows/`)

### 5.1 Pull Request Validation (`pr-check.yml` & `pr-check-build.yml`)

Every PR targeting `dev` or `main` triggers automated quality gates across Markdown, TypeScript/React, Python, and Rust:

```mermaid
flowchart TD
    PR["Pull Request to dev or main"] --> PRCheck["pr-check.yml"]
    PR -->|"If frontend/** changed"| PRBuild["pr-check-build.yml"]

    subgraph PRCheckJobs["pr-check.yml Jobs (ubuntu-latest)"]
        Lint["Linting Job"]
        FE["Frontend Tests Job"]
        BE["Backend Tests Job"]
    end

    PRCheck --> Lint & FE & BE

    Lint --> L1["markdownlint-cli2 (.github/.markdownlint-cli2.jsonc)"]
    Lint --> L2["Agent hook tests (node scripts/agent-format-hook.test.mjs)"]
    Lint --> L3["Duplicate issue detector tests (python)"]
    Lint --> L4["Frontend: npm run lint:check & format:check"]
    Lint --> L5["Python: pre-commit (Black 88-col & Ruff)"]
    Lint --> L6["Rust: cargo fmt -- --check"]
    Lint --> L7["MyPy on changed backend/*.py & sync-microservice/*.py"]

    FE --> FE1["Node 18: npm install && npm test"]

    BE --> BE1["PyInstaller build check: PictoPy_Server"]
    BE --> BE2["PyInstaller build check: PictoPy_Sync_Microservice"]
    BE --> BE3["pytest (backend/tests)"]

    subgraph PRBuildMatrix["pr-check-build.yml Matrix (Tauri + --features ci)"]
        Mac["macos-latest (aarch64-apple-darwin)"]
        Lin["ubuntu-22.04"]
        Win["windows-latest"]
    end

    PRBuild --> Mac & Lin & Win
```

### 5.2 Release & Distribution Pipeline (`release-prep.yml`, `build-and-release.yml`, `aur-publish.yml`, `docs-deploy.yml`)

```mermaid
flowchart LR
    subgraph Prep["1. Release Preparation (release-prep.yml)"]
        TriggerPrep["Manual workflow_dispatch (version X.Y.Z)"]
        Bump["npm run version:bump (root, frontend, Cargo.toml)"]
        Changelog["Generate CHANGELOG.md draft from merged PRs"]
        TriggerPrep --> Bump --> Changelog
    end

    subgraph BuildRelease["2. Build & Release (build-and-release.yml on Release Published)"]
        Val["validate-changelog (verify CHANGELOG.md entry)"]

        subgraph SidecarBuilds["6 Parallel PyInstaller Builds"]
            SWin["Server Windows (onnxruntime-directml)"]
            SUbu["Server Ubuntu (onnxruntime-gpu)"]
            SMac["Server macOS (default onnxruntime)"]
            SyncWin["Sync Windows"]
            SyncUbu["Sync Ubuntu"]
            SyncMac["Sync macOS"]
        end

        NoONNX["Verify zero .onnx files bundled"]
        TauriBuild["publish-tauri Matrix (macos, ubuntu-22.04, windows) --features ci"]
        Assets["Upload Signed Installers (.nsis, .deb, .app) + latest.json"]

        Val --> SidecarBuilds --> NoONNX --> TauriBuild --> Assets
    end

    subgraph PostRelease["3. Downstream Publishing"]
        AUR["aur-publish.yml: Update PKGBUILD SHA256 & push pictopy-bin"]
        Docs["docs-deploy.yml (on push to main): mkdocs gh-deploy --force"]
    end

    Changelog -.->|"Tag & Publish GitHub Release"| Val
    Assets -.->|"workflow_dispatch"| AUR
```

### Summary of All GitHub Actions Workflows

| Workflow File | Trigger | Purpose |
| --- | --- | --- |
| `pr-check.yml` | `pull_request` (`main`, `dev`) | Linting (Markdown, ESLint, Prettier, Black, Ruff, `cargo fmt`, MyPy), unit tests, PyInstaller smoke builds |
| `pr-check-build.yml` | `pull_request` (`frontend/**`), `push` (`src-tauri/**`), weekly cron | Cross-platform Tauri build check (`macos-latest`, `ubuntu-22.04`, `windows-latest`) with Rust cache |
| `release-prep.yml` | `workflow_dispatch` | Bumps version across manifests and drafts `CHANGELOG.md` from merged PRs |
| `build-and-release.yml` | `release` (`published`), `workflow_dispatch` | Validates changelog, builds 6 PyInstaller sidecars, packages & signs Tauri installers + updater `latest.json` |
| `aur-publish.yml` | `workflow_dispatch` | Fetches latest `.deb` SHA-256, updates `publishing/PKGBUILD`, and publishes `pictopy-bin` to AUR |
| `docs-deploy.yml` | `push` (`main`) | Builds and deploys MkDocs Material documentation to GitHub Pages |
| `issue-triage.yml` | Issue events | Automated issue triage |
| `pr-label.yml` | PR events | Automated PR labeling |
| `duplicate-detection-report.yml` | Issue/schedule events | Duplicate issue detection reporting |
| `stale-merge-conflicts.yml` | Schedule/PR events | Detects stale PRs with merge conflicts |
| `update-release-drafter.yml` | Push/PR events | Updates Release Drafter notes |
