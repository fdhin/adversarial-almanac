---
name: "airgeddon"
categories:
  - blackarch-wireless
version: "v12.02.r0.g700ad7d"
homepage: "https://github.com/v1s1t0r1sh3r3/airgeddon"
packaged-by: [blackarch, kali, aur, nixpkgs]
blackarch-builddate: "2026-09-26"
build-system: scripts
license: GPL-3.0-or-later
meta-checked: "2026-11-09"
github-repo: "v1s1t0r1sh3r3/airgeddon"
github-stars: 8117
github-pushed: "2026-11-06"
github-archived: false
github-issues: 0
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 241
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# airgeddon

> Interactive all-in-one bash menu for auditing wireless networks: capture, DoS, evil twin, WPS, and offline cracking in one place.

## What it's for

airgeddon wraps the whole workflow of a WiFi audit behind numbered interactive menus: it puts a selected interface into monitor mode, then walks through target discovery, WPA/WPA2 handshake and PMKID capture (driving airodump-ng and hcxdumptool under the hood), deauthentication and other DoS attacks, evil-twin/captive-portal setups with credential harvesting, WPS attacks, and handoff of captured material to offline crackers — it invokes [[hashcat]] (or John the Ripper) itself for the cracking step rather than implementing any cryptanalysis. It has no command-line flags at all: everything happens through menus, with language selection and configuration stored on first run, an optional plugin directory, and xterm windows spawned per task (tmux replaces them under Docker). Requirements are bash 4.2+, root, the [[aircrack-ng]] suite (airmon-ng/airodump-ng/aircrack-ng are the essential dependencies), and a monitor-mode-capable card; hashcat, hcxtools, bettercap, and BeEF are optional and unlock additional menu entries when present. It does not bypass anything on its own — its value is orchestrating the underlying tools with correct arguments and sane sequencing.

## Typical use cases

### Launch the interactive audit session

Start a root menu session on the auditing host.

```
sudo airgeddon
```

Outcome: airgeddon checks for root, scans its dependencies (disabling menu entries whose optional tools are missing), optionally checks for script updates, and opens the main menu — select the wireless interface, confirm monitor-mode switching, and then navigate the numbered menus (handshake/PMKID capture, DoS, evil twin, WPS, offline cracking). Run `sudo bash airgeddon.sh` from a source checkout the same way.

### Run inside Docker on a headless host

Audit from a container using the official Kali-based image.

```
docker run --rm -ti --name airgeddon --net=host --privileged --userns=host -v /path/to/dir:/io -e AIRGEDDON_WINDOWS_HANDLING=tmux v1s1t0r1sh3r3/airgeddon
```

Outcome: pulls and starts the official image with host networking and privileged access to the host's wireless stack; `AIRGEDDON_WINDOWS_HANDLING=tmux` makes airgeddon use tmux panes instead of xterm windows so the menus work over SSH, and files (captures, converted hash files) are written to the mounted `/io` directory on the host. On a desktop X11/Wayland host, use `-e DISPLAY="${DISPLAY}" -e XDG_SESSION_TYPE="${XDG_SESSION_TYPE}"` instead of the tmux variable to keep native window handling.

### Capture a WPA/WPA2 handshake or PMKID

Drive the assisted capture flow against one authorized AP.

```
sudo airgeddon
# → select interface → put it in monitor mode
# → "Handshake/PMKID tools" menu → explore targets (airodump-ng scan)
# → "Capture Handshake" (deauth-assisted) or "Capture PMKID" (clientless, hcxdumptool)
```

Outcome: airgeddon runs an airodump-ng scan, lets you pick the target BSSID/channel, then either waits for/forces a 4-way handshake (optionally firing a targeted deauth to speed reassociation) or pulls a PMKID from the AP directly with no client present. It writes a `.cap`/`.pcapng` to the working directory and can clean/optimize it for cracking. PMKID is the quieter path — it needs no connected client and no deauth.

### Offline-crack a captured handshake or PMKID

Hand captured material to the cracking menu.

```
sudo airgeddon
# → "Offline WPA/WPA2 decrypt" menu
# → choose aircrack (dictionary), hashcat (GPU dictionary/bruteforce/rules), or John
# → point it at the .cap/.pcapng/22000 hash and a wordlist
```

Outcome: airgeddon converts the capture to the right hash format (e.g. hashcat mode 22000 via `hcxpcapngtool`) and invokes the selected cracker with sane arguments, streaming its progress in a spawned window. Nothing here touches the air — it is pure local compute on already-captured data. `crunch` is available for generated charsets; rule-based and bruteforce modes are hashcat-only.

*No corpus evidence — derived from upstream documentation.*

## Bug bounty workflow with airgeddon

airgeddon is the near-opposite of a passive recon tool, and the single most important fact about running it on an engagement is this: **almost everything it does is actively, physically intrusive and legally sensitive.** Deauthentication is a denial-of-service against real users on a real radio; an evil twin or captive portal impersonates a network and harvests live credentials, potentially from bystanders who never consented; WPS bruteforce can lock an AP. Wireless is rarely in a public bug-bounty scope — this workflow assumes a **written wireless/physical penetration-test authorization** that names the target SSIDs/BSSIDs, the physical location, the permitted attack classes, and a testing window. Without that, none of the active menus should be touched.

That reframes the brief's recon phases around RF and consent rather than archive volume:

1. **The air is shared and local.** Unlike an HTTP target you can scope by hostname, a wireless radio has neighbours. A deauth or evil twin aimed at the wrong BSSID hits a tenant, a coffee shop, or a hospital next door — a real-world DoS and a likely legal violation. BSSID/channel scoping is the whole game.
2. **Capture-first, attack-second.** Prefer the techniques that take no RF action: a passive airodump scan, and PMKID capture (clientless, no deauth) over handshake capture (which usually needs a deauth). Escalate to active deauth, WPS, and evil twin only when the quieter path fails and the engagement permits it.
3. **airgeddon has no CLI flags** — it is menu-driven, so there is no `--scope` switch. Discipline is procedural: you decide the in-scope BSSID list *before* you open a menu, and you re-check it at every target-selection prompt. The only non-menu controls are environment variables / the `.airgeddonrc` options file.

### Phase 0 — Scope and prepare before monitor mode

Write down the authorized BSSIDs, ESSIDs, channels, and location, and keep that list beside you. Set the options you need up front rather than mid-attack, via `.airgeddonrc` (same directory as the script; `/etc/airgeddonrc` on Pentoo) or per-launch environment variables — these are the *only* knobs airgeddon exposes outside the menus:

```bash
# per-session controls (override the options file for this launch)
sudo AIRGEDDON_AUTO_UPDATE=false \
     AIRGEDDON_5GHZ_ENABLED=true \
     AIRGEDDON_6GHZ_ENABLED=false \
     AIRGEDDON_MDK_VERSION=mdk4 \
     AIRGEDDON_WINDOWS_HANDLING=tmux \
     bash airgeddon.sh
```

`AIRGEDDON_5GHZ_ENABLED` / `AIRGEDDON_6GHZ_ENABLED` only matter with a band-capable card and a correct regulatory domain (`iw reg set <CC>`); attacking a band or channel your licence does not permit is its own violation. `AIRGEDDON_WINDOWS_HANDLING=tmux` is required on a headless/SSH host (no X). `AIRGEDDON_AUTO_UPDATE=false` keeps the tool from self-updating mid-engagement (note: disabling it also disables 5 GHz on the *next* launch per upstream). `AIRGEDDON_FORCE_IPTABLES`, `AIRGEDDON_DEVELOPMENT_MODE`, and `AIRGEDDON_DEBUG_MODE` are file/CLI-only and never appear in the menus.

### Phase 1 — Passive discovery (no RF emission)

Put the card in monitor mode and run airgeddon's scan (menu: *Explore targets*), which drives `airodump-ng`. This only listens — it transmits nothing. Let it run long enough to enumerate APs, their channels, encryption (WEP/WPA/WPA2/WPA3/Enterprise), WPS state, and associated clients:

```
sudo airgeddon
# → interface → monitor mode → "Explore for targets" (airodump-ng sweep)
# → note BSSID, channel, ENC, WPS column, and client count for IN-SCOPE APs only
```

Record which in-scope APs have clients (handshake-capturable) versus none (PMKID-only), which show WPS enabled, and which advertise WPA3/transition mode. This is your target map; everything active is chosen from it.

### Phase 2 — Scope-filter the target list (procedural, not a flag)

airgeddon will happily list every AP in range. *You* filter. Before any active menu, confirm the BSSID you are about to select is on the authorization list — by BSSID, not ESSID (ESSIDs are trivially spoofed and duplicated). Cross off neighbouring networks, guest SSIDs the client didn't authorize, and anything whose physical owner you can't confirm. There is no undo on a deauth that already went out.

### Phase 3 — Triage by value and cost

Rank in-scope targets by the cheapest attack that could succeed, lowest RF/impact first:

| Prefer | Over | Because |
|---|---|---|
| PMKID capture | Handshake capture | No client needed, **no deauth** → no user disruption |
| Handshake capture | WPS bruteforce | One brief deauth vs. sustained AP hammering / lockout risk |
| WPS Pixie Dust | WPS PIN bruteforce | Seconds and offline-ish vs. thousands of live PIN tries |
| Captured-hash offline crack | Evil twin | Local compute vs. impersonating a network to real users |
| Evil twin (last resort) | — | Only with explicit authorization for credential capture |

### Phase 4 — First contact at minimum volume

When you do emit, emit as little as possible. For a handshake, a **single targeted deauth** of one associated client is usually enough to force a reassociation and catch the 4-way — airgeddon lets you choose a specific client rather than broadcast-deauthing the whole AP. Broadcast deauth knocks every user offline and is the most disruptive, most detectable thing in the toolkit; use it only if a targeted deauth fails and the scope allows it. Capture, confirm airgeddon reports a valid handshake/PMKID, and **stop** — move the cracking offline (Phase 3 of Typical use cases).

### Phase 5 — Targeted active testing on the scoped AP

Escalate only on the specific in-scope AP, only to the attack the engagement authorizes:

- **WPS** (*WPS attacks* menu, `reaver`/`bully`): try Pixie Dust and the known-PIN database first; reserve PIN bruteforce for last and watch for AP lockouts. Null PIN is `reaver`-only.
- **Evil twin / captive portal** (*Evil Twin* menu): the captive-portal variant stands up a rogue AP (`hostapd`), DHCP, a DNS blackhole, and a `lighttpd` portal to capture the WPA passphrase, validating it against a previously captured handshake/PMKID. "DoS Pursuit mode" keeps the rogue AP's deauth following the real AP across channel hops. This captures **real user credentials** — run it only under explicit authorization, minimise exposure time, and never in a shared space where uninvolved people will connect.
- **WPA2-Enterprise** (*Enterprise* menu, `hostapd-wpe`): "smooth"/"noisy" rogue-AP modes capture enterprise identities and challenge/response hashes for offline `asleap`/`hashcat`/`john` cracking; custom-certificate and identity-capture steps are built in.
- **WPA3**: downgrade over WPA2/WPA3 transitional networks and MFP analysis are core; Dragon Drain / Cookie Guzzler DoS and the online dictionary attack are **plugin-provided** (plugin system on by default, `AIRGEDDON_PLUGINS_ENABLED=true`).

### Phase 6 — There is no snapshot diff here

airgeddon has no historical-archive or diffing feature — its "time series" is the live set of APs/clients in range, which changes as you move and as users come and go. The nearest equivalent is re-running the Phase 1 passive scan at intervals and comparing the airodump CSVs yourself to spot APs/clients that appear or vanish, and to confirm a target is actually present in your window before you attack it. Treat that as a liveness check, not a feature of the tool.

## Where the money is with airgeddon

On a wireless engagement the finding is the *access or credential* airgeddon's orchestration gets you, and the report value tracks how impactful and how well-evidenced that access is. Priorities, cheapest-and-quietest first:

| Priority | Finding class | airgeddon path | Impact | Risk/noise |
|---|---|---|---|---|
| 1 | Crackable WPA2-PSK (weak passphrase) | PMKID capture → offline hashcat | High — full network access | Low (PMKID = no deauth) |
| 2 | WPS Pixie Dust / known-PIN recoverable | WPS menu (reaver/bully) | High — recovers PSK | Low–Med (lockout risk) |
| 3 | WPA2-Enterprise identity/hash capture | Enterprise rogue AP (hostapd-wpe) | High — domain creds | Med (impersonation) |
| 4 | Captive-portal credential capture | Evil Twin captive portal | High — live PSK from user | **High** — real users, consent |
| 5 | WPA3 transition-mode downgrade | WPA3 menu / plugins | Med–High | Med |
| 6 | Deauth/DoS resilience gap (MFP off) | DoS menu / MFP analysis | Med — availability finding | **High** — it *is* the DoS |
| 7 | Hidden ESSID / rogue-AP susceptibility | ESSID decloak, evil twin | Low–Med | Med |

The best risk/reward lines are #1 and #2: a PMKID that cracks offline is a full compromise obtained with **zero disruption to users** (the triager-friendly story — "no deauth, no outage, no bystanders"), and WPS weaknesses are a one-AP, bounded-blast finding. The lines to approach with the most caution are #4 and #6, because the *technique* is itself the harm — a captive portal harvests real credentials and a deauth is a real outage, so both demand explicit written authorization and tight scoping or they become the incident rather than the report.

## Command recipes

airgeddon is menu-driven and takes **no command-line flags** — "recipes" are launch-time environment variables plus the menu path and the tools airgeddon drives underneath. Variable names and defaults are verified against the upstream Options wiki (airgeddon 9.0+); the version badge reads 12.10.

```bash
# Baseline interactive launch (installed package)
sudo airgeddon
#   -> root check, dependency scan (greys out menus whose optional tool is
#      missing), optional self-update, then the main menu. From source:
#      sudo bash airgeddon.sh
```

```bash
# Headless / over SSH — tmux panes instead of xterm windows
sudo AIRGEDDON_WINDOWS_HANDLING=tmux bash airgeddon.sh
#   -> required when there is no X/Wayland display; menus and per-task
#      windows render as tmux panes. Values: xterm (default) | tmux.
```

```bash
# Freeze the tool for a timed engagement
sudo AIRGEDDON_AUTO_UPDATE=false AIRGEDDON_SKIP_INTRO=true bash airgeddon.sh
#   -> no mid-engagement self-update, no intro animation. NOTE: upstream warns
#      that with auto-update off, 5GHz is disabled on the NEXT launch.
```

```bash
# Band control (needs a band-capable card + correct reg domain)
sudo iw reg set <CC>
sudo AIRGEDDON_5GHZ_ENABLED=true AIRGEDDON_6GHZ_ENABLED=false bash airgeddon.sh
#   -> enables 5GHz scanning/attacks; 6GHz is partial support upstream. Only
#      operate on bands/channels your regulatory licence permits.
```

```bash
# DoS engine + plugin system selection
sudo AIRGEDDON_MDK_VERSION=mdk4 AIRGEDDON_PLUGINS_ENABLED=true bash airgeddon.sh
#   -> AIRGEDDON_MDK_VERSION: mdk3 | mdk4 (default mdk4) chooses the DoS tool;
#      plugins (default on) provide WPA3 Dragon Drain / Cookie Guzzler etc.
```

```bash
# File-only / menu-hidden controls (set in .airgeddonrc or CLI, never in menus)
sudo AIRGEDDON_FORCE_IPTABLES=true bash airgeddon.sh   # iptables instead of nftables
#   -> also AIRGEDDON_DEVELOPMENT_MODE / AIRGEDDON_DEBUG_MODE for troubleshooting.
#      Persist any option by editing the .airgeddonrc hidden file instead.
```

```bash
# Dockerized run writing captures to the host
docker run --rm -ti --name airgeddon --net=host --privileged --userns=host \
  -v "$(pwd)/io:/io" -e AIRGEDDON_WINDOWS_HANDLING=tmux v1s1t0r1sh3r3/airgeddon
#   -> official Kali-based image; captures/hash files land in ./io on the host.
#      --privileged + --net=host are needed to reach the wireless stack.
```

Underlying-tool mapping worth knowing when reading what airgeddon spawns: scanning/handshake = `airodump-ng`; deauth = `aireplay-ng`/`mdk4`; PMKID = `hcxdumptool` + `hcxpcapngtool`; WPS = `wash`/`reaver`/`bully`/`pixiewps`; cracking = `aircrack-ng`/`hashcat`/`john` (+`crunch`); evil twin = `hostapd`/`lighttpd`/`dnsmasq`-or-`kea`/`bettercap`/`ettercap`/`beef`; Enterprise = `hostapd-wpe`/`asleap`.

## Pitfalls, noise and scope discipline

airgeddon's menus make genuinely dangerous actions one keypress away, so the discipline is about *not* pressing the loud button:

- **Broadcast deauth as a reflex.** The deauth prompt will offer to knock every client off the AP. That is a full-AP outage and the most detectable thing you can do. Prefer PMKID (no deauth at all), then a *targeted* single-client deauth. Reserve broadcast deauth for a last resort that the scope explicitly covers.
- **Attacking by ESSID, or the wrong BSSID.** ESSIDs are spoofable and duplicated across unrelated networks; two "Guest" APs in range may belong to different owners. Select and confirm targets by BSSID against the written authorization every time — an evil twin or deauth on a neighbour's radio is a real DoS and likely illegal.
- **Evil twin / captive portal in a shared space.** It impersonates a network and harvests live credentials; bystanders who were never in scope can connect and be captured. Run it only under explicit authorization, in a controlled area, for the minimum time, and purge captured credentials per the engagement's data-handling rules.
- **WPS lockouts.** Sustained PIN bruteforce (`reaver`/`bully`) trips many APs' WPS lockout, denying the legitimate owner WPS and tipping your hand. Try Pixie Dust and the known-PIN database first; throttle bruteforce and stop on lockout.
- **Regulatory / band violations.** Enabling 5/6 GHz without setting the correct `iw reg` domain can transmit on channels your licence forbids. Set the regulatory domain and only touch authorized bands.
- **Greyed-out menu entries.** airgeddon disables features whose optional tool is missing (e.g. no `hostapd-wpe` → no Enterprise, no `hashcat` → no GPU crack). A "missing" attack is usually an uninstalled dependency, not a tool bug — check the dependency screen.
- **Monitor-mode and interface cleanup.** A crashed session can leave the card in monitor mode, `NetworkManager` killed, or `nftables`/`iptables` rules and a rogue DHCP/DNS still running. Use airgeddon's own exit/cleanup, and verify the interface is back in managed mode and firewall rules are restored before you leave.
- **Self-update mid-engagement.** With auto-update on, airgeddon may pull a new version between runs, changing behaviour under you. Pin it with `AIRGEDDON_AUTO_UPDATE=false` for the engagement window (accepting the next-launch 5 GHz caveat).

## Reporting evidence

The report is the *access or credential obtained*, with a reproducible, consent-bounded trail — not "airgeddon output":

- **Target identity by BSSID + ESSID + channel + band**, matched to the line in the written authorization, plus the physical location and the testing window. This pre-empts "was this even our network?".
- **The capture artifact**: the `.cap`/`.pcapng` (or 22000 hash) with the handshake/PMKID, and the airgeddon confirmation that it was valid. State whether capture used PMKID (no user impact) or a deauth, and if deauth, that it was targeted/single-client where possible.
- **The crack proof**: the cracker (aircrack/hashcat/john), the mode, the wordlist/rules, and that cracking ran **offline** on already-captured data — with the recovered passphrase redacted in the report body.
- **For WPS findings**: the method (Pixie Dust / known-PIN / bruteforce), the tool (reaver/bully), the recovered PIN/PSK redacted, and whether a lockout occurred.
- **For evil-twin / captive-portal / Enterprise findings**: proof of credential capture with the credential redacted, an explicit note that capture stayed within authorized targets and time, and confirmation that captured data was handled/destroyed per the rules of engagement. Do **not** paste captured hashes or passphrases into third-party online crackers or "is this valid" services — that is itself a disclosure.
- **Impact/outage statement**: for any deauth/DoS step, note what was disrupted and for how long, so the client can reconcile it with their monitoring. Explicitly state that all active steps stayed within the authorized BSSIDs, bands, and window.

## References

- airgeddon — official repository and README — https://github.com/v1s1t0r1sh3r3/airgeddon
- airgeddon Options (environment variables, `.airgeddonrc`, defaults) — https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Options
- airgeddon Features (attack types, Evil Twin/Enterprise/WPA3/WPS/WEP, bands, plugins) — https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Features
- airgeddon Essential Tools (iw, aircrack-ng suite, iproute2, xterm/tmux, pciutils) — https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Essential-Tools
- airgeddon Optional Tools (hashcat, hostapd, reaver/bully, hcxdumptool/hcxtools, hostapd-wpe, bettercap/ettercap/beef, …) — https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Optional-Tools
- airgeddon Docker (Linux) usage and `AIRGEDDON_WINDOWS_HANDLING=tmux` — https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Docker-Linux
- reaver / bully — WPS attack backends — https://github.com/t6x/reaver-wps-fork-t6x
- pixiewps — WPS Pixie Dust offline brute — https://github.com/wiire-a/pixiewps
- hcxdumptool / hcxtools — PMKID capture and conversion (mode 22000) — https://github.com/ZerBea/hcxdumptool
- hashcat — WPA/PMKID offline cracking (mode 22000) — https://github.com/hashcat/hashcat

*Research supplement added 2026-12-03, grounded in the v1s1t0r1sh3r3/airgeddon repository, README (version badge 12.10), and the Options, Features, Essential-Tools, Optional-Tools, and Docker-Linux wiki pages (model: claude-opus-4-8).*
