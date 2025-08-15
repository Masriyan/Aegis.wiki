# AEGIS Wiki

Welcome to the **AEGIS — Automated Enrichment & Global Intelligence Scanner** wiki.  
This wiki is your hub for understanding, configuring, and extending AEGIS.

> **Legal & Ethical**  
> Use AEGIS only on assets you own or have explicit permission to test. You are responsible for complying with laws and terms of service.

---

## 📚 Table of Contents

- **Getting Started**
  - [[Getting-Started]]
  - [[UI-Guide]]
- **Capabilities**
  - [[Modules]]
  - [[Subdomain-Scanner]]
  - [[Semi-Offensive-Mode]]
- **Data & Output**
  - [[Exports-and-Storage]]
- **For Developers**
  - [[Developer-Guide]]
- **Help**
  - [[Troubleshooting]]
  - [[FAQ]]

---

## ✨ What is AEGIS?

**AEGIS** is a Windows-friendly, single-file web app for URL reconnaissance, OSINT enrichment, and light semi-offensive checks (opt-in). It’s built for blue/purple teams and learners who want actionable results in a clean UI with history, exports, and subdomain intelligence.

### Key Highlights
- Passive & semi-offensive modules (opt-in)
- Subdomain scanner (CT logs + optional DNS brute-force)
- Presets picker, results filter, expand/collapse all
- History & permalinks (`/history`, `/view/<id>`)
- Summary header + per-module timings
- Exports: JSON, CSV, Subdomains CSV, PDF (optional via WeasyPrint)
- Human-readable rendering for all modules
- Windows-friendly (SQLite next to script)

---

## 🧭 Quick Links

- **Start here:** [[Getting-Started]]  
- **Understand modules:** [[Modules]]  
- **Tune results & storage:** [[Exports-and-Storage]]  
- **Build on AEGIS:** [[Developer-Guide]]  

---

## 🔒 Responsible Use

AEGIS offers “semi-offensive” checks that send limited requests and download client-side JS for pattern scanning. These are strictly opt‑in and must be authorized. See [[Semi-Offensive-Mode]].
