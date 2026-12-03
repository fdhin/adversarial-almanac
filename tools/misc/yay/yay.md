---
name: "yay"
categories:
  - blackarch-misc
version: "13.0.1"
homepage: "https://github.com/Jguer/yay"
packaged-by: [blackarch, aur, nixpkgs]
blackarch-builddate: "2026-11-01"
build-system: go
license: GPL-3.0-or-later
meta-checked: "2026-11-09"
github-repo: "Jguer/yay"
github-stars: 13823
github-pushed: "2026-11-02"
github-archived: false
github-issues: 226
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.9
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 152
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# yay

> Yet Another Yogurt — a pacman wrapper and AUR helper written in Go: install, build and upgrade Arch-family packages (including the Arch User Repository) with dependency solving and interactive search menus.

*No corpus evidence — derived from upstream documentation.*

## What it's for

Package management, not offense: yay wraps pacman and adds everything the Arch User Repository needs — interactive search menus, PKGBUILD download and review before build, dependency solving across repo and AUR packages, and full-system upgrades that include AUR packages. It earns its place in a pentest toolbox as the standard way to keep bleeding-edge tooling installed and current on Arch/BlackArch workstations (it is packaged by the BlackArch repo itself). It does nothing beyond Arch-family package management — no other distribution's package format, and it is not a hardening or auditing tool.

## Typical use cases

### Search and install interactively

```
yay smbmap
```

Outcome: presents a numbered package-installation selection menu spanning the official repos and the AUR; choosing an entry downloads the PKGBUILD, shows its diff for review, resolves dependencies, builds and installs it. Extra words narrow the search: `yay linux header` first searches `linux`, then narrows on `header`.

### Upgrade the whole system, AUR included

```
yay -Syu --devel
```

Outcome: syncs repos and AUR, then upgrades every package; `--devel` additionally rebuilds VCS/`-git` packages whose upstream has new commits (after a one-time `yay -Y --gendb`). Bare `yay` is an alias for `yay -Syu`.

### Build and install a local PKGBUILD

```
yay -Bi .
```

Outcome: resolves and installs the dependencies of the PKGBUILD in the current directory, builds it and installs the result — the shortcut for installing a tool from a hand-written or unreleased PKGBUILD.

### Pull a PKGBUILD for inspection

```
yay -G fireprox
```

Outcome: downloads the PKGBUILD from ABS or AUR into a local directory, letting you review exactly what a package builds and runs before installing it.

## Bug bounty workflow with yay

Be clear about what yay is in an engagement: **it never touches the target.** yay is a workstation tool. It provisions and maintains the offensive toolchain on an Arch/BlackArch operator box and it is also, unavoidably, a **supply-chain attack surface pointed at your own machine.** Every AUR package is a user-submitted `PKGBUILD` — an arbitrary shell script that runs as your user during `build()`/`package()`, with `.install` hooks that run as **root** on install. There is no review gate on the AUR itself. So the "workflow" with yay is not about finding bugs in a program's scope; it is about (a) keeping the tools you *do* hunt with current, and (b) never letting a malicious PKGBUILD compromise the box that holds your session cookies, API keys, loot and client data.

The two risks are asymmetric. yay generates zero target traffic, so it cannot violate a program's scope or rate limit. The entire risk budget lives on the *build* side: a backdoored AUR package owns the operator, not the target.

### Phase 0 — Decide your trust posture before installing anything

Set yay's review menus to *on* and save them as defaults, so you can never absent-mindedly build an unreviewed PKGBUILD. The diff/edit/clean menus are yay's only built-in defence against a hostile package:

```bash
# Turn on review menus and persist them to config.json via --save
yay -Y --diffmenu --editmenu --cleanmenu --save
#   -> writes these to $XDG_CONFIG_HOME/yay/config.json (falls back to
#      ~/.config/yay). From now every build shows a diff and an edit prompt.
```

The anti-pattern — common in dotfiles people copy off forums — is the opposite: `--answerdiff None --answeredit None --answerclean None`, which auto-answers every safety prompt and builds whatever the AUR served, unseen. On an operator box that holds credentials, that is the setting that gets you owned. Keep the menus interactive, or set deliberate per-run answers you understand.

### Phase 1 — Review the PKGBUILD before the first build

For anything you have not installed before — especially low-popularity, recently-updated, or single-maintainer AUR packages — read the build script *before* yay runs it. Pull it without building:

```bash
yay -Gp some-recon-tool          # print the PKGBUILD (and .install) to stdout
yay -G  some-recon-tool          # or clone it into ./some-recon-tool for a full read
```

What to look for in `-Gp` output: `source=()` URLs that point at a personal host or a URL-shortener instead of the upstream project; `sha256sums=('SKIP')` on a non-VCS source (defeats integrity checking); `curl … | bash`, `base64 -d`, or obfuscated blobs inside `prepare()`/`build()`; an `.install` file with a `post_install()` that touches `~/.ssh`, cron, systemd units, or network. Only after it reads clean do you install — and the interactive `--diffmenu` will show you *subsequent* changes on every future upgrade, which is where a long-trusted package turns malicious.

### Phase 2 — Install with the menus live

```bash
yay -S some-recon-tool
#   -> diff menu, then edit menu, then build. Read the diff; it is the cheap
#      moment to catch a maintainer change you did not expect.
```

Prefer repo/BlackArch packages over AUR when both exist — they are built and signed by the distro, not arbitrary user scripts. Constrain the source explicitly when you mean to:

```bash
yay -S nmap --repo      # (-N) only consider official/BlackArch repos, never AUR
yay -S some-tool --aur  # (-a) force AUR, e.g. for a tool not yet in the repos
```

### Phase 3 — Keep the toolchain current (this is the real hunting edge)

Stale tools are missed findings: an old nuclei, an old subdomain wordlist generator, an out-of-date recon binary silently skips checks the current version ships. Upgrade the whole system, AUR and VCS `-git` tools included:

```bash
yay -Syu --devel        # repo + AUR + rebuild -git packages with new upstream commits
```

`--devel` requires a one-time `yay -Y --gendb` to seed the development-package database. Make devel-checking permanent so your `*-git` offensive tools (which upstream fast) never silently lag:

```bash
yay -Y --gendb                     # once, to register already-installed -git packages
yay -Y --devel --save              # persist: every upgrade now checks devel packages
```

### Phase 4 — Audit what is installed and rotting

yay's stats operation doubles as a hygiene audit — orphaned packages, out-of-date AUR packages (a stale, possibly-vulnerable tool), and packages dropped from the AUR (maintainer gone — no more security fixes):

```bash
yay -Ps          # or: yay -P --stats
#   -> system health: orphans, out-of-date foreign packages, packages no longer
#      present in the AUR. The out-of-date and dropped rows are your "patch or
#      replace this tool" list.
yay -Yc          # clean unneeded dependencies after you prune tools
```

### Phase 5 — Read the news before you upgrade a working rig

Arch ships breaking changes that can brick a mid-engagement toolbox (a libc bump, a manual-intervention notice). Check before pulling:

```bash
yay -P --news    # (-Pw) print recent Arch news; pass -ww for the full feed
```

There is no "snapshot diffing against a target" phase for yay — it has no target. The closest analogue is the `--diffmenu` on every upgrade, which diffs each PKGBUILD against the version you last reviewed: that *is* your change-detection surface, and it protects the operator box rather than finding a bug in scope.

## Where the money is with yay

yay yields no bounty findings on its own — it is a package manager, not a scanner. Its payoff to a hunter is indirect and entirely operational, so the honest "value" table is about enabling hunting and avoiding self-compromise, not about severities:

| Priority | What yay actually buys you | yay feature | Why it matters to the bounty |
|---|---|---|---|
| 1 | A toolchain on the current version, so you run the checks stale tools skip | `yay -Syu --devel`, `-Y --devel --save` | Fresh nuclei/recon binaries = findings the `-git`-lagging crowd misses |
| 2 | Not getting owned by a malicious AUR PKGBUILD | `--diffmenu`/`--editmenu` on, `-Gp` review | A backdoored build script steals your cookies, keys and client loot |
| 3 | Fast provisioning of a one-off tool mid-engagement | `yay <term>`, `yay -S pkg --aur` | Install a niche tool in one command instead of hand-building |
| 4 | Installing/trialling an unreleased or hand-written PKGBUILD | `yay -Bi .` | Run a custom tool build with AUR dependency solving |
| 5 | Hygiene: spotting rotting/dropped tooling before it fails you | `yay -Ps`, `yay -Yc` | Out-of-date/removed-from-AUR rows flag tools to patch or replace |

The only row with genuine security *stakes* is #2. Everything the hunting box is worth — credentials, session state, in-progress loot, client-confidential scope — sits one unreviewed `PKGBUILD` away from a user-level (and, via `.install`, root-level) compromise. Treat the AUR as hostile input and yay's review menus as the mitigating control; that is the discipline, not a payout.

## Command recipes

Flag spellings verified against the `yay.8` man page (next branch, "Yay v13.0+") and the upstream README. yay passes unrecognised operations straight through to pacman, so standard pacman flags (`-S`, `-R`, `-Q`, `-Syu`) work as usual.

```bash
# Persist the safety menus so no build is ever unreviewed
yay -Y --diffmenu --editmenu --cleanmenu --save
#   -> saved to $XDG_CONFIG_HOME/yay/config.json (or ~/.config/yay/config.json).
```

```bash
# Read a PKGBUILD before trusting it — the single most important habit
yay -Gp some-tool         # -G with -p/--print: PKGBUILD + .install to stdout
yay -G  some-tool         # clone into ./some-tool for a full, scrollable read
#   -> inspect source= URLs, sha256sums=('SKIP'), and any .install hooks.
```

```bash
# Interactive install with review menus live
yay -S some-tool
#   -> clean menu -> diff menu -> edit menu -> build. Read each diff.
```

```bash
# Constrain the source deliberately
yay -S nmap --repo        # -N: repos/BlackArch only, never AUR (signed builds)
yay -S some-tool --aur    # -a: force AUR for a tool not yet packaged in repos
```

```bash
# Full system upgrade including AUR and VCS tools
yay -Y --gendb            # once: seed the devel DB from installed -git packages
yay -Syu --devel          # repo + AUR + rebuild -git packages with new commits
yay -Y --devel --save     # make devel-checking the permanent default
```

```bash
# Build and install a local or hand-written PKGBUILD
yay -Bi .                 # -B (build) with -i (install): deps + build + install
#   -> resolves AUR deps for the PKGBUILD in the current directory.
```

```bash
# Health/hygiene audit of the toolbox
yay -Ps                   # -P --stats: orphans, out-of-date + AUR-dropped packages
yay -Yc                   # remove unneeded (orphaned) dependencies
```

```bash
# Read Arch news before upgrading a working rig
yay -P --news             # -Pw; pass the news flag twice (-Pww) for the full feed
```

```bash
# Rebuild/redownload when you suspect a cached build is stale or poisoned
yay -S some-tool --redownload --rebuild
#   -> --redownload re-fetches the PKGBUILD even if cached; --rebuild always
#      rebuilds even if a built package exists. --redownloadall/--rebuildall
#      apply the same to every AUR target.
```

```bash
# Long builds without repeated sudo prompts, cleaning build cruft after
yay -S big-tool --sudoloop --cleanafter
#   -> --sudoloop keeps sudo alive during a long build; --cleanafter removes
#      untracked build files afterward (VCS dirs are kept so -git can pull).
#      Pass extra makepkg args with --mflags, e.g. --mflags "--nocheck".
```

## Pitfalls, noise and scope discipline

yay cannot get you banned from a *program* — it never contacts the target — but it is the one tool in the kit that can compromise the operator. The failure modes are all local:

- **Auto-answering the safety menus.** `--answerdiff None --answeredit None --answerclean None` (or copying a dotfile that sets them) builds every AUR PKGBUILD unseen. On a box holding credentials and client loot, this is the setting that gets you owned. Keep `--diffmenu`/`--editmenu` interactive, or set answers you actually understand.
- **Trusting low-reputation AUR packages blindly.** The AUR has no review gate. A new, unpopular, or recently-transferred package can ship a `curl | bash` in `build()` or a root `.install` hook. Always `yay -Gp` and read it before the first build, and read the upgrade diff every time thereafter — a trusted package can turn malicious in an update.
- **`sha256sums=('SKIP')` on remote sources.** This disables integrity checking: the maintainer (or anyone who compromised the source host) can swap the tarball silently. Treat `SKIP` on a non-VCS `source=` as a red flag during review.
- **Running yay as root.** yay refuses to run as root by design, and it is correct — makepkg must not build as root. Do not work around it with sudo; run yay as your normal user and let it escalate only for the pacman install step.
- **Blind `-Syu` mid-engagement.** A partial upgrade or an unread manual-intervention notice can brick a working toolbox at the worst time. Run `yay -P --news` first, and avoid upgrading a rig you depend on in the middle of active testing unless you have a reason to.
- **Confusing the box's package hygiene with the target's scope.** None of yay's output is a finding. Nothing it installs, upgrades or audits has anything to do with the program's scope — it is purely your own workstation state. Never present yay output as evidence about a target.
- **Version drift between distro snapshots.** This note's frontmatter version may trail the latest upstream tag; yay itself is fast-moving. Confirm a flag with `yay --help` or the installed `man yay` on the actual box before relying on it in a script.

## Reporting evidence

yay is operator tooling, so it essentially never appears in a vulnerability report to a program — it generates no target traffic and no findings. The places it legitimately shows up are **internal**, documenting the integrity of the testing environment:

- **Toolchain provenance / reproducibility.** When a finding depends on a specific tool version, record how it was installed and at what version (`yay -Q <pkg>` / `pacman -Qi <pkg>`), so the result is reproducible and you can state the exact binary that produced it.
- **Environment-integrity note (engagement internal).** Where the rules of engagement require it, record that offensive tooling was installed from reviewed sources, that AUR PKGBUILDs were inspected before build, and that review menus were enabled — evidence of a hardened operator box, not a target finding.
- **Never** attach yay stats, installed-package lists, or upgrade logs to a program submission as if they said something about the target. They describe your machine, not the scope.
- If a malicious AUR package is ever discovered during review, that is a finding **about the AUR/upstream**, reported to the Arch/AUR maintainers and the package's TU — not to the bug-bounty program you happen to be testing.

## References

- yay (Jguer/yay) — official repository and README — https://github.com/Jguer/yay
- yay README (raw, next branch) — operations, `--devel`/`--gendb`, review menus — https://raw.githubusercontent.com/Jguer/yay/next/README.md
- yay man page (`doc/yay.8`, next branch) — verified flag spellings and FILES/config paths — https://raw.githubusercontent.com/Jguer/yay/next/doc/yay.8
- yay release tags — current versions — https://github.com/Jguer/yay/tags
- Arch Wiki — Arch User Repository (PKGBUILD trust model, build-as-user) — https://wiki.archlinux.org/title/Arch_User_Repository
- Arch Wiki — makepkg (`--mflags` targets, build process) — https://wiki.archlinux.org/title/Makepkg
- Arch Wiki — AUR helpers (comparison, review-menu behaviour) — https://wiki.archlinux.org/title/AUR_helpers

*Research supplement added 2026-12-03, grounded in the Jguer/yay repository README, the `doc/yay.8` man page (next branch, "Yay v13.0+"), and the release tags at https://github.com/Jguer/yay (model: claude-opus-4-8).*
