# integrations

## What it is

The bridge between DevBoard and the outside world.

It's the only service that receives inbound GitHub/GitLab webhooks. It's also the only service that writes to the shared Redis event stream. Everything else that reacts to "something happened in DevBoard" — Slack/Discord messages, in-app notifications, analytics — flows through it first.

- **Stack:** Flask, served as ASGI via uvicorn, SQLAlchemy, PostgreSQL, Redis Streams. Port 8002.
- **Data store:** its own Postgres database — inbound webhook configs and secrets, Slack/Discord channel configs, an audit log of processed events, and in-app notification rows per user.
- **How it fits in:** issue-tracker pushes domain events here over HTTP whenever something notification-worthy happens (a ticket gets assigned, a sprint starts, and so on). GitHub/GitLab push events here directly as webhooks. Either way, the event ends up on the Redis stream `stream:events:core`, which this service's own background workers and the analytics service both read from.

This service actually runs as **three separate processes**, not one: the Flask API, and two independent workers (`integrations_worker`, `notifications_worker`) that each maintain their own Redis consumer group on the same stream.

## Responsibilities

- Verify and ingest inbound GitHub/GitLab webhooks.
- Extract ticket-key mentions (like `DEV-42`) from commit messages and PR/MR titles and descriptions, and publish them as events.
- Accept domain events pushed by issue-tracker (`POST /api/events`) and publish them to the stream.
- Manage per-project inbound webhook secrets and Slack/Discord channel configuration.
- Dispatch outbound Slack/Discord messages for a small set of event types.
- Maintain each user's in-app notification inbox.
- Keep an audit log of what happened to every event: `queued`, `processed`, `dispatched`, `failed`, or `ignored`.

## Main endpoints

All internal-key gated, except the two webhook receivers, which are public and verified by provider signature instead:

| Endpoint | Purpose |
|---|---|
| `POST /api/webhooks/github`, `/api/webhooks/gitlab` | Inbound webhook receivers (public, signature-verified) |
| `POST /api/events` | Accept a domain event pushed from issue-tracker |
| `.../webhooks/inbound` (CRUD) | Manage a project's inbound webhook secret |
| `.../channels` (CRUD) | Manage a project's Slack/Discord destinations |
| `/api/users/{id}/notifications...` | Read, mark-read, delete in-app notifications |
| `GET /api/logs` | Browse the event audit log |
| `POST /api/internal/projects/cleanup` | Bulk cleanup when a team/project is deleted |

## Two background workers, one stream

Both workers read from `stream:events:core` using their own Redis consumer group, but they do different jobs and don't coordinate with each other.

**`integrations_worker`** only cares about three event types: `sprint.started`, `sprint.completed`, and `ticket.assigned`. For each one, it looks up the project's active Slack/Discord channels, formats a message, and posts it to the channel's webhook URL. Whether that succeeds or fails gets recorded in the audit log. Anything outside those three event types — including every Git webhook event — is acknowledged and dropped without a chat message.

**`notifications_worker`** looks at every event type, not just those three. For each one, it works out who the intended recipients are (from the event's `recipient_ids`) and writes one `Notification` row per recipient — this is what powers the in-app notification inbox. If an event doesn't carry any recipients, it's acknowledged and skipped; there's nothing to notify anyone about. This matters for Git webhook events specifically — see the [webhook flow](../flows/webhook-notification-flow.md) for why a ticket mention in a commit never produces a notification.

Both workers rely on Redis's stale-message reclaim mechanism to recover automatically if a worker instance crashes mid-message. There's no separate retry cap or dead-letter queue, so a message that keeps failing will be retried indefinitely by whichever worker instance picks it up next.

## Verifying inbound webhooks

GitHub and GitLab are verified differently:

- GitHub signs the raw request body with HMAC-SHA256; the signature is checked against a per-project secret.
- GitLab instead sends a static secret token in a header, compared directly against the stored value.

Both secrets are generated when the webhook is registered for a project, and only shown unmasked at creation or rotation time.

## Notable gaps

- The README mentions email as a notification channel. There's no email-dispatch code here at all — only Slack and Discord.
- Outbound Slack/Discord delivery doesn't actually retry on failure, despite the code being structured to look like it does. The first failed attempt gives up and marks the event `failed`.
- Only three event types produce a chat message. Everything else reaches `notifications_worker` and analytics, just not Slack/Discord.
- This service never calls issue-tracker to confirm that a ticket key mentioned in a commit actually exists — it publishes whatever the regex matched and lets consumers decide what to do with it.
