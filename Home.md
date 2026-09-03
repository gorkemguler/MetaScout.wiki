<p align="center"><sub>🇬🇧 English · <a href="Home-tr">🇹🇷 Türkçe</a></sub></p>

# Welcome to the MetaScout wiki!

**MetaScout** is an open-source, cross-platform document discovery and metadata-leak reconnaissance tool — a maintained, non-Windows-only alternative to [FOCA](https://github.com/elevenpaths/foca). It finds documents (PDF/Office and more) published on a target site, downloads them, and reports what their metadata — and, optionally, their actual content — leaks: usernames, emails, internal paths, server/printer names, software versions, GPS coordinates, and more.

For the full manual (installation, every CLI flag, every feature in depth), see the **[README](https://github.com/gorkemguler/MetaScout#readme)** — this wiki is a shorter orientation page pointing you at the right places. This wiki has no other pages yet; if you'd like to suggest one (troubleshooting tips, a walkthrough, FAQ), [open an issue](https://github.com/gorkemguler/MetaScout/issues) on the repo.

## Three ways to use it

| Interface | For | Command |
|---|---|---|
| **CLI** | Running scans by hand from a terminal, or scripting/CI | `metascout scan example.com` |
| **Web UI** | A local, single-user browser form — no CLI flags to remember | `metascout web` |
| **REST API** *(new in v0.2.0)* | Programmatic/enterprise integration — start a scan from your own app, poll it, pull the result into a SIEM/dashboard/wherever | `pip install 'metascout[api]'` then `metascout api` |

## Key features

- **Multiple discovery methods**: direct site crawling, `sitemap.xml`/`robots.txt` parsing, the Wayback Machine's archive, and optional search-engine dorking (Google/Serper/Brave/DDGS)
- **Multi-target scanning** — dozens of domains, one merged report
- **Passive subdomain enumeration** via crt.sh, no API key needed
- **Metadata leaks**: usernames, emails, software/OS versions, internal file paths, server/printer names, and **GPS coordinates** (with a "View on map" link)
- **Opt-in content scan** (`--scan-content`, heuristic): national ID numbers, emails/phones, IBANs/card numbers, address/DOB hints, signature hints, **leaked credentials** (AWS/GitHub/Slack/Stripe keys, private keys, DB connection strings, JWTs), and **leaked infrastructure info** (cloud storage links, internal hostnames/private IPs) — with an **OCR fallback** for scanned/image-only PDF pages
- **Critical/sensitive-file discovery** (`--critical-files`): a second discovery pass for plaintext/config-style files that leak by simply existing and being indexed — an exposed `.env`, a debug `.log`, a forgotten `.sql`/`.bak` dump
- **Scan history + diff**: the web UI keeps every past run and can compare any two of them (`metascout diff` from the CLI too) to see what changed since the last scan
- **EXPERIMENTAL visual (wet) signature detection** — looks for handwritten-signature-shaped ink in page images
- Detailed **HTML report** (English or Turkish) plus a **JSON report** for automation
- No exotic dependencies — the only native component is `exiftool`, available on every platform

## Getting started

```bash
# macOS
brew install exiftool
pip install metascout   # or: pipx install metascout

# first scan
metascout scan example.com
```

See the README's **[Installation](https://github.com/gorkemguler/MetaScout#installation)** section for Linux/Windows steps, and **[Quick start](https://github.com/gorkemguler/MetaScout#quick-start)** for what happens next. Full option reference: **[Full CLI reference](https://github.com/gorkemguler/MetaScout#full-cli-reference)**.

## Responsible use

Only run MetaScout against targets you're authorized to test — it's a reconnaissance tool built for authorized security assessments and your own infrastructure, not for scanning sites you don't have permission for. See the README's **[Responsible use](https://github.com/gorkemguler/MetaScout#responsible-use)** section.

## Links

- [Source code](https://github.com/gorkemguler/MetaScout)
- [Releases](https://github.com/gorkemguler/MetaScout/releases)
- [Issues](https://github.com/gorkemguler/MetaScout/issues)
- License: [MIT](https://github.com/gorkemguler/MetaScout/blob/main/LICENSE)
