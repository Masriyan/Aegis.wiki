# Semi-Offensive Mode

This mode is **opt-in** and should only be used with explicit authorization.

## What it does
- **Exposure checks**: HEAD requests to these paths relative to the target URL:
  - `/.git/config`
  - `/.env`
  - `/server-status`
  - `/phpinfo.php`
- **JS secret scan**: Follows `<script src>` and downloads client-side JS files; checks for naive secrets (e.g., AWS AKIA access keys).

## What it does **not** do
- No port scanning
- No aggressive crawling
- No intrusive payloads

## Good Practice
- Obtain written authorization (scope, dates, contacts).
- Rate-limit yourself; keep the list small.
- Respect `robots.txt` and target’s testing policy.
