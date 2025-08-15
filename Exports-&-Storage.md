# Exports & Storage

## SQLite
- File: `threat_hunter.db` in the script directory
- Table: `scans`
  - `id INTEGER PRIMARY KEY AUTOINCREMENT`
  - `url TEXT NOT NULL`
  - `results TEXT NOT NULL` (JSON blob)
  - `scan_date TIMESTAMP NOT NULL`

## Routes
- `/export/json` — Latest scan JSON
- `/export/csv` — Flattened key/value CSV across modules
- `/export/subdomains.csv` — Structured subdomains CSV
- `/export/pdf` — PDF of the latest results (if WeasyPrint installed)

## Subdomains CSV
Columns may include:
- `subdomain`, `source`, `a_records` (comma-joined), `cname`

## JSON
- Stores the entire result structure including `_summary` and `_meta` (timings).
