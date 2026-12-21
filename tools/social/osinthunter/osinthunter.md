---
name: "osinthunter"
categories:
  - social
version: "git (2026-12-08)"
homepage: "https://github.com/letox4/osinthunter"
origin: "kitploit"
recipe: "upstream"
packaged-by: []
build-system: python
meta-checked: "2026-12-21"
github-repo: "letox4/osinthunter"
github-stars: 492
github-pushed: "2026-12-08"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 15
gh-activity-checked: "2026-12-21"
worth: 5.6
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: MIT
github-issues: 3
---

# osinthunter

> Local-first OSINT desktop workbench with 62+ modules, 3,000+ username sites, investigation graph, timeline, map, and multi-format reporting — no API keys required.

## What it's for

OsintHunter 2.0 (by letox4) is a Python desktop application that consolidates username, email, domain, infrastructure, people, crypto, and forensic OSINT modules behind a single GUI and CLI. Username sweeps cover 3,000+ sites by combining the Sherlock, WhatsMyName, and Maigret datasets with a curl_cffi Chrome-TLS fallback. All core functionality works without API keys; thirteen optional integrations (Shodan, VirusTotal, Hunter.io, Have I Been Pwned, and others) unlock additional sources when keys are provided. It is not a scanner or exploitation tool — it queries public sources and analyzes user-supplied files. The README limits intended use to defensive, fraud-prevention, journalism, forensics, missing-person, and self-audit purposes.

## Typical use cases

### Hunt a username across 3,000+ sites

```
python -m app.cli search "targetuser"
```

Outcome: OsintHunter probes username existence across its deduplicated site list and returns confirmed accounts with URLs, organized by platform category.

### Run an infrastructure scan on a domain

```
python -m app.cli scan example.com --preset infra --export stix --out report.json
```

Outcome: The infra preset runs DNS, subdomain, certificate-transparency, WHOIS, and related modules against the domain, then exports findings as a STIX 2.1 JSON bundle.

### Launch the GUI for interactive investigation

```
python -m app
```

Outcome: A local web UI starts on `http://127.0.0.1:8787` with the investigation graph, timeline heatmap, GEOINT map, and all 62+ modules accessible from the sidebar.

### Export an investigation as an encrypted case vault

After completing an investigation in the GUI, use the export menu to save an AES-256-GCM encrypted case vault (`.osintenc`). Available export formats include HTML, PDF, PNG, JSON, CSV, Gephi GEXF, KML, GeoJSON, STIX 2.1, and Obsidian Vault.

Outcome: A portable, encrypted archive of the investigation with an OpenTimestamps SHA-256 evidence chain, suitable for handoff or long-term storage.

### Start the MCP server for tool integration

```
python -m app.mcp_server
```

Outcome: A stdio JSON-RPC 2.0 MCP server starts, exposing OsintHunter's modules to compatible AI agent frameworks.

*No corpus evidence — upstream-only. Admitted from the KitPloit feed triage 2026-12-21; rewritten from the feed entry and verified against upstream letox4/osinthunter.*
