---
name: "vuls"
categories:
  - blackarch-scanner
version: "v0.35.1.r3.g0ba85f8"
homepage: "https://github.com/future-architect/vuls"
packaged-by: [blackarch, nixpkgs]
blackarch-builddate: "2025-11-12"
build-system: go
license: GPL-3.0-only
meta-checked: "2026-11-09"
github-repo: "future-architect/vuls"
github-stars: 12330
github-pushed: "2026-11-06"
github-archived: false
github-issues: 101
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.7
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 178
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# vuls

> Agentless vulnerability scanner for Linux and FreeBSD, driven by a TOML config and a scan/tui/report workflow.

## What it's for

Vuls scans servers for vulnerabilities in OS packages (and can also cover WordPress, pip, and language-ecosystem packages), matches them against CVE/OVAL/KEV data from companion dictionaries (go-cve-dictionary, goval-dictionary, gost, …), and reports what needs patching. It is agentless: targets are described in a `config.toml` under `[servers.<name>]` sections (SSH for remote hosts, `port = "local"` for the machine it runs on), and scan depth is chosen per server with `scanMode` values such as `fast`, `fast-root`, `deep` and `offline`. Results live in a SQLite database per scan, so you can revisit, diff and re-report old scans. Reach for it when you maintain a fleet and want a repeatable, scriptable patch-audit loop; it is a defensive auditing tool, not an exploit scanner.

## Typical use cases

### Validate the target configuration before scanning

```
vuls configtest
```

Outcome: reads `config.toml`, checks SSH connectivity, sudo settings and OS detection for every `[servers.*]` entry, and reports configuration problems — run this first; a configtest failure means the scan will fail on that host.

### Scan all configured servers

```
vuls scan
```

Outcome: connects to every target in `config.toml`, collects installed packages (and any enabled non-OS package scanning), matches them against the configured vulnerability dictionaries and stores the results in the per-scan SQLite database — no report is printed yet.

### Scan a subset of targets

```
vuls scan server1 server2
```

Outcome: same scan as above but restricted to the named `[servers.server1]` / `[servers.server2]` entries, useful when one host needs a re-scan after patching.

### Explore results interactively

```
vuls tui
```

Outcome: opens a terminal UI over the latest scan — drill down from vulnerable hosts to packages to CVE summaries; `vuls tui <scan-id>` (IDs come from `vuls history`) reopens an older scan.

### Produce a machine-readable or one-line report

```
vuls report -format-one-line-text
vuls report -format-list
```

Outcome: re-renders the stored scan without rescanning — `-format-one-line-text` gives one summary line per host (handy for cron jobs and chat alerts), `-format-list` a per-CVE list; `-format-full-text` and `-format-json` are also available for archives and tooling.

*No corpus evidence — derived from upstream documentation.*

## Bug bounty workflow with vuls

Be clear-eyed about where vuls fits before you reach for it. **Vuls is a credentialed, agentless package auditor — not an external recon tool.** It does not crawl, fuzz, or probe web apps; it reads the installed-package manifest off a host you can already reach (SSH, or `port = "local"` on the box itself) and matches those versions against CVE/OVAL/KEV/exploit dictionaries. That means it earns its keep in exactly three authorized situations, and nowhere else:

1. **Infrastructure / cloud VDPs and pentest-scope programs** that explicitly grant host-level or SSH access to in-scope servers for a patch-state audit.
2. **Post-foothold enumeration** on an engagement where you have already landed a shell under written authorization and want to enumerate local-privilege-escalation and known-CVE pivot candidates without dragging a loud scanner onto the box.
3. **Your own staging/bastion hosts** that are in scope and that you control, to prove a specific unpatched service is the one a program's asset actually runs.

If the program is black-box web-app only, vuls is the wrong tool — it needs credentials it will not have. The whole value proposition is turning *credentialed* access into a ranked, exploit-aware patch gap. Everything below assumes you are inside that boundary.

### Phase 0 — Scope the run before launching

vuls will scan every `[servers.*]` block in `config.toml`, and `host` accepts a CIDR range — one careless entry sweeps a whole subnet. Pin the config to only the hosts the authorization names, and keep a one-host-per-block layout so a typo can't widen the blast radius:

```toml
# config.toml — only authorized hosts, explicit per-server blocks
[servers.bastion]
host     = "198.51.100.10"      # single in-scope host, never a CIDR unless the scope IS the range
port     = "22"
user     = "audit"
keyPath  = "/home/op/.ssh/audit_ed25519"
scanMode = ["fast"]             # non-root, no deps installed on target — least-invasive default
```

Then validate before you ever scan — `configtest` checks SSH reach, sudo, and OS detection without collecting anything:

```
vuls configtest
```

A `configtest` failure means the real scan fails on that host; fix it here, not mid-run.

### Phase 1 — Stand up the dictionaries (passive, local)

vuls matches against local SQLite databases built by companion `vulsio` tools. Fetch them **once, on your own box**, before any target contact — this is pure local data collection and touches no scope:

```bash
go-cve-dictionary fetch nvd                 # -> cve.sqlite3        (NVD; add `fetch jvn` for JVN)
goval-dictionary  fetch ubuntu 20 22 24     # -> oval.sqlite3       (distro OVAL; redhat/debian/alpine/suse/oracle/amazon too)
gost              fetch redhat              # -> gost.sqlite3       (vendor security tracker; also debian/ubuntu/windows)
go-kev            fetch kevuln             # -> go-kev.sqlite3     (CISA KEV — the exploited-in-the-wild list)
go-exploitdb      fetch exploitdb         # -> go-exploitdb.sqlite3
go-msfdb          fetch msfdb             # -> go-msfdb.sqlite3   (CVE -> Metasploit module map)
go-cti            fetch threat            # -> go-cti.sqlite3     (ATT&CK/CAPEC mappings)
```

Point `config.toml` at them so matching enriches every finding with exploit/KEV context:

```toml
[cveDict]
type = "sqlite3"
sqlite3Path = "/opt/vuls/cve.sqlite3"
[ovalDict]
type = "sqlite3"
sqlite3Path = "/opt/vuls/oval.sqlite3"
[gost]
type = "sqlite3"
sqlite3Path = "/opt/vuls/gost.sqlite3"
[kevuln]
type = "sqlite3"
sqlite3Path = "/opt/vuls/go-kev.sqlite3"
[exploit]
type = "sqlite3"
sqlite3Path = "/opt/vuls/go-exploitdb.sqlite3"
[metasploit]
type = "sqlite3"
sqlite3Path = "/opt/vuls/go-msfdb.sqlite3"
[cti]
type = "sqlite3"
sqlite3Path = "/opt/vuls/go-cti.sqlite3"
```

The KEV and exploit/metasploit sections are what separate a vuls report from a raw `apt list --upgradable`: they tell you *which* of the hundreds of matched CVEs actually has a public exploit or is on CISA's exploited list.

### Phase 2 — Scan at the least-invasive depth that answers the question

The scan is the one phase that touches the target. Choose `scanMode` deliberately — it is a per-server config value, not a CLI flag:

- `["fast"]` — no root, installs nothing on the target. The polite default; start here.
- `["fast-root"]` — needs root/sudo; catches more (e.g. which packages actually need a reboot).
- `["deep"]` — "same as fast-root for now" per upstream; reserved for future deeper analysis.
- append `"offline"` (e.g. `["fast", "offline"]`) when the host has no internet — vuls uses only on-box metadata and your local dictionaries, sending zero outbound traffic from the target. Ideal for isolated/air-gapped in-scope hosts.

```
vuls scan bastion
```

Results are written to the results dir (default `$HOME/results`) as timestamped JSON — nothing is printed yet, and the scan itself is read-only package enumeration. Keep per-run timeouts sane on slow links (`-timeout`, `-timeout-scan` are seconds).

### Phase 3 — Triage by exploitability, not by count

A fleet host easily matches hundreds of CVEs; the report flags let you cut straight to what matters. Render the stored scan (no re-scan) filtered to real, actionable risk:

```
vuls report -format-list -cvss-over 7 -ignore-unscored-cves -ignore-unfixed
```

- `-cvss-over 7` drops everything below High.
- `-ignore-unscored-cves` removes CVEs with no CVSS (usually noise/disputed).
- `-ignore-unfixed` hides CVEs with no vendor fix available — you can't report "patch this" if there's no patch, so for a patch-audit this focuses the list; drop it when you specifically want the un-fixable exposure too.

Then drill with the TUI, which surfaces the KEV/exploit badges per CVE:

```
vuls tui
```

Prioritize in this order: **on the KEV list → public Metasploit module → public exploit-db PoC → CVSS alone.** A CVSS 9.8 with no exploit is a lower *practical* priority than a CVSS 7.5 that's on KEV with a working module — and triagers reward the exploitable one.

### Phase 4 — Confirm reachability and real exploitability

vuls proves a *vulnerable package version is installed*. It does not prove the vulnerable code path is reachable, the service is exposed, or the config is the vulnerable one. That gap is where false positives die on contact with a triager. Before writing anything up, close it within scope:

- Confirm the service is actually running and listening (`ss -tlnp`, a local `curl` to the service banner) — a vulnerable library on disk that no process loads is not a finding.
- For a network-reachable CVE, confirm the port is reachable from where the threat model says it should be.
- Where a safe, authorized PoC exists (and only where the rules of engagement permit active validation), demonstrate the specific condition — version banner + the one benign request that proves the code path — rather than citing the CVE on package-version evidence alone.

### Phase 5 — Diff snapshots to show drift and prove fixes

vuls keeps every scan, so two scans over time diff cleanly. This is both an early-warning feed (new CVEs appearing against unchanged packages as the dictionaries update) and your proof-of-fix after a patch:

```
vuls history                          # list scan IDs / dates
vuls report -diff                     # CVEs added AND removed vs the previous scan
vuls report -diff-plus                # only newly-appeared CVEs (fresh exposure)
vuls report -diff-minus               # only resolved CVEs (what a patch cleared)
```

A `-diff-plus` that lights up without any package change means a dictionary update newly flagged an installed version — a cheap way to catch "we were always exposed, it just got a CVE yesterday." A `-diff-minus` after the owner patches is the clean artifact that closes the report.

## Where the money is with vuls

vuls is an enabler; the payout is the specific exploitable gap it ranks to the top. Priorities, with the vuls feature that reaches each and the realistic dupe/validity risk:

| Priority | Finding class | vuls feature that reaches it | Typical severity | Dupe / validity risk |
|---|---|---|---|---|
| 1 | Installed package on the **CISA KEV** list, service exposed | `[kevuln]` dict + `-cvss-over`/TUI badges | High–Critical | Low dupe, high validity — exploited-in-wild is hard to dismiss |
| 2 | Known-CVE **local privesc** post-foothold (kernel/sudo/polkit) | `fast-root` scan + `[exploit]`/`[metasploit]` map | High | Medium — validate reachability of the code path |
| 3 | Public **Metasploit/exploit-db** PoC against an exposed service pkg | `[metasploit]` + `[exploit]` cross-ref | High–Critical | Medium — confirm it's the vulnerable config |
| 4 | Unpatched internet-facing daemon (OpenSSL/nginx/OpenSSH class) | `ospkg` scan + `-ignore-unfixed` | Medium–High | Medium — prove the service is actually listening |
| 5 | Drift: newly-CVE'd package since last audit | `-diff-plus` across snapshots | Varies | Low — snapshot evidence is self-proving |
| 6 | Non-OS ecosystem CVEs (WordPress core, lockfile deps) | `scanModules` wordpress/lockfile | Medium–High | Medium — version-match false positives common |

Rows #1 and #2 are the best risk/reward. KEV-listed exposure is the hardest finding for a triager to downgrade, and post-foothold privesc candidates are the pivot that turns a modest foothold into a critical — and vuls' exploit/metasploit enrichment hands you that shortlist directly instead of grepping CVE feeds by hand. The weakness in every row is the same: vuls asserts *version*, so the operator's job is proving *reachability and the vulnerable config* before reporting (Phase 4).

## Command recipes

Flag and subcommand spellings below are verified against the vuls.io usage docs (scan/report/config) and the `vulsio` dictionary tools.

```
# Validate config/SSH/sudo/OS detection before any scan — collects nothing
vuls configtest
#   -> per-server PASS/FAIL on reachability. Fix failures here; a FAIL means the scan fails too.
```

```
# Generate a config template for an authorized CIDR (prints to stdout — redirect yourself)
vuls discover 198.51.100.0/24 > config.toml
#   -> TOML template with [cveDict]..[cti], [default], and a [servers.<ip>] per live host.
#      Edit it down to ONLY authorized hosts before scanning — discover finds everything that pings.
```

```
# Least-invasive scan of one named host (non-root, nothing installed on target)
vuls scan bastion
#   -> timestamped JSON in $HOME/results. Read-only package enumeration; no report printed yet.
#      Use -config / -results-dir to relocate; -timeout / -timeout-scan (seconds) for slow links.
```

```
# Fully offline scan for an isolated in-scope host (zero outbound from target)
#   config: scanMode = ["fast", "offline"]  + local sqlite3 dictionaries
vuls scan airgap-host
#   -> matches on-box metadata against your LOCAL dicts only. Nothing leaves the host.
```

```
# High-signal report: High+ severity, drop unscored and unfixable noise
vuls report -format-list -cvss-over 7 -ignore-unscored-cves -ignore-unfixed
#   -> re-renders the stored scan (no re-scan). -cvss-over is a float (0 = all).
```

```
# One-line summaries for a fleet (chat/cron friendly) vs. full detail for the archive
vuls report -format-one-line-text          # one summary line per host
vuls report -format-full-text              # full per-CVE detail
vuls report -format-json   -to-localfile   # machine-readable, written to disk
#   -> other formats: -format-csv, -format-cyclonedx-json/-xml (SBOM). Destinations include
#      -to-slack, -to-email, -to-http, -to-s3 — point these only at infra you control.
```

```
# Interactive triage with KEV/exploit badges
vuls tui                                   # latest scan
vuls tui <scan-id>                         # an older scan (IDs from `vuls history`)
#   -> drill host -> package -> CVE; the exploited/exploit-available flags drive your priority order.
```

```
# Prove a patch closed the gap (diff vs previous snapshot)
vuls history
vuls report -diff-minus -format-json -to-localfile
#   -> only the CVEs the patch RESOLVED, written as a *_diff.json you can attach as proof-of-fix.
#      -diff-plus shows only newly-appeared CVEs; -diff shows both directions.
```

## Pitfalls, noise and scope discipline

- **CIDR in `host` sweeps a subnet.** `host` accepts a range, and `vuls discover` happily templates every live address. One broad block or an un-trimmed discover output scans hosts you were never authorized for — a scope violation even though the scan is "only" reading packages. Keep one authorized host per `[servers.*]` block and trim discover output before scanning.
- **Credential and SSH-key handling.** vuls needs real SSH keys/sudo to in-scope hosts. Treat that config like the sensitive credential it is: keep `keyPath` pointed at a dedicated least-privilege audit key, never commit `config.toml` with live hosts/keys, and remove access when the engagement ends.
- **Version match ≠ exploitable.** The single biggest source of rejected vuls findings: reporting a CVE because the package version matches, without proving the service runs, the port is reachable, or the vulnerable config is in use. Always close the Phase 4 gap. A vulnerable library nothing loads is not a finding.
- **`-ignore-unfixed` cuts both ways.** It focuses a patch-audit on actionable items, but it hides exposure that has no vendor fix yet — which can be the most interesting risk. Run once with and once without, and know which list you're quoting.
- **Stale dictionaries invent and hide findings.** Matches are only as current as your last `fetch`. An un-updated `cve.sqlite3`/`go-kev.sqlite3` misses days-old KEV entries and mis-scores others. Re-fetch before an audit, and note the fetch date in the report.
- **`deep` is not deeper yet.** Upstream states `deep` is "same as fast-root for now" — don't claim extra coverage from it; `fast-root` is the real depth increment over `fast`.
- **Don't point report destinations at third parties.** `-to-slack`/`-to-http`/`-to-s3`/`-to-email` will ship host inventory and CVE detail off-box. Only ever target infrastructure you control; a program's host list is sensitive.
- **Wrong tool for black-box web scope.** vuls has no crawler or request engine. On a web-app-only program with no host access it produces nothing — reach for web tooling instead and don't try to force it.

## Reporting evidence

vuls output on its own is a version-match assertion; a triager needs the chain from that assertion to real, scoped risk:

- **The scan context:** the exact `scanMode`, the host (redacted to the in-scope asset), the scan date, and the dictionary fetch date — matches change as dictionaries update, so timestamps matter.
- **The specific package and version** vuls flagged, and the CVE(s) it mapped, with the enrichment that sets priority: KEV membership, and any Metasploit/exploit-db reference vuls attached.
- **The reachability proof** (Phase 4): that the service is actually running and listening where it shouldn't be, or that the vulnerable code path is loaded — the evidence that converts "version X is installed" into "this is exploitable here."
- **For a safe, authorized active validation:** the minimal PoC (version banner + the one benign confirming request), nothing destructive, and only where the rules of engagement allow it.
- **The fix and its proof:** the patched version, and ideally a `vuls report -diff-minus` snapshot after the owner patches, showing the CVE cleared.
- **Scope statement:** note that vuls accessed only the authorized host(s) over credentialed SSH, enumerated packages read-only, and that dictionary fetches and reporting stayed on infrastructure you control.

## References

- vuls (future-architect/vuls) — official repository and README — https://github.com/future-architect/vuls
- vuls docs — scan usage and flags — https://vuls.io/docs/en/usage-scan.html
- vuls docs — report usage, output formats and diff flags — https://vuls.io/docs/en/usage-report.html
- vuls docs — config.toml format (`[servers.*]`, dictionary sections, `scanMode`) — https://vuls.io/docs/en/config.toml.html
- vuls docs — automatic discovery (`vuls discover <CIDR>`) — https://vuls.io/docs/en/usage-automatic-discovery.html
- go-cve-dictionary (NVD/JVN → `cve.sqlite3`) — https://github.com/vulsio/go-cve-dictionary
- goval-dictionary (distro OVAL → `oval.sqlite3`) — https://github.com/vulsio/goval-dictionary
- gost (vendor security trackers → `gost.sqlite3`) — https://github.com/vulsio/gost
- go-kev (CISA KEV → `go-kev.sqlite3`) — https://github.com/vulsio/go-kev
- go-exploitdb (ExploitDB → `go-exploitdb.sqlite3`) — https://github.com/vulsio/go-exploitdb
- go-msfdb (CVE↔Metasploit → `go-msfdb.sqlite3`) — https://github.com/vulsio/go-msfdb
- go-cti (ATT&CK/CAPEC → `go-cti.sqlite3`) — https://github.com/vulsio/go-cti

*Research supplement added 2026-12-03, grounded in the vuls.io usage/config docs and the vulsio dictionary-tool repositories (model: claude-opus-4-8).*
