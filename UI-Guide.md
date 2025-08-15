# UI Guide

## Home Screen
- **URL field** — Target to investigate.
- **Scan Mode**
  - *Defensive*: passive modules only.
  - *Semi-offensive*: enables exposure checks & JS secret scan (authorized use).
- **Presets**
  - *Recon*: passive OSINT focus.
  - *Passive*: safe defaults; broader enrichment.
  - *Semi-offensive*: passive + light brute force/exposure checks.
- **Modules** — Check the modules to run.
- **Output Format** — Human-readable or JSON.

## Results Screen
- **Summary tiles** — subdomain count, missing security headers, VT malicious, total duration.
- **Module timings** — per-module execution time.
- **Human vs JSON view** — switch buttons.
- **Filter** — live text filter across cards.
- **Expand/Collapse all** — toggles all `<details>` sections.
- **Permalink** — shareable local link: `/view/<id>`.
- **Exports**
  - JSON: `/export/json`
  - CSV: `/export/csv`
  - Subdomains CSV: button within Subdomain section or `/export/subdomains.csv`
  - PDF: `/export/pdf` (if WeasyPrint is installed)

## History
Navigate to `/history` to view the last 100 scans. Click **View** to open a previous run.
