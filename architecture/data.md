# Data map

Every service owns its storage. Nothing reads another service's database.

## PostgreSQL — one database per service

Five of six services use Postgres. Separate databases, not shared schemas.

| Service | What's in it |
|---|---|
| **issue-tracker** | `Team`, `TeamMembership`, `Project`, `ProjectMembership`, `Ticket`, `Sprint`, `Label`, `Comment`, `EntityAttachment` (pointer to a file id only), local `User` mirror (same id as auth) |
| **auth** | `User` (credentials, role, `is_validated`, soft-delete), refresh tokens, email-validation tokens, password-reset tokens |
| **files** | One `files` table: bucket + object key, status (`pending` / `completed` / `failed`), uploader, linked entity, declared vs detected content type, size, SHA-256 |
| **integrations** | `InboundWebhook` (per-project Git secrets), `ChannelConfig` (Slack/Discord URL + subscribed events), `EventAuditLog`, `Notification` (in-app inbox) |
| **analytics** | Derived report tables only — rebuildable from MongoDB (see below) |

Why Postgres: structured, relational, source of truth.

Things worth knowing:

- **Soft delete is the default** in issue-tracker (`deleted_at`) and auth. Files and integrations hard-delete.
- `EventAuditLog` only gets rows for the three channel events (`sprint.started`, `sprint.completed`, `ticket.assigned`). Other events aren't logged there.
- Files can belong to a `user` (avatar), `team`, `project`, `ticket` or `comment`.

## MongoDB — analytics' landing zone

Only analytics uses MongoDB. Two collections:

- `events` — every event from the Redis stream, as received. Deduplicated by Redis message id.
- `checkpoints` — how far the aggregation step has read.

Why MongoDB:

- Events have no fixed shape (`ticket.created` ≠ `github.push`).
- Keeping the raw history lets us **replay everything and rebuild the Postgres reports**. See the [analytics pipeline flow](flows/analytics-pipeline-flow.md).

Who reads it:

- `aggregation_worker` → builds the Postgres tables.
- **Activity feeds** (`/api/activity/...`) read events straight from here.

Analytics' Postgres tables — all derived from MongoDB:

- `ticket_snapshot`, `ticket_status_history`, `sprint_snapshot`
- `user_activity_summary`, `ticket_external_activity`, `daily_project_snapshot`

The `/api/reports/*` endpoints read these.

## Redis — event backbone + dedupe keys

Two uses, both owned by integrations:

- **Stream `stream:events:core`** — the event transport.
  - Producer: integrations only.
  - Consumer groups: `integrations-group`, `notifications-group` (integrations), `analytics-ingest-group` (analytics).
  - Capped at 500,000 entries.
- **Webhook dedupe keys** — `webhook_delivery:{provider}:{project}:{delivery_id}`, set with a 24 h TTL so a redelivered Git webhook is ignored.

Nothing in Redis is meant to be durable. Durable copies live in MongoDB `events` (analytics) and Postgres `EventAuditLog` (integrations, channel events only).

## MinIO — file bytes

- Holds every uploaded file, one bucket (`file-uploads` by default).
- Object key is built from entity type, entity id, file id and filename.
- Browser uploads and downloads **directly** with presigned URLs.
- The files service only reads the bytes once, on confirm, to hash them and detect the real type.

See the [file upload flow](flows/file-upload-flow.md).

## SMTP — outbound mail only

The email service has no storage. Request in → Jinja2 template → SMTP out. Nothing persisted.

## Chat — no persistent storage

The chat service has no database. Conversation sessions are held in a process-level dictionary, keyed by `(project_id, user_id)`. They are lost on every restart or redeploy. Everything the assistant knows about the project is fetched live from issue-tracker on demand through MCP tools.
