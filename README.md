# Creditors Scraper

This workspace contains a one-off extraction of a public NocoDB shared view:

- Public view: `https://app.nocodb.com/nc/view/e9ecea24-23c9-40d0-8a85-ff42ec016c6b`
- View title: `[Ext] Cap Stack Landscape map - PUBLIC`

## Result

- Extracted rows: `239`
- Publicly exposed columns: `12`
- Output formats: `CSV` and `JSON`

Columns in the export:

1. `Investor (Company or Angel)`
2. `Investor Type`
3. `Description`
4. `Preference notes / Specialization`
5. `Structure`
6. `Stage`
7. `Tech stack`
8. `Min Check Size`
9. `Max Check Size`
10. `Sector / Vertical Industry`
11. `Geo`
12. `Id`

## Files

- `data/nocodb_rows_all.csv`: consolidated CSV export of all `239` rows
- `data/nocodb_rows_all.json`: consolidated JSON export of all `239` rows
- `data/nocodb_meta.json`: raw metadata for the public shared view
- `data/nocodb_rows.json`: page 1 raw API response
- `data/nocodb_rows_page2.json`: page 2 raw API response
- `data/nocodb_rows_page3.json`: page 3 raw API response

## How It Was Extracted

The browser URL is a frontend route. The actual data came from NocoDB's public API:

- Metadata: `https://app.nocodb.com/api/v1/db/public/shared-view/e9ecea24-23c9-40d0-8a85-ff42ec016c6b/meta`
- Rows: `https://app.nocodb.com/api/v1/db/public/shared-view/e9ecea24-23c9-40d0-8a85-ff42ec016c6b/rows?page=<n>&limit=100`

Notes:

- Direct CSV download is disabled for this view.
- The rows endpoint capped page size at `100`, so the export required `3` paginated requests.
- Fetching `/nc/view/<uuid>` directly with `curl` does not return the table data.

## Reproduce

```bash
mkdir -p data

curl -sL --max-time 30 \
  'https://app.nocodb.com/api/v1/db/public/shared-view/e9ecea24-23c9-40d0-8a85-ff42ec016c6b/rows?page=1&limit=100' \
  -o data/nocodb_rows.json

curl -sL --max-time 30 \
  'https://app.nocodb.com/api/v1/db/public/shared-view/e9ecea24-23c9-40d0-8a85-ff42ec016c6b/rows?page=2&limit=100' \
  -o data/nocodb_rows_page2.json

curl -sL --max-time 30 \
  'https://app.nocodb.com/api/v1/db/public/shared-view/e9ecea24-23c9-40d0-8a85-ff42ec016c6b/rows?page=3&limit=100' \
  -o data/nocodb_rows_page3.json

jq -n '[inputs.list[]]' \
  data/nocodb_rows.json \
  data/nocodb_rows_page2.json \
  data/nocodb_rows_page3.json \
  > data/nocodb_rows_all.json
```
