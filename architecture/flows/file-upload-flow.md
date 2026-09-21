# Flow: file upload

Uploading a file is a **3-step process**. It's deliberately split so the file bytes never have to pass through issue-tracker or the files service — only the browser and MinIO ever see the actual content.

Diagram source: [file-upload-flow.mmd](../../diagrams/flows/file-upload-flow.mmd).

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Files as files
    participant MinIO

    Note over Browser,MinIO: Step 1 — get a place to upload to
    Browser->>IT: POST /api/attachments/upload-url/
    IT->>Files: POST /api/files/upload-url
    Files->>Files: create DB row, status = pending
    Files->>MinIO: generate presigned PUT URL
    Files-->>IT: file_id, upload_url, expires_at
    IT-->>Browser: file_id, upload_url

    Note over Browser,MinIO: Step 2 — upload the bytes directly
    Browser->>MinIO: PUT upload_url (the file itself)
    MinIO-->>Browser: 200

    Note over Browser,MinIO: Step 3 — tell files the upload is done
    Browser->>IT: POST /api/attachments/{file_id}/confirm/
    IT->>Files: POST /api/files/{file_id}/confirm
    Files->>MinIO: check the object exists, stream it
    Files->>Files: compute checksum, detect real content type
    Files->>Files: status = completed (or failed)
    Files-->>IT: file metadata
    IT-->>Browser: file metadata
```

**Step 1 — request an upload URL.** issue-tracker asks the files service for a presigned URL, telling it which entity the file will belong to (a ticket, a comment, a project...) and who's uploading.

Files creates a `pending` row and returns a `file_id` plus a presigned URL. That URL is only valid for a limited time — 15 minutes by default.

**Step 2 — upload straight to MinIO.** The browser sends the file directly to that presigned URL with a plain `PUT`.

Neither issue-tracker nor the files service is involved in this step at all. The bytes go straight from the browser to object storage.

**Step 3 — confirm.** The browser tells issue-tracker (which tells files) that the upload finished.

Only at this point does the files service actually look at the file. It checks the object is really there, streams it to compute a SHA-256 checksum, and detects the real content type — rather than trusting what the browser claimed when requesting the URL.

If everything checks out, the row flips to `completed`. That's the point where the file becomes visible in `GET` listings.

If the upload was too large or the detected content type doesn't match what was declared, the object is deleted from MinIO and the row is marked `failed` instead.

Downloading works the same way in reverse. issue-tracker asks files for a presigned GET URL, and the browser fetches the file straight from MinIO.

If a client requests an upload URL in step 1 and never gets to step 3, that row is left `pending` forever. There's currently no cleanup job for abandoned uploads.
