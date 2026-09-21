# Flow: event in → stored → report out

Analytics never talks to another service directly. Everything it knows, it learned from the Redis stream that integrations publishes to.

The pipeline has four independent stages. Each one can fail and recover on its own, without taking the others down.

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

    Redis->>Ingest: ticket.updated
    Ingest->>Mongo: insert raw event (deduped by stream id)
    Ingest->>Redis: ack

    loop every ~2s
        Agg->>Mongo: fetch events after last checkpoint
        Agg->>PG: upsert ticket_snapshot, ticket_status_history, etc.
        Agg->>Mongo: advance checkpoint
    end

    Note over Sched,PG: once a day, 23:59 UTC
    Sched->>PG: read current/ historical ticket state
    Sched->>PG: upsert daily_project_snapshot

    API->>PG: GET /api/reports/velocity, /burndown, ...
```

**Stage 1 — ingest.** `ingest_worker` reads from the stream and writes each event into MongoDB's `events` collection exactly as received, deduplicated by the Redis message id.

This is the only stage that talks to Redis. Everything after it works purely off MongoDB.

**Stage 2 — aggregate.** `aggregation_worker` polls MongoDB for events landed since its last checkpoint and turns them into normalized Postgres rows.

A few examples of that translation: a `ticket.created` becomes a `ticket_snapshot` row plus a `ticket_status_history` entry. A `sprint.completed` recomputes that sprint's completed points. A `github.push` becomes a `ticket_external_activity` row, but only if it references a ticket that actually exists.

Each batch is processed as one database transaction. The checkpoint only moves forward once the whole batch succeeds — a failure mid-batch means the whole batch gets retried, not just the failed event.

**Stage 3 — daily rollup.** Once a day, `daily_scheduler_worker` computes each project's ticket counts and completed points and stores them as a `daily_project_snapshot` row.

This is what powers "last 7 days" style report views without having to recompute history from scratch on every request.

**Stage 4 — serve.** The `/api/reports/*` and `/api/activity/*` endpoints just read the Postgres tables built in stages 2 and 3. Nothing is computed live on request, except for velocity on a sprint that's still in progress.

## Recovering from a bad state

Because MongoDB keeps every event untouched, the Postgres tables can be thrown away and rebuilt.

`rebuild_cli` truncates all the computed Postgres tables, resets the checkpoint, and replays the entire MongoDB history from the beginning through the same aggregation logic used in stage 2 — including recomputing every historical daily snapshot.

This only replays what already made it into MongoDB. It doesn't reach back into Redis, so anything lost before landing in MongoDB is gone for good.
