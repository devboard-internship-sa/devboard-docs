# Flow: inbound Git webhook → mention → notification

A commit or PR happens outside DevBoard and needs to show up inside it.

Common wrong assumption: **mentioning a ticket in a commit notifies someone.** It doesn't. It only shows up on the ticket's activity feed. Why is below.

Diagram source: [webhook-notification-flow.mmd](../../diagrams/flows/webhook-notification-flow.mmd).

```mermaid
sequenceDiagram
    participant Git as GitHub/GitLab
    participant Integ as integrations
    participant Redis as Redis
    participant IntegW as integrations_worker
    participant NotifW as notifications_worker
    participant Analytics as analytics

    Git->>Integ: POST /api/webhooks/github/?project_id=... (signed)
    Integ->>Integ: active webhook for project? verify signature / token
    Integ->>Redis: SET webhook_delivery:...:{delivery_id} NX EX 24h
    alt key already existed
        Integ-->>Git: 200 duplicate ignored
    else new delivery
        Integ->>Integ: scan commits / PR text for ticket keys (e.g. DEV-42)
        alt no ticket key found
            Integ-->>Git: 204, nothing published
        else ticket key(s) found
            Integ->>Redis: XADD github.push / github.pull_request
            Integ-->>Git: 202
        end
    end

    Redis->>IntegW: github.push
    IntegW->>Redis: ack, marked ignored (not a channel event)

    Redis->>NotifW: github.push
    NotifW->>Redis: ack, no recipient_ids → no Notification

    Redis->>Analytics: github.push
    Analytics->>Analytics: MongoDB event → ticket_external_activity row
```

## Setting it up

- A project admin creates a webhook through issue-tracker (`/api/projects/{id}/webhooks/inbound/`), which proxies to integrations.
- Response contains the **secret** (shown in full only now) and the **webhook URL** with `?project_id=` to paste into GitHub/GitLab.
- One active webhook per provider per project.

## Verifying and deduping

- No active webhook for that project + provider → 401.
- **GitHub:** HMAC-SHA256 of the raw body vs `X-Hub-Signature-256`.
- **GitLab:** static token in `X-Gitlab-Token`.
- **Dedupe:** the provider's delivery id is stored in Redis for 24 h. A redelivery → 200, ignored.
- `ping` / test events → 200 "pong".

## Finding the mention

integrations looks for a ticket-key pattern like `DEV-42` in:

- commit messages
- PR (GitHub) / MR (GitLab) titles
- PR/MR descriptions

No match → 204, **no event at all**.

## Why nobody gets notified

- **`integrations_worker`** only posts for `sprint.started`, `sprint.completed`, `ticket.assigned`. Git events are acked and dropped.
- **`notifications_worker`** needs `recipient_ids`. Git events never have any:
  - GitHub/GitLab don't know DevBoard user ids.
  - integrations doesn't ask issue-tracker who's assigned to or watching the ticket.

The event isn't lost — **analytics** matches the key against `ticket_snapshot` and stores a `ticket_external_activity` row. That's what shows on the ticket's activity feed (`/api/tickets/{id}/analytics/`). It's the only place a Git mention becomes visible.

## Contrast: events that *do* notify

Events built inside issue-tracker usually know who to address — e.g. `ticket.assigned` carries the new assignee:

- `notifications_worker` → one in-app `Notification` for the assignee.
- `integrations_worker` → a message to the project's subscribed Slack/Discord channels naming the assignee.

Rule of thumb: **a notification happens only if the event carries a recipient**, regardless of its type.
