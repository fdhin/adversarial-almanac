---
tool: "open-suite"
build-system: "java"
upstream: "https://github.com/open-web-security/open-suite"
recipe: "upstream"
version: "20261216-043017"
license: "AGPL-3.0"
---

# Installing open-suite

> Open-source web security testing suite: intercepting proxy, Repeater, Intruder, Collaborator, ZAP-engine scanning.

Source: kitploit feed; upstream [`open-web-security/open-suite`](https://github.com/open-web-security/open-suite).

## Prebuilt / releases

Each download is one file bundling the Java runtime, the scan engine and a testing browser — nothing to install:

```sh
f=opensuite-linux-x64.appimage \
  && wget https://github.com/open-web-security/open-suite/releases/latest/download/$f \
  && chmod +x $f \
  && ./$f
```

Other builds: `opensuite-linux-arm64.appimage`, `opensuite-macos-arm64.dmg`, `opensuite-macos-x64.dmg` (macOS 12+, not notarised — allow once in Privacy & Security), `opensuite-windows-x64.zip` (Windows 10/11 64-bit, unsigned — "More info → Run anyway"). The ARM64 AppImage uses the distribution's Chromium and chromedriver, which must be the same version — install those first; on sandbox-restricting systems tick Settings → Tools → Browser → "Allow Open Suite's browser to run without a sandbox".

## Not yet packaged

No distro packages this tool yet (checked 2026-12-16).

## Build from source

Requires Java 25+; `./fetch-jdk.sh` drops a portable JDK in `jdk/` that the scripts use:

```sh
./build.sh      # compile
./test.sh       # run the tests
./run.sh        # start the development build
```

`./fetch-zap.sh` and `./fetch-browser.sh` fetch the scan engine and testing browser (pinned versions and checksums in `tools/versions`).
