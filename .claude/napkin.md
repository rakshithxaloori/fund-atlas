# Napkin

## Corrections
| Date | Source | What Went Wrong | What To Do Instead |
|------|--------|----------------|-------------------|

## User Preferences
- Prefer end-to-end extraction over just describing a method.

## Patterns That Work
- Start public dataset scraping tasks by checking for direct export or API-backed JSON endpoints before resorting to browser automation.
- Public NocoDB shared views can be fetched from `/api/v1/db/public/shared-view/<uuid>/meta` and `/api/v1/db/public/shared-view/<uuid>/rows`.
- For this NocoDB public view API, requested `limit=500` was capped to `pageSize=100`; fetch subsequent pages with `page=2`, `page=3`, etc. and concatenate.

## Patterns That Don't Work
- Assuming a workspace is a git repo; verify first.
- Fetching the browser route `/nc/view/<uuid>` directly with `curl` returns `Cannot GET`; use the backend API route instead.

## Domain Notes
- This workspace is currently an empty scratch directory being used for one-off extraction work.
- The public rows response exposed 12 fields for this shared view, and metadata included more workspace details than needed for extraction.
