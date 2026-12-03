---
name: "rustscan"
categories:
  - scanner
homepage: "https://github.com/RustScan/RustScan"
origin: "pentest-book"
recipe: "upstream"
packaged-by: [arch, nixpkgs]
build-system: rust
github-repo: "RustScan/RustScan"
github-stars: 20714
github-match: "exact"
gh-checked: "2026-11-13"
worth: 8.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-13"
license: "GPL-3.0"
last-refresh: "2026-12-03"
---

# rustscan

> Fast asynchronous port scanner that finds all 65k ports in seconds and hands them straight to nmap.

## What it's for

RustScan is a modern port scanner built for speed: it probes all 65,535 ports in seconds (3,000 ports per second by default) and then automatically pipes the open ports into nmap, so one command gives you rustscan's breadth plus nmap's service detection. The default speed is loud — it can trip IDS/IPS or get your IP blocked — so batch size and per-connection timeout flags throttle it down when stealth matters. A scripting engine (Python, Lua, shell) can react to discovered ports, for example auto-running SMB enumeration when port 445 answers. Hostnames, IPv6, CIDR blocks, and newline-separated target files are all accepted. It is not a service/version detector by itself: that part is done by the nmap it invokes.

## Typical use cases

### Full-port scan with automatic nmap handoff

One command for all 65k ports plus service enumeration.

```
rustscan -a 198.51.100.10
```

Outcome: all ports are probed, open ones print as `Open 198.51.100.10:443` lines, then nmap runs automatically (the default template is `nmap -vvv -p $PORTS -4 198.51.100.10`) against exactly the ports found. Note: RustScan's built-in default does **not** add `-Pn` — pass it yourself after `--` if the target drops pings.

### Check a specific set of ports

Fast verification of known or suspected service ports.

```
rustscan -a 198.51.100.10 -p 22,80,443
```

Outcome: only the listed ports are probed; each open port is reported and passed to the nmap stage.

### Scan a range in randomized order

Cover the low ports without an obvious sequential pattern.

```
rustscan -a 198.51.100.10 --range 1-1000 --scan-order Random
```

Outcome: ports 1-1000 are probed in random order (harder for pattern-matching defenses to fingerprint) and open ports are listed as normal.

### Throttle the scan for stealth

Slow down so fragile or watched targets survive the attention.

```
rustscan -a 198.51.100.10 -b 10 -T 5000
```

Outcome: ports are probed in batches of 10 with up to 5 seconds' wait per connection — much slower than the 3,000-ports/second default but far less likely to trigger rate-based defenses or crash a sensitive server.

### Control the nmap stage directly

Add version detection or scripts to the automatic follow-up scan.

```
rustscan -a 198.51.100.10 -- -sV -sC
```

Outcome: everything after `--` is passed verbatim to nmap, which runs its default invocation plus your flags (here service version detection and default scripts) on the ports rustscan found.

### Feed targets from a file or CIDR

Scale the same scan across many hosts.

```
rustscan -a 'targets.txt'
```

Outcome: rustscan reads newline-separated targets (IPs, hostnames, or CIDR blocks) from the file and scans each in turn; `-a 198.51.100.0/30` does the same for a range given inline.

No corpus evidence — derived from upstream documentation (RustScan v2.4.1).

## Bug bounty workflow with rustscan

The single most important fact about RustScan on an authorized program is the mirror image of a passive tool's: **RustScan is loud, active, and touches the target on every port.** At its defaults it opens connections at a batch size of 4500 with a 1500 ms per-port timeout, racing through 65,535 ports. That has consequences that shape the whole workflow:

1. **Every scan is live traffic against the scope.** Unlike archive-mining recon, there is no "passive" phase here — the moment you press enter you are sending tens of thousands of SYNs. Scope and rate discipline apply from the very first command, not downstream.
2. **The defaults will trip defenses.** The marketing line ("all 65k ports in seconds") is literally a port-flood. On a watched or fragile target it trips IDS/IPS, gets your source IP firewalled, or knocks over a thin service. Throttling (`-b`, `-t`, `--tries`, `--ulimit`, `--interval`) is not optional on bounty targets — it is the price of staying unblocked and in-scope.
3. **Many programs restrict or forbid network port scanning.** A large share of web bug-bounty scopes are *web assets only*, explicitly disallow volumetric scanning, or cap request rate. Read the program policy before you scan anything. A port sweep of an out-of-scope or CDN-fronted host is both useless (you fingerprint Cloudflare, not the target) and a policy violation.

### Phase 0 — Scope and authorize the run before you launch it

RustScan happily scans whatever `-a` resolves to, including shared CDN edges and out-of-scope siblings. Decide the target set first, and prove it is in scope and resolves to target-owned IPs:

```bash
# resolve in-scope hostnames to the IPs you will actually scan
dnsx -l scope-hosts.txt -a -resp-only -silent | sort -u > scope-ips.txt

# carve out anything you must not touch (shared infra, explicitly excluded ranges)
# RustScan takes exclusions directly:
rustscan -a 198.51.100.0/24 -x 198.51.100.53,198.51.100.0/28 --greppable
```

Confirm the IPs are not fronted by a CDN/WAF (scanning Cloudflare/Akamai ranges is out-of-scope noise). If the program lists apexes only, enumerate subdomains first and resolve them — RustScan scans hosts, it does not discover them.

Set sane defaults once in `~/.rustscan.toml` so you are not re-typing throttles (CLI flags override the file):

```toml
# ~/.rustscan.toml  — conservative bounty defaults
addresses = []
ports     = []
greppable = false
accessible = false
batch_size = 1500        # well under the 4500 default; also stays under typical ulimit
timeout   = 2000         # ms; raise for distant/slow hosts
tries     = 1
scan_order = "Serial"
# command is the nmap tail appended after the port discovery stage
command   = ["-sV", "-sC"]
```

### Phase 1 — Broad discovery sweep (greppable, throttled)

Get the open-port inventory across the scope in a parse-friendly form, with the port-flood dialed down and `nmap` suppressed for now (`-g` prints ports only and skips the nmap stage):

```bash
rustscan -a scope-ips.txt --greppable --ulimit 5000 -b 1500 -t 2000 \
         --scan-order Random > open-ports.txt
#   -> one line per host:  198.51.100.10 -> [22,80,443,8080,9200]
```

`-g`/`--greppable` is the switch that turns RustScan into a feeder for the rest of your pipeline: no colored banners, no automatic nmap, just `ip -> [ports]`. `--ulimit 5000` raises the file-descriptor ceiling so your batch size isn't silently clamped (batch size cannot exceed the OS ulimit — this is the #1 reason scans run slower than expected). `--scan-order Random` avoids a tidy sequential fingerprint.

### Phase 2 — Normalize and scope-filter the inventory

Flatten the `ip -> [ports]` lines into `ip:port` pairs and keep only in-scope hosts before you do anything active:

```bash
# flatten  "198.51.100.10 -> [22,80,443]"  into  198.51.100.10:22 ...
awk -F' -> ' '{gsub(/[][]/,"",$2); n=split($2,p,","); for(i=1;i<=n;i++) print $1":"p[i]}' \
    open-ports.txt | sort -u > sockets.txt

# guard: drop anything that isn't an in-scope IP
grep -Ff scope-ips.txt sockets.txt > scoped-sockets.txt
```

### Phase 3 — Triage by value (what each open port is worth)

Sort the open ports by what they usually mean before spending request budget on them:

```bash
# web-ish ports worth handing to an HTTP prober
grep -E ':(80|81|443|591|2082|2087|3000|4443|5000|7001|8000|8008|8080|8081|8443|8888|9000|9200|9443)$' \
     scoped-sockets.txt > web-sockets.txt

# data stores / admin surfaces that should rarely face the internet — high signal
grep -E ':(1433|1521|3306|3389|5432|5900|5984|6379|7474|9200|9300|11211|27017|27018)$' \
     scoped-sockets.txt > exposed-services.txt
```

An exposed database (`3306`, `5432`, `6379`, `27017`, `9200`) or a remote-admin port (`3389`, `5900`) on an in-scope host is the highest-value RustScan lead — it is often a direct finding, not just an enabler.

### Phase 4 — First contact: service/version detection on the scoped subset

Now resolve *what* is listening, on exactly the ports you found, at a controlled volume. Either let RustScan drive nmap on a single host, or hand the socket list to focused tooling:

```bash
# RustScan -> nmap service+script scan on the discovered ports of one host
rustscan -a 198.51.100.10 -b 1500 -t 2000 -- -sV -sC -Pn
#   -> everything after `--` is appended to nmap's call; RustScan supplies the -p port list.

# HTTP liveness/fingerprint on the web ports, rate-limited
httpx -l web-sockets.txt -silent -rl 20 -title -tech-detect -status-code -o live-web.txt
```

`-rl 20` keeps httpx program-polite; adjust to the program's stated limit (many want ≤ 5–10 rps).

### Phase 5 — Targeted active testing on the scoped, live subset

Feed only the filtered, live, in-scope services into deeper tooling — never re-blast the whole range:

```bash
# version-specific checks on live web services, capped severity and rate
nuclei -l live-web.txt -severity medium,high,critical -rate-limit 20 -c 10

# auto-react to specific ports with the scripting engine (see recipes) instead of manual follow-up
rustscan -a 198.51.100.10 --scripts custom
```

### Phase 6 — Diff snapshots for newly-opened ports

A port inventory is a time series. Re-run the greppable sweep on a cadence and diff — a newly-opened port is fresh, least-reviewed surface (a just-shipped service, a debug port left open during a deploy):

```bash
rustscan -a scope-ips.txt --greppable -b 1500 > ports-$(date +%F).txt
diff <(sort -u ports-2026-11-01.txt) <(sort -u ports-2026-12-03.txt)
#   -> added lines/ports = new listeners to investigate first
```

## Where the money is with rustscan

RustScan's job is discovery; the payouts come from the services it exposes. Priorities, with the RustScan feature that reaches each class and the realistic dupe risk (port scanning is heavily automated, so standard web ports dupe fast — your edge is the odd port and the forgotten host):

| Priority | Finding class | RustScan feature that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Internet-exposed database / cache (MySQL, Postgres, Redis, Mongo, Elastic) | full-port sweep + Phase 3 service grep | High–Critical | Low–Medium — few hunters scan all 65k |
| 2 | Web app on a **non-standard port** (`:8443`, `:9000`, `:7001`…) the 80/443 crowd misses | full-range `-r 1-65535` + `-g` → httpx | Medium–High | Low — the single best RustScan edge |
| 3 | Exposed admin/remote surfaces (RDP 3389, VNC 5900, Jenkins, actuator) | Phase 3 grep → nmap `-sC` | High | Medium |
| 4 | Forgotten dev/staging services on odd ports | `--scan-order Random` full sweep, snapshot diff | Medium–High | Low |
| 5 | Version-vulnerable service pinned by the nmap stage | `-- -sV -sC` handoff | Medium–High | Medium |
| 6 | Newly-opened port on a revisited target | Phase 6 greppable diff | Varies | Low |
| 7 | Default-credential / unauth panels behind an open port | `--scripts custom` auto-trigger | High | Medium |
| 8 | Pure open-port inventory feeding manual testing | `-g`, `-a file` | Info (enabler) | — |

The two rows with the best risk/reward are #1 and #2: an exposed data store is frequently a direct critical, and a web application living on a non-standard port is the surface that the "httpx over 80/443" automation never sees — RustScan's whole-range sweep is exactly what surfaces it. That is where a full-port scan earns its noise.

## Command recipes

Each block pairs a command with what you should see and the setting that keeps it program-safe. Flag names and defaults are verified against RustScan v2.4.1 source (`src/input.rs`).

```bash
# Full 65k sweep, greppable, throttled for a bounty target
rustscan -a 198.51.100.10 --greppable --ulimit 5000 -b 1500 -t 2000
#   -> "198.51.100.10 -> [22,80,443]". -g suppresses the nmap stage and banners.
#      Default range is 1-65535 when neither -p nor -r is given.
```

```bash
# Specific ports or ranges (ports and range are mutually exclusive)
rustscan -a 198.51.100.10 -p 22,80,443,8080
rustscan -a 198.51.100.10 -r 1-1024,8000-8100
#   -> -p takes a comma list; -r takes comma-separated start-end pairs.
```

```bash
# Throttle hard for a fragile / watched host
rustscan -a 198.51.100.10 -b 10 -t 5000 --tries 1 --interval 50
#   -> batches of 10, 5 s per-port timeout, one try each, 50 ms gap between ports.
#      Defaults are -b 4500 / -t 1500 / --tries 1 / --interval 0 — far louder.
```

```bash
# Raise the file-descriptor ceiling so batch size isn't clamped
rustscan -a 198.51.100.10 --ulimit 5000 -b 4500
#   -> batch_size cannot exceed the OS ulimit; -u/--ulimit lifts it (Unix only).
#      If scans feel slow/truncated, this is almost always why.
```

```bash
# Hand the discovered ports to nmap with your own flags (after --)
rustscan -a 198.51.100.10 -- -sV -sC -Pn -oA host-scan
#   -> RustScan runs its default template then appends your args; it supplies -p $PORTS.
#      RustScan's own default template is `nmap -vvv -p {{port}} -{{ipversion}} {{ip}}`
#      (no -Pn), so add -Pn yourself when the host blocks pings.
```

```bash
# Randomized order + exclusions across a CIDR
rustscan -a 198.51.100.0/24 --scan-order Random -x 198.51.100.53 -e 9100 --greppable
#   -> scans the /24 in random port order, skips host .53 (-x/--exclude-addresses)
#      and port 9100 (-e/--exclude-ports). Keeps you off carve-outs mid-sweep.
```

```bash
# UDP mode (slower, noisier — scope a short port list)
rustscan -a 198.51.100.10 --udp -p 53,123,161,500,1900
#   -> --udp switches to UDP probing; pin a small -p list, never the full range.
```

```bash
# Targets from a file; one line per IP / host / CIDR
rustscan -a targets.txt --greppable -b 1500 --no-banner > open-ports.txt
#   -> -a accepts a filename; --no-banner drops the ASCII art for clean logs.
```

```bash
# Custom DNS resolver and config isolation for a specific engagement
rustscan -a scope-hosts.txt --resolver 198.51.100.2 --config-path ./engagement.toml -g
#   -> --resolver sets the DNS server(s) used to resolve hostnames;
#      -c/--config-path points at a per-engagement config instead of ~/.rustscan.toml.
#      -n/--no-config ignores config files entirely.
```

```bash
# Scripting engine: auto-react to an open port
rustscan -a 198.51.100.10 --scripts custom
#   -> --scripts {none|default|custom}. "default" runs the bundled nmap template;
#      "none" prints ports and stops; "custom" runs scripts from ~/.rustscan_scripts.toml.
```

The scripting engine reads `~/.rustscan_scripts.toml` (tags select which scripts run) and script files carry a header comment with `tags`, `trigger_port`, and a `call_format` such as `python3 {{script}} {{ip}} {{port}}` — so a script tagged for port 445 fires SMB enumeration only when 445 is found. Supported interpreters per upstream: Python, Shell, and Perl (the README also lists Lua). Keep custom scripts throttled — they run live against the target too.

## Pitfalls, noise and scope discipline

RustScan's defaults are tuned for speed, not for staying in-scope or unblocked. The failure modes:

- **Running the defaults at a bounty target.** `-b 4500 -t 1500` across 65k ports is a flood. It trips IDS/IPS, gets the source IP firewalled, and can knock over thin services — ending your access and possibly violating the program's rate policy. Throttle (`-b`, `-t`, `--interval`) on anything you don't own.
- **Scanning out-of-scope or CDN-fronted hosts.** `-a apex/24` and loose target files pull in sibling hosts, shared infra, and CDN edges. Scanning a Cloudflare/Akamai range is both a scope violation and a waste — you fingerprint the CDN, not the target. Resolve and filter to target-owned IPs first; use `-x`/`--exclude-addresses` for carve-outs.
- **Port scanning a program that forbids it.** Many web bounty scopes are asset-restricted or explicitly disallow volumetric/port scanning. Read the policy before the first `rustscan`. "I only ran a scanner" is not a defense against an out-of-scope-activity rejection.
- **Batch size silently clamped by ulimit.** If a scan is far slower or thinner than expected, the OS file-descriptor limit is throttling your batch. Raise it with `--ulimit` (Unix) rather than assuming the host is slow.
- **Treating an open port as a finding.** A port answering a SYN is not a vulnerability. RustScan proves a listener exists; the finding is what the service *is* and what it exposes. Always attach the nmap/httpx service evidence, not just the `Open` line.
- **Assuming `-Pn` is applied.** RustScan's default nmap template has no `-Pn`; if the host drops pings, nmap's own host-discovery can mark it down. Pass `-Pn` yourself after `--`.
- **Firewalls that tarpit or fake-open.** Rate-limiting firewalls can make every port look filtered, or an IPS can report thousands of false "open" ports. Cross-check surprising results with a slow confirmation scan before reporting.

## Reporting evidence

RustScan is a discovery enabler, so the report is almost never "rustscan output" — it is the validated service finding it led to, with a reproducible trail from scan to proof:

- **The exact RustScan command**, including `-a` target, `-p`/`-r`, and the throttle flags (`-b`, `-t`, `--ulimit`), so the triager can reproduce the discovery at the same (safe) volume. State the run date — open ports change over time.
- **The open-port evidence** — the greppable `ip -> [ports]` line or the `Open IP:PORT` output identifying the listener.
- **The service confirmation** — the nmap `-sV -sC` or httpx request/response identifying the product and version behind the port. This is what turns an open port into a service finding.
- **The impact proof** for the specific class: for an exposed datastore, a minimal unauthenticated connection proving reachability (no data exfiltration beyond a version banner); for an admin panel, the login/version page; for a vulnerable version, the matched evidence. Keep it minimal and in-scope.
- **Scope statement:** note the target IPs were confirmed in-scope and target-owned (not CDN), that scanning was permitted by program policy, and the rate/volume you used — pre-empts the "how much traffic did you send" question that an active scan invites.

## References

- RustScan — official repository and README — https://github.com/RustScan/RustScan
- RustScan CLI definition (flags, defaults: `batch_size=4500`, `timeout=1500`, `tries=1`, `scan_order=serial`, `scripts=default`) — https://raw.githubusercontent.com/RustScan/RustScan/master/src/input.rs
- RustScan default nmap template & scripting (`src/scripts/mod.rs`: `call_format = "nmap -vvv -p {{port}} -{{ipversion}} {{ip}}"`) — https://raw.githubusercontent.com/RustScan/RustScan/master/src/scripts/mod.rs
- RustScan output format (`src/scanner/mod.rs` `Open {socket}`; `src/main.rs` greppable `{ip} -> [{ports}]`) — https://raw.githubusercontent.com/RustScan/RustScan/master/src/main.rs
- RustScan version 2.4.1 (`Cargo.toml`) — https://raw.githubusercontent.com/RustScan/RustScan/master/Cargo.toml
- RustScan wiki — Usage — https://github.com/RustScan/RustScan/wiki/Usage
- RustScan wiki — Config File (`~/.rustscan.toml`) — https://github.com/RustScan/RustScan/wiki/Config-File
- RustScan wiki — Scripting Engine (`~/.rustscan_scripts.toml`) — https://github.com/RustScan/RustScan/wiki/RustScan-Scripting-Engine
- nmap — service/version detection and NSE invoked by the handoff — https://nmap.org/book/man.html
- httpx (ProjectDiscovery) — HTTP probing with rate limiting — https://github.com/projectdiscovery/httpx
- dnsx (ProjectDiscovery) — resolve in-scope hostnames to IPs — https://github.com/projectdiscovery/dnsx
- nuclei (ProjectDiscovery) — templated scanning with `-rate-limit` — https://github.com/projectdiscovery/nuclei

*Research supplement added 2026-12-03, grounded in the RustScan v2.4.1 repository and verified source (`src/input.rs`, `src/scripts/mod.rs`, `src/scanner/mod.rs`, `src/main.rs`, `Cargo.toml`) plus the project wiki at https://github.com/RustScan/RustScan (model: claude-opus-4-8).*
