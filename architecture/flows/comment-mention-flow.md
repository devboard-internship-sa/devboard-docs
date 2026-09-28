# Flow: comment + mention → notification

A comment produces up to two events:

- `comment.created` — always.
- `comment.mentioned` — only if it `@mentions` another project member.

They take the same path but end up very differently.

Diagram source: [comment-mention-flow.mmd](../../diagrams/flows/comment-mention-flow.mmd).

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Integ as integrations
    participant Redis as Redis Stream
    participant IntegW as integrations_worker
    participant NotifW as notifications_worker
    participant Analytics as analytics

    Browser->>IT: POST /api/tickets/{id}/comments/  (content: "@bob take a look")
    IT->>IT: create Comment row
    IT->>IT: extract @usernames → keep project members, drop the author
    IT->>Integ: POST /api/events  (comment.created)

    opt a mention was found
        IT->>Integ: POST /api/events  (comment.mentioned, recipient_ids: [bob])
    end

    Integ->>Redis: publish event(s)

    Redis->>IntegW: comment.created / comment.mentioned
    IntegW->>Redis: ack, no Slack/Discord message (not a channel event)

    Redis->>NotifW: comment.created
    NotifW->>Redis: ack, no recipient_ids - nothing to notify

    Redis->>NotifW: comment.mentioned
    NotifW->>NotifW: write Notification row for bob
    NotifW->>Redis: ack

    Redis->>Analytics: comment.created
    Analytics->>Analytics: user_activity_summary.comments_added += 1

    Redis->>Analytics: comment.mentioned
    Analytics->>Analytics: lands in MongoDB, not aggregated into any report yet
```

## Detecting mentions

- Pattern: `@username` (letters, digits, `_ . -`, up to 32 chars).
- Only usernames that are **members of the ticket's project** count. Unknown names are ignored.
- The author mentioning themselves is ignored.
- **Editing a comment** only notifies users who weren't mentioned before the edit — no duplicate pings.

## Where each event ends up

| | Slack/Discord | In-app notification | Analytics |
|---|---|---|---|
| `comment.created` | No | No (no recipients) | `comments_added` +1 for the author that day |
| `comment.mentioned` | No | **Yes**, one per mentioned user | Stored in MongoDB, shows in the project feed only; no report |

- Comments and mentions never reach Slack/Discord — only `sprint.started`, `sprint.completed` and `ticket.assigned` do.
- The mentioned user reads the notification through issue-tracker: `GET /api/users/{id}/notifications/` (paginated, filter `is_read`), plus unread count and mark-read endpoints.
