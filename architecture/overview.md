# Architecture overview

DevBoard is split into six independent backend services. Each one owns its own data and is reachable over HTTP. There's no shared database and no API gateway in front of them.

The **issue-tracker** service is the one the frontend talks to directly for almost everything. It fans out to the others on the backend.

## The services, at a glance

- **issue-tracker** (Django) is the core domain service: teams, projects, tickets, sprints, labels, comments. It's also the front door — the browser calls it for auth, file uploads, and notification settings too, and it proxies those calls to the right service.
- **auth** (FastAPI) owns user accounts and issues the JWTs everyone else trusts.
- **files** (FastAPI) owns file/attachment storage, backed by MinIO (an S3-compatible object store).
- **integrations** (Flask) receives GitHub/GitLab webhooks and sends outbound notifications to Slack, Discord, and the in-app notification inbox. It's also the only service that writes to the shared Redis event stream. It runs as three separate processes: the API, and two background workers (`integrations_worker`, `notifications_worker`).
- **email** (FastAPI) sends transactional emails. It has no database — it's a thin, stateless mailer.
- **analytics** (FastAPI) reads the same Redis event stream and turns it into activity feeds and computed reports. It runs as four separate processes: the API and three background workers (`ingest_worker`, `aggregation_worker`, `daily_scheduler_worker`).

## Diagram

The source for this diagram is at [diagrams/architecture.mmd](../diagrams/architecture.mmd).

```mermaid
flowchart TB
    %% =========================
    %% CLIENT / EXTERNAL
    %% =========================
    FE["Frontend / API client"]

    GH["GitHub / GitLab"]
    SMTP["SMTP (Gmail)"]
    CHAT["Slack / Discord"]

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
        INTEG["Integrations & Webhooks<br/>Flask :8002"]
        PG_INTEG[("PostgreSQL<br/>integrations")]
        REDIS[("Redis Streams<br/>events:core")]
    end

    %% =========================
    %% ANALYTICS
    %% =========================
    subgraph analytics["Analytics"]
        ANALYTICS["Analytics & Activity<br/>FastAPI :8005"]
        MONGO[("MongoDB<br/>landing zone")]
        PG_AN[("PostgreSQL<br/>analytics reports")]
    end

    %% =========================
    %% CLIENT REQUESTS
    %% =========================
    FE -->|"HTTPS / JWT"| IT
    FE -.->|"HTTPS / Direct Query"| ANALYTICS

    %% =========================
    %% CORE SERVICE CALLS
    %% =========================
    IT -->|"Service Key"| AUTH
    IT -->|"Service Key"| EMAIL
    IT -->|"Service Key"| FILES
    IT -->|"Service Key"| INTEG
    AUTH -->|"Service Key"| EMAIL

    %% =========================
    %% CORE DATABASES
    %% =========================
    IT --- PG_IT
    AUTH --- PG_AUTH
    FILES --- PG_FILES
    FILES -->|"S3 API"| MINIO

    %% =========================
    %% EVENTS
    %% =========================
    IT -->|"Publish"| REDIS
    INTEG -->|"Publish"| REDIS
    REDIS -->|"Consume"| INTEG
    REDIS -->|"Consume"| ANALYTICS

    %% =========================
    %% INTEGRATIONS
    %% =========================
    INTEG --- PG_INTEG
    GH -->|"Inbound Webhook"| INTEG
    INTEG -->|"HTTPS Webhook"| CHAT

    %% =========================
    %% EMAIL
    %% =========================
    EMAIL -->|"SMTP"| SMTP

    %% =========================
    %% ANALYTICS STORAGE
    %% =========================
    ANALYTICS --- PG_AN
    ANALYTICS --- MONGO
```

A few things worth noting from the diagram:

- Each service has its **own** Postgres database. Nothing queries another service's tables directly.
- File uploads and downloads go straight from the browser to MinIO using a short-lived presigned URL. The actual bytes never pass through the files service or issue-tracker. See the [file upload flow](flows/file-upload-flow.md).
- **integrations** is both the only producer and one of the consumers of the Redis stream. It publishes events (from issue-tracker's HTTP pushes and from Git webhooks), and its own two workers read that same stream back to dispatch chat messages and write in-app notifications.
- **analytics** never talks to any other service directly. It only listens to the Redis stream. Its `ingest_worker` writes into MongoDB, and its `aggregation_worker`/`daily_scheduler_worker` turn that into the Postgres tables the reporting API reads from — see the [analytics pipeline flow](flows/analytics-pipeline-flow.md).
- **email** is a pure dead end. It receives calls but makes none of its own to other DevBoard services, and nothing calls it expecting a reply that matters to the user in real time — sending is fire-and-forget from the caller's point of view.

## Why split it this way

**issue-tracker** is deliberately the "big" service. It holds almost all of the product's domain model — teams, projects, tickets, sprints, labels, comments — because those entities are heavily related and query each other constantly (for example: "give me all tickets in this sprint with their labels and comments"). Splitting that further would mean constant cross-service joins.

**auth**, **files**, and **email** were split out because they're generic, reusable concerns with a very different shape than the domain model. User credentials, blob storage, and outbound mail don't need to know anything about tickets or sprints.

**integrations** and **analytics** were split out because they're both driven by an event stream rather than direct request/response, and both need to survive bursts of external traffic — webhooks, high-volume ticket activity — without slowing down the core service.

For details on any single service, see its page under [services/](services/).
