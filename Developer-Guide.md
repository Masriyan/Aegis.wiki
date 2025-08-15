# Developer Guide

This guide covers the app’s structure and how to extend it.

## Architecture (high-level)

```mermaid
flowchart TD
    UI[Flask UI: index -> scan] -->|POST /scan| Runner[run_scan(url, services, mode)]
    Runner --> Mods[Modules]
    Mods --> DB[(SQLite: scans)]
    DB --> History[/history & /view/<id>/]
    Runner --> Results[results dict + timings]
    Results -->|render| Human[Human View]
    Results -->|render| JSON[JSON View]
    Results -->|export| Exports[CSV, JSON, PDF, Subdomains CSV]
```

## File/Layout
- **Single file** (`aegis.py`) by design for easy tweak.
- HTML templates are embedded strings (INDEX_HTML, RESULTS_HTML, HISTORY_HTML).

## Adding a Module
1. Implement a function that returns a dict/list suitable for human rendering. Example:
   ```python
   def my_module(domain_or_url):
       return {"rows": [{"foo": "bar"}]}
   ```
2. Register it in `run_scan()` using `run_mod("my_module", cond, my_module, args...)`.
3. Add a **render block** in `RESULTS_HTML`:
   ```jinja2
   {% elif key == 'my_module' and value.get('rows') %}
       <table> ... </table>
   {% endif %}
   ```
4. Add checkbox & label in `INDEX_HTML` form if you want it user-selectable.
5. Optionally update `_summary` with relevant counters.

## Theming
- Tailwind via CDN.
- Simple “invert” theme toggle in the form header.

## Performance
- Keep timeouts short (DEFAULT_TIMEOUT=15s).
- DNS brute-force uses a small thread pool (20 workers) to stay polite.
- Consider caching passive sources if you extend the tool.

## Testing
- Use known public targets and compare module outputs to independent sources.
- Keep “semi-offensive” tests within your lab or authorized test scopes.
