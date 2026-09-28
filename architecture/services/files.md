# Files

## What it is

Owns attachment storage for the platform. MinIO holds the bytes; this service hands out presigned URLs and keeps the metadata.

- **Stack:** FastAPI, async SQLAlchemy, PostgreSQL, MinIO, `python-magic` (libmagic). Port 8001.
- **Data store:** one `files` table in its own Postgres — see the [data map](../data.md).
- **How it fits in:**
  - Called only by issue-tracker.
  - Knows nothing about tickets or teams — only `entity_type` + `entity_id`.
  - issue-tracker keeps its own `EntityAttachment` row pointing at the `file_id`.

## Responsibilities

- Presigned upload URL + confirm (3-step flow, see [file upload flow](../flows/file-upload-flow.md)).
- List files per entity, get metadata, presigned download URLs (single or bulk).
- Delete one file, bulk delete by ids, bulk delete by entity.

## Main endpoints

All require the internal service key.

| Endpoint | Purpose |
|---|---|
| `POST /api/files/upload-url` | Step 1 — create `pending` row, return presigned PUT URL |
| `POST /api/files/{id}/confirm` | Step 3 — verify object, finalize |
| `GET /api/files?entity_type=&entity_id=` | List (default status `completed`, paginated `limit`/`offset`) |
| `GET /api/files/{id}` | Metadata, **any status** — issue-tracker uses it to check uploader before confirming |
| `GET /api/files/{id}/download?inline=` | 307 redirect to a presigned GET URL |
| `POST /api/files/download-urls` | Bulk presigned GET URLs (skips non-completed files) |
| `DELETE /api/files/{id}` | Delete MinIO object, then the row |
| `POST /api/internal/files/bulk-delete` | Delete a list of file ids |
| `POST /api/internal/files/entity-cleanup` | Delete every file of a set of entities |

Step 2 (the upload) is a plain `PUT` from the browser to MinIO — not an endpoint here.

## Limits and rules

- **Max size:** 5 MB (`MAX_FILE_SIZE_BYTES`). Checked on the declared size (step 1) and the real size (step 3).
- **URL lifetime:** 15 min (`PRESIGNED_EXPIRY_SECONDS`).
- **Entity types:** `user` (avatar), `team`, `project`, `ticket`, `comment`.
- **Allowed types:** images (jpeg/png/gif/webp), pdf, txt, csv, json, Office (docx/xlsx/pptx + legacy doc/xls/ppt), zip.
- **Inline viewing** only for safe types (images, pdf, plain text). Everything else is forced to download.
- **Two MinIO clients:** an internal one for reading/deleting, and a signer on `MINIO_PUBLIC_ENDPOINT` so presigned URLs work from the browser when services run in Docker.

## How confirm validates an upload

Doesn't trust the client:

- Object must exist in MinIO → else row `failed`, 409.
- Real size ≤ limit → else object deleted, row `failed`, 413.
- Streams the object once: SHA-256 checksum + real content type from the first bytes.
- Detected type must match the declared type → else object deleted, row `failed`, 422.
  - Office exception: libmagic sees `.docx/.xlsx/.pptx` as ZIP and legacy `.doc/.xls/.ppt` as a generic OLE2 container. When the container matches the declared Office type, the declared type is accepted.
- Already `completed` → 409.

## Delete behaviour

- MinIO object first, then the DB row. If MinIO delete fails, the row is kept (502) — no orphaned objects.
- Bulk endpoints return **207 Multi-Status** with `failed_keys` when some objects couldn't be deleted.

## Notable gaps

- No sweeper for uploads that never get confirmed — they stay `pending`.
- Duplicate content (same checksum) is logged, not deduplicated.
- Trusts `entity_id` / `uploader_id` blindly. issue-tracker does the real checks (entity access on request and confirm, uploader match on confirm).
