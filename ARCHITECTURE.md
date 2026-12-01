# Reel — Architecture

## 1. What shapes the design

- **Same-evening publishing without manual editing** on one machine, with free, local processing.
- **Every stage can be restarted safely.** All state is in SQLite. Every external side effect (upload, post) is recorded and checked before it could be repeated.
- **Consent is a hard gate before anything leaves the machine.**
- **Clean seams for the Core Engine and Academy Library teams.** Both are reached only through small interfaces with documented contracts.

## 2. Components

```
                          ┌──────────────────────────── Reel (one Python app) ───────────────────────────┐
 watched folder(s) ─────► │ Watcher ──► SQLite (jobs, artifacts, audit log) ◄── Web dashboard (FastAPI) │ ◄── staff (browser)
                          │                 ▲        │                                                   │
                          │                 │        ▼                                                   │
                          │              Workers ── stages ──► FFmpeg · faster-whisper · Ollama (local)  │
                          └───────────────────┬──────────────────────────────────────────────────────────┘
                                              ├──► Core Engine — consent         (port: ConsentProvider)
                                              ├──► YouTube Data API — unlisted upload, playlist
                                              ├──► Slack — group link post, staff alerts
                                              ├──► Google Classroom — announcement with link
                                              └──► Academy Library — catalogue   (port: LibraryPublisher)
```

| Component | Responsibility |
|---|---|
| Watcher | Finds new, fully written recordings and creates one job per file. |
| Job queue (SQLite) | Persistent jobs, stages, leases, retries, holds, audit events. |
| Workers | Claim jobs and run the next stage; heavy stages are limited in parallel. |
| Stages | One module per pipeline step with clear inputs and outputs. |
| Media toolkit | FFmpeg/ffprobe wrappers: probe, validate, extract audio, detect, render. |
| STT | `Transcriber` interface; local faster-whisper implementation; fake for tests. |
| LLM | `LLMClient` interface; Ollama implementation; fake for tests. |
| Integrations | YouTube, Slack, Classroom clients; Consent and Library ports; dry-run mode. |
| Web dashboard | Staff login, status by stage, recording details, actions, metrics, integration API. |

## 3. Pipeline

| # | Stage (dashboard name) | What happens | Main outputs |
|---|---|---|---|
| 1 | **Imported** | Stable file → SHA-256 duplicate check → validation → 16 kHz mono audio → group/lesson/date identification | Recording, `audio.wav` |
| 2 | **Transcribed** | Local Whisper (Armenian, voice activity detection, word timestamps) over the raw audio | `transcript.raw.json` |
| 3 | **Cleaned** | Silences (only over a static picture) + lesson start/end phrases + nobody at the board > 10 s → 5 s → cut list → render with padding + loudness normalisation → transcript mapped to the cleaned timeline | `cutlist.json`, `cleaned.mp4`, `transcript.clean.json` |
| 4 | **Chapters** | Identification gate → chapters (LLM, validated) → title (template) → description → thumbnail | `metadata.json`, `thumbnail.jpg` |
| 5 | **Consent** | Consent of every student in the group → continue, or hold | ConsentCheck |
| 6 | **Uploaded** | YouTube resumable upload (unlisted), metadata, thumbnail, group playlist | Publication (YouTube) |
| 7 | **Posting links** | Slack, Classroom and Library as independent targets | Publication (per target) |

Reel transcribes before cleaning because lesson boundaries are found from speech.

## 4. Job lifecycle (`reel.queue`)

```
            claim (lease)             stage OK, more stages
  queued ───────────────► running ──────────────────────────► queued (next stage)
    ▲  ▲                    │  │ │                                   …
    │  │  retryable error,  │  │ └── last stage OK ──────────────► done
    │  └── attempts left ───┘  │
    │      (backoff)           ├── fatal error / no attempts left ─► failed ── re-run from stage ─► queued
    │                          └── hold(reason) ──► on_hold ── release (staff) ─► queued
    │                                                  └────── cancel (staff) ──► cancelled
    ├── lease expired (worker crashed) — counts as an attempt
    └── interrupt (worker stopping) — not counted
```

- **Leases:** `JobQueue.claim()` leases the oldest due job to one worker inside one `BEGIN IMMEDIATE` transaction; the worker renews the lease with `heartbeat()` during long stages. A job whose lease expires is given back (counting as an attempt) by the next `claim()` or `recover_expired()`. Worker calls carry their `Claim`; a stale one (cancelled job, expired lease, older attempt) gets `LeaseLost` and changes nothing.
- **Retries:** delay = `base × factor^(attempt − 1)`, capped by `workers.backoff_max_seconds`; attempts and timings are configurable (`[workers]`). Fatal errors fail at once. Staff can skip the wait (`retry_now`).
- **Holds:** a stage calls `hold(reason, message)`. Staff `release()` it to run the held stage again, or with `advance=True` to accept the stage and continue (consent).
- **Re-run:** staff choose a stage the job has already reached; finished stages before it are not repeated; external effects are updated in place rather than duplicated.
- **Heavy stages:** `claim(heavy_stages=..., heavy_limit=...)` counts running heavy stages in the same transaction, so the limit holds across processes.
- **Audit:** every transition writes a `JobEvent` (who, when, what) and is logged with the job id; every stage attempt has a `StageRun` (attempt, worker, start/end, outcome, error, metrics).

## 5. Data model (`reel.db`)

SQLite file `data/reel.db` (setting `paths.database_file`), SQLAlchemy ORM, schema version 1.

| Table | Main fields | Entity |
|---|---|---|
| `recordings` | source path, size, file time, content hash (unique once known), duplicate of, group, lesson number, recording date, identification sources, original duration, media info, detected at | Recording |
| `jobs` | recording (unique: one job per recording), stage, status, attempts, next attempt time, lease owner/expiry, hold reason/message, last error, flags, started/finished, row version | Job |
| `stage_runs` | job, stage, attempt, status, worker, start/end, error, compute metrics | Job (stage timestamps, errors) |
| `job_events` | job, time, kind, actor kind and name, stage, message, data | audit |
| `cut_lists` | job, version, original/final duration, segments (start, end, keep/remove, reason), parameters | CutList |
| `transcripts` | job, kind (raw/clean, unique per job), language, text, segments, model, cut list used | Transcript |
| `video_metadata` | job (unique), title, summary, description, chapters, thumbnail path, generator info | VideoMetadata |
| `consent_checks` | job, time, provider, Core Engine group, students, result, message, released by/at, note | ConsentCheck |
| `publication_targets` | job + target (unique), status, dry run, external id, URL, details (e.g. playlist id), attempts, error, published at | Publication |
| `library_entries` | job (unique), title, video URL, group, lesson, date, chapters | — interim Academy Library |
| `seen_files` | path (unique), size, file time, first seen, stable since, last checked, state, recording | watcher state |
| `staff_users` | username (unique, canonical form), display name, password hash, active, last login | dashboard auth |
| `schema_versions`, `app_meta` | applied schema versions; database `instance_id`, creation time | — |

The Publication entity is stored as one row per target; `Job.publication_summary()` returns its fields. Deleting a recording or job deletes its rows in the other tables in the database itself (`ON DELETE CASCADE`).

| Module | Role |
|---|---|
| `reel.db.base` | declarative base, UTC datetime type, JSON and enum storage |
| `reel.db.enums` | stages (order, dashboard names), job/stage-run/publication/consent/watcher states |
| `reel.db.models` | the tables above, cut-list validation, username normalisation |
| `reel.db.engine` | `Database`: connection settings (WAL, foreign keys, busy timeout), sessions, `transaction(immediate=...)` |
| `reel.db.versioning` | schema version: `init_database`, `inspect_database`, `open_database`, `upgrade_database`, `backup_database` |
| `reel.db.commands` | `reel db init`, `reel db status`, `reel db upgrade` |

## 6. Files on disk

```
data/reel.db                      SQLite database; reel.db-wal and reel.db-shm
                                  are SQLite's WAL files and belong to it
data/backups/                     database backups made by `reel db upgrade`
data/jobs/<job-id>/audio.wav      16 kHz mono audio for STT and analysis
                  /transcript.raw.json
                  /cutlist.json
                  /cleaned.mp4
                  /transcript.clean.json
                  /metadata.json
                  /thumbnail.jpg
                  /job.log         per-job log, readable
logs/reel-<role>.jsonl            structured JSON log per process role, rotated
```

Logging: `reel.logging_setup.configure_from_config(cfg, role=...)` installs three outputs on the root logger: console (readable), `logs/reel-<role>.jsonl` (JSON, UTC, rotated) and `data/jobs/<id>/job.log` (readable, per recording). `log_context(job_id=..., stage=...)` adds job fields to every record in the block. A redactor masks secrets in all three outputs.

## 7. Configuration (`reel.config`)

- `config/reel.toml`: folders, thresholds, phrase lists, templates, provider options, worker counts, retention. Copied from `config/reel.example.toml`, which documents every setting with its default.
- `config/groups.toml`: group → YouTube playlist, Slack channel, Classroom course, Core Engine group id, STT vocabulary, folder aliases.
- `config/prompts/*.txt`: LLM prompt templates with `$placeholders`.
- `.env` / environment (and the OS secret store): tokens and keys only. Never in TOML, never logged or shown.
- Any setting can be overridden with `REEL__SECTION__KEY` environment variables.
- `ConfigProvider` re-reads the files when they change; stages ask it for the current snapshot when they start, so changes apply without a code deploy. An invalid edit keeps the last valid configuration and records the error.

| Module | Role |
|---|---|
| `reel.config.schema` | pydantic models of all sections, defaults and validation rules |
| `reel.config.groups` | group mapping and folder-name matching (case/separator-insensitive, aliases) |
| `reel.config.loader` | discovery, TOML + `.env` reading, overrides, path resolution, error messages, `ConfigProvider` |
| `reel.config.prompts` | prompt files, read on every use |
| `reel.config.secrets` | secret names, `Secrets` (values never printed), secrets required by enabled features |
| `reel.config.check` / `commands` | `reel config check`, `reel config init`, `reel config show` |

## 8. Integrations and ports

| Integration | Implementations | Notes |
|---|---|---|
| ConsentProvider | `http` (Core Engine contract) · `file` (interim registry) · mock server (tests) | Unknown status = opted out |
| LibraryPublisher | `http` (Library contract) · `local` (interim, shown in dashboard) | Upsert by `reel-<instance_uuid_hex>-job-<id>` |
| YouTube | Data API v3 · dry-run | Privacy constant `unlisted`; idempotency tag `reel-job-<id>` |
| Slack | Bot token · dry-run | Message metadata carries the job id for idempotency |
| Classroom | Classroom API · dry-run | Announcement with link (default) |
| Transcriber | faster-whisper · fake | Language `hy`, VAD, word timestamps |
| LLMClient | Ollama · fake | JSON-schema structured output + validation |

## 9. Concurrency and performance

- Worker threads in one process (or several processes) share the SQLite queue. `reel worker` runs `workers.count` slots; each slot claims a job and runs its stage in a separate stage thread, so the slot can renew the lease (every third of `workers.lease_seconds`), stop a stage that runs past its timeout, notice a staff cancel, and give the job back when the worker stops.
- Stopping is cooperative: stages call `ctx.check()` / `ctx.wait()` and register `ctx.on_cancel()` for external processes. A stage that does not stop within `workers.stop_grace_seconds` is abandoned and its late result is ignored.
- Stage contract (`reel.queue.stage`): a `StageHandler` with `name`, `heavy`, optional `timeout_seconds` and `run(ctx)`; it returns (optionally a `StageResult` with metrics) or raises `Hold`, `StageFailed` (retryable or not) or any other exception (retryable). Implementations are registered in `reel.stages.default_registry()`; stages without one are not claimed.
- Failures after the last attempt and holds call the notifier hook, which alerts staff in Slack.
- **Heavy stages** (transcription, render, LLM) are limited by a configurable global count (default 1 on this laptop) to avoid overloading the CPU. Light stages (upload, posting) run in parallel.
- Without a GPU, local transcription is the slowest step.

## 10. Security and privacy

- Audio and transcripts are processed locally; no third-party STT/LLM service receives them.
- Secrets come from the environment or the OS secret store, never from config files or logs.
- The dashboard requires staff login; forms are CSRF-protected; transcripts and recordings are visible only to staff.
- Videos are always `unlisted`. Consent gate before upload.

## 11. Directory layout

```
ReelProject/
├── README.md · ARCHITECTURE.md · CHANGELOG.md · THIRD_PARTY.md
├── pyproject.toml · .gitignore · .env.example
├── config/            reel.example.toml, groups.example.toml, consent.example.json, prompts/
├── src/reel/          application package
│   ├── cli.py, logging_setup.py, runtime.py (reel serve), metrics.py, retention.py
│   ├── config/        settings schema, loader, groups, prompts, secrets, checks, `reel config`
│   ├── db/            tables, connections, schema versions, `reel db`
│   ├── queue/         jobs (state machine), stage contract, worker, `reel worker`, job commands
│   ├── ingest/        folder watcher, identification, dashboard uploads
│   ├── media/         FFmpeg wrappers, test media, render, thumbnails
│   ├── stt/           Transcriber interface, faster-whisper, transcript format, fake
│   ├── llm/           LLMClient interface, Ollama (on demand), meter, fake
│   ├── cleaning/      silences, lesson boundaries, empty board, cut list, transcript remap
│   ├── metadata/      chapters and summary, title/description rules
│   ├── consent/       consent providers (file, HTTP) and mock Core Engine
│   ├── publish/       Google API client, YouTube, Slack, Classroom
│   ├── library/       Academy Library port (local, HTTP) and mock
│   ├── auth/          secret store (Credential Manager), Google OAuth, `reel auth`
│   ├── notify/        staff notifications
│   ├── stages/        import, transcribe, clean, chapters, consent, upload + post
│   └── web/           FastAPI app, security, views, uploads, API, templates, static
├── tests/             unit/, integration/ (FFmpeg, processes, end-to-end)
├── scripts/           setup_ffmpeg/whisper/ollama/person_model, make_test_media, autostart.ps1, network.ps1
├── docs/              setup/ (Google, autostart, network), integrations/ (contracts)
├── tools/             downloaded FFmpeg and Ollama (not committed)
├── models/            Whisper, Ollama and person-detector models (not committed)
├── data/              database, job files, uploads, uploaded recordings (not committed)
├── logs/              logs (not committed)
└── inbox/             default watched folder (not committed)
```
