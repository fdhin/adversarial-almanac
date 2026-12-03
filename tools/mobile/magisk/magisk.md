---
name: "magisk"
categories:
  - mobile
homepage: "https://github.com/topjohnwu/Magisk"
origin: "hacktricks"
recipe: "upstream"
packaged-by: []
build-system: cpp
meta-checked: "2026-11-13"
github-repo: "topjohnwu/Magisk"
github-stars: 63984
github-pushed: "2026-11-10"
github-archived: false
github-match: "exact"
gh-checked: "2026-11-13"
github-commits-year: 437
gh-activity-checked: "2026-11-13"
worth: 8.9
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-13"
license: "GPL3"
last-refresh: "2026-12-03"
---

# magisk

> Android rooting suite whose bundled binaries — `magiskpolicy`, `magiskboot`, `su`, `resetprop` — form a systemless-root toolkit: SELinux policy patching, boot-image unpack/repack, and root-shell access.

## What it's for

Magisk modifies the Android operating system systemlessly — through a patched boot image rather than touched system partitions — providing root (`MagiskSU`), loadable modules, and `Zygisk` code injection into every app process. For offensive work the interesting parts are the four binaries it ships: `magiskpolicy` (patch SELinux policies at the binary or live-policy level, aliased `supolicy`), `magiskboot` (unpack/repack Android boot images, edit ramdisk CPIO and DTB, hexpatch kernels), plus the `su` and `resetprop` applets and a denylist CLI for hiding root from specific apps. It is the standard substrate on which Android instrumentation frameworks and Wi-Fi research patches (e.g. nexmon on Pixel devices) are installed. It does not itself exploit anything — the bootloader of the target device must already be unlockable/unlocked to flash a Magisk-patched boot image.

## Typical use cases

### Patch a live SELinux policy

```
magiskpolicy --live "permissive su"
```

Outcome: the `su` domain is immediately switched to permissive in the kernel's running policy (`/sys/fs/selinux/policy`), so SELinux denials no longer block root-shell actions — no reboot or policy recompile needed; verified in the next `dmesg` denial log (which now shows `permissive=1` entries).

### Patch a policy file on disk

```
magiskpolicy --load sepolicy --save sepolicy.patched "allow magisk * * *"
```

Outcome: reads the monolithic sepolicy blob from `sepolicy`, applies the allow rule (the same built-in rule set `--magisk` applies), and writes the modified binary policy to `sepolicy.patched` — suitable for baking into an image before first boot.

### Apply a whole ruleset from a file

```
magiskpolicy --apply rules.txt
```

Outcome: every line of `rules.txt` is parsed as a policy statement (allow/deny/auditallow/type/permissive/…, one statement per line) and applied to the currently loaded policy; multiple `--apply` files are allowed in one invocation.

### Dump and inspect current rules

```
magiskpolicy --print-rules
```

Outcome: prints every rule in the loaded sepolicy to stdout — the quick way to audit what a root environment or module has already allowed before adding more.

### Unpack and repack a boot image

```
magiskboot unpack -h boot.img
magiskboot repack boot.img new-boot.img
```

Outcome: `unpack` splits `boot.img` into kernel, ramdisk.cpio, dtb and header files in the current directory (`-h` also dumps header info for editing); after editing, `repack` rebuilds a flashable image reusing the original headers, compressing each component back to its detected format.

### Edit the ramdisk in place

```
magiskboot cpio ramdisk.cpio "mkdir 750 su.d" "add 750 su.d/stage.sh stage.sh"
magiskboot cpio ramdisk.cpio test
```

Outcome: creates `su.d` and inserts a script into the ramdisk CPIO without repacking anything else; `test` reports the ramdisk state (0 stock, 1 Magisk-patched). Use before `repack` to persist init-time changes.

### Hide root from a target app

```
magisk --denylist enable
magisk --denylist add com.example.target
```

Outcome: denylist enforcement is switched on and the package is registered, so Magisk's mounts are hidden from that app's processes — the counter-move when an app detects root and refuses to run on an instrumented device.

*No corpus evidence — derived from upstream documentation.*

## Bug bounty workflow with magisk

The single most important fact about Magisk in a bounty context: **it is an enabler, not a scanner.** Magisk finds nothing on its own. What it does is turn a stock, locked-down Android handset into a *testable* one — a device where you have root, where SELinux can be relaxed on demand, where boot images can be unpacked and re-signed, and where a target app's own root-detection can be hidden from. Every payout that touches Magisk is really a mobile-app finding (cert-pinning bypass, insecure IPC, hard-coded secret, broken auth, exported-component abuse) that Magisk made reachable. That shapes the whole workflow — and it carries a non-negotiable constraint the web tools never had:

1. **Rooting is destructive and device-bound.** Unlocking the bootloader to flash a Magisk-patched boot image **wipes the device** and permanently trips Android Verified Boot state. Do this only on a dedicated test handset you own, never a personal daily-driver and never hardware you do not own. Many managed/corporate programs forbid rooted-device testing outright — read the program's device policy first.
2. **Root changes the app's trust environment.** The moment you root, apps that gate on integrity (SafetyNet/Play Integrity, home-grown root detection) may behave differently or refuse to run. That is exactly the surface Magisk's DenyList addresses, but it means your test device is no longer a "normal" user device — findings must be framed as reproducible on a representative configuration, not as artifacts of the root itself.
3. **Magisk generates no network traffic against the program.** Unpacking a boot image, patching SELinux, toggling DenyList — all local to your handset. Scope and rate discipline apply to what you do *after* root: the instrumented traffic (Frida hooks, intercepted API calls, exported-component probes) that hits the program's backend.

### Phase 0 — Scope and device prep before you flash

Confirm the program permits rooted/instrumented mobile testing and that the device is yours. Then obtain the stock boot (or `init_boot` on modern devices) image for the exact build, and either patch it in the Magisk app or at the CLI. Verify what you are about to flash is actually signed/stock before and patched after:

```
magiskboot verify boot.img
magiskboot sha1 boot.img
```

Outcome: `verify` reports whether the image carries an AVB 1.0 signature; `sha1` gives a checksum you record so you can prove which build you tested and detect a corrupted download before flashing a brick.

### Phase 1 — Unpack, inspect and patch the boot image

Pull the image apart to see the ramdisk/DTB and confirm its patch state, so you know whether you are starting from stock:

```
magiskboot unpack -h boot.img
magiskboot cpio ramdisk.cpio test        # 0:stock 1:Magisk 2:unsupported
```

Outcome: `unpack -h` writes `kernel`, `ramdisk.cpio`, `dtb`, etc. plus a `header` file to the current directory (`-n` skips decompression if you want raw components). The `cpio … test` return value tells you if this image is already patched. On devices that boot from `init_boot`, extract it from an OTA payload first:

```
magiskboot extract payload.bin init_boot init_boot.img
```

For most work you let the Magisk app patch the image; the CLI path matters when you are scripting a lab, baking in an `su.d` script, or integrating a research patch (e.g. a nexmon Wi-Fi payload) into the ramdisk before `repack`.

### Phase 2 — Establish root and relax SELinux for instrumentation

After flashing the patched image and booting, you have `MagiskSU`. Instrumentation frameworks (Frida gadget/server, objection helpers) frequently hit SELinux denials on stock enforcing policy. Relax *only the domains you need*, live, so no reboot or recompile is required:

```
magiskpolicy --live "permissive su"
```

Outcome: the `su` domain goes permissive in the running kernel policy immediately; re-check `dmesg` for `avc: denied` lines turning into `permissive=1`. Keep the blast radius minimal — prefer a targeted `allow`/`permissive` on the specific domain over flipping the whole system permissive, which changes the device's behaviour far more than the app under test would ever see in the wild. For a reproducible lab, apply a vetted ruleset from a file rather than ad-hoc live edits:

```
magiskpolicy --apply frida.rules
```

### Phase 3 — Hide root from the target app (DenyList / Zygisk)

Apps that detect root will refuse to run or hide the very functionality you want to test. Enable Zygisk in the Magisk app, then register the target so Magisk's mounts are stripped from its process tree:

```
magisk --denylist enable
magisk --denylist add com.example.target
magisk --denylist ls
```

Outcome: enforcement switches on, the package is enrolled, and `ls` confirms the current list. DenyList handles the mount-visibility layer; stronger integrity checks (Play Integrity, native detectors) usually need a dedicated hiding module on top — DenyList is the baseline, not a complete bypass. Document that you tested with root hidden, because the app's real-world population includes rooted users and "refuses to run when root is detected" is itself rarely a valid finding.

### Phase 4 — Instrument and test (where traffic begins)

With root established, SELinux relaxed for the instrumentation domain, and the app no longer seeing root, you now run the actual tests — this is the first phase that touches the program's backend, so rate/scope discipline starts here. Typical moves: a Frida/objection session to defeat TLS pinning and read the app's API traffic through a proxy; dumping app-private storage and `shared_prefs` for secrets; probing exported activities/services/providers; and reading what the app wrote. A handy cross-check for property-based device checks the app may read:

```
resetprop ro.debuggable
resetprop -n ro.debuggable 1
```

Outcome: the first prints the current value; the second sets it **bypassing `property_service`** (`-n`) — the mode the Magisk guides require inside `post-fs-data`, because a plain `setprop` there deadlocks boot. Use `-p` to persist, `-d`/`--delete` to remove a property. Only spoof properties when a specific detector reads them; gratuitous property edits change device behaviour unpredictably.

### Phase 5 — Snapshot and diff the boot image you tested

Because you can decompose a boot image deterministically, keep auditable snapshots. Record the SHA1 of stock vs patched so a triager (or future-you) can prove exactly what was on the device, and diff ramdisks between builds to spot init-time changes a vendor shipped:

```
magiskboot sha1 boot-stock.img
magiskboot sha1 boot-patched.img
magiskboot unpack boot-stock.img   # then diff ramdisk.cpio / dtb against a second unpack dir
```

Outcome: two checksums you attach to the report, and a before/after of the ramdisk/DTB. This is the Magisk equivalent of a passive-recon snapshot diff: the artifact is the firmware state, not an HTTP response, and it is what lets you distinguish an app/OS behaviour from a side-effect of your own patch.

## Where the money is with magisk

Magisk is pure substrate; the payouts come from the mobile-app testing it unlocks. Priorities, with the Magisk capability that reaches each class and the realistic dupe risk:

| Priority | Finding class | Magisk capability that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | TLS/cert-pinning bypass → intercepted API → broken auth / IDOR / mass-assignment on the backend | root + SELinux relax → Frida/objection | High–Critical | Medium — the backend bug is the prize, not the bypass |
| 2 | Hard-coded secrets / API keys in app-private storage, `shared_prefs`, SQLite | root read of `/data/data/<pkg>` | High–Critical | Medium |
| 3 | Insecure IPC — exported activities/services/providers reachable without permission | root + instrumentation to drive components | Medium–High | Medium |
| 4 | Weak local crypto / key material recoverable at runtime | Frida hooks under root | Medium–High | Low–Medium |
| 5 | Business logic reachable only after defeating root/integrity detection | DenyList + Zygisk hiding | Varies | Low — many hunters stop at the detection wall |
| 6 | Firmware/boot-chain observations (verity/avb handling, ramdisk init scripts) | `magiskboot unpack`/`dtb`/`cpio` | Low–Medium | Low |

The best risk/reward is rows #1 and #5. Row #1 because the pinning bypass is just the key — the valid, well-paid finding is whatever the now-visible API does wrong, and that lives on the backend where it is often not yet a dupe. Row #5 because defeating root/integrity detection is where most hunters give up, so the functionality behind that wall is under-tested. Reporting "the app does not detect root" by itself is **not** a finding and will be closed — Magisk's hiding is a means to reach the real bug, never the bug.

## Command recipes

Each block pairs a command with what you should see. Flags are verified against the upstream `docs/tools.md` usage text.

```
# Boot image: unpack with header dump, check patch state
magiskboot unpack -h boot.img
magiskboot cpio ramdisk.cpio test
#   -> components + 'header' written to CWD; `test` returns 0:stock 1:Magisk 2:unsupported.
#      Add -n to unpack to keep components in their original compressed format.
```

```
# Boot image: pull a partition out of an OTA payload (modern init_boot devices)
magiskboot extract payload.bin init_boot init_boot.img
#   -> extracts named partition; omit the partition name to auto-pick init_boot or boot.
#      payload.bin may be '-' to stream from STDIN.
```

```
# Boot image: repack after editing, then checksum both for the report
magiskboot repack boot.img new-boot.img
magiskboot sha1 new-boot.img
#   -> rebuilds using files in CWD, recompressing each component to its detected format
#      (output defaults to new-boot.img). Record the SHA1 of what you flash.
```

```
# Boot image: audit the ramdisk and fstab for verity/avb handling (read-only first)
magiskboot cpio ramdisk.cpio "ls -r"
magiskboot dtb dtb print -f
#   -> recursive ramdisk listing; `dtb print -f` prints only fstab nodes. Inspect before
#      you patch — `cpio ... patch` and `dtb ... patch` modify in place.
```

```
# SELinux: relax a single domain live, then audit what is already allowed
magiskpolicy --live "permissive su"
magiskpolicy --print-rules | grep -i su
#   -> `--live` loads into the running kernel with no reboot; `--print-rules` dumps the
#      full loaded policy. Prefer a narrow `allow`/`permissive` over system-wide permissive.
```

```
# SELinux: patch a policy file on disk for baking into an image
magiskpolicy --load sepolicy --save sepolicy.patched --magisk "allow su * * *"
#   -> loads monolithic sepolicy, applies the built-in Magisk rules (--magisk) plus your
#      statement, writes the result. Use --load-split / --compile-split for split CIL policy.
```

```
# SELinux: apply a reviewed ruleset from a file (reproducible lab)
magiskpolicy --live --apply frida.rules
#   -> each line of frida.rules parsed as a policy statement; multiple --apply allowed.
#      Keep the ruleset in version control so your test environment is auditable.
```

```
# DenyList: hide Magisk mounts from the target app
magisk --denylist enable
magisk --denylist add com.example.target
magisk --denylist status
#   -> actions: status | enable | disable | add PKG [PROC] | rm PKG [PROC] | ls | exec.
#      Per-process targeting: `add com.example.target com.example.target:remote`.
```

```
# Properties: read then spoof a device-check property (boot-safe mode)
resetprop ro.debuggable
resetprop -n ro.debuggable 0
#   -> -n sets bypassing property_service (required inside post-fs-data; a plain setprop
#      there deadlocks boot). -p persists to storage, -d/--delete removes, -w waits.
```

## Pitfalls, noise and scope discipline

- **Testing on a device you do not own, or one the program forbids.** Bootloader unlock wipes the device and trips Verified Boot permanently; doing it to non-personal or program-prohibited hardware is out of bounds before any app is even touched. Use a dedicated handset you own and confirm the program allows rooted testing.
- **Reporting "no root detection" as a finding.** Hiding root with DenyList/Zygisk is a means to reach the real bug, not a vulnerability itself — triagers close "the app runs on a rooted device" as informational. Chase what the unlocked app *does wrong*.
- **Flipping the whole system permissive.** `magiskpolicy --live "permissive *"`-style blanket relaxation changes device behaviour far beyond the app under test and can mask or manufacture behaviour, muddying your finding. Relax only the specific domain your instrumentation needs, and record exactly which rules you added.
- **`setprop` inside boot scripts.** In `post-fs-data`/`service` scripts a plain `setprop` deadlocks boot — the upstream guide is explicit that you must use `resetprop -n`. Gratuitous property spoofing elsewhere changes device state unpredictably; only spoof what a specific detector reads.
- **Confusing archived/patched state with stock behaviour.** A bug you only reproduce because of your own ramdisk patch, permissive SELinux, or spoofed property is a lab artifact, not a program finding. Snapshot stock vs patched (`magiskboot sha1`, dual `unpack`) so you can tell them apart and prove the finding holds on a representative config.
- **Wrong partition on modern devices.** Newer devices patch `init_boot`, not `boot`; flashing a patched `boot.img` where `init_boot` is expected (or vice-versa) bricks the boot or does nothing. Use `magiskboot extract` without a partition name to let it auto-pick, and confirm against the device's GKI layout.
- **Applet name collisions.** `resetprop` and `su` are Magisk applets dispatched through the `magisk` binary; on a device with another `su` provider or a stock `resetprop`, confirm you are invoking Magisk's (`magisk resetprop …`) so your flags behave as documented here.

## Reporting evidence

Magisk is an enabler, so the report is the downstream mobile-app finding plus a clean trail showing the device state you tested on:

- **Device and build identity:** model, exact build/fingerprint, and the `magiskboot sha1` of both the stock and the patched boot/`init_boot` image, so a triager knows precisely what was flashed.
- **The enabling configuration, stated plainly:** which SELinux domains you relaxed (the exact `magiskpolicy` statements or the `--apply` ruleset), that root was hidden from the target via DenyList, and which Magisk/Zygisk modules were loaded. This pre-empts "is this just an artifact of your root?".
- **The actual finding's PoC** from the downstream tool — the Frida script and intercepted request/response for a pinning-bypass → backend bug, the file path and redacted contents for a storage-secret finding, the `am`/intent invocation for an exported-component issue — with secrets redacted in the report body.
- **Reproducibility framing:** note that the finding reproduces on a representative device configuration and does not depend on the device being rooted (unless the vulnerability genuinely is a root-specific one), and that the backend testing stayed within the program's scope and rate.
- **No-traffic statement for the Magisk steps:** boot-image patching, SELinux edits and DenyList changes are local to your handset and generated no traffic against the program — only the instrumented app testing did.

## References

- Magisk — official repository — https://github.com/topjohnwu/Magisk
- Magisk tools reference (`magiskboot`, `magiskpolicy`, `magisk`, `su`, `resetprop` usage) — https://github.com/topjohnwu/Magisk/blob/master/docs/tools.md
- Magisk developer guides (modules, `sepolicy.rule`, `resetprop -n` in boot scripts, BusyBox) — https://github.com/topjohnwu/Magisk/blob/master/docs/guides.md

*Research supplement added 2026-12-03, grounded in the topjohnwu/Magisk repository docs (`docs/tools.md`, `docs/guides.md`) at https://github.com/topjohnwu/Magisk (model: claude-opus-4-8).*
