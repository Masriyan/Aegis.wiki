# FAQ

### Is AEGIS safe to run on production domains?
- **Defensive mode** is passive and generally safe.
- **Semi-offensive** sends limited requests and downloads linked JS. Use only with authorization.

### Do I need API keys?
No. AEGIS works without them. Keys unlock richer data and better rate limits.

### Can I add more subdomain sources?
Yes. Extend `subdomain_scan()` and add your source logic; keep requests polite.

### Can I change ports or binding address?
Yes. Edit the `app.run(host="127.0.0.1", port=8080, debug=True)` line.

### How do I export just subdomains?
Use the **Export Subdomains CSV** button in the results or visit `/export/subdomains.csv`.

### Why don’t I see PDF export?
Install WeasyPrint (optional). If it’s installed, a PDF button appears in the results page.
