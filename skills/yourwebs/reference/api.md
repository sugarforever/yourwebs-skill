# YourWebs REST API reference

Base URL: `https://yourwebs.cc/api/v1`

Authentication: `Authorization: Bearer <token>` where the token is `ywb_...`,
generated in the YourWebs dashboard. Read it from `YOURWEBS_API_TOKEN`; never
hardcode or commit it. Every endpoint needs a token. Publishing and replacing pages
also need a verified email on the account.

All error responses share this shape:

```json
{ "error": { "code": "machine_code", "message": "human readable message" } }
```

## Page object

Returned by `POST /pages` (201 or 202), `GET /pages/:id` (200), `PUT /pages/:id`
(200 or 202), and as each element of the array from `GET /pages`.

```json
{
  "id": "01J000000000000000000000",
  "subdomain": "my-page",
  "url": "https://my-page.yourwebs.app",
  "title": "My Page",
  "size_bytes": 4096,
  "total_views": 0,
  "status": "active",
  "review_status": null,
  "created_at": 1747900800000,
  "updated_at": 1747900800000,
  "expires_at": 1750492800000
}
```

- `created_at` / `updated_at` / `expires_at` are epoch milliseconds. `expires_at` is
  `null` for a page that never expires. On the free plan a page expires 30 days after it
  was last published or replaced; after that its URL returns `410`.
- `url` is null unless `status` is `active`.
- `status_url` is present while `review_status` is `pending`. Open it to follow the review.

## Endpoints

### POST /pages — publish

- Auth: required, with a verified email.
- Body, one of:
  - JSON `{ "html": string, "title"?: string, "subdomain"?: string }`.
    - `html` (required): the full HTML document.
    - `title` (optional): overrides the title; otherwise derived from `<title>`.
    - `subdomain` (optional): random when omitted. Validation below.
  - A ZIP of a static site, sent raw with `Content-Type: application/zip` and a
    `Content-Length` header. `title` and `subdomain` go in the query string. See
    "Multi-file sites" below.
- Success: `201` with a page object when live, or `202` when it needs review.
- Errors: `400 bad_request` (body not JSON, or missing `html`), `400 invalid_html`,
  `400 invalid_project`, `400 subdomain_invalid`, `401 unauthorized`,
  `403 email_verification_required`, `403 page_limit_reached`,
  `403 storage_limit_reached`, `403 upload_rejected`, `409 subdomain_taken`,
  `411 length_required`, `413 payload_too_large`, `413 file_too_large`,
  `413 too_many_files`, `429 rate_limited` (30/hour per account),
  `503 no_subdomain_available`.

### GET /pages — list owned pages

- Auth: required (`401 unauthorized` without a token).
- Success: `200` with `{ "pages": [ <page object>, ... ] }`.

### GET /pages/:id — fetch one

- Auth: required. Only the owner can read the page.
- Success: `200` page object.
- Errors: `401 unauthorized`, `404 not_found` (missing or not owned by caller).

### PUT /pages/:id — replace a page

- Auth: required, owner only.
- Body: JSON `{ "html": string }`, or a ZIP as for publish. Same validation as publish.
  A ZIP replaces all of the page's files at once.
- Success: `200` with the updated page object when live, or `202` when it needs review.
  On `202` the public URL still serves the previous version.
- Errors: `400 bad_request`, `400 invalid_html`, `400 invalid_project`,
  `401 unauthorized`, `403 email_verification_required`, `403 storage_limit_reached`,
  `403 upload_rejected`, `403 page_taken_down`, `404 not_found`, `409 page_changed`,
  `411 length_required`, `413 payload_too_large`, `413 file_too_large`,
  `413 too_many_files`, `429 rate_limited` (60/hour per account).

### DELETE /pages/:id — delete

- Auth: required, owner only.
- Success: `200` with `{ "deleted": true }`.
- Errors: `401 unauthorized`, `404 not_found`.

## Subdomain rules (custom subdomain on publish)

- 3–32 characters.
- Lowercase letters, digits, and hyphens: `^[a-z0-9](?:[a-z0-9-]*[a-z0-9])?$`.
- No leading or trailing hyphen; no doubled hyphen (`--`).
- Not a reserved word (e.g. `www`, `api`, and other system names).

## HTML constraints

- Non-empty, valid UTF-8 text.
- Maximum 5,000,000 bytes (5 MB).
- Must contain `<!doctype html>` or `<html>` (case-insensitive).

## Multi-file sites

- A ZIP with `index.html` at its top level, or inside one wrapping folder (which is
  removed).
- At most 100 files, 5 MB per file and 10 MB in total.
- Allowed types: html, htm, css, js, mjs, json, txt, csv, svg, png, jpg, jpeg, gif, webp,
  avif, ico, woff, woff2, ttf, otf. Text files must be UTF-8.
- Dotfiles and `__MACOSX` are skipped. Symbolic links, unsafe names (`..`, absolute
  paths, backslashes) and two names that differ only in case are refused.
- Serving: each file at its path with its own `Content-Type`; `/` and `/dir/` serve their
  `index.html`, and `/dir` redirects to `/dir/`. Any other path without a file extension
  that names no file serves the root `index.html` (for client-side routes); a missing
  asset is `404`. The site's own `favicon.ico` and `robots.txt` are used if present.
  Service workers cannot be registered.

## Account limits (free plan)

- Up to 20 pages per account; a page counts until it is deleted or expires, including
  pages awaiting review.
- Up to 100 MB of files in total per account.

## Error code summary

| Code | HTTP | Meaning |
|---|---|---|
| `bad_request` | 400 | Body is not JSON, or `html` field missing/not a string |
| `invalid_html` | 400 | Empty, not UTF-8, or not an HTML document |
| `invalid_project` | 400 | The ZIP is not valid, has an unsafe name, a symbolic link, an unsupported type, or no `index.html` |
| `subdomain_invalid` | 400 | Custom subdomain fails the validation rules |
| `unauthorized` | 401 | No token was provided |
| `invalid_token` | 401 | Token provided but invalid or expired |
| `email_verification_required` | 403 | The account must verify its email before uploading |
| `page_limit_reached` | 403 | The account holds its maximum number of pages; delete one first |
| `storage_limit_reached` | 403 | The upload would take the account over its storage limit |
| `upload_rejected` | 403 | The upload was blocked; relay the message |
| `page_taken_down` | 403 | The page was taken down and cannot be updated |
| `not_found` | 404 | Page does not exist or is not owned by the caller |
| `subdomain_taken` | 409 | Requested subdomain already in use |
| `page_changed` | 409 | The page changed while the upload was being checked; try again |
| `length_required` | 411 | A ZIP was sent without a `Content-Length` header |
| `payload_too_large` | 413 | Request body is too large |
| `file_too_large` | 413 | The HTML or a file in the ZIP is over 5 MB, or the ZIP is over 10 MB |
| `too_many_files` | 413 | The ZIP has more than 100 files |
| `rate_limited` | 429 | Too many requests (30 publishes/hr, 60 updates/hr, 600 requests/hr in total) |
| `no_subdomain_available` | 503 | Could not allocate a random subdomain; retry |
