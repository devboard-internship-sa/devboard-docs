# Integrations

## What it is

The bridge between DevBoard and the outside world, and the owner of the event stream.

- **Only** service that receives GitHub/GitLab webhooks.
- **Only** service that writes to Redis `stream:events:core`.
- Everything reacting to "something happened" — Slack/Discord, in-app notifications, analytics — goes through it first.

- **Stack:** Flask (served via uvicorn/ASGI), SQLAlchemy, PostgreSQL, Redis Streams, httpx. Port 8002.
- **Data store:** own Postgres — inbound webhook secrets, channel configs, event audit log, notifications.
- **How it fits in:**
  - issue-tracker pushes domain events over `POST /api/events`, and proxies config/notification calls.
  - GitHub/GitLab push webhooks directly.
  - Everything ends up on the stream, read by this service's two workers and by analytics.

Runs as **three processes**: the Flask API, `integrations_worker`, `notifications_worker`.

## Responsibilities

- Verify, dedupe and ingest Git webhooks; extract ticket keys (`DEV-42`) from commits and PR/MR text.
- Accept domain events from issue-tracker and publish them to the stream.
- Manage per-project Git webhook secrets and Slack/Discord channels.
- Post Slack/Discord messages for three event types.
- Maintain each user's in-app notification inbox.
- Audit-log the three channel event types: `queued` → `dispatched` / `processed` / `failed` / `ignored`.

## Main endpoints

All require the internal service key, except the webhook receivers (verified by provider signature). All list endpoints are paginated (`limit` 1–100, default 20, `offset`) and return `{items, total, limit, offset}`.

| Endpoint | Purpose |
|---|---|
| `POST /api/webhooks/github/?project_id=`, `/gitlab/?project_id=` | Git webhook receivers (public) |
| `POST /api/events` | Accept a domain event from issue-tracker → 202 |
| `/api/projects/{id}/webhooks/inbound` (CRUD) | Git webhook secret per provider; one active per provider per project |
| `/api/projects/{id}/channels` (CRUD) | Slack/Discord destinations + subscribed events |
| `/api/users/{id}/notifications...` | List, unread count, mark read / read-all, delete one / all |
| `GET /api/logs` | Browse the audit log (filter by project, event type) |
| `POST /api/internal/projects/{id}/cleanup` | Delete a project's channels + webhooks |
| `POST /api/internal/projects/cleanup` | Same, for a list of projects (team delete) |

## Event types

Shared list, mirrored in issue-tracker and analytics:

- **Sprint:** `sprint.created`, `sprint.started`, `sprint.completed`, `sprint.deleted`
- **Ticket:** `ticket.created`, `ticket.updated`, `ticket.bulk_updated`, `ticket.assigned`, `ticket.deleted`
- **Comment:** `comment.created`, `comment.mentioned`
- **Label:** `label.added`, `label.removed`
- **Membership:** `team.member_added`, `project.member_added`
- **Git:** `github.push`, `github.pull_request`, `gitlab.push`, `gitlab.merge_request`

Each stream entry carries `id`, `event_type`, `team_id`, `project_id`, `actor_id`, `recipient_ids`, `source`, `payload`, `occurred_at`.

## Two workers, one stream

Each worker has its own consumer group. They don't coordinate.

**`integrations_worker`** → Slack/Discord

- Handles only `sprint.started`, `sprint.completed`, `ticket.assigned`. Everything else: ack, mark `ignored`.
- Finds the project's **active** channels subscribed to that event (a channel with an empty `events` list gets all three).
- Formats and posts to each channel's webhook URL.
- **Retries** each post up to 3 times with exponential backoff + jitter, on timeouts, network errors, 5xx and 429. Other 4xx fail immediately.
- All channels OK → `dispatched`, ack. No channels → `processed`, ack.
- Any channel failed → `failed`, **not acked** → picked up again later by stale-message reclaim. Already `dispatched`/`processed` events are skipped on redelivery.

**`notifications_worker`** → in-app inbox

- Handles every event type.
- Writes one `Notification` per id in `recipient_ids`, **minus the actor** (you never notify yourself).
- No recipients → ack and skip. This is why Git events never notify anyone — see the [webhook flow](../flows/webhook-notification-flow.md).

Both workers reclaim messages idle for > 60 s (`XAUTOCLAIM`). No retry cap, no dead-letter queue.

## Verifying Git webhooks

- URL includes `?project_id=` — the project must have an **active** webhook for that provider (else 401).
- **GitHub:** HMAC-SHA256 of the raw body vs `X-Hub-Signature-256`.
- **GitLab:** static token in `X-Gitlab-Token`, compared to the stored secret.
- **Dedupe:** delivery id (`X-GitHub-Delivery` / `X-Gitlab-Event-UUID`) stored as a Redis key for 24 h. Repeats → 200 "Duplicate delivery ignored".
- `ping` / test events → 200 "pong".
- Secrets are generated on create/rotate, shown in full only then, masked (`whsec_****abcd`) afterwards.

## Notable gaps

- Only three event types reach Slack/Discord.
- Only those three get audit-log rows — you can't trace other events here.
- A mentioned ticket key is never checked against issue-tracker; whatever the regex matches is published.
- A channel delivery that keeps failing is retried forever (no cap, no DLQ). A partial failure re-posts to channels that already succeeded.
