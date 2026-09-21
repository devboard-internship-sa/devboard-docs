# analytics

## What it is

A read-only reporting service.

It never receives a direct call from issue-tracker or any other service telling it to *do* something. It just listens to the same Redis stream that integrations publishes to, builds up its own copy of the data, and answers questions about it: velocity, burndown, activity feeds, daily snapshots.

- **Stack:** FastAPI, MongoDB (raw event landing), PostgreSQL via async SQLAlchemy (computed reports), Redis Streams. Port 8005.
- **Data store:** MongoDB holds every event exactly as it arrived. Postgres holds the computed, queryable projections built from those events. See the [data map](../data.md) for why it's split this way.
- **How it fits in:** downstream of integrations. It never calls another service — it's a pure consumer of `stream:events:core`. Its HTTP endpoints only serve reads back out.

Like integrations, this isn't one process — it's an API plus three independent background workers (`ingest_worker`, `aggregation_worker`, `daily_scheduler_worker`), plus a manual `rebuild_cli` command for disaster recovery.

## Responsibilities

- Land every event from the stream into MongoDB, unmodified, without losing any.
- Turn those raw events into normalized Postgres tables: current ticket state, ticket status history, sprint state, per-user daily activity, linked git activity, and a daily per-project snapshot.
- Serve reports and activity feeds over HTTP.
- Be able to fully rebuild its Postgres tables from the MongoDB history if something goes wrong.

## Main endpoints

All internal-key gated, all read-only:

| Endpoint | Purpose |
|---|---|
| `GET /api/reports/velocity` | Completed story points per sprint |
| `GET /api/reports/project-summary` | Ticket counts by status + points completed, last 7 days |
| `GET /api/reports/activity` | Per-user activity totals and trend |
| `GET /api/reports/burndown` | Daily burndown for a sprint |
| `GET /api/activity/projects/{id}` | Human-readable project activity feed |
| `GET /api/activity/tickets/{id}` | Activity feed for one ticket, including linked git commits |
| `GET /api/health` | Checks Mongo, Postgres, and Redis connectivity |

## What it stores

**MongoDB** — the landing zone, two collections:

- `events` — every event consumed from the stream, stored as received. Deduplicated by the Redis message id, and indexed by project, ticket, event type, and time so the aggregation step can query it efficiently.
- `checkpoints` — a single document tracking how far the aggregation step has read into `events`.

**Postgres** — the computed projections, rebuilt entirely from MongoDB if needed:

- `ticket_snapshot` — current state of every ticket: status, priority, story points, assignee, sprint.
- `ticket_status_history` — an append-only log of every status transition, used to reconstruct what a project looked like on any past date.
- `sprint_snapshot` — one row per sprint, including committed and completed points.
- `user_activity_summary` — per-user, per-project, per-day counters: tickets created/completed, comments added, points completed.
- `ticket_external_activity` — git commits/PRs/MRs linked to a ticket key.
- `daily_project_snapshot` — one row per project per day, the source of "last 7 days" style reports.

## What it listens for

The event types that actually get turned into Postgres rows today: ticket created/updated/bulk-updated/deleted, comment created, sprint created/started/completed/deleted, and the four Git events (`github.push`, `github.pull_request`, `gitlab.push`, `gitlab.merge_request`).

A few other event types reach MongoDB but aren't aggregated into any report yet — see [known limitations](../../known-limitations.md).

## The pipeline, in short

Four separate background processes make up the actual pipeline. Full detail is in the [analytics pipeline flow](../flows/analytics-pipeline-flow.md).

1. **`ingest_worker`** — reads the Redis stream, writes each event into MongoDB.
2. **`aggregation_worker`** — reads newly-landed MongoDB events and updates the Postgres tables.
3. **`daily_scheduler_worker`** — once a day, computes and stores that day's per-project snapshot.
4. **`rebuild_cli`** — a manual, disaster-recovery command that wipes the Postgres tables and replays the entire MongoDB history to rebuild them from scratch.

## Notable gaps

- Events without aggregation logic yet — label add/remove, team/project member-added, comment mentions, `ticket.assigned` itself — land safely in MongoDB but never show up in a Postgres report.
- The Redis stream itself isn't replayed by the rebuild process, only what already made it into MongoDB. Anything lost before it landed in Mongo can't be recovered this way.
