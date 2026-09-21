# Flow: inbound Git webhook → mention → notification

Something happens outside DevBoard — a commit, a pull request — and it needs to reach the right place inside it. This flow covers that inbound direction, and it's also where a common assumption breaks: **mentioning a ticket in a commit does not notify anyone.** It only shows up on the ticket's activity feed. The reason why is below.

See [diagrams/flows/webhook-notification-flow.mmd](../../diagrams/flows/webhook-notification-flow.mmd) for the diagram source.

```mermaid
sequenceDiagram
    participant Git as GitHub/GitLab
    participant Integ as integrations
    participant Redis as Redis Stream
    participant IntegW as integrations_worker
    participant NotifW as notifications_worker
    participant Analytics as analytics

    Git->>Integ: POST /api/webhooks/github (signed)
    Integ->>Integ: verify signature, dedupe by delivery id
    Integ->>Integ: scan commits/PR text for ticket keys (e.g. DEV-42)

    alt at least one ticket key found
        Integ->>Redis: publish github.push / github.pull_request event
    end

    Redis->>IntegW: github.push
    IntegW->>IntegW: not sprint.started/completed/ticket.assigned
    IntegW->>Redis: ack, no Slack/Discord message sent

    Redis->>NotifW: github.push
    NotifW->>NotifW: event has no recipient_ids
    NotifW->>Redis: ack, no Notification row written

    Redis->>Analytics: github.push
    Analytics->>Analytics: link commit to ticket_external_activity
```

## Verifying the webhook

Verification differs by provider:

- **GitHub** webhooks are verified with an HMAC-SHA256 signature computed over the raw request body.
- **GitLab** webhooks are verified against a static secret token instead — GitLab doesn't sign the body the way GitHub does.

Both secrets are generated per project when the webhook is registered. They're stored in integrations' own database and only ever shown unmasked at creation or rotation time.

Each webhook delivery is also deduplicated by its provider-assigned delivery id, so a retried delivery from GitHub/GitLab doesn't get processed twice.

## Finding the mention

integrations scans three places for a ticket-key pattern like `DEV-42`:

- commit messages
- pull request (GitHub) or merge request (GitLab) titles
- pull/merge request descriptions

If nothing matches, the webhook is still acknowledged, but **nothing is published** — a commit that doesn't mention a ticket produces no event at all.

## Why no one gets notified

Once the event reaches the stream, both workers that could turn it into a notification look at it and pass:

- **`integrations_worker`** only reacts to three event types: `sprint.started`, `sprint.completed`, and `ticket.assigned`. A `github.push` or `gitlab.merge_request` event isn't one of those, so it's acknowledged and dropped without posting to Slack or Discord.
- **`notifications_worker`** creates a `Notification` row per recipient, but it needs the event to actually name a recipient (`recipient_ids`). A Git webhook event never has one — GitHub and GitLab have no concept of a DevBoard user id, and integrations doesn't call issue-tracker to look up who's watching or assigned to the mentioned ticket. So there's no one to address the notification to, and the worker just acknowledges the message and moves on.

The event doesn't disappear, though — **analytics** still picks it up, matches the ticket key against its own `ticket_snapshot` table, and records the commit as a `ticket_external_activity` row. That's what makes the commit show up when you look at that ticket's activity feed. It's the only place a Git mention becomes visible.

## Contrast: events that *do* notify someone

Events that issue-tracker pushes for a genuinely user-facing action — most importantly `ticket.assigned` — are a different story. Those are built with a real DevBoard user already attached (the new assignee), so when they reach `notifications_worker` there's someone to notify, and an in-app `Notification` row gets written. `ticket.assigned` also reaches `integrations_worker`, which resolves the assignee's Slack or Discord identity and posts a message to the project's configured channels.

The rule of thumb: **whether a notification happens depends entirely on whether the event carries a recipient — not on the event type itself.** Events that originate inside DevBoard usually know who to address; events that originate from GitHub/GitLab usually don't.
