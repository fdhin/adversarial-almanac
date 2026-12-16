---
tool: "artex"
build-system: "go"
upstream: "https://github.com/BaaRai/ARTEX"
recipe: "upstream"
version: "v0.7.2"
license: "AGPL-3.0"
---

# Installing artex

> Self-hosted multi-agent autonomous penetration testing platform (planner/worker LLM agents, evidence-bound findings).

Source: kitploit feed; upstream [`BaaRai/ARTEX`](https://github.com/BaaRai/ARTEX). Requires PostgreSQL and an LLM API key (Anthropic or OpenAI, also configurable in the UI) for exploration.

## Prebuilt / releases

Multi-arch release images (`linux/amd64`, `linux/arm64`) on GHCR — `0.7.1` and later pull anonymously:

```sh
docker pull ghcr.io/baarai/artex
```

Prebuilt single binaries and cross-platform release archives also ship in [upstream releases](https://github.com/BaaRai/ARTEX/releases) (current line v0.7.x).

## One-click install script

```sh
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
./install.sh
```

The script detects or installs Docker, then offers all-Docker (writes `.env`, builds panel/runner/sandbox images, starts the stack) or local build-and-run (generates `config.json`, builds the embedded binary, starts it). Open `http://localhost:8787`; `/setup` asks for the one-time token printed at startup.

## Build the single binary from source

Requires Node.js >= 20.9 (22 LTS recommended; Next.js 16 frontend) and Go:

```sh
cd web && npm ci && npm run build:static && cd ..
cp -r web/out server/webui/dist
CGO_ENABLED=0 go build -tags embedui -o artex ./cmd/artex
./start.sh
```

Only `-tags embedui` embeds the frontend into the binary.

## Not yet packaged

No distro packages this tool yet (checked 2026-12-16).
