---
name: "ghostlock-app"
categories:
  - mobile
version: "git (2026-12-21)"
homepage: "https://github.com/yukonga/ghostlock-app"
origin: "kitploit"
recipe: "upstream"
packaged-by: []
build-system: gradle
meta-checked: "2026-12-21"
github-repo: "yukonga/ghostlock-app"
github-stars: 3624
github-pushed: "2026-12-21"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 633
gh-activity-checked: "2026-12-21"
worth: 6.1
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: GPL-3.0
github-issues: 277
---

# ghostlock-app

> Modular Android kernel privilege-escalation app that gains temporary root via CVE-2026-43499 and can bootstrap root managers like KernelSU or APatch.

## What it's for

Ghostlock-app (upstream name: LSPrivilege) is an on-device Android application that exploits kernel-level vulnerabilities to achieve temporary root on supported devices. Its primary backend targets CVE-2026-43499 using exact `uname -r` offset profiles and PI-futex race conditions; a secondary experimental backend targets CVE-2026-145930 (DirtyWrap) via kTLS on aarch64 kernels matching by KMI and SUBLEVEL ranges. After escalation the app can load a root manager (KernelSU, APatch, or compatible forks) so the device stays rooted across sessions. It requires an exact kernel release match — kernels that have patched the vulnerability are out of scope. This tool is intended for use on your own device or in a consented engagement; unauthorized use against devices you do not own is illegal.

## Typical use cases

### Root a supported device with one tap

Install a root manager APK (KernelSU, SukiSU Ultra, or APatch), install the LSPrivilege APK, verify the backend requirements match your kernel, and tap Run.

Outcome: The app escalates privileges via CVE-2026-43499, loads the root manager's daemon (`ksud` or `apd`), and the device gains persistent root.

### Generate a kernel offset profile from a boot image

Use the app's built-in profile generator: supply an OTA URL or a local `boot.img` (with optional `xbl_config.img`) and the app extracts kernel offsets.

Outcome: A candidate offset profile is created for the device's exact kernel release. The profile is unverified until a successful escalation confirms it.

### Run the exploit from ADB for testing

```
adb push lsprivilege /data/local/tmp/
adb push offsets.conf /data/local/tmp/
adb shell chmod +x /data/local/tmp/lsprivilege
adb shell /data/local/tmp/lsprivilege --load-prebuilt-profile
```

Outcome: The native binary runs the escalation from an ADB shell. The app's seccomp bypass stage is skipped when launched this way; root is gained if the offset profile matches the running kernel.

*No corpus evidence — upstream-only. Admitted from the KitPloit feed triage 2026-12-21; rewritten from the feed entry and verified against upstream yukonga/ghostlock-app.*
