# Flow: event in → stored → report out

analytics never calls another service. Everything it knows comes from the Redis stream integrations publishes to. Everything it serves goes out through issue-tracker.

Four independent stages — each can fail and recover without taking the others down.

Diagram source: [analytics-pipeline-flow.mmd](../../diagrams/flows/analytics-pipeline-flow.mmd).

```mermaid
sequenceDiagram
    participant Redis as Redis Stream
    participant Ingest as ingest_worker
    participant Mongo as MongoDB (events)
    participant Agg as aggregation_worker
    participant PG as Postgres (reports)
    participant Sched as daily_scheduler_worker
    participant API as analytics API
    participant IT as issue-tracker

    Redis->>Ingest: ticket.updated
    Ingest->>Mongo: insert raw event (deduped by stream id)
    Ingest->>Redis: ack

    loop every ~2s, batches of 100
        Agg->>Mongo: fetch events after last checkpoint
        Agg->>PG: upsert ticket_snapshot, ticket_status_history, etc.
        Agg->>Mongo: advance checkpoint
    end

    Note over Sched,PG: once a day, 23:59 UTC
    Sched->>PG: read current / historical ticket state
    Sched->>PG: upsert daily_project_snapshot

    IT->>API: GET /api/reports/velocity/, /burndown/, ... (service key)
    API->>PG: read report tables
    IT->>API: GET /api/activity/projects/{id}/
    API->>Mongo: read raw events
```

**1 — Ingest** (`ingest_worker`)

- Reads the stream, writes each event to MongoDB `events` as received.
- Deduped by Redis message id.
- The only stage that touches Redis.

**2 — Aggregate** (`aggregation_worker`)

- Every ~2 s, reads up to 100 events after the checkpoint and updates Postgres. Examples:
  - `ticket.created` → `ticket_snapshot` row + `ticket_status_history` entry.
  - `sprint.completed` → recompute the sprint's completed points.
  - `github.push` → `ticket_external_activity` row, only if the ticket key exists.
- One transaction per batch. Checkpoint moves only if the whole batch succeeds; a failure retries the whole batch.

**3 — Daily rollup** (`daily_scheduler_worker`)

- 23:59 UTC: per-project ticket counts + completed points → `daily_project_snapshot`.
- Powers "last 7 days" views without recomputing history.

**4 — Serve** (analytics API, via issue-tracker)

- Browser → issue-tracker `/api/projects/{id}/reports/...` → `CanViewProject` + existence checks → analytics.
- **Reports** read Postgres. Only live computation: velocity for a sprint still in progress.
- **Activity feeds** read MongoDB directly (ticket feed also merges Git activity from Postgres).

## Recovering from a bad state

MongoDB keeps every event untouched, so Postgres is disposable.

`rebuild_cli`:

1. truncates all computed Postgres tables,
2. resets the checkpoint,
3. replays all of MongoDB through the same stage-2 logic,
4. recomputes every historical daily snapshot.

It doesn't reach back into Redis — anything lost before landing in MongoDB is gone.
