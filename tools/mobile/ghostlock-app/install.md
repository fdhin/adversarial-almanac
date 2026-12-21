---
tool: "ghostlock-app"
build-system: "gradle"
upstream: "https://github.com/yukonga/ghostlock-app"
recipe: "upstream"
version: "git (2026-12-21)"
license: "GPL-3.0"
---

# Installing ghostlock-app

> Modular Android kernel privilege-escalation app (LSPrivilege).

Source: kitploit directory; upstream [`yukonga/ghostlock-app`](https://github.com/yukonga/ghostlock-app).

## Prebuilt / releases

Download the APK from [upstream releases](https://github.com/yukonga/ghostlock-app/releases) and sideload it onto the target device.

## Build from source

```bash
git clone https://github.com/yukonga/ghostlock-app.git
cd ghostlock-app
./gradlew assembleRelease
```

Requires Android SDK and Gradle. The native exploit binaries may require Docker and the Android DDK for cross-compilation.

## Not yet packaged

No distro packages this tool yet (checked 2026-12-21).

Backlinks: [[mobile]] · [[ghostlock-app]]
