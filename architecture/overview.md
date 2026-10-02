# Architecture overview

DevBoard is six independent backend services.

- Each service owns its own data and is reachable over HTTP.
- No shared database, no API gateway.
- **issue-tracker is the single front door.** The browser talks to it for everything, and it fans out to the other services on the backend.
- The only thing the browser talks to directly besides issue-tracker is **MinIO**, for file bytes (through presigned URLs).

## The services, at a glance

| Service | Job | Processes |
|---|---|---|
| **issue-tracker** (Django) | Core domain (teams, projects, tickets, sprints, labels, comments) + proxy for auth, files, integrations, analytics, chat | API |
| **auth** (FastAPI) | User accounts, passwords, JWTs | API |
| **files** (FastAPI) | Attachment metadata + presigned MinIO URLs | API |
| **integrations** (Flask) | Git webhooks in, Slack/Discord out, in-app notifications, **only writer to the Redis stream** | API + `integrations_worker` + `notifications_worker` |
| **email** (FastAPI) | Renders and sends transactional email. No database | API |
| **analytics** (FastAPI) | Reads the event stream, builds reports and activity feeds | API + `ingest_worker` + `aggregation_worker` + `daily_scheduler_worker` |
| **chat** (FastAPI) | AI assistant (Gemini + MCP). Answers questions about a project and can create or update tickets | API |

## Diagram

Source: [diagrams/architecture.mmd](../diagrams/architecture.mmd).

```mermaid
flowchart TB
    %% =========================
    %% CLIENT / EXTERNAL
    %% =========================
    FE["Frontend / API client"]

    GH["GitHub / GitLab"]
    SMTP["SMTP (Gmail)"]
    SLACK["Slack / Discord"]
    GEMINI["Gemini API (Google)"]

    %% =========================
    %% CORE PLATFORM
    %% =========================
    subgraph core["Core Platform"]
        IT["Issue Tracker<br/>Django + DRF :8000"]
        AUTH["Auth<br/>FastAPI :8003"]
        EMAIL["Email<br/>FastAPI :8004"]
        FILES["Files<br/>FastAPI :8001"]

        PG_IT[("PostgreSQL<br/>issue-tracker")]
        PG_AUTH[("PostgreSQL<br/>auth")]
        PG_FILES[("PostgreSQL<br/>files")]
        MINIO[("MinIO<br/>object storage")]
    end

    %% =========================
    %% INTEGRATIONS
    %% =========================
    subgraph integrations["Integrations"]
        INTEG["Integrations & Webhooks<br/>Flask :8002<br/>+ integrations_worker<br/>+ notifications_worker"]
        PG_INTEG[("PostgreSQL<br/>integrations")]
        REDIS[("Redis<br/>stream:events:core<br/>+ webhook dedupe keys")]
    end

    %% =========================
    %% ANALYTICS
    %% =========================
    subgraph analytics["Analytics"]
        ANALYTICS["Analytics & Activity<br/>FastAPI :8005<br/>+ ingest / aggregation / daily workers"]
        MONGO[("MongoDB<br/>landing zone")]
        PG_AN[("PostgreSQL<br/>analytics reports")]
    end

    %% =========================
    %% CHAT
    %% =========================
    subgraph chat["Chat"]
        CHAT_SVC["Chat Assistant<br/>FastAPI :8006"]
    end

    %% =========================
    %% CLIENT REQUESTS
    %% =========================
    FE -->|"HTTPS + JWT"| IT
    FE -->|"presigned PUT / GET"| MINIO

    %% =========================
    %% SERVICE-TO-SERVICE (HTTP + X-Internal-Service-Key)
    %% =========================
    IT -->|"HTTP · service key"| AUTH
    IT -->|"HTTP · service key"| FILES
    IT -->|"HTTP · service key<br/>events, config, notifications"| INTEG
    IT -->|"HTTP · service key<br/>reports proxy"| ANALYTICS
    IT -->|"HTTP · service key<br/>member-added mail"| EMAIL
    IT -->|"HTTP · service key<br/>+ user JWT + user id"| CHAT_SVC
    AUTH -->|"HTTP · service key<br/>validation / reset mail"| EMAIL

    %% =========================
    %% STORAGE
    %% =========================
    IT --- PG_IT
    AUTH --- PG_AUTH
    FILES --- PG_FILES
    FILES -->|"S3 API"| MINIO
    INTEG --- PG_INTEG
    ANALYTICS --- PG_AN
    ANALYTICS --- MONGO

    %% =========================
    %% EVENTS
    %% =========================
    INTEG -->|"XADD"| REDIS
    REDIS -->|"XREADGROUP"| INTEG
    REDIS -->|"XREADGROUP"| ANALYTICS

    %% =========================
    %% EXTERNAL
    %% =========================
    GH -->|"HTTPS webhook<br/>signed"| INTEG
    INTEG -->|"HTTPS webhook"| SLACK
    EMAIL -->|"SMTP"| SMTP
    CHAT_SVC -->|"HTTPS · Gemini API"| GEMINI
```

## How to read it

- **Two ways services talk:**
  - **HTTP** with the shared `X-Internal-Service-Key` header — every call issue-tracker makes, plus auth → email.
  - **Redis stream** `stream:events:core` — integrations publishes, its own two workers and analytics consume.
- **issue-tracker never touches Redis.** It pushes domain events to integrations over `POST /api/events`, and integrations puts them on the stream.
- **analytics is only reached through issue-tracker.** issue-tracker checks the user can view the project, then proxies the request (`/api/projects/{id}/reports/...`, `.../analytics/`). analytics itself never calls another service.
- **chat is only reached through issue-tracker.** issue-tracker checks project access, then proxies to `POST /api/chat/projects/{id}/`, forwarding the user JWT and user ID. chat calls back into issue-tracker to fetch data through MCP tools, using that same JWT.
- **email is a dead end.** Two callers: auth (validation, password reset) and issue-tracker (member added). It calls nothing back.
- **File bytes skip the services.** Browser ↔ MinIO directly via presigned URLs. See the [file upload flow](flows/file-upload-flow.md).

## When a dependency is down

| Down | What breaks | What still works |
|---|---|---|
| **auth** | Register, login, refresh, password flows | Already-logged-in users — issue-tracker checks access tokens locally |
| **integrations** | Notifications, Slack/Discord, Git webhooks, analytics stops getting new events. Project/team **deletion is refused** (502) | Ticket/sprint/comment work. Each event push retries 3× then is dropped, so requests get slower but succeed |
| **Redis** | Event publishing: integrations answers 503, issue-tracker retries 3× then drops the event | Everything synchronous |
| **analytics** | Reports and activity feeds (503 from the proxy) | Everything else. Events wait in the Redis stream until `ingest_worker` is back |
| **files / MinIO** | Uploads, downloads, attachment cleanup on delete | Everything else |
| **email service** | Register and password reset return an error. Member-added mails are skipped (logged only) | Everything else |
| **SMTP only** | Nothing visible — email already answered 200, the mail is just lost | Everything |
| **chat** | `/api/projects/{id}/chat/` returns 503. All other features unaffected | Everything else |
| **Gemini API** | Chat returns 503. Sessions are recreated automatically on recovery | Everything else |

## Why split it this way

- **issue-tracker is deliberately big.** Teams, projects, tickets, sprints, labels and comments query each other constantly. Splitting them would mean cross-service joins everywhere.
- **auth, files, email are generic.** Credentials, blobs and mail don't need to know what a ticket is.
- **integrations and analytics are event-driven.** Both must absorb bursts (webhooks, heavy ticket activity) without slowing down the core request path.

Per-service details: [services/](services/).
