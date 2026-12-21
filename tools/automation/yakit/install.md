---
tool: "yakit"
build-system: "electron"
upstream: "https://github.com/yaklang/yakit"
recipe: "upstream"
version: "v1.4.9-1219 (pre-release)"
license: "AGPL-3.0"
---

# Installing yakit

> All-in-one interactive security testing platform built on the Yaklang security DSL.

Source: kitploit directory; upstream [`yaklang/yakit`](https://github.com/yaklang/yakit).

## Prebuilt / releases

Download the desktop installer for your platform from [upstream releases](https://github.com/yaklang/yakit/releases). The latest stable release is v1.4.9-1212; v1.4.9-1219 is a pre-release.

## Build from source

```bash
git clone https://github.com/yaklang/yakit.git
cd yakit
yarn cli install
yarn cli start -v yakit
yarn cli electron
```

Requires Node.js 22.x and Yarn 1.x.

## Not yet packaged

No distro packages this tool yet (checked 2026-12-21).

Backlinks: [[automation]] · [[yakit]]
