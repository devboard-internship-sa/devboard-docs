# Analytics

## What it is

A read-only reporting service.

- Nobody tells it to *do* anything. It listens to the same Redis stream integrations publishes to, builds its own copy of the data, and answers questions: velocity, burndown, activity, feeds.
- The browser reaches it **only through issue-tracker**, which checks project access and proxies the call.

- **Stack:** FastAPI, MongoDB (Motor), PostgreSQL (async SQLAlchemy), Redis Streams, APScheduler. Port 8005.
- **Data store:** MongoDB = raw events as received. Postgres = derived report tables. See the [data map](../data.md).
- **How it fits in:** pure consumer of `stream:events:core` (group `analytics-ingest-group`). Never calls another service.

Runs as **four processes** — API, `ingest_worker`, `aggregation_worker`, `daily_scheduler_worker` — plus a manual `rebuild_cli`.

## Responsibilities

- Land every stream event in MongoDB, unmodified.
- Turn events into Postgres tables: ticket state, status history, sprints, per-user daily activity, linked Git activity, daily project snapshots.
- Serve reports (from Postgres) and activity feeds (from MongoDB).
- Rebuild all Postgres tables from MongoDB on demand.

## Endpoints

All require the internal service key. All read-only.

| Endpoint | Reads from | Returns | issue-tracker route |
|---|---|---|---|
| `GET /api/reports/velocity/?project_id=&sprint_id=` | Postgres | Completed points per sprint. Paginated (`limit` ≤ 50, `offset`). A single active sprint is computed live | `/api/projects/{id}/reports/velocity/` |
| `GET /api/reports/project-summary/?project_id=` | Postgres | Ticket counts by status + points completed, last 7 days | `.../reports/summary/` |
| `GET /api/reports/activity/?project_id=&user_id=&since=&until=` | Postgres | Per-user totals and trend | `.../reports/activity/` |
| `GET /api/reports/burndown/?project_id=&sprint_id=` | Postgres | Daily actual vs ideal burndown | `.../reports/burndown/` |
| `GET /api/activity/projects/{id}/` | MongoDB | Human-readable project feed, newest first (`limit` 20–100, `skip`) | `/api/projects/{id}/analytics/` |
| `GET /api/activity/tickets/{id}/` | MongoDB + Postgres | Ticket events merged with linked commits/PRs | `/api/tickets/{id}/analytics/` |
| `GET /api/health/` (+ `/mongo/`, `/postgres/`, `/redis/`) | — | Dependency checks | — |

## What gets aggregated

Turned into Postgres rows today:

- `ticket.created`, `ticket.updated`, `ticket.bulk_updated`, `ticket.deleted`
- `comment.created`
- `sprint.created`, `sprint.started`, `sprint.completed`, `sprint.deleted`
- `github.push`, `github.pull_request`, `gitlab.push`, `gitlab.merge_request` — one `ticket_external_activity` row per ticket key that exists in `ticket_snapshot`

Everything else still lands in MongoDB (and shows in the project feed) but no report uses it — see [known limitations](../../known-limitations.md).

Activity feeds:

- **Project feed** — every event for the project, newest first.
- **Ticket feed** — only ticket created/updated/bulk-updated/deleted and `comment.created`, merged with the ticket's Git activity.

## The pipeline, in short

Full detail: [analytics pipeline flow](../flows/analytics-pipeline-flow.md).

1. **`ingest_worker`** — Redis → MongoDB `events`.
2. **`aggregation_worker`** — MongoDB → Postgres, batches of 100, polls every ~2 s, moves a checkpoint.
3. **`daily_scheduler_worker`** — 23:59 UTC, writes `daily_project_snapshot`.
4. **`rebuild_cli`** — manual: truncate Postgres, reset checkpoint, replay all of MongoDB.

## Notable gaps

- Label, membership, `comment.mentioned` and `ticket.assigned` events aren't aggregated into any report.
- Rebuild only replays what reached MongoDB. Anything lost before ingest is gone.
