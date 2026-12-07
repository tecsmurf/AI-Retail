<div align="center">

# PurpleSol

### Retail analytics from the CCTV a store already has

**Google Analytics for physical stores: anonymous footfall, zone visits, dwell time, queues, customer journeys and POS correlation, computed from ordinary CCTV recordings. No facial recognition and no demographics.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![YOLO](https://img.shields.io/badge/Detection-Ultralytics%20YOLO26-111F68)
![ByteTrack](https://img.shields.io/badge/Tracking-ByteTrack-purple)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)
![Tests](https://img.shields.io/badge/backend%20tests-91-success)

</div>

> **Status (October 2026):** v2 works end to end on a local stack and in CI, and has been validated on public test clips. It is **not deployed yet** and has **not been validated on real store footage**. See [docs/BUILD_SUMMARY.md](docs/BUILD_SUMMARY.md) for the full checklist.

| Overview (desktop) | Phone |
|:---:|:---:|
| ![Overview](screenshots/v2/desktop-overview.png) | ![Videos on a phone](screenshots/v2/mobile-videos.png) |

<sub>Screenshots show a lab store built from public sample clips. The older images in `screenshots/` are from the v1 demo, which used invented data.</sub>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Computer Vision Pipeline](#computer-vision-pipeline)
- [Event Model](#event-model)
- [Job Lifecycle](#job-lifecycle)
- [Video Upload Flow](#video-upload-flow)
- [Data Model](#data-model)
- [API Overview](#api-overview)
- [Getting Started](#getting-started)
- [Walkthrough: From a Recording to a Dashboard](#walkthrough-from-a-recording-to-a-dashboard)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Testing & CI](#testing--ci)
- [Checking the Computer Vision Yourself](#checking-the-computer-vision-yourself)
- [Privacy](#privacy)
- [Project Structure](#project-structure)
- [Documentation](#documentation)

---

## Overview

Online shops know exactly how visitors behave. Physical stores mostly know only what was sold. PurpleSol closes that gap using the cameras the store already has:

1. **Upload** a CCTV recording for a camera, from a phone or a laptop.
2. A **background worker** detects people (YOLO), tracks them (ByteTrack) as anonymous numbers, and turns their movement into events. These are entries and exits across a drawn line, zone visits with dwell time, queue waits, and whether the person reached the counter.
3. The **dashboard** reports footfall, zones, queues, journeys, revenue and an estimated conversion rate (which needs POS data), plus rule-based anomalies and insights.

Every number shows its definition and where its data came from. Sample data is never mixed with real data unless you ask for it.

## Features

| Area | What you get |
|---|---|
| **Store setup** | Stores, cameras, a reference frame per camera, a polygon **zone editor** and a virtual entry line |
| **Video processing** | Upload from a phone (presigned URL, straight to object storage), durable job queue, progress, cancel and retry |
| **Computer vision** | YOLO person detection → ByteTrack → track stitching → appearance-based shopper linking (no faces) |
| **Analytics** | Overview, footfall, zones and dwell, queues, revenue, conversion, POS correlation, heatmap |
| **Journeys** | The ordered path of each anonymous shopper, joined across cameras recorded at the same time |
| **Anomalies** | Long queue waits, queue build-ups, traffic drops against a baseline; deduplicated, with alerts |
| **Insights** | Deterministic, evidence-backed rules that state their sample size and confidence; no LLM |
| **POS import** | Idempotent CSV import, matched to stores by POS store code and time zone |
| **Accounts** | Admin and viewer roles, httpOnly session cookie, CSRF header, rate limiting, "sign out everywhere" |
| **Operations** | `/health/live`, `/health/ready`, worker heartbeats and a **System** page |

---

## System Architecture

```mermaid
flowchart LR
    subgraph Client["Browser · desktop or phone"]
        UI["Next.js 16 dashboard<br/>React 19 · Tailwind 4 · Recharts"]
    end

    subgraph Vercel["Vercel"]
        PROXY["Next.js rewrites<br/>/api/* · /health/* → API<br/>(first-party session cookie)"]
    end

    subgraph Railway["Railway"]
        API["FastAPI API<br/>auth · stores · videos · jobs<br/>events · POS · analytics"]
        W1["CV worker(s)<br/>python -m app.worker"]
    end

    DB[("PostgreSQL · Neon<br/>data + job queue")]
    OBJ[("S3 / Cloudflare R2 / MinIO<br/>videos + artifacts")]

    UI --> PROXY --> API
    UI -- "presigned PUT<br/>(large videos skip the API)" --> OBJ
    API <--> DB
    API -- "presign · verify" --> OBJ
    W1 -- "claim job · heartbeat · results" --> DB
    W1 -- "download video · upload artifacts" --> OBJ
```

| Component | Responsibility |
|---|---|
| `frontend/` | Dashboard pages: Overview, Videos, Setup (zone editor), Analytics, Heatmap, Journeys, Insights, System, Login |
| `backend/app/api/` | REST routers: `auth`, `stores`, `videos` (uploads + jobs), `events`, `pos`, `analytics`, `system` |
| `backend/app/services/` | `metrics.py` (the single source of truth for every number), journeys, visits, anomalies, insights, POS, job queue |
| `backend/app/cv/` | Video I/O, detector, tracker, stitcher, zone mapper, event engine, re-ID descriptors, linker, pipeline |
| `backend/app/worker.py` | Claims jobs, runs the pipeline in a thread, heartbeats, writes results in one transaction |
| `backend/alembic/` | Schema migrations (`0001` v1 baseline, `0002` jobs, auth and provenance) |

**Why a Postgres table and not Redis for the queue:** job state has to survive restarts anyway, and Postgres is already required. One fewer service is cheaper and simpler. Claiming is an atomic conditional `UPDATE … WHERE status = 'queued'`.

---

## Computer Vision Pipeline

```mermaid
flowchart LR
    V["Video file"] --> P["Probe<br/>(OpenCV / FFmpeg)"]
    P --> S["Time-based sampling<br/>ANALYSIS_FPS = 5<br/>one frame in memory"]
    S --> D["YOLO person detection<br/>class 0 only · normalized boxes"]
    D --> T["ByteTrack<br/>Kalman + low-conf rescue"]
    T --> ST["Track stitcher<br/>re-joins ids lost ≤ 2 s"]
    ST --> Z["Zone mapper<br/>bottom-centre point → zone<br/>(priority → smallest polygon)"]
    Z --> E["Event engine<br/>debounced zone · queue · line events"]
    T --> R["Re-ID descriptors<br/>LMBN body appearance, ~1/s<br/>kept in memory only"]
    R --> L["Linker<br/>fragments → shoppers"]
    E & L --> OUT["PipelineResult<br/>events · journeys · occupancy · artifacts"]
    OUT --> VS["Visit service<br/>one id per shopper across<br/>cameras & files of one store"]
```

| Stage | Module | Key detail |
|---|---|---|
| Sampling | `cv/video_io.py` | Samples by timestamp, not every Nth frame, so variable frame rates still give an even rate |
| Detection | `cv/detector.py` | Ultralytics YOLO26 (`yolo26s.pt`, YOLO11 also supported); CUDA when available |
| Tracking | `cv/tracker.py` | ByteTrack (supervision); a new tracker per job so ids never leak across videos |
| Stitching | `cv/stitcher.py` | Joins fragments that ByteTrack loses at 5 fps behind shelves or other shoppers |
| Zones | `cv/zone_mapper.py` | Types: `ENTRANCE` `SHELF` `DISPLAY` `QUEUE` `BILLING` `EXIT` `OTHER` |
| Events | `cv/event_engine.py` | Pure Python, deterministic, unit-tested with synthetic tracks; never looks at pixels |
| Linking | `cv/reid.py` · `cv/linker.py` | Clothing and build descriptors to stop one shopper being counted two or three times |

---

## Event Model

```mermaid
stateDiagram-v2
    [*] --> Outside
    Outside --> InStore: crosses entry line → ENTRY
    InStore --> InZone: stays in zone ≥ zone_enter_min_s → ZONE_ENTER
    InZone --> InStore: leaves → ZONE_EXIT (dwell_seconds)
    InStore --> Queueing: QUEUE zone → QUEUE_ENTER
    Queueing --> AfterQueue: QUEUE_EXIT (queue_wait_seconds)
    AfterQueue --> AtCounter: reaches BILLING zone → QUEUE_COMPLETED (observed)
    AfterQueue --> InStore: never reaches counter → QUEUE_ABANDONED (inferred)
    AtCounter --> InStore
    InStore --> Outside: crosses entry line → EXIT
```

The reference point for every event is the bottom-centre of the person's box, which estimates where they stand. ENTRY and EXIT need a virtual entry line on the camera; without one they are not produced. All definitions are in [docs/METRICS.md](docs/METRICS.md) and [docs/CV_VALIDATION.md](docs/CV_VALIDATION.md).

---

## Job Lifecycle

```mermaid
stateDiagram-v2
    [*] --> queued: video uploaded and verified
    queued --> running: worker claims (atomic UPDATE)
    running --> completed: results written in one transaction
    running --> queued: retryable error / stale heartbeat (attempts + 1)
    running --> queued: SIGTERM on redeploy (no attempt used)
    running --> failed: permanent error / attempts exhausted
    queued --> cancelled: user cancels
    running --> cancelled: stops at next check
    failed --> queued: user retries
    cancelled --> queued: user retries
    completed --> [*]
```

Running jobs heartbeat every few seconds. If a worker dies, another worker re-queues the job once its heartbeat is older than `JOB_STALE_AFTER_SECONDS`, up to `JOB_MAX_ATTEMPTS`. A retry deletes the job's previous partial output first, so events are never duplicated. Any number of workers can run against the same database.

---

## Video Upload Flow

```mermaid
sequenceDiagram
    autonumber
    actor U as User (phone or laptop)
    participant FE as Dashboard
    participant API as FastAPI
    participant S3 as Object storage
    participant DB as PostgreSQL
    participant W as CV worker

    U->>FE: choose store, camera, file
    FE->>API: POST /api/videos (name, size, camera)
    API-->>FE: video record + presigned PUT URL
    FE->>S3: PUT file (XHR progress bar)
    FE->>API: POST /api/videos/{id}/complete
    API->>S3: verify object exists with declared size
    API->>DB: insert processing_job (queued)
    API-->>FE: job
    Note over U,FE: closing the browser now is fine
    W->>DB: claim job
    W->>S3: download video
    W->>W: run CV pipeline (progress + heartbeat)
    W->>DB: events · journeys · occupancy · results
    W->>S3: upload artifacts (tracks.jsonl.gz, snapshots)
    FE->>API: GET /api/jobs/{id} (poll)
    API-->>FE: completed → dashboard updates
```

With `STORAGE_BACKEND=local`, the PUT goes to `PUT /api/videos/{id}/content` instead of a presigned URL.

---

## Data Model

```mermaid
erDiagram
    STORES ||--o{ CAMERAS : has
    STORES ||--o{ ZONES : has
    CAMERAS ||--o{ ZONES : "drawn on"
    STORES ||--o{ VIDEO_ASSETS : has
    VIDEO_ASSETS ||--o{ PROCESSING_JOBS : "processed by"
    PROCESSING_JOBS ||--o{ EVENTS : produces
    PROCESSING_JOBS ||--o{ OCCUPANCY_SAMPLES : produces
    PROCESSING_JOBS ||--o{ CUSTOMER_JOURNEYS : produces
    CUSTOMER_JOURNEYS ||--o{ JOURNEY_EVENTS : "ordered steps"
    STORES ||--o{ ANOMALIES : has
    ANOMALIES ||--o{ ALERTS : raises

    STORES {
        uuid id PK
        string store_code
        string name
        string timezone
        string pos_store_code
    }
    CAMERAS {
        uuid id PK
        uuid store_id FK
        string camera_code
        json entry_line
        string reference_frame_key
        int config_version
    }
    ZONES {
        uuid id PK
        uuid store_id FK
        uuid camera_id FK
        string zone_type
        json polygon_points
        int priority
        bool is_revenue_zone
    }
    VIDEO_ASSETS {
        uuid id PK
        string storage_key
        bigint size_bytes
        string status
        datetime recorded_start
    }
    PROCESSING_JOBS {
        uuid id PK
        string status
        float progress
        string stage
        int attempts
        string locked_by
        datetime heartbeat_at
        string model_sha256
        string pipeline_version
    }
    EVENTS {
        uuid id PK
        string event_type
        string customer_id
        string zone_name
        datetime timestamp
        string source "real / sample / legacy_cv"
        string event_key "unique per store"
        float dwell_seconds
        float queue_wait_seconds
    }
    CUSTOMER_JOURNEYS {
        uuid id PK
        string customer_id
        datetime entry_time
        datetime exit_time
        int zone_count
        bool visited_billing
        bool made_purchase
    }
    POS_TRANSACTIONS {
        uuid id PK
        string order_id
        string store_id "POS store code"
        datetime ordered_at_utc
        float total_amount
    }
```

Other tables: `journey_events`, `occupancy_samples`, `worker_heartbeats`, `anomalies`, `alerts` and `users`.

---

## API Overview

Interactive docs are at **http://localhost:8000/docs** when the API is running.

<details>
<summary><b>Endpoint summary</b></summary>

| Area | Endpoints |
|---|---|
| **Auth** | `POST /api/auth/login` · `logout` · `logout-everywhere` · `password` · `GET /api/auth/me` |
| **Users** (admin) | list, create, deactivate under `/api/users` |
| **Stores & cameras** | `GET/POST /api/stores` · `GET/PATCH /api/stores/{id}` · cameras · zones · `GET/PUT /api/cameras/{id}/config` · reference frame |
| **Videos & jobs** | `POST /api/videos` · `PUT …/content` · `POST …/complete` · `GET /api/videos` · `POST/GET /api/jobs` · `cancel` · `retry` · artifacts |
| **Events** | `POST /api/events` · `POST /api/events/batch` (accepts `X-API-Key`) · `GET /api/events` |
| **POS** | `POST /api/pos/import` · `GET /api/pos/unassigned` |
| **Analytics** | `/api/analytics/{store}/overview` · `footfall` · `zones` · `queue` · `revenue` · `conversion` · `pos-correlation` · `journeys` · `journeys/analytics` · `heatmap` · `insights` · `anomalies` · `detect-anomalies` · `alerts` · `data-extent` · `GET /api/analytics/definitions` |
| **System** | `/health/live` · `/health/ready` · `/health` · `/api/system/status` · `/api/system/metrics` |

`/api/analytics/{store}/demographics` returns `available: false` on purpose, so that clients never invent age or gender values.

</details>

---

## Getting Started

### Prerequisites

Docker, **or** Python 3.11 + Node 22 + PostgreSQL. FFmpeg is needed for local CV runs.

### Option A: Docker (backend) + npm (dashboard)

```bash
git clone https://github.com/tecsmurf/AI-Retail.git
cd AI-Retail

docker compose up --build                 # Postgres, migrations, API :8000, worker
cd frontend && npm ci && npm run dev      # dashboard http://localhost:3000
```

The first admin is `ADMIN_EMAIL` / `ADMIN_PASSWORD` (compose defaults: `admin@purplesol.local` / `change-this-password`). Add `--profile s3` to also start MinIO for testing S3 uploads.

### Option B: GitHub Codespaces / Dev Container

Open the repo in Codespaces. Setup runs automatically; then run `make dev` (API :8000, worker, dashboard :3000). Development sign-in details are in `.devcontainer/docker-compose.yml`.

### Option C: Manual

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-worker.txt -r requirements-dev.txt
cp .env.example .env                      # set DATABASE_URL, SECRET_KEY, ADMIN_EMAIL, ADMIN_PASSWORD
cd .. && make migrate && make seed        # schema + stores, cameras, zones + labelled sample data
make dev                                  # API + worker + dashboard
```

| Make target | Does |
|---|---|
| `make dev` | API, worker and dashboard together (Ctrl+C stops all) |
| `make api` · `make worker` · `make web` | One component |
| `make migrate` | `python -m app.migrate` (stamps a v1 database first, never drops data) |
| `make seed` | Stores, cameras, zones and the bundled sample data, labelled `source=sample` |
| `make test` · `make lint` | Backend pytest + frontend lint/typecheck · ruff + ESLint |

Admin commands: `python -m app.cli create-user EMAIL --role admin` and `python -m app.cli reset-password EMAIL`.

---

## Walkthrough: From a Recording to a Dashboard

1. **Sign in** at http://localhost:3000 with the admin account.
2. **Setup → Stores and cameras.** Pick a store (or create one with its time zone and POS store code) and add a camera.
3. **Upload a reference frame** for the camera. This is a still image the zone editor draws on.
4. **Draw zones** on the frame (entrance, shelves, displays, queue, billing) and set their priority. On an entrance camera, **draw the entry line** and mark which side is inside. Saving bumps the camera's `config_version`.
5. **Videos → Upload** a recording for that camera. A phone works. A job appears and shows its stage and progress.
6. When the job **completes**, open **Overview** for footfall, zone dwell, queue waits and conversion. Then try **Heatmap**, **Journeys** and **Analytics** (date ranges, real vs. all data).
7. **Import POS data** (`order_id, order_date, order_time, store_id, product_id, brand_name, total_amount`) to unlock revenue, conversion and POS correlation.
8. **Insights** and **anomalies** run over the chosen range. Each one shows the numbers it is based on.
9. **System** shows worker heartbeats, the loaded model and device, and queue health.

---

## Configuration

`backend/.env` (copy from `.env.example`):

| Variable | Default | Purpose |
|---|---|---|
| `APP_ENV` | `development` | `production` enables strict checks and JSON logs |
| `SECRET_KEY` | — | Session signing key (`python -c "import secrets; print(secrets.token_urlsafe(48))"`) |
| `DATABASE_URL` | local Postgres | `postgresql+asyncpg://…`; Neon/Railway `postgres://…?sslmode=require` URLs are accepted as-is |
| `API_CORS_ORIGINS` | `http://localhost:3000` | Browser origins allowed to call the API directly |
| `ADMIN_EMAIL` · `ADMIN_PASSWORD` | — | First admin, created only when the users table is empty |
| `INGEST_API_KEY` | — | Optional machine-to-machine event ingestion (`X-API-Key`) |
| `STORAGE_BACKEND` | `local` | `local` or `s3` (AWS S3, Cloudflare R2, Backblaze B2, MinIO) |
| `S3_BUCKET` · `S3_ENDPOINT_URL` · `S3_REGION` · `S3_ACCESS_KEY_ID` · `S3_SECRET_ACCESS_KEY` | — | Object storage |
| `MAX_UPLOAD_BYTES` · `VIDEO_RETENTION_DAYS` | 2 GiB · 30 | Upload cap and video retention |
| `YOLO_MODEL` · `CV_DEVICE` · `ANALYSIS_FPS` | `yolo26s.pt` · `auto` · `5` | Detector weights, `cpu`/`cuda:0`, frames analysed per second |

Frontend: `API_ORIGIN` (read at build time; default `http://localhost:8000`) is where `/api/*` is forwarded.

---

## Deployment

```mermaid
flowchart LR
    GH["GitHub repo"] --> VC["Vercel<br/>frontend/ · API_ORIGIN"]
    GH --> RA["Railway: API<br/>backend/railway.toml<br/>pre-deploy: python -m app.migrate<br/>health: /health/ready"]
    GH --> RW["Railway: worker<br/>backend/railway.worker.toml<br/>≥ 2 GB RAM · 60 s drain"]
    RA & RW --> NEON[("Neon PostgreSQL")]
    RA & RW --> R2[("Cloudflare R2")]
```

The step-by-step guide is in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md). It covers creating the Neon database and R2 bucket (with CORS for presigned uploads), the two Railway services from their config files, and the Vercel project. Using and changing PurpleSol from a phone is covered in [docs/REMOTE_ACCESS.md](docs/REMOTE_ACCESS.md).

---

## Testing & CI

```bash
make test        # backend pytest (91 tests) + frontend lint and type check
make lint        # ruff + ESLint
```

| Test module | Covers |
|---|---|
| `test_api.py` | Health, login and rate limiting, CSRF, roles, store/camera/zone config, event ingest, analytics, POS import, production config checks |
| `test_cv_logic.py` | Geometry, zone mapping and the event engine on synthetic tracks |
| `test_stitcher.py` · `test_linker.py` | Fragment stitching and shopper linking |
| `test_jobs_worker.py` | Upload → process → analytics end to end, reprocessing, duplicate and corrupt uploads, cancel and retry |
| `test_video_pipeline.py` | Probing, truncated videos, queue-to-counter and entry-line scenarios, cancellation |
| `test_seed_migrations.py` | Idempotent seed and v1 → v2 migrations |

**GitHub Actions** runs ruff and pytest (with FFmpeg and CPU PyTorch). It also runs ESLint, `tsc --noEmit` and `next build` for the dashboard. Finally it builds both Docker images and checks that the worker image can load the YOLO model.

---

## Checking the Computer Vision Yourself

```bash
cd backend
python -m app.cv.process_videos clip.mp4 --config camera.json --out out/    # events, tracks, snapshots
python -m app.cv.evaluate eval/public_clips.json --media-dir /path/to/clips  # compare with hand counts
```

On public clips: **detection precision 1.00 and recall 0.95 on 58 people**, and visitor and entry counts correct on all 3 counting clips. Method, speed and camera-placement advice are in [docs/CV_VALIDATION.md](docs/CV_VALIDATION.md).

---

## Privacy

- **No faces, no identities.** People are anonymous track numbers. Re-ID descriptors describe clothing and build from the whole-body crop. They are kept in memory for one job and only ever compared within one store.
- **No demographics.** Age and gender fields present in the bundled v1 sample file are deliberately not stored. The demographics endpoint reports them as unavailable.
- **Provenance.** Every event records its source (`real`, `sample`, `legacy_cv`). Analytics default to real data only.
- **Retention.** Source videos expire after `VIDEO_RETENTION_DAYS`.

---

## Project Structure

```text
AI-Retail/
├── backend/
│   ├── app/
│   │   ├── main.py · worker.py · config.py · database.py · security.py · storage.py
│   │   ├── api/          # auth, stores, videos, events, pos, analytics, system
│   │   ├── cv/           # video_io, detector, tracker, stitcher, zone_mapper, event_engine, reid, linker, pipeline
│   │   ├── services/     # metrics, journeys, visits, anomalies, insights, POS, job queue, ingest
│   │   ├── models/ · schemas/
│   │   └── seed.py · migrate.py · cli.py
│   ├── alembic/versions/ # 0001 baseline, 0002 jobs/auth/provenance
│   ├── tests/ · eval/
│   ├── yolo26s.pt · yolo11n.pt · lmbn_n_duke.torchscript   # model weights
│   ├── Dockerfile · Dockerfile.worker · railway*.toml
├── frontend/src/
│   ├── app/              # overview, videos, setup, analytics, heatmap, journeys, insights, system, login
│   ├── components/       # shell, filters, charts, dashboard, zone-editor, session
│   └── lib/              # api client, hooks, types
├── docs/                 # architecture, metrics, decisions, deployment, validation
├── purple/               # original brief: store layouts, sample events, POS CSV
├── screenshots/
├── docker-compose.yml · Makefile · .devcontainer/
└── .github/workflows/ci.yml
```

---

## Documentation

| Document | What it covers |
|---|---|
| [BUILD_SUMMARY](docs/BUILD_SUMMARY.md) | What works, with evidence; what is blocked; risks |
| [PROJECT_AUDIT](docs/PROJECT_AUDIT.md) | Problems found in v1 and how each was fixed |
| [DEPLOYMENT](docs/DEPLOYMENT.md) | Neon, R2, Railway and Vercel, step by step |
| [REMOTE_ACCESS](docs/REMOTE_ACCESS.md) | Using and changing PurpleSol from a phone |
| [CV_VALIDATION](docs/CV_VALIDATION.md) | Accuracy, speed, setup advice for cameras |
| [REID](docs/REID.md) | How shopper re-identification works and its limits |
| [METRICS](docs/METRICS.md) | Definition of every number on the dashboard |
| [DECISIONS](docs/DECISIONS.md) | Engineering decisions and their trade-offs |
| [IMPLEMENTATION_PLAN](docs/IMPLEMENTATION_PLAN.md) | Phases, status, next steps |
| [BUILD_LOG](docs/BUILD_LOG.md) | What was done, in order |
| [TEST_REPORT](docs/TEST_REPORT_2026-11-11.md) | Test report of 11 November 2026 |

Docs numbered `00` to `20` describe the original v1 design.
