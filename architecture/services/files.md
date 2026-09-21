# files

## What it is

Owns file/attachment storage for the whole platform. It doesn't store bytes itself — MinIO does — it brokers presigned URLs so the browser can upload and download directly, and it keeps the metadata (who uploaded what, what it's attached to, its status) in Postgres.

- **Stack:** FastAPI, async SQLAlchemy, PostgreSQL, MinIO (S3-compatible object storage). Port 8001.
- **Data store:** a single `files` table in its own Postgres database — object location, owner, linked entity (`entity_type` + `entity_id`, e.g. a ticket or a comment), status, checksum, detected content type.
- **How it fits in:** called by issue-tracker (which is the one that knows which ticket/comment/project a file belongs to). issue-tracker keeps its own lightweight `EntityAttachment` record pointing at the file id; files itself has no idea what a "ticket" is.

## Responsibilities

- Issue presigned upload URLs and confirm completed uploads (see the [file upload flow](../flows/file-upload-flow.md) — it's a 3-step process, not a single call).
- List files by owning entity, fetch metadata, issue presigned download URLs (single or bulk).
- Delete files (removes the MinIO object first, then the database row).
- Bulk cleanup by entity — used when a ticket/project/team is deleted upstream.

## Main endpoints

All under `/api/files`, gated by the internal service key:

| Endpoint | Purpose |
|---|---|
| `POST /upload-url` | Step 1 — get a presigned PUT URL |
| `POST /{file_id}/confirm` | Step 3 — verify and finalize the upload |
| `GET /` | List files for an entity |
| `GET /{file_id}` | Get one file's metadata |
| `GET /{file_id}/download` | Redirect to a presigned GET URL |
| `POST /download-urls` | Bulk presigned GET URLs |
| `DELETE /{file_id}` | Delete a file |
| `POST /api/internal/files/bulk-delete` | Delete a specific list of files |
| `POST /api/internal/files/entity-cleanup` | Delete every file attached to a set of entities |

Step 2 — the actual upload — is a plain HTTP `PUT` from the browser straight to MinIO. It isn't an endpoint on this service at all.

## How it validates an upload

The confirm step (step 3 of the [upload flow](../flows/file-upload-flow.md)) is where the service actually inspects the file, rather than just trusting the client:

- Confirms the object really exists in MinIO.
- Streams it to compute a SHA-256 checksum.
- Detects the real content type from the bytes, instead of trusting what the client declared when requesting the URL.
- Rejects it — deletes the MinIO object, marks the row `failed` — if it's oversized or the detected type doesn't match what was declared.

## Notable gaps

- No cleanup job for uploads that never get confirmed — a `pending` row whose presigned URL expired just sits there.
- Duplicate content (same checksum) is detected and logged, but not deduplicated — every upload gets its own object and row even if identical bytes already exist.
- This service trusts the `entity_id`/`entity_type`/`uploader_id` it's given; it never checks with issue-tracker that the entity actually exists or that the uploader is allowed to attach to it. That check happens upstream, in issue-tracker.
