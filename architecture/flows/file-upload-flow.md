# Flow: file upload

A **3-step process**, split so the bytes never pass through issue-tracker or files — only the browser and MinIO see them.

Diagram source: [file-upload-flow.mmd](../../diagrams/flows/file-upload-flow.mmd).

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Files as files
    participant MinIO

    Note over Browser,MinIO: Step 1 — get a place to upload to
    Browser->>IT: POST /api/attachments/upload-url/ (entity, filename, type, size)
    IT->>IT: can this user upload to this entity?
    IT->>Files: POST /api/files/upload-url (+ uploader_id)
    Files->>Files: size ≤ 5 MB? create row, status = pending
    Files->>MinIO: sign presigned PUT URL (15 min)
    Files-->>IT: file_id, upload_url, expires_at
    IT-->>Browser: file_id, upload_url, expires_at

    Note over Browser,MinIO: Step 2 — upload the bytes directly
    Browser->>MinIO: PUT upload_url (the file itself)
    MinIO-->>Browser: 200

    Note over Browser,MinIO: Step 3 — confirm
    Browser->>IT: POST /api/attachments/{file_id}/confirm/
    IT->>Files: GET /api/files/{file_id}
    IT->>IT: caller == uploader? still has access to entity?
    alt not allowed
        IT->>Files: DELETE /api/files/{file_id}
        IT-->>Browser: 403 / 404
    else allowed
        IT->>Files: POST /api/files/{file_id}/confirm
        Files->>MinIO: stat + stream object
        Files->>Files: size, SHA-256, detect real type
        Files->>Files: status = completed (or failed + object deleted)
        Files-->>IT: file metadata
        IT->>IT: create EntityAttachment (replace old avatar if entity = user)
        IT-->>Browser: file metadata
    end
```

**Step 1 — request an upload URL**

- issue-tracker checks the user may attach to that entity (user avatar, team, project, ticket, comment).
- files rejects declared sizes over 5 MB, creates a `pending` row, returns a presigned PUT URL valid **15 min**.

**Step 2 — upload straight to MinIO**

- Plain `PUT` from the browser. No DevBoard service involved.

**Step 3 — confirm**

- issue-tracker first reads the file's metadata and checks:
  - the caller **is the uploader**,
  - the caller **still has access** to the entity.
  - Either fails → the file is deleted, the user gets 403/404.
- files then inspects the real object: exists, real size ≤ 5 MB, SHA-256, real content type must match the declared one (Office files handled specially — see [files](../services/files.md)).
  - Pass → `completed`, visible in listings.
  - Fail → object deleted, row `failed` (409 / 413 / 422).
- issue-tracker creates the `EntityAttachment` link. For avatars, the previous avatar file is deleted.

**Downloads** are the reverse: issue-tracker checks read access, files returns a presigned GET URL (307 redirect), the browser fetches from MinIO. `inline=true` only works for images, PDF and plain text.

**Abandoned uploads** (step 1 without step 3) stay `pending` forever — no sweeper yet.
