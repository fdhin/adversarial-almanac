---
tool: "osinthunter"
build-system: "python"
upstream: "https://github.com/letox4/osinthunter"
recipe: "upstream"
version: "git (2026-12-08)"
license: "MIT"
---

# Installing osinthunter

> Local-first OSINT desktop workbench with 62+ modules and 3,000+ username sites.

Source: kitploit directory; upstream [`letox4/osinthunter`](https://github.com/letox4/osinthunter).

## Prebuilt / releases

Windows: download `OsintHunter.exe` from [upstream releases](https://github.com/letox4/osinthunter/releases). SmartScreen may warn because the binary is unsigned.

## Any other Linux distro

```bash
git clone https://github.com/letox4/osinthunter.git
cd osinthunter
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m app
```

Requires Python 3.11+. Optional local-AI and browser support:

```bash
pip install -r requirements-local-ai.txt
python -m playwright install chromium
```

## Not yet packaged

No distro packages this tool yet (checked 2026-12-21).

Backlinks: [[social]] · [[osinthunter]]
