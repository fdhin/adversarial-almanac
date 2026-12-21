---
tool: "jsluice"
build-system: "go"
upstream: "https://github.com/BishopFox/jsluice"
recipe: "upstream"
version: "git (no releases)"
license: "MIT"
---

# Installing jsluice

> Extract URLs, paths, and secrets from JavaScript using tree-sitter AST analysis.

Source: upstream [`BishopFox/jsluice`](https://github.com/BishopFox/jsluice).

## Go install

```bash
go install github.com/BishopFox/jsluice/cmd/jsluice@latest
```

## Go library

```bash
go get github.com/BishopFox/jsluice
```

## Build from source

```bash
git clone https://github.com/BishopFox/jsluice.git
cd jsluice
go build -o jsluice ./cmd/jsluice
```

## Not yet packaged

No distro packages this tool yet (checked 2026-12-21).

Backlinks: [[recon]] · [[jsluice]]
