# Cloudinary Upload System Prompt

Copy everything below the line and paste it to any AI (ChatGPT, Claude, Codex, Copilot, etc.).
Swap the example field names (avatar, coverImage, document) for your domain if needed — keep the logic identical.

---

You are a senior Node.js backend engineer. Build a complete, production-ready Cloudinary file-upload system that I can drop into any backend application. It must be domain-independent: the uploadable fields (e.g. avatar, cover image, document, video) are config, but the upload logic, APIs, cleanup behaviour, and replacement/deletion order below are fixed. Do not redesign the logic. Preserve the reference utility contract `uploadOnCloudinary(localFilePath)` — configure Cloudinary from environment variables, upload a locally stored file with `resource_type: "auto"`, delete the temporary local file after a successful upload, clean up on failure, and return Cloudinary's full response object. If a detail is unspecified, choose the safer option and note it.

## Non-negotiable logic rules

1. Credentials come from environment variables ONLY (`CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`). Configure Cloudinary once at module load in one utility module with `secure: true`. NEVER hardcode, log, return, or commit credentials. In production the app must refuse to start if any of the three is missing.
2. The fixed flow is: client upload → Multer writes a TEMPORARY local file → authenticate/validate → `uploadOnCloudinary(req.file.path)` → Cloudinary → store `secure_url` + `public_id` + `resource_type` in the database → delete the local temp file. Never delete the local file before the upload resolves, and never return the local path to the client as if it were a permanent URL.
3. The local temp file is never storage. It exists only between Multer and the Cloudinary upload, and it must be removed on EVERY outcome: upload success, upload failure, later validation failure, and database failure after a successful upload. Prefer `fs.promises.unlink` wrapped in its own `try/catch` (a cleanup error is logged and must never mask the upload result or the original error); the reference `fs.unlinkSync` form is acceptable only with an `fs.existsSync` guard.
4. `resource_type: "auto"` is the default so one helper handles image, video, and raw files. Use an explicit `resource_type` only when the upload-field config says the field is a single fixed type. Always store the `resource_type` Cloudinary RETURNS, because deleting a video/raw asset later needs it.
5. Always expose and store `secure_url` (HTTPS), never the plain `url` when `secure_url` exists. `public_id` is mandatory data, not optional metadata: a URL alone cannot be deleted, replaced, or transformed later.
6. Utility contract (preserve the reference behaviour): `uploadOnCloudinary(localFilePath)` returns the full Cloudinary response on success and `null` on failure (including a missing path, without calling Cloudinary). Inside the utility, log the underlying error (message only, NEVER credentials) before returning `null`. Callers must convert `null` into a `502 UPLOAD_FAILED` API error — a silent `null` must never reach the client as a success.
7. No-orphan compensation: Cloudinary and the database cannot share a transaction. If the database write fails AFTER a successful upload, destroy the just-uploaded asset by its new `public_id`. If replacing an existing file: upload the new file first, save the database second, and destroy the OLD `public_id` only after both succeed. Never destroy the old asset before the new one is safely stored.
8. Deletion is by explicit stored `public_id` + stored `resource_type` with `invalidate: true`, one asset at a time. NEVER delete by folder or by prefix in request handling — prefix deletion is destructive and irreversible.
9. Validation is the security boundary and runs server-side in Multer (`limits`, `fileFilter`) BEFORE the utility is called. Never trust the client's claimed mimetype, extension check, or size check — that is UX only. A missing file fails closed with `400 NO_FILE`; never dereference `req.file.path` without checking it exists.
10. Authenticate BEFORE the upload work (route order: authenticate → Multer → controller), so unauthenticated requests do not write temp files or consume Cloudinary quota. Where a field is per-user (e.g. avatar), the authenticated user can only replace/delete their OWN asset.
11. Generate server-side names only: temp filenames and any explicit `public_id` use `crypto.randomUUID()` plus a sanitized extension. Never use the client's `originalname` as a filesystem path or as a `public_id` (path traversal, collisions, overwrites). Do not pass a user-supplied options object straight into `uploader.upload()` — pass only the allowlisted options built from config (`folder`, `resource_type`).

## Data model

Every uploadable field on every domain record stores the same asset trio, and generic file features use one `files` table with the same columns:

- `<field>_url`: `secure_url` returned by Cloudinary (e.g. `avatar_url`)
- `<field>_public_id`: `public_id` returned by Cloudinary (e.g. `avatar_public_id`) — required for delete/replace/transform
- `<field>_resource_type`: `resource_type` returned by Cloudinary (`image` | `video` | `raw`)
- `files` (only if generic uploads are needed): id, owner_type, owner_id, field_key, public_id, secure_url, resource_type, format, bytes, created_at, updated_at

Constraints: `public_id` is unique per `resource_type` within your cloud; the trio columns are either all set or all null (clear all three together on delete); indexes on `files(owner_type, owner_id)` and `files(public_id)`. NEVER store a local/temp path, a signed URL, or the Cloudinary `url` as the source of truth.

Define one upload-field catalog as the single source of truth, e.g.:

uploadFields = [
  { key: "avatar",     folder: "avatars",   maxCount: 1, maxSizeMB: 5,  allowedFormats: ["jpg","jpeg","png","webp"] },
  { key: "coverImage", folder: "covers",    maxCount: 1, maxSizeMB: 10, allowedFormats: ["jpg","jpeg","png","webp"] },
  { key: "document",   folder: "documents", maxCount: 1, maxSizeMB: 10, allowedFormats: ["pdf"], resource_type: "auto" },
  { key: "video",      folder: "videos",    maxCount: 1, maxSizeMB: 100, allowedFormats: ["mp4","mov","webm"], resource_type: "auto" },
]

Multer fields, size limits, format allowlists, and Cloudinary folders are GENERATED from this catalog — do not hardcode a divergent list in a route. Start from this example and swap the field keys for your domain.

## Configuration

- `utils/cloudinary.js` is the only place `cloudinary.config()` is called: `{ cloud_name: process.env.CLOUDINARY_CLOUD_NAME, api_key: process.env.CLOUDINARY_API_KEY, api_secret: process.env.CLOUDINARY_API_SECRET, secure: true }`, with an import from `cloudinary` as `{ v2 as cloudinary }`.
- Required env vars, by name only in examples/docs: `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`. Ship a `.env.example` with placeholder values; never put real values in code, docs, logs, or API responses.
- In production, missing any of the three env vars = refuse to start (fail fast at boot, not on the first upload). Dev fallbacks must be clearly labelled insecure.
- Upload endpoints are rate-limited more strictly than normal JSON routes, and multipart body size is capped by the Multer `limits` from the catalog — not by a global JSON body limit.

## Utility specification

- `uploadOnCloudinary(localFilePath, options?)` — the reference helper. Guard clause first: falsy path → return `null` without touching Cloudinary. Then `await cloudinary.uploader.upload(localFilePath, { resource_type: "auto", folder: options?.folder })` using only allowlisted options from config. On success: delete the local temp file, return the full response (callers pick `secure_url`, `public_id`, `resource_type`, `format`, `bytes`). On failure: log the error, attempt temp cleanup, return `null`.
- `deleteFromCloudinary(publicId, resourceType)` — the matching helper built on `cloudinary.uploader.destroy(publicId, { resource_type: resourceType, invalidate: true })`. A "not found" result on delete is logged and treated as already-gone, not as a request failure.
- Comment every non-obvious step in both helpers: why config lives in env vars, why `"auto"`, why the temp file is deleted only AFTER the upload resolves, and why cleanup failure must not change the result.
- Use `fs.promises.unlink` in a nested `try/catch`. If you keep the reference `fs.unlinkSync` version for learning purposes, keep the `existsSync` guard and mention the event-loop cost in a comment.

## File reception (Multer) specification

- Multer `diskStorage` writes to a dedicated temp directory (config, not a committed folder) with a server-generated filename (`crypto.randomUUID()` + sanitized extension from the allowlist). Never store the file under the client's `originalname`.
- Per-field `upload.single(key)` or `upload.fields(...)` generated from the catalog, each with its own `limits.fileSize` (= catalog `maxSizeMB`) and `fileFilter` checking extension AND mimetype against the catalog allowlist. SVG is disallowed by default (script-embedding risk); allow it only with sanitization and a public-delivery note.
- A Multer error handler converts `LIMIT_FILE_SIZE` → `413 FILE_TOO_LARGE` and filter rejections → `400 UNSUPPORTED_FILE_TYPE`, in the standard error envelope below, and removes any partially written temp file.
- Multiple files (`req.files`) follow the exact same rules per file: validate all first, upload, and on any failure clean up every temp file and destroy any already-uploaded assets from that request (compensation, rule 7).

## API specification

All responses use the envelope:
success: `{ success: true, data, meta? }`
error:   `{ success: false, error: { code, message, fields? }, statusCode }`

Every upload endpoint: authenticate → (authorize field ownership if the domain requires it) → Multer validation → handler → `uploadOnCloudinary` → database write → compensation/cleanup. The frontend file-picker checks are UX only; the API is the security boundary.

Reference domain endpoints to include as proof (multipart/form-data unless noted):
- `POST /users/me/avatar` (field `avatar`) — upload or replace the caller's avatar; replace order is rule 7 (upload new → save trio → destroy old). Returns the updated user DTO with `avatar_url` only.
- `POST /files` (multipart, field from the catalog) — generic create: validate against the catalog, upload, save a `files` row, return `{ secure_url, public_id, resource_type }`.
- `DELETE /users/me/avatar` — destroy the stored asset, then clear the trio to null. If the destroy fails, keep the DB row pointing at the asset and return `502 DELETE_FAILED` (never clear the DB first and orphan the cloud file).
- `DELETE /files/:id` — 404 `FILE_NOT_FOUND` if the row does not exist; destroy by stored `public_id`/`resource_type`, then delete the row.

Error codes: `400 NO_FILE`, `400 UNSUPPORTED_FILE_TYPE`, `401 UNAUTHORIZED`, `403 FORBIDDEN` (someone else's asset), `404 FILE_NOT_FOUND`, `413 FILE_TOO_LARGE`, `502 UPLOAD_FAILED` (Cloudinary rejected/failed — utility returned `null`), `502 DELETE_FAILED`, `500 INTERNAL_ERROR` (database write failed after upload; the new asset has already been destroyed by compensation).

Response DTOs expose only what the client needs (`secure_url`, and `public_id`/`resource_type` only where the client legitimately manages the asset). Never expose credentials, signed parameters, local paths, or the raw Cloudinary response.

## Cleanup, replacement, and deletion rules

1. Replace: upload new → save new trio → destroy old `public_id`. If destroying the old asset fails, log it (with the old `public_id`) and return success for the new file — schedule/queue a retry, do not roll back the user's new upload.
2. Database failure after upload: destroy the NEW asset before returning the error. The user must never be told an upload failed while an orphaned copy sits in the cloud.
3. Delete: destroy in Cloudinary first, clear the database second (or delete the `files` row second). If destroy reports not-found, proceed as success.
4. Temp sweep: a periodic/startup cleanup deletes temp files older than a configured age (e.g. 24h) so crashed processes cannot fill the disk forever. The temp directory is `gitignored` and never served statically.
5. Log every upload success/failure and every destroy with `public_id` and `resource_type` — never with credentials or signed URLs.

## Security

- Secrets from env vars only; refuse to start in production without them; never log `api_secret`, the full config object, or signed upload parameters.
- Server-side allowlists only: formats, mimetypes, max size, and max count all come from the catalog. Re-check `req.file` existence in the handler — a crafted request with no file must be a clean `400`, not a crash.
- Public delivery (`secure_url`) is the default only for public fields (avatar, cover). Private documents need an explicit access decision (signed URLs / restricted `access_mode`) chosen in config and noted as a limitation — never silently make a private file public.
- Helmet/security headers, strict CORS allow-list, authentication on every upload/delete route, and stricter rate limiting on upload routes than on read routes.

## Frontend specification (only if a UI is requested — otherwise omit, do not invent a page)

- File input `accept` is generated from the same catalog as the server allowlist, and the picker shows the max size/format before upload. Client checks are UX only — always display the server's envelope error message on rejection.
- Preview the selected file locally before sending; show upload progress and disable the save button while uploading; on success render the returned `secure_url`, never a locally constructed Cloudinary URL or a blob URL persisted as the asset URL.
- Replace and delete actions need confirmation; after replace, refetch the record so the UI shows the new `secure_url`. Loading/empty/error-with-retry states on the upload control; accessible label on the file input.

## Data-access rules

- In SQL/ODM terms the trio always travels together: write `secure_url`, `public_id`, and `resource_type` from the SAME upload response in one update — never update the URL from one upload and the `public_id` from another.
- Cloudinary calls are outside any DB transaction. The compensation rules above (destroy-new on DB failure, destroy-old only after save) ARE the transaction substitute — implement them in the handler, with tests.
- Validate all write inputs server-side (catalog field key must exist, owner must match the token subject). Client validation is UX only.

## Tests & acceptance criteria

Backend unit tests (mock `cloudinary.uploader` and `fs`): missing/empty path returns `null` and never calls Cloudinary; successful upload returns the full response AND deletes the local temp file; failed upload returns `null` AND deletes the local temp file; a cleanup failure does not change the returned result; `deleteFromCloudinary` calls `destroy` with the stored `public_id`, stored `resource_type`, and `invalidate: true`.

API tests: `401` without a token; `400 NO_FILE` when no file is sent; `413 FILE_TOO_LARGE` over the catalog limit; `400 UNSUPPORTED_FILE_TYPE` for a disallowed format even if the client mimetype lies; successful upload stores the trio from one response and leaves the temp folder empty; forced database failure destroys the just-uploaded asset (no orphan); replace destroys the OLD `public_id` only after the new trio is saved; delete destroys the asset and clears the trio; another user's asset returns `403`.

Frontend/E2E check (if a UI exists): user logs in → uploads an avatar → preview shows the returned `secure_url` → replaces it → old asset is gone from Cloudinary → oversized/wrong-type file is rejected by the SERVER even when the client check is bypassed; temp folder is empty after success, after rejection, and after a forced upload failure.

## Output format

1. Architecture summary + data model (asset trio / `files` table) + API table (endpoint, auth required, errors).
2. File tree, then complete code file by file (no placeholders, no TODOs): `utils/cloudinary.js` (config + `uploadOnCloudinary` + `deleteFromCloudinary`), the upload-field catalog, the Multer middleware + error handler, and one reference route/controller pair.
3. How to run everything locally (commands + required env vars by name only, plus where to get the three Cloudinary credentials). A `.env.example` with placeholder values only.
4. Test commands and results. State limitations honestly (e.g. the reference utility returns `null` on failure, so error detail exists only in logs unless you change the contract; Cloudinary + database cannot be atomic, so compensation can still leave a logged orphan if the compensating destroy also fails; deleting by prefix is destructive and banned here).

Forbidden shortcuts: hardcoded Cloudinary credentials; permanent local-disk storage; returning or storing the local/temp path as the file URL; keeping the temp file after success OR failure; deleting the local file before the upload resolves; storing only the URL without `public_id` + `resource_type`; destroying the old asset before the new one is saved; deleting by folder/prefix; trusting client-side type/size checks; logging secrets or signed parameters; passing user-supplied upload options straight to `uploader.upload()`.
