# Subdomain Scanner

AEGIS combines **Certificate Transparency (CT)** and optional **DNS brute-force** to enumerate subdomains.

## Passive (Defensive)
- Source: **crt.sh** (`?q=%.domain.tld&output=json`)
- De-duplicates & normalizes names
- Resolves A/AAAA + CNAME (short timeouts)

## Semi-offensive
- Adds a compact brute-force pass using a safe list (`_BRUTE_WORDS`).
- Parallel DNS resolutions with a small thread pool (`max_workers=20`).

## Output
- **Table** with: `Subdomain`, `Source (crt.sh|bruteforce)`, `A/AAAA`, `CNAME`  
- **Export** button: `Subdomains CSV`

## Tuning
- Edit `_BRUTE_WORDS` in code to customize the brute-force list.
- You can also add your own passive sources within `subdomain_scan()`.
