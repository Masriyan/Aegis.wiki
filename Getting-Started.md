# Getting Started

This page walks you through installation, optional configuration, and launching AEGIS.

## ✅ Prerequisites
- Python **3.9+**
- Internet access for OSINT queries
- (Optional) API keys for VT/OTX/Shodan/etc.

## ⬇️ Install

```bash
git clone <your-repo-url> aegis
cd aegis

# Create a virtual environment
python -m venv .venv           # Windows PowerShell
.venv\Scripts\Activate.ps1

# Or on macOS/Linux
# python3 -m venv .venv
# source .venv/bin/activate

# Install dependencies
pip install Flask requests beautifulsoup4 dnspython python-whois python-dotenv
# Optional (PDF export):
# pip install weasyprint
```

## 🔐 Environment Variables (optional)

Create a `.env` in the project root if you have API keys:
```env
VT_API_KEY=your_virustotal_key
OTX_API_KEY=your_alienvault_otx_key
GITHUB_TOKEN=your_github_token
SHODAN_API_KEY=your_shodan_key
GREYNOISE_API_KEY=your_greynoise_key
ABUSEIPDB_API_KEY=your_abuseipdb_key
```

AEGIS degrades gracefully without keys. Related modules will display “API key not set.”

## ▶️ Run

```bash
python aegis.py
```

Open **http://127.0.0.1:8080** in your browser.

> Binding to localhost avoids Windows firewall prompts for public networks.

## 🧪 First Scan

1) Enter a URL.  
2) Choose **Scan Mode** (Defensive or Semi-offensive).  
3) Pick a **Preset** (Recon / Passive / Semi).  
4) Click **Start Hunt**.  
5) Explore **Human** vs **JSON** views, **timings**, **filters**, and **exports**.
