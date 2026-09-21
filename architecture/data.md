# Data map

Every service owns its own storage — nothing reads another service's database directly. Here's what lives where and why.

## PostgreSQL — one database per service

Five of the six services use Postgres for their durable, structured data. Each is a **separate** database/instance, not shared schemas:

| Service | What's in it |
|---|---|
| **issue-tracker** | `Team`, `TeamMembership`, `Project`, `ProjectMembership`, `Ticket`, `Sprint`, `Label`, `Comment`, `EntityAttachment` (attachment *metadata* only), and a local `User` mirror table (kept in sync with auth, keyed by the same id). |
| **auth** | `User` (credentials, role, soft-delete flag), plus one table each for refresh tokens, email-validation tokens, and password-reset tokens. |
| **files** | A single `files` table with the object's storage location, status (`pending`/`completed`/`failed`), owner, linked entity, checksum, and detected content type. |
| **integrations** | `InboundWebhook` (per-project GitHub/GitLab secrets), `ChannelConfig` (Slack/Discord destinations), `EventAuditLog` (a log of events processed), `Notification` (in-app notifications per user). |
| **analytics** | Computed report tables only — see below. Nothing here is a source of truth; all of it can be rebuilt from MongoDB. |

Postgres is the right fit everywhere it's used because the data is structured, relational, and needs to survive restarts as the source of truth.

## MongoDB — analytics' landing zone

Analytics is the one service with MongoDB, used specifically as an append-only **landing zone** for raw events before they're processed:

- `events` — every event consumed from the Redis stream, stored as-received, deduplicated by the Redis message id.
- `checkpoints` — a single document tracking how far the aggregation step has gotten through the `events` collection.

MongoDB was picked here for two reasons. The incoming events don't have one fixed shape — a `ticket.created` event looks nothing like a `github.push` event. And keeping the raw, untouched event history is what makes it possible to **replay everything and rebuild the Postgres report tables from scratch** if something goes wrong. See the [analytics pipeline flow](flows/analytics-pipeline-flow.md).

Analytics' own Postgres tables (`ticket_snapshot`, `ticket_status_history`, `sprint_snapshot`, `user_activity_summary`, `ticket_external_activity`, `daily_project_snapshot`) are all *derived* from what's in MongoDB — they're the fast-to-query, always-current projections that the report endpoints actually read from.

## Redis — the event backbone, not a database

Redis is used as a **stream** (`stream:events:core`), not as a cache or key-value store. It's the transport between integrations (the only producer) and its consumers:

- integrations' own workers (dispatch Slack/Discord messages, create in-app notifications)
- analytics' ingest worker (lands events into MongoDB)

Nothing is meant to be durable in Redis long-term — the stream is capped at 500,000 entries.

The real durable copy of every event lives elsewhere: MongoDB's `events` collection for anything analytics cares about, and Postgres' `EventAuditLog` for anything integrations dispatched.

## MinIO — file bytes

MinIO (an S3-compatible object store) holds the actual file bytes for every upload. The files service never streams the bytes itself except when confirming an upload (to compute a checksum and detect the real content type) — uploads and downloads go straight from the browser to MinIO using presigned URLs. Postgres, in the files service, only holds the metadata (where the object lives, who uploaded it, what it's attached to) — see the [file upload flow](flows/file-upload-flow.md).

## SMTP — outbound mail only

The email service has no database at all. It's a stateless pass-through: it receives a request, renders a Jinja2 template, and sends it over SMTP. There's nothing to look up and nothing to persist.
