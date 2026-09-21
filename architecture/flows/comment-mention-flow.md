# Flow: comment + mention → notification

Adding a comment on a ticket can produce up to two events: `comment.created` (always) and `comment.mentioned` (only if the comment names another user). They're handled differently once they reach integrations.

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
    IT->>IT: detect mentioned user(s) in content*
    IT->>Integ: POST /api/events  (comment.created)

    opt a mention was found
        IT->>Integ: POST /api/events  (comment.mentioned, recipient_ids: [bob])
    end

    Integ->>Redis: publish event(s)

    Redis->>IntegW: comment.created / comment.mentioned
    IntegW->>Redis: ack, no Slack/Discord message (not one of its 3 event types)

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

- Posting a comment always produces a `comment.created` event. issue-tracker's comment dispatcher pushes it to integrations over `POST /api/events`, the same path every other domain event takes.
- `comment.mentioned` is a distinct, real event type — it appears in the shared event-type list used by integrations and analytics, and integrations' own API documentation includes a worked example of its JSON body.
- Neither `comment.created` nor `comment.mentioned` is one of the three event types `integrations_worker` reacts to (`sprint.started`, `sprint.completed`, `ticket.assigned`). **A comment or a mention never produces a Slack/Discord message.**
- `notifications_worker` treats both event types the same way it treats any event: if `recipient_ids` is present, it writes one `Notification` row per recipient; if not, it acknowledges the message and moves on.
- On the analytics side, `comment.created` is aggregated — it increments that user's `comments_added` counter for the day in `user_activity_summary`. `comment.mentioned` is not aggregated into any Postgres table yet; it lands in MongoDB and stays there.
