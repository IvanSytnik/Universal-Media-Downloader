# Universal Media Downloader

[![CI](https://img.shields.io/github/actions/workflow/status/IvanSytnik/Universal-Media-Downloader/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white)](https://github.com/IvanSytnik/Universal-Media-Downloader/actions/workflows/ci.yml)
[![Python 3.13](https://img.shields.io/badge/python-3.13-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/downloads/release/python-3130/)
[![aiogram 3](https://img.shields.io/badge/aiogram-3-2CA5E0.svg?logo=telegram&logoColor=white)](https://docs.aiogram.dev/)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED.svg?logo=docker&logoColor=white)](docker-compose.yml)
[![Code style: ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![Type checked: mypy --strict](https://img.shields.io/badge/mypy-strict-2A6DB2.svg)](https://mypy.readthedocs.io/en/stable/command_line.html#cmdoption-mypy-strict)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

A Telegram bot that downloads videos and audio from YouTube, TikTok, X and
other sites with `yt-dlp`, lets the user pick the quality, shows live
progress and delivers files of up to 2 GB as playable Telegram videos.

**At a glance**

- **What it does:** send a link, get a preview card, choose *Video* (720p / 1080p) or *MP3*, receive the file in the chat. English and Russian.
- **How it is built:** Python 3.13, aiogram, arq workers, PostgreSQL, Redis, a local Telegram Bot API server, all in Docker Compose. Clean Architecture with the dependency rule enforced by a test.
- **How it is checked:** 686 tests plus 3 PostgreSQL migration tests in CI; `ruff`, `mypy --strict`; a 90% coverage gate on the core layers (99% as of v1.2.0).
- **Status:** pre-beta. Runs end to end on a local Docker stack; not yet deployed to a server and has no production users.

## Contents

- [Demo](#demo)
- [Why this is interesting](#why-this-is-interesting)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start) · [Configuration](#configuration)
- [Testing and quality](#testing-and-quality)
- [Project structure](#project-structure)
- [Architecture decision records](#architecture-decision-records)
- [Operations](#operations)
- [Limitations and roadmap](#limitations-and-roadmap)
- [Contributing](#contributing)
- [Legal / Terms of use](#legal--terms-of-use)
- [License and author](#license-and-author)

## Demo

<!--
Screenshots go here (English client, test bot). Expected files:
  docs/screenshots/demo-flow.gif        link → preview → quality → progress → ✅ Sent (10–15 s)
  docs/screenshots/demo-preview.png     preview card with [Video] [MP3]
  docs/screenshots/demo-quality.png     [720p] [1080p] [Back]
  docs/screenshots/demo-progress.png    progress card, "Downloading… 61%"
  docs/screenshots/demo-delivered.png   "✅ Sent" and the inline video player
  docs/screenshots/demo-error.png       a localized refusal (unsupported site)

![Download flow](docs/screenshots/demo-flow.gif)

| Preview | Quality | Progress | Delivered |
|---|---|---|---|
| ![](docs/screenshots/demo-preview.png) | ![](docs/screenshots/demo-quality.png) | ![](docs/screenshots/demo-progress.png) | ![](docs/screenshots/demo-delivered.png) |
-->

*Screenshots are being prepared.* Until then, here is an example dialog
built from the bot's English messages
([`locales/en/messages.ftl`](locales/en/messages.ftl)). Values in angle
brackets come from the source site; buttons are shown in `[ ]`.

**Example dialog** (link → quality → file):

```text
You:  https://www.youtube.com/watch?v=<video id>

Bot:  🔍 Fetching video info…
      (the same message turns into the preview card)

Bot:  📹 <video title>
      Author: <channel name>
      Duration: 4:13
      Type: video
      [ ⬇️ Video ] [ 🎵 MP3 ]
      [ ❌ Cancel ]

You:  taps ⬇️ Video
Bot:  (the buttons under the card are replaced in place)
      [ 720p ] [ 1080p ]
      [ ◀️ Back ]

You:  taps 1080p
Bot:  📹 <video title>
      Author: <channel name>
      Duration: 4:13
      Type: video

      ⏳ Download started — I'll send the file here when it's ready.

Bot:  (the worker then edits the same card)
      ⏳ Downloading… 61%
      ⏳ Sending the file…

Bot:  <video file named after the title, playable inline>

Bot:  (the card's final state)
      ✅ Sent
```

The quality step depends on the source: `[720p] [1080p]` for 1080p and
above, `[720p] [<height>p (best)]` between the two, and none at 720p or
below, where *Video* downloads the best inline-playable quality at once.
*MP3* skips the quality step and shows `⏳ Converting to MP3…` before
sending. If something goes wrong, the card ends in `❌ Failed` and the
reason arrives as a separate message, for example
`This video was removed or no longer exists. Double-check the link.`

## Why this is interesting

The download itself is one library call. The engineering is in keeping a
blocking, crash-prone library away from an asyncio event loop and in
never leaving a user without an answer.

- **Downloads run in killable processes, not threads.** A thread running `yt-dlp` cannot be stopped, and `asyncio.wait_for` only stops waiting. Previews run in a `forkserver` child and downloads in a `spawn` child, both terminated and then killed on timeout. → [ADR 0003](docs/adr/0003-preview-timeout-process-isolation.md), [`ytdlp_downloader.py`](src/infrastructure/downloader/ytdlp_downloader.py)
- **Progress crosses three process boundaries.** yt-dlp hooks in the child → `multiprocessing.Queue` → worker event loop → Redis pub/sub → the bot's listener → throttled `editMessageText`. → [architecture.md, Progress bridge](docs/architecture.md#progress-bridge)
- **No request is lost silently.** Status transitions that a job and the stale-request reaper can race on are compare-and-set updates, with `FOR UPDATE SKIP LOCKED` on the reaper side. Each repository call is its own transaction, and the request row is committed before its job is enqueued. → [ADR 0004](docs/adr/0004-stale-request-reaper.md)
- **Quality is the short side of the frame.** `DownloadSpec = VideoSpec(tier) | AudioSpec` makes meaningless combinations unrepresentable. A vertical 1080x1920 Short is "1080p", and the inline-playable codec is one constant shared by the preview and the download. → [ADR 0001](docs/adr/0001-download-spec-sum-type.md)
- **The database is untrusted input.** An unreadable value degrades to a truthful default or raises a domain error that the worker reports to the user, instead of a `ValueError` after the user was told "accepted". → [architecture.md](docs/architecture.md#the-database-is-untrusted-input)
- **Errors are keys, not text.** yt-dlp failures are classified into domain exceptions carrying an `error_key`, which is rendered through Fluent in the user's language; raw diagnostics go only to logs and Sentry. A test fails on any Cyrillic literal in code, so text cannot bypass the locale files. → [`error_classifier.py`](src/infrastructure/downloader/error_classifier.py)

## Features

- Preview card (title, author, duration) before anything is downloaded.
- Video in 720p, 1080p or the best inline-playable quality; MP3 audio.
- Real-time progress that ends in "✅ Sent" or "❌ Failed".
- Files up to 2 GB through a local Telegram Bot API server, delivered as a playable video or audio track named after the title.
- English and Russian, switched with `/language`.
- Domain allowlist, blocked subdomains and a per-source format kill switch.
- Per-user rate limits; a double tap cannot start two downloads.
- Commands: `/start`, `/help`, `/language`, `/download <url>`, `/preview <url>`, `/ping`; for admins, `/health`, `/worker_ping`, `/worker_status`.

## Architecture

```mermaid
flowchart TB
    presentation["presentation<br/>aiogram handlers, i18n, progress listener"]
    infrastructure["infrastructure<br/>PostgreSQL, Redis, arq, yt-dlp, Telegram client"]
    application["application<br/>use cases, policies"]
    domain["domain<br/>entities, value objects, ports, exceptions"]
    presentation --> application
    infrastructure --> application
    application --> domain
    infrastructure -. implements ports .-> domain
```

Arrows point at what a layer may import. `tests/unit/test_architecture.py`
enforces the rule by parsing every module; two documented exceptions are
explained in [docs/architecture.md](docs/architecture.md#layers-and-the-dependency-rule).

**One download, end to end:**

```mermaid
sequenceDiagram
    actor U as User
    participant B as Bot (aiogram)
    participant R as Redis
    participant P as PostgreSQL
    participant W as Worker (arq)
    participant C as Child process (yt-dlp)
    participant T as Local Bot API

    U->>B: link
    B->>C: preview (forkserver child, timeout)
    C-->>B: title, formats
    B->>R: PreviewContext under a token
    B-->>U: card [Video] [MP3]
    U->>B: 1080p
    B->>R: GETDEL token
    B->>P: commit request (pending)
    B->>R: enqueue job
    R->>W: download_job(request_id)
    W->>P: claim (CAS: pending → processing)
    W->>C: download (spawn child, timeout)
    loop progress
        C-->>W: hook via multiprocessing.Queue
        W->>R: PUBLISH umd:progress:<id>
        R-->>B: listener
        B-->>U: edit card (throttled)
    end
    W->>T: sendVideo (multipart, up to 2 GB)
    T-->>U: video
    W->>P: done
    W->>R: PUBLISH DONE
    B-->>U: ✅ Sent
```

**Request status and the reaper:**

```mermaid
stateDiagram-v2
    [*] --> pending: committed before enqueue
    pending --> processing: claim_for_processing (CAS)
    processing --> processing: arq retry re-claims
    processing --> done: delivered
    processing --> failed: download / delivery error
    pending --> failed: enqueue failed
    pending --> failed: reaper (untouched > job_timeout + grace)
    processing --> failed: reaper (untouched > job_timeout + grace)
    done --> [*]
    failed --> [*]
```

More in [docs/architecture.md](docs/architecture.md): ports, process
isolation, large-file delivery, localization, testing strategy and the
numbered engineering pitfalls the code comments refer to.

## Tech stack

| Area | Choice | Why |
|---|---|---|
| Bot framework | aiogram 3 | async, typed, FSM with Redis storage |
| Extraction | yt-dlp (Python API) + `yt-dlp-ejs`, deno, ffmpeg | the maintained extractor; deno solves YouTube's JS challenge; ffmpeg merges and transcodes |
| Jobs | arq on Redis | asyncio-native and small; jobs only carry a request id, so Celery's routing and result backends add nothing |
| Isolation | `multiprocessing` (`spawn` / `forkserver`) | the only way to stop a stuck extraction for real |
| Large files | local Telegram Bot API server | raises the upload limit from 50 MB to 2000 MB and keeps inline playback, instead of re-encoding or sending a link |
| Storage | PostgreSQL 16, SQLAlchemy 2 async, Alembic | request history and state transitions with row locks |
| i18n | aiogram-i18n + Fluent | plural rules and translator-friendly files |
| Observability | structlog (JSON), opt-in Sentry | persistent per-service logs with request context |
| Tooling | uv + `uv.lock`, ruff, mypy `--strict`, pytest | the image, CI and local runs install the same locked versions |

## Quick start

Requirements: Docker with Compose v2 and a bot token from
[@BotFather](https://t.me/BotFather).

```bash
git clone https://github.com/IvanSytnik/Universal-Media-Downloader.git
cd Universal-Media-Downloader
cp .env.example .env        # set BOT_TOKEN
docker compose up -d --build
docker compose logs -f bot worker
```

Migrations run in a one-shot `migrate` service before `bot` and `worker`
start. `.env.example` describes two profiles:

- **minimal** (default): the cloud Bot API with its 50 MB upload limit. MP3s and short clips arrive; most YouTube videos get a "too large" message after downloading.
- **full**: a local Bot API server, uploads up to 2000 MB. Set `USE_LOCAL_BOT_API=true` and `COMPOSE_PROFILES=local-bot-api`, add `TELEGRAM_API_ID` / `TELEGRAM_API_HASH` (free at [my.telegram.org/apps](https://my.telegram.org/apps)) and `MAX_DELIVERABLE_FILE_SIZE_MB=2000`. A bot that has been used with the cloud API must be logged out of it once before its first local start, otherwise updates are not guaranteed:

  ```bash
  curl "https://api.telegram.org/bot<BOT_TOKEN>/logOut"   # {"ok":true,"result":true}
  ```

  After that call the bot cannot use the cloud API again for 10 minutes. To move a bot that already runs on a local server, see [docs/deployment.md](docs/deployment.md).

On a small server shared with another stack (2 vCPU, 4 GB RAM), add the production override `docker-compose.prod.yml` (memory limits, log rotation, optional outbound proxy for yt-dlp): `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build`. Step-by-step guide in Russian: [docs/DEPLOY_VPS_COEXIST.md](docs/DEPLOY_VPS_COEXIST.md).

### Configuration

Every setting is an environment variable read by
[`src/config/settings.py`](src/config/settings.py); `.env.example`
lists all of them (a test fails when one is missing). The ones you are
most likely to change:

| Variable | Default | Meaning |
|---|---|---|
| `BOT_TOKEN` | required | token from @BotFather |
| `USE_LOCAL_BOT_API`, `COMPOSE_PROFILES` | `false`, empty | full profile: `true`, `local-bot-api` |
| `TELEGRAM_API_ID`, `TELEGRAM_API_HASH` | empty | required when `USE_LOCAL_BOT_API=true` |
| `MAX_DELIVERABLE_FILE_SIZE_MB` | `50` | up to `2000` with the local server |
| `WORKER_MAX_JOBS` | `4` | concurrent downloads per worker (RAM, disk, source-site load) |
| `DOWNLOAD_MIN_FREE_DISK_MB` | `3072` | refuse downloads below this free space; `0` disables |
| `ALLOWED_DOMAINS`, `BLOCKED_DOMAINS` | YouTube, TikTok, Instagram, X, VK; `music.youtube.com` | JSON lists, suffix match per label |
| `DISABLED_FORMATS` | `{}` | per extractor, e.g. `{"youtube": ["audio"]}` |
| `ADMIN_TELEGRAM_IDS` | `[]` | who may run `/health` and the worker commands |
| `RATE_LIMIT_DOWNLOADS_PER_HOUR`, `RATE_LIMIT_PREVIEWS_PER_MINUTE` | `10`, `5` | per Telegram user |
| `POSTGRES_PASSWORD` | `umd` | change it anywhere but a laptop |
| `SENTRY_DSN` | empty | set to enable error reporting |

<details>
<summary>All other variables</summary>

| Variable | Default | Meaning |
|---|---|---|
| `ENVIRONMENT` | `local` | `local`, `staging` or `production` |
| `LOG_LEVEL` | `INFO` | log level for all services |
| `LOG_DIR` | unset (stdout only); `/var/log/umd` in Compose | directory for the rotating JSON log files |
| `LOG_FILE_MAX_MB`, `LOG_FILE_BACKUPS` | `50`, `10` | rotation: size per file, files kept |
| `LOCAL_BOT_API_BASE_URL` | `http://telegram-bot-api:8081` | address of the local Bot API server (full profile) |
| `DEFAULT_LOCALE` | `en` | used when the user has not run `/language` and Telegram's language is not `en` or `ru` |
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER` | `postgres`, `5432`, `umd`, `umd` | database connection inside the Docker network |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_DB` | `redis`, `6379`, `0` | Redis connection inside the Docker network |
| `HOST_POSTGRES_PORT`, `HOST_REDIS_PORT` | `5433`, `6380` | ports published on `127.0.0.1` for `psql` / `redis-cli` (Compose only) |
| `PREVIEW_CONTEXT_TTL_SECONDS` | `600` | how long a preview card's buttons stay usable |
| `PREVIEW_TIMEOUT_SECONDS` | `60` | one preview extraction; the process is killed on expiry |
| `DOWNLOAD_TIMEOUT_SECONDS` | `1800` | one download; keep it below the worker's `job_timeout` (2100 s) |
| `FILE_UPLOAD_TIMEOUT_SECONDS` | `1800` | uploading one file to Telegram |
| `STALE_REQUEST_GRACE_SECONDS` | `300` | added to `job_timeout` before the reaper fails a stuck request |
| `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`, `NO_PROXY` | unset | outbound proxy for yt-dlp in `bot` and `worker` (`docker-compose.prod.yml` only), e.g. `ALL_PROXY=socks5://user:pass@host:1080` |

</details>

## Testing and quality

```bash
uv sync --locked --extra dev
uv run ruff check src tests && uv run ruff format --check src tests
uv run mypy --strict src tests/unit/test_ytdlp_downloader.py
uv run pytest --cov=src/domain --cov=src/application --cov-fail-under=90
```

- **686 tests** pass, 3 are skipped locally: the migration tests, which run upgrade and downgrade against PostgreSQL in a separate CI job (`UMD_MIGRATION_TEST_PG=host:port`). That job fails if they are skipped, and the main job fails on any other skip.
- **Coverage gate:** ≥ 90% on `domain` and `application`, enforced in CI; 99% as of v1.2.0.
- **Guards as tests:** the dependency rule (`test_architecture.py`), no Cyrillic in code (`test_no_cyrillic_literals.py`), locale key parity (`test_i18n.py`), `.env.example` completeness (`test_env_example.py`).
- **CI** ([`ci.yml`](.github/workflows/ci.yml)): lint, types and tests from `uv.lock` (with ffmpeg installed), migrations on PostgreSQL 16, and a Docker image build.
- Changes to start-up, migrations or extraction are also checked by a live run in Docker, because unit tests only see the yt-dlp options, not the file that comes out.

## Project structure

```
src/
  domain/          entities, value objects, ports (Protocols), exceptions
  application/     use cases and FormatPolicy
  infrastructure/  database, downloader (yt-dlp), queue (arq), Redis adapters,
                   Telegram notifier, observability
  presentation/    aiogram handlers, keyboards, i18n, progress listener
  shared/          logging
  config/          Settings
  composition.py, main.py
infra/
  alembic/         migrations 0001–0006
  docker/          bot.Dockerfile (one image for bot, worker and migrate)
locales/{en,ru}/   Fluent messages
tests/             unit/, integration/, fixtures/ (real yt-dlp format lists)
docs/              architecture.md, deployment.md, DEPLOY_VPS_COEXIST.md, adr/
```

## Architecture decision records

| ADR | Decision |
|---|---|
| [0001](docs/adr/0001-download-spec-sum-type.md) | `DownloadSpec` as a sum type with explicit columns |
| [0002](docs/adr/0002-format-policy-kill-switch.md) | Per-extractor format kill switch, enforced in UI and use case |
| [0003](docs/adr/0003-preview-timeout-process-isolation.md) | Preview extraction in a killable child process |
| [0004](docs/adr/0004-stale-request-reaper.md) | Stale-request reaper with per-call transactions |
| [0005](docs/adr/0005-disk-guard.md) | Disk guard for the download directory |
| [0006](docs/adr/0006-persistent-logs-and-sentry.md) | Persistent JSON logs and opt-in Sentry |

## Operations

- **Logs:** JSON lines on stdout and in `/var/log/umd/{bot,worker}.log` (volume `app_logs`, rotated), with request id, extractor and job bound to every line.
- **Errors:** Sentry when `SENTRY_DSN` is set; errors only, low-cardinality tags, no frame locals.
- **Self-healing:** an arq cron fails requests stuck past `job_timeout` + grace and tells their users; another sweeps leftover download directories and warns on low disk.
- **Health:** `/health` and `/worker_ping` for admins; the worker container has a Compose healthcheck (`arq --check`).
- **Deployment:** a provider-neutral runbook for a Linux VPS (firewall, backups, migrations, moving the bot to a new Bot API server, updating yt-dlp) is in [docs/deployment.md](docs/deployment.md). Production override for a shared 4 GB host: `docker-compose.prod.yml`, guide in [docs/DEPLOY_VPS_COEXIST.md](docs/DEPLOY_VPS_COEXIST.md).

## Limitations and roadmap

Known limitations, all deliberate or documented:

- **Not deployed yet.** Everything above has run on a local Docker stack; resource figures for a server have not been measured.
- **Datacenter IPs are often blocked by YouTube** ("Sign in to confirm you're not a bot"). Whether a given server works can only be found out by testing its IP.
- **Instagram Reels need a login,** and cookies are deliberately not supported (a separate security decision). Photos and carousels are refused with a clear message.
- **Error signatures are calibrated mainly on YouTube and TikTok;** some failures elsewhere fall back to a generic message.
- **No metrics yet** (Prometheus/Grafana); logs and Sentry only.
- Text that is not an `http(s)` link gets a hint rather than being normalized.
- Telegram's blue command menu follows the app language, not `/language`.
- A progress card closed by the reaper keeps its last state; the disk guard does not cover the Bot API server's temporary files.
- `mypy --strict` covers `src/` and one test module, not all of `tests/`.

Roadmap: deploy to a VPS after testing candidate IPs → closed beta →
download history (the data is already stored) → CI/CD deployment and
metrics. A web or HTTP API front end is considered by the architecture
but not built.

## Contributing

Bug reports, ideas and pull requests are welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the local setup, the checks CI
runs, the commit format, and how to add a source platform or a port.
Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## Legal / Terms of use

This is an engineering project, not a licence to copy content. Download
only what you own or are allowed to copy, and respect the terms of
service of the sites involved. The domain allowlist, rate limits and size
limits keep the bot a personal tool rather than a public mirror. See
[SECURITY.md](SECURITY.md) for the security model and how to report a
vulnerability.

- **You are responsible for what you download.** The bot automates `yt-dlp`; it grants no rights to the content. The person who sends a link and the operator who runs an instance are responsible for complying with copyright law and with the terms of service of the source platform (YouTube, TikTok, Instagram, X, VK and others), which may prohibit downloading.
- **Running an instance for others** is the operator's decision and responsibility. Do not open an instance to the general public without your own legal review.
- **Data an instance keeps.** PostgreSQL stores each user's Telegram id and chosen language, and every requested link with its status and timestamps; nothing deletes these rows automatically. Logs are kept in the `app_logs` volume, and errors go to Sentry if `SENTRY_DSN` is set. If other people use your instance, you are responsible for telling them and for complying with the data-protection law that applies to you.
- **No affiliation.** This project is not affiliated with or endorsed by Telegram or any of the platforms it downloads from. Their names are trademarks of their owners.
- **No warranty.** The software is provided "as is", without warranty of any kind, under the [MIT License](LICENSE).

## License and author

[MIT](LICENSE) © 2026 Ivan Sytnik ·
[GitHub](https://github.com/IvanSytnik) ·
[LinkedIn](https://www.linkedin.com/in/ivan-sytnik/)
