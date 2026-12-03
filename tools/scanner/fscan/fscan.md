---
name: "fscan"
categories:
  - blackarch-scanner
version: "v2.2.2.r0.g2ede41d"
homepage: "https://github.com/shadow1ng/fscan"
packaged-by: [blackarch, aur, nixpkgs]
blackarch-builddate: "2026-10-03"
build-system: go
license: MIT
meta-checked: "2026-11-09"
github-repo: "shadow1ng/fscan"
github-stars: 14758
github-pushed: "2026-10-01"
github-archived: false
github-issues: 14
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.9
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 186
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# fscan

> A Security Auditing Tool.

## What it's for

fscan (shadow1ng/fscan) is an all-in-one **internal-network** scanner: give it a CIDR and it discovers live hosts, port-scans them, fingerprints services, **brute-forces credentials**, and fires exploit/POC checks — all in one pass. It is the Go successor to the classic "intranet comprehensive scanning" workflow, rewritten for v2.x into a plugin architecture (`plugins/services`, `plugins/web`, `plugins/local`) with a Go SDK at `pkg/fscan`. Version 2.2.3 is current.

The critical thing to understand before the first run: **fscan is the opposite of a passive recon tool.** Left at its defaults (`-m all`), a single invocation runs alive-detection, a scan of ~150 built-in service ports with 600 threads, credential brute-force against every service it finds, *and* vulnerability POCs — including ones that can write files, create accounts, or execute code on a target. It is loud, it authenticates, and it exploits. That makes it enormously useful on an authorized internal engagement and enormously dangerous to point at anything you are not explicitly cleared to attack. Every section below is organized around keeping the blast radius inside the authorization.

Its home ground is the authorized internal pentest, red-team lateral movement, and bug-bounty programs that grant **internal/VPN scope** or where you have reached an internal network through a validated finding (SSRF, RCE foothold, exposed management plane). It is rarely the right tool against a plain external web-app program.

## Typical use cases

### Map an internal subnet without touching credentials

Discovery and port map only — no brute force, no exploits.

```
fscan -h 198.51.100.0/24 -nobr -nopoc -o recon.txt
```

Outcome: ICMP/ping alive-detection, then a TCP connect scan of the built-in `main` port list (~150 ports) across live hosts, with service identification. `-nobr` disables all credential brute-forcing and `-nopoc` disables the POC/vulnerability checks, so the run is pure reconnaissance. Results stream to `result.txt` by default; `-o recon.txt` overrides the filename.

### Target one protocol on known hosts

Scope a run to a single service module.

```
fscan -hf hosts.txt -m ssh -p 22 -nobr -o ssh-inventory.txt
```

Outcome: reads targets from `hosts.txt` (`-hf`), runs only the `ssh` module (`-m`) against port 22, and — with `-nobr` — just fingerprints the service rather than attempting logins. Drop `-nobr` only when credential testing is authorized. `-list-plugins` prints every module name, type and default port compiled into your build, which is the authoritative source for valid `-m` values.

### Web surface sweep against an in-scope app

Title, fingerprint and POC scan over HTTP(S).

```
fscan -u https://app.example.com -proxy http://127.0.0.1:8080 -o web.txt
```

Outcome: fetches the URL (`-u`; `-uf` takes a file of URLs), grabs title, fingerprints CMS/middleware/WAF, and runs web POCs. Routing through Burp (`-proxy`) logs every request fscan sends so you can audit and throttle it. Add `-cookie` for authenticated testing.

### Port-group scan scoped to databases

Use a named port group instead of the full list.

```
fscan -h 198.51.100.0/24 -p db -nobr -nopoc -o db-hosts.txt
```

Outcome: `-p` accepts the built-in groups `web`, `main`, `db`, `service`, `common`, and `all` (= `1-65535`) as well as explicit comma lists and ranges. `-p db` scans only the database-service ports (1433, 3306, 5432, 6379, 9200, 27017, …), a fast way to inventory one class of host before deciding what to test.

## Bug bounty workflow with fscan

fscan only belongs in a bounty engagement when the program's scope is **internal** — a VPN-access program, a cloud/infra target with RFC 1918 or dedicated ranges in scope, or a position you reached legitimately through an already-reported entry point. On a pure external web program it is the wrong tool and its brute-force defaults will get you banned. Assuming internal scope is in play, the workflow is about peeling back fscan's aggression one layer at a time.

### Phase 0 — Pin the scope and neuter the dangerous defaults

Before anything, write down the exact authorized ranges and the exact things you are *not* allowed to do (lockout-inducing brute force? destructive POCs? account creation?). Then build a target file and an exclude list so a typo cannot stray out of bounds:

```bash
printf '%s\n' '198.51.100.0/24' '203.0.113.10' > scope-hosts.txt   # authorized only
printf '%s\n' '198.51.100.1' '198.51.100.254' > exclude.txt         # gateways, jump hosts, fragile kit
```

fscan excludes with `-eh <hosts>` or `-ehf <file>`, and excludes ports with `-ep`. Use them every run. The single most important discipline point: **`-m all` runs brute-force and POCs by default.** For first contact, always start with `-nobr -nopoc` so the opening pass cannot lock an account or trip an exploit.

### Phase 1 — Alive detection and port map (read-only)

Establish what exists before authenticating to anything:

```bash
fscan -hf scope-hosts.txt -ehf exclude.txt -nobr -nopoc -o 1-portmap.txt
```

This gives you hosts, open ports and service identification — a map — with zero credential attempts and zero exploit traffic. If ICMP is filtered and hosts look dead, `-np` (disable ping) forces fscan to port-scan every address instead of skipping "down" hosts; `-ntp`/`-nsp` disable the TCP and subnet probes if those are noisy in the environment. To *only* enumerate live hosts, `-ao` (alive-only) stops after discovery.

### Phase 2 — Triage the map by value (still read-only)

Read `1-portmap.txt` and sort targets into classes before sending a single login:

- **Unauth-by-default services** — Redis, MongoDB, Memcached, Elasticsearch. fscan checks these for no-auth access without any brute force; they are the cleanest, lowest-risk wins.
- **Patch-gated vulns** — SMB on 445 (MS17-010 EternalBlue, SMBGhost / CVE-2020-0796). These are detectable read-only; *exploiting* them is a separate, usually-forbidden step.
- **Credentialed services** — SSH, RDP, SMB, the SQL family, FTP. These require brute force to probe further, which is where lockout risk lives (Phase 4).
- **Web apps** — hand these to the web module / your normal web tooling.

### Phase 3 — Unauthenticated checks (low risk, high value)

Run the modules that find misconfigurations *without* guessing passwords. Keep brute force off:

```bash
fscan -hf scope-hosts.txt -ehf exclude.txt -m redis -nobr -o 3-redis.txt
fscan -hf scope-hosts.txt -ehf exclude.txt -m mongodb -nobr -o 3-mongo.txt
```

An open Redis/Mongo/Elasticsearch with no authentication is a reportable finding on its own — capture it here, before touching any exploitation primitive.

### Phase 4 — Credential testing, only if authorized, rate-bounded

Brute force is the step most likely to cause harm. **Account lockout is a denial of service**, and many programs forbid it outright — check the rules, and if in doubt, don't. When it *is* authorized, scope it tightly: one service, a short curated wordlist, low concurrency, and a packet-rate cap.

```bash
fscan -hf scope-hosts.txt -m ssh -p 22 \
      -userf users.txt -pwdf pass-small.txt \
      -mt 5 -rate 50 -retry 1 -o 4-ssh-brute.txt
```

`-userf`/`-pwdf` supply your own lists (`-usera`/`-pwda` *append* to the built-in dictionaries — avoid, they balloon the attempt count); `-mt 5` caps per-module concurrency; `-rate 50` limits packets/sec; `-retry 1` avoids piling retries onto locked accounts. If you already have a credential or hash, skip guessing entirely: `-user`/`-pwd`, or `-hash` for NTLM pass-the-hash, or `-sshkey` for key auth — targeted single attempts, not a spray.

### Phase 5 — Vulnerability POCs on the scoped, live subset

Only after you know what is live and in-scope, and only with POCs authorized, enable them against a narrowed target set:

```bash
fscan -hf live-web.txt -nobr -full -num 10 -proxy http://127.0.0.1:8080 -o 5-poc.txt
```

`-full` runs the complete POC set (default is a reduced set); `-num 10` caps POC concurrency; the proxy logs every probe. Point POCs at the filtered list from Phase 1, never the raw apex range. **The exploitation primitives are a hard line:** the Redis write flags (`-rf`, `-rwp`/`-rwc`/`-rwf`, `-rs`), shellcode injection (`-sc`), and the reverse-shell/persistence options modify or take control of the target. On a bounty program, *demonstrating* a vuln almost never requires them — detection plus a benign PoC is the finding. Leave them off unless the program explicitly authorizes active exploitation.

### Phase 6 — Re-scan to confirm and to diff

fscan has no built-in snapshot-diff, so diff its output files yourself between runs (after a remediation, or on a re-test):

```bash
sort -u 1-portmap.txt > old.txt ; sort -u rescan.txt > new.txt
comm -13 old.txt new.txt > appeared.txt   # new hosts/ports/services since last run
comm -23 old.txt new.txt > gone.txt        # closed/remediated
```

`-f json` (or `csv`) gives structured output if you want to diff fields rather than lines; the default is `txt` to `result.txt`.

## Where the money is with fscan

fscan's payouts come from internal misconfiguration and weak-credential hygiene, not from clever single bugs. Priorities, with the feature that reaches each class and the authorization caveat that governs it:

| Priority | Finding class | fscan feature | Typical severity | Authorization note |
|---|---|---|---|---|
| 1 | Unauthenticated data stores (Redis/Mongo/Memcached/Elasticsearch) | per-module no-auth check, `-nobr` | High–Critical | Safe — detection only |
| 2 | Exposed internal service inventory / management planes | port map, `-m all -nobr -nopoc` | Info–Medium (enabler) | Safe |
| 3 | MS17-010 / SMBGhost on unpatched SMB | SMB POC detection | Critical | Detect only; do NOT exploit without sign-off |
| 4 | Weak/default credentials on SSH/RDP/SQL/FTP | brute modules, `-userf`/`-pwdf` | High–Critical | Lockout risk — needs explicit OK |
| 5 | Web app vulns via bundled POCs | web plugins, `-full`/`-pocpath` | Medium–High | POC scan OK; exploitation gated |
| 6 | Reused credentials across hosts (spray a known pair) | `-user`/`-pwd`/`-hash` | High | Targeted; safer than a spray |

The two best risk/reward rows are **#1 and #2**: unauthenticated data stores are genuine, reportable findings that require no credential guessing and no exploit, and a clean internal service map is the enabler every other finding hangs off. Rows 3–5 are where fscan's power lives but also where it can cause real harm — treat "detect" and "exploit" as different authorizations, and default to detect.

## Command recipes

Each recipe pairs a verified flag set with what to expect. Flags are confirmed against `common/flag.go` at v2.2.3.

```bash
# Safe recon: map a range, no brute, no POC
fscan -h 198.51.100.0/24 -nobr -nopoc -o portmap.txt
#   -> alive hosts + open ports + service ID only. Default scan is -m all; -nobr/-nopoc
#      strip the aggressive stages. Default output is result.txt; -o renames it.
```

```bash
# Target file + exclusions (keep a run inside scope)
fscan -hf scope-hosts.txt -ehf exclude.txt -ep 25,110 -nobr -nopoc -o map.txt
#   -> -hf reads targets; -eh/-ehf exclude hosts; -ep excludes ports. Use every run.
```

```bash
# Named port groups instead of the full list
fscan -h 198.51.100.0/24 -p web -nobr -nopoc
#   -> -p accepts web | main | db | service | common | all (=1-65535), plus comma
#      lists and ranges. 'main' (~150 ports) is the default when -p is omitted.
```

```bash
# Single module (see -list-plugins for valid names)
fscan -hf hosts.txt -m redis -nobr -o redis.txt
#   -> runs only the redis plugin. -m defaults to 'all'. -list-plugins prints every
#      module name/type/default-port compiled into your binary.
```

```bash
# Throttle an authorized brute-force
fscan -hf hosts.txt -m ssh -p 22 -userf u.txt -pwdf p.txt -mt 5 -rate 50 -retry 1
#   -> -userf/-pwdf = your lists; -usera/-pwda APPEND to built-ins (avoid). -mt caps
#      per-module concurrency (default 20); -rate caps packets/sec (0=unlimited);
#      -t is global thread count (default 600 — lower it for politeness).
```

```bash
# Use a known credential or hash instead of guessing
fscan -hf hosts.txt -m smb2 -user admin -hash <ntlm-hash> -nobr -o pth.txt
#   -> -hash does NTLM pass-the-hash; -user/-pwd a single pair; -sshkey for SSH keys.
#      A targeted single attempt avoids the lockout risk of a spray.
```

```bash
# Web scan through a logging proxy
fscan -uf urls.txt -cookie "session=..." -proxy http://127.0.0.1:8080 -wt 8 -o web.txt
#   -> -u/-uf targets; -cookie for auth; -proxy routes via Burp; -wt is the web
#      timeout (sec, default 5); -socks5 for a SOCKS proxy instead.
```

```bash
# Structured output for diffing / ingestion
fscan -hf hosts.txt -nobr -nopoc -f json -o map.json
#   -> -f takes txt (default) | json | csv. -no disables saving entirely; -silent
#      suppresses the banner/progress for clean piping; -nocolor drops ANSI codes.
```

```bash
# Rate/volume ceilings for a fragile environment
fscan -h 198.51.100.0/24 -t 100 -rate 100 -maxpkts 500000 -icmp-rate 0.5 -nobr -nopoc
#   -> -t lowers threads from 600; -rate caps pkts/sec; -maxpkts caps total packets
#      (0=off); -icmp-rate throttles ping (default 0.1). Use these on anything
#      that might fall over under load.
```

## Pitfalls, noise and scope discipline

fscan is one of the easiest tools in the kit to get yourself banned — or to cause real damage — with, because its defaults do things that are destructive on a bounty program:

- **`-m all` brute-forces and exploits by default.** The number-one mistake is running `fscan -h <range>` with no flags and assuming it is "just a scanner." It will attempt logins against every service and fire POCs. Always open with `-nobr -nopoc` and add aggression deliberately, stage by stage.
- **Credential brute force causes account lockouts = DoS.** Lockout is an availability impact and is forbidden on most programs. Even where allowed, cap it: short curated lists, `-mt` low, `-rate` set, `-retry 1`. Never point brute force at a domain controller or SSO without explicit, written authorization — one spray can lock out an organization.
- **600 default threads is a lot of traffic.** `-t 600` plus `-rate 0` (unlimited) will saturate links and knock over fragile internal kit (printers, IoT, legacy appliances). Lower `-t`, set `-rate`/`-maxpkts`, and keep gateways/jump hosts in `-ehf`.
- **The exploitation flags cross the line.** `-rf`/`-rwp`/`-rwc`/`-rwf`/`-rs` (Redis file/key/shell writes), `-sc` (shellcode), and the reverse-shell/persistence options *modify* or *control* the target. Demonstrating a finding on a bounty program virtually never needs them — detect, then write a benign PoC. Using them without sign-off can be a crime, not a finding.
- **Out-of-scope drift in a CIDR.** A `/16` in the prompt is thousands of hosts, many likely out of scope or shared infrastructure. Enumerate conservatively, keep an explicit allow-file (`-hf`) and exclude-file (`-ehf`), and never scan a range you cannot point to in the program's scope.
- **POCs are third-party and noisy.** The bundled POC set (and `-full`) sends known exploit signatures that WAFs and EDR flag instantly; expect to light up the blue team. Coordinate, or keep POCs to a scoped, authorized subset.
- **`result.txt` is appended/flushed in real time.** fscan writes as it goes and ends a TXT run with a summary of discovered web URLs. Don't reuse the same `-o` file across unrelated runs without rotating it, or you will mix evidence. Default is `result.txt` in the working directory.
- **It is an internal tool.** Against an external web-app program with no internal scope, fscan is the wrong choice and its defaults are a fast route to a ban. Confirm internal scope exists before you run it at all.

## Reporting evidence

fscan output alone is rarely the finding — the report is the validated issue it led you to, with a reproducible, scoped trail:

- **The exact command**, including `-m`, the target/exclude files, and every rate/thread cap you applied — so the triager sees the run was bounded and in-scope. State the date.
- **The service evidence** for the specific host:port — fscan's identification line plus an independent confirmation (a manual `redis-cli`/`curl`/client banner) proving the service and its state. A screenshot of the unauthenticated data store beats a log line.
- **For unauthenticated access:** minimal proof (one read-only command showing you reached data without credentials), with any sensitive content redacted.
- **For weak credentials:** that the pair works (one authenticated call), the credential redacted in the report body, and a note that testing used a bounded wordlist/rate and caused no lockout.
- **For a patch-gated vuln (MS17-010/SMBGhost):** the detection result and version/patch evidence — *not* an exploitation artifact, unless active exploitation was explicitly authorized.
- **Scope and impact statement:** the authorized ranges, that brute force (if used) was rate-limited and caused no lockout, and that no destructive/exploitation primitive was run. This pre-empts the "what did you do to our network" question that aggressive internal tooling always raises.

## References

- fscan (shadow1ng/fscan) — official repository — https://github.com/shadow1ng/fscan
- fscan README (Chinese, v2.2.3) — https://raw.githubusercontent.com/shadow1ng/fscan/main/README.md
- fscan README (English) — https://raw.githubusercontent.com/shadow1ng/fscan/main/README_EN.md
- fscan flag definitions (authoritative flag names/defaults) — `common/flag.go` — https://raw.githubusercontent.com/shadow1ng/fscan/main/common/flag.go
- fscan port groups and defaults — `common/config/constants.go` — https://raw.githubusercontent.com/shadow1ng/fscan/main/common/config/constants.go
- fscan global defaults (`DefaultScanMode`, `DefaultThreadNum`, `DefaultTimeout`) — `common/globals.go` — https://raw.githubusercontent.com/shadow1ng/fscan/main/common/globals.go
- fscan plugin architecture (services/web/local) — https://github.com/shadow1ng/fscan/tree/main/plugins

*Research supplement added 2026-12-03, grounded in the shadow1ng/fscan repository, README (v2.2.3), and verified source (`common/flag.go`, `common/config/constants.go`, `common/globals.go`) at https://github.com/shadow1ng/fscan (model: claude-opus-4-8).*
