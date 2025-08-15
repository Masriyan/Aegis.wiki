# Troubleshooting

## WeasyPrint errors on Windows
PDF export is optional. If installation is painful, skip it; the app runs fine without it.

## `whois` import or lookup issues
Install `python-whois`. Some registrars block or throttle; data fields vary.

## `crt.sh` slow or rate-limited
It’s a public service. Add caching or try again later.

## API rate limits / 401s
- Add API keys in `.env`
- Reduce frequency and breadth of modules
- Check typos in keys

## TLS handshake errors
Some targets enforce SNI or block requests. Module will show an error message; proceed with other modules.

## Corporate proxy / SSL inspection
Configure `requests` proxies via environment variables or session settings.
