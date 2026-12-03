---
name: "zenmap"
categories:
  - information-gathering
version: "7.993-1"
homepage: "https://nmap.org/"
origin: "arch"
arch-repo: "extra"
packaged-by: [arch, kali, nixpkgs]
arch-builddate: "2026-10-28"
build-system: python
meta-checked: "2026-11-09"
github-repo: "nmap/nmap"
github-stars: 13959
github-pushed: "2026-11-09"
github-archived: false
github-issues: 726
github-match: "search"
gh-checked: "2026-11-09"
worth: 8.9
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 541
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# zenmap

> The official Nmap GUI: interactive scan profiles, searchable results, scan diffing and a network topology viewer.

## What it's for

Zenmap is the Nmap Project's cross-platform front end for nmap. Instead of memorizing flag combinations you pick a command profile (Intense scan, Quick scan, Quick scan plus, ...) from a dropdown, edit it visually, and launch; results land in a browsable, filterable table that you can save and later reopen or diff against another scan of the same hosts to see what changed. Its topology view draws the discovered network as an interactive radial map, and a profile editor lets you save your own frequently-used command lines. Zenmap does not scan by itself — it builds and runs nmap commands, so everything nmap supports is available and everything it does not is unavailable; for headless/automation work plain nmap output (or nmap's XML + other front ends) is the better fit.

## Typical use cases

### Launch a scan with a preset profile and target

Start scanning without composing flags by hand.

```
zenmap -p "Quick scan" -t target.example.com
```

Outcome: opens the GUI with the "Quick scan" profile selected and the target pre-filled; press Scan to run the equivalent `nmap -T4 -F` command. Any profile name shown in the GUI's profile dropdown works, and a target given as a positional argument (`zenmap target.example.com`) does the same with the default profile.

### Reopen a saved scan for browsing or diffing

Review earlier results without re-scanning.

```
zenmap -f saved-scan.xml
```

Outcome: loads the saved nmap/XML results file into the GUI's ports, hosts and services views; open a second saved scan and use Tools → Compare Results (Ctrl+D) to show hosts/ports that appeared, disappeared or changed state between the two runs.

### Run an arbitrary nmap command and read it in the GUI

Hand Zenmap a full command line and browse the structured result.

```
zenmap -n nmap -sV -p 1-1000 198.51.100.10
```

Outcome: `-n`/`--nmap` must be the **last** option — every argument after it is handed to nmap verbatim, *including the `nmap` program name*, so Zenmap runs `nmap -sV -p 1-1000 198.51.100.10` and renders it in the Ports/Hosts, Services and Topology tabs. This is how you drive any flag combination nmap supports (nmap's own options are not Zenmap options) while keeping the browsable, savable, diffable result view.

*No corpus evidence — derived from upstream documentation.*

## Bug bounty workflow with zenmap

The one fact that governs everything below: **Zenmap is a front end for nmap, and nmap is an active tool.** Unlike passive archive miners, every profile you launch sends live packets at the target. There is no "harmless" Zenmap run — the moment you press Scan, you are generating traffic against the scope, so scope and rate discipline apply from the very first click, not at some later stage. Three consequences shape the workflow:

1. **Only IPs/CIDRs explicitly in scope may be scanned.** Most web-bug-bounty programs scope *web assets* (`*.example.com`), not arbitrary infrastructure. A hostname resolving to a shared host, a CDN edge, or cloud infrastructure you do not own is a scope (and sometimes legal) violation to port-scan. Confirm the program allows network/port scanning and that the specific IP ranges are listed before you scan anything.
2. **Timing is a target-impact knob.** Zenmap's loud default profiles (`-T4 -A`) run OS detection, version detection, traceroute and default NSE scripts at aggressive speed — enough to trip IDS/WAF, exhaust connection tables on fragile appliances (printers, IoT, legacy SCADA), or get your source IP blocked. The profile dropdown hides this; read the command bar before you launch.
3. **Zenmap is for interactive analysis, not automation.** For scripted/headless scanning use nmap directly (`-oX`) and `ndiff` on the CLI; reach for Zenmap when you want to *read* results — browse services, draw topology, and visually diff two scans.

### Phase 0 — Scope and authorize before launching

Confirm the program's policy allows active port scanning, note the stated rate/timing limits, and write down the exact in-scope IP ranges. Keep a targets file so you never fat-finger an out-of-scope host:

```bash
# in-scope IP ranges, one per line (from the program's scope page)
printf '%s\n' '198.51.100.0/24' '203.0.113.10' > scope-targets.txt
```

Then set verbose logging on so the console shows exactly what ran, and keep the default per-user config dir (or point `--confdir` at a per-engagement one so profiles and scan history stay isolated):

```bash
zenmap --confdir ~/engagements/example/zenmap -v
```

### Phase 1 — Host discovery (light, first)

Start with the least-intrusive sweep to learn which addresses are alive, before any port scan. The **Ping scan** profile is `nmap -sn` (no ports, host discovery only):

```bash
zenmap -n nmap -sn -iL scope-targets.txt
#   -> Topology/Hosts tabs fill with live hosts. -sn sends no port probes.
#      This is the quietest way to turn a CIDR into a live-host list.
```

### Phase 2 — Port and service enumeration on live hosts

Now enumerate ports *only on the hosts that answered*, and prefer a bounded, version-aware scan over the all-ports firehose. The **Quick scan plus** profile (`nmap -sV -T4 -O -F --version-light`) hits the top-100 ports with version detection; step up to a full-port scan only on hosts that look interesting:

```bash
# top-ports, versioned — the normal first enumeration pass
zenmap -n nmap -sV --version-light -T3 -F 198.51.100.10

# full TCP range on a single promising host (loud — do it deliberately, not CIDR-wide)
zenmap -n nmap -sV -p 1-65535 -T3 198.51.100.10
```

Keep `-T3` (or lower) rather than the profile default `-T4` unless the program's rate guidance permits faster, and scope full `-p 1-65535` scans to individual hosts — never a whole CIDR at once.

### Phase 3 — Triage by value (read the Services tab)

Switch to the **Services** view and the per-host **Ports/Hosts** tab to sort by what pays. The classes worth chasing:

- **Non-web services exposed to the internet** — databases (3306, 5432, 1433, 27017, 6379, 9200), management planes (SSH on odd ports, RDP 3389, VNC 59xx, Redis, Memcached), mail (25/465/587), SNMP (161/udp).
- **Web apps on non-standard ports** — a service nmap tags `http`/`https` on 8080, 8443, 8000, 9000, etc. expands the web attack surface your subdomain recon missed; feed those into the web pipeline.
- **Outdated service versions** — the `-sV` banner (e.g. `OpenSSH 7.2`, `nginx 1.10`, `Jenkins`, `Elasticsearch 1.x`) is your lead to a known-CVE finding. The version string is the deliverable, not the open port.
- **Unexpected/forgotten services** — staging daemons, debug ports, default-config appliances.

### Phase 4 — First contact at low volume

Before any heavy NSE run, confirm an interesting service politely with a single targeted probe so you are not hammering a fragile host:

```bash
zenmap -n nmap -sV -p 6379 --version-intensity 2 -T2 198.51.100.10
#   -> one service, slow timing. Confirms the banner before you escalate.
```

### Phase 5 — Targeted NSE scripts on the scoped subset

Run nmap's scripting engine only against confirmed, in-scope services, and prefer the `safe`/`default` categories over `intrusive`/`exploit`/`brute` unless the program explicitly authorizes them:

```bash
# safe discovery scripts against one host's open ports
zenmap -n nmap -sV --script "default or (discovery and safe)" -T3 198.51.100.10

# a specific, documented check — e.g. unauthenticated Redis — one service only
zenmap -n nmap -p 6379 --script redis-info 198.51.100.10
```

Never point `--script vuln` or `*-brute` at a whole range: `brute` scripts are credential attacks and `exploit`/`dos` categories can take a service down — both are out of bounds on most programs and loud on all of them.

### Phase 6 — Diff snapshots for newly exposed services

Infrastructure changes; a port that opens between two scans is fresh, least-reviewed surface. Save each pass as XML, reopen both, and use **Tools → Compare Results (Ctrl+D)** — Zenmap runs **ndiff** between the "A scan" and the "B scan" (order matters: the diff runs A→B regardless of timestamps) and color-codes removals red, additions green:

```bash
# week 1
zenmap -n nmap -sV -oX week1.xml -iL scope-targets.txt
# week 2, same command
zenmap -n nmap -sV -oX week2.xml -iL scope-targets.txt
# then in the GUI: Tools -> Compare Results (Ctrl+D), load week1.xml as A, week2.xml as B
#   -> green lines = newly open ports / new services to test first.
```

For headless/scheduled diffing the same engine is available on the CLI: `ndiff week1.xml week2.xml`.

## Where the money is with zenmap

Zenmap/nmap is infrastructure reconnaissance; the payouts come from the services it surfaces. Priorities for a program whose scope includes IP ranges (web-only programs get far less from port scanning):

| Priority | Finding class | What surfaces it in Zenmap | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Internet-exposed database / cache with no auth (Redis, Mongo, Elastic, Memcached) | Services tab: open 6379/27017/9200/11211 + `-sV` banner | High–Critical | Medium |
| 2 | Exposed management plane (RDP/VNC/SSH on odd ports, admin consoles) | Ports/Hosts tab, non-standard port with mgmt service | High | Medium |
| 3 | Known-CVE service version (`-sV` banner → public exploit) | Version column in Services view | Medium–Critical | Medium–High |
| 4 | Web app on a non-standard port (new web surface) | nmap tags `http`/`https` off :80/:443 | Varies (enabler) | Low |
| 5 | Default-config / debug / staging daemon left running | unexpected service in enumeration | Medium–High | Low |
| 6 | Newly opened port between scans (fresh surface) | Compare Results (Ctrl+D) green lines | Varies | Low |
| 7 | Info leak via SNMP/NSE script (`snmp-*`, `*-info`) | NSE script output pane | Low–Medium | Medium |

The best risk/reward rows are #1 and #4: an unauthenticated database is a clean, high-severity, easy-to-prove finding, and a web app on a weird port is the long-tail surface the `subfinder | httpx` crowd never port-scanned — both reward thorough, scope-disciplined enumeration over speed.

## Command recipes

Each block pairs a Zenmap invocation with the nmap command it runs and the setting that keeps it program-safe. Flag names are verified against the Zenmap man page; nmap options are nmap's, not Zenmap's.

```bash
# Launch the GUI with a named profile + target pre-filled (press Scan to run)
zenmap -p "Quick scan" -t 198.51.100.10
#   -> GUI opens, "Quick scan" profile (nmap -T4 -F) selected, target filled.
#      -p/--profile takes any profile name shown in the dropdown; combine with
#      -t/--target to pre-stage a scan. Nothing runs until you press Scan.
```

```bash
# Open a saved result for browsing / as a diff input
zenmap -f week1.xml
#   -> -f/--file loads an nmap XML (nmap -oX) or Zenmap-saved file into the
#      Ports/Hosts, Services and Topology views. No packets sent.
```

```bash
# Drive an exact nmap command (--nmap/-n MUST be last; include the nmap name)
zenmap -n nmap -sn -iL scope-targets.txt
#   -> quiet host discovery (nmap -sn). Everything after -n is nmap's command
#      line verbatim, so no further Zenmap options can follow it.
```

```bash
# Bounded, versioned enumeration at polite timing
zenmap -n nmap -sV --version-light -T3 -F 198.51.100.10
#   -> top-100 ports with light version detection at -T3. Prefer this over the
#      -T4 -A default profiles for a first pass against unknown hosts.
```

```bash
# Per-engagement config dir + verbose console
zenmap --confdir ~/engagements/example/zenmap -v
#   -> keeps profiles/scan history isolated per target; -v (repeatable) raises
#      Zenmap's OWN verbosity, not nmap's, printing to the console.
```

```bash
# Save XML for later diffing while you scan
zenmap -n nmap -sV -oX week1.xml -iL scope-targets.txt
#   -> -oX is an nmap option; the XML feeds Compare Results / ndiff later.
```

## Pitfalls, noise and scope discipline

- **Scanning out-of-scope IPs.** A web-only program (`*.example.com`) rarely authorizes port-scanning the hosts those names resolve to — they may be shared hosting, a CDN, or cloud infra you do not control. Port-scanning them is a scope and potentially legal violation even though nmap "just" enumerates ports. Scan only IP ranges the program explicitly lists, from your `scope-targets.txt`.
- **The loud default profiles.** Intense scan (`-T4 -A -v`) bundles OS detection, version detection, traceroute and default NSE at aggressive timing. On fragile appliances that alone can exhaust connection tables or crash the device; everywhere it lights up IDS/WAF and can get your IP blocked. Read the command bar, drop to `-T3`/`-T2`, and add `-A`/`-O` only deliberately.
- **`--script vuln`, `*-brute`, `exploit`/`dos` categories.** `brute` scripts are credential-guessing attacks; `exploit`/`dos` can take a service down. Both are out of bounds on nearly all programs and noisy on all of them. Stick to `safe`/`default`/`discovery and safe` unless the program authorizes more, and target a single service, never a CIDR.
- **`-p 1-65535` across a whole range.** A full-port scan of a CIDR is enormous and loud. Full-port-scan individual promising hosts, not the whole scope at once.
- **UDP scans are slow and rate-limited.** `-sU` against many ports/hosts takes hours and provokes ICMP rate-limiting that both slows you and annoys the target. Scope UDP to the few ports that matter (53, 161, 123, 500).
- **Treating Zenmap as an automation tool.** It is an interactive GUI; it will not drive a pipeline well. For scripted scanning and diffing use nmap (`-oX`) and `ndiff` on the CLI, and bring the XML into Zenmap only to read/visualize/compare.
- **"No automated scanning" rules.** Some programs forbid automated scanners outright — Zenmap/nmap counts. Check the policy; if scanning is disallowed, do not run it.

## Reporting evidence

Zenmap is a recon tool, so the report is the validated finding it led you to, plus a reproducible trail:

- **The exact nmap command** — Zenmap always shows it in the command bar; copy it verbatim (e.g. `nmap -sV -p 6379 198.51.100.10`) so the triager can reproduce the scan. State the scan date and your source IP — exposed services change.
- **The specific host, port and service/version banner** from the Services/Ports view — the `-sV` string (`Redis 5.0.7`, `OpenSSH 7.2`) is what ties the open port to the vulnerability. A screenshot of the Ports/Hosts tab, or the saved XML, is clean evidence.
- **The downstream proof** — for an exposed database, a single read-only authenticated/unauthenticated query showing access (minimal, redacted); for a version-based CVE, the matching advisory and a safe confirmation. The open port alone is usually "informational"; the access or exploitable-version proof is what pays.
- **For a diff-based finding**, the before/after (ndiff output or the Compare Results view) showing the port/service that newly appeared.
- **Scope statement:** note that scanning stayed within the program's listed IP ranges and stated timing, and name the timing template you used (`-T3`) — pre-empts the "how aggressive was your scan" question.

## References

- Zenmap GUI Users' Guide (official) — https://nmap.org/book/zenmap.html
- Zenmap command-line options (flags, `-n` ordering rule, `--confdir`) — https://nmap.org/book/zenmap-command-line.html
- Zenmap "Comparing Results" (Compare Results / Ctrl+D, ndiff engine, A→B order, color coding) — https://nmap.org/book/zenmap-compare.html
- Zenmap Reference Guide (man page) — https://nmap.org/zenmap/man.html
- Ndiff — the diff engine Zenmap uses, also a standalone CLI — https://nmap.org/ndiff/
- Nmap Reference Guide (the scan/timing/NSE options nmap exposes, which Zenmap passes through) — https://nmap.org/book/man.html
- Nmap Scripting Engine (NSE) categories — https://nmap.org/book/nse-usage.html
- nmap/nmap source repository — https://github.com/nmap/nmap
