---
technology: "SOCKS proxy (SOCKS4/5)"
kind: bug-bounty-methodology
audience: ai-agent
family: network-services
version: 1.1
layer: "Circuit-level relay (RFC 1928/1929; TCP CONNECT/BIND, UDP ASSOCIATE; default port 1080)"
status: "upstream-only — bucket-2 new-unit, zero corpus evidence by design"
source: "enrichment pass 2026-12-03 — expanded to the FastAPI methodology standard; grounded in RFC 1928/1929, nmap nsedoc, and primary advisories (see References)"
last-refresh: 2026-12-03
ht-source:
  - "rewritten from HackTricks (src/network-services-pentesting/1080-pentesting-socks.md), CC BY-NC 4.0, accessed 2026-11-13"
provenance: "upstream-only: rewritten from HackTricks per the third-party-reference rule; NSE script names/arguments verified against nmap.org nsedoc (socks-brute, socks-open-proxy), handshake bytes against RFC 1928/1929, and the 3proxy configuration shape against the 3proxy upstream README plus the tools vault 3proxy note. Dante treated at banner level only — its current upstream documentation pages were not retrievable this pass, so no Dante-specific defaults are asserted. Zero corpus evidence by design (new-unit wave 3, 2026-11-13). Enrichment 2026-12-03: expanded to the FastAPI methodology standard (triage table, deepened phases with expected-output and decision points, VULNERABLE/SECURE config pairs, verified CVE quick table, coverage closeout, References). Grounded against RFC 1928 (method/CMD/ATYP/REP bytes, IANA SOCKS reply-code registry), RFC 1929 (username/password sub-negotiation), nmap nsedoc (socks-open-proxy, socks-brute), Dante sockd.conf/danted.conf man pages (clientmethod/socksmethod defaults), curl advisory CVE-2023-38545, VulnCheck/OpenCVE CVE-2026-109438 (3proxy SOCKS4 uninitialized-stack disclosure), Wiz/NVD CVE-2025-34451 (proxychains-ng config parsing overflow), and MikroTik/Cloudflare Mēris reporting. Dante defaults now asserted from the man pages were previously withheld; this corrects that gap."
---

# SOCKS (1080) — enumeration and pivoting

Target model: a SOCKS4/5 listener, default port 1080/tcp. SOCKS relays a
client's connection to a destination through the proxy: method
negotiation first (RFC 1928), then TCP `CONNECT`, `BIND`, or UDP
ASSOCIATE, with RFC 1929 username/password as an optional sub-negotiation.
Two facts drive every finding here: **authentication is optional in the
protocol**, and **the proxy chooses which destinations it will reach** —
so the two questions for any listener are "does it want credentials?"
and "will it connect inward?" A SOCKS listener that answers both
wrong-way is a full network pivot, the exact property that makes SOCKS
the standard post-exploitation relay (and why a SOCKS daemon found on a
host you did not install it on is itself an incident indicator —
red-team tooling and commodity malware both drop them). Compare
[[turn-bug-bounty|TURN relay]] (the WebRTC world's
authenticated equivalent) and [[http-proxy]]/[[squid]] for the
HTTP-layer version of the same pivot.

`socks5h` / `--socks5-hostname` is a client convention worth internalizing:
it asks the proxy to resolve the hostname remotely. Plain `socks5`
resolves locally — which leaks your query to the local resolver and can
split behavior (internal names only resolving on the proxy side).

**Audience and discipline.** This is a reference for operators working
under written authorization who respect the engagement's rules. Every
technique below is single-request or low-volume and evidence-oriented.
A SOCKS relay *is* a live network service and *is* someone's egress path:
brute force, relayed scanning, and egress abuse are all noisy and all
real actions against real infrastructure. Keep concurrency conservative,
gate anything state-changing or outward-reaching on explicit scope, and
prove a pivot with one request rather than a sweep. The protocol makes
total compromise cheap to demonstrate; that is exactly why you stop at
proof.

## Where the money is (triage priority)

The whole report value of a SOCKS listener collapses onto the two
questions above. Rank what you find by *what the relay reaches*, not by
how exotic the technique was.

| Priority | Finding class | Shape on the wire | Typical severity |
|---|---|---|---|
| 1 | Open relay with **inward** reach (full pivot) | no-auth (`\x05\x00`) + `CONNECT` to an RFC 1918 / internal host returns REP `\x00` | Critical |
| 2 | Open relay reaching **cloud metadata** | no-auth + `CONNECT 169.254.169.254:80` succeeds → IAM/role credentials one hop away | Critical |
| 3 | Open relay, **outward** only (anonymization abuse) | no-auth + internet egress; the host's IP shows up in third-party abuse | Medium–High |
| 4 | Weak / default credentials (RFC 1929) | `\x05\x02` then `socks-brute`/hydra find a valid pair | High (+ whatever the pivot then reaches) |
| 5 | Unexplained SOCKS daemon on a server | a listener you did not install, odd port, odd config | High — incident indicator, escalate per RoE |
| 6 | Proxy-header / NAT / version-split quirks | SOCKS4 open but SOCKS5 closed; `-Ne` NAT info-leak (CVE-2026-109438) | Low–Medium |
| 7 | DNS-leak / resolution split | `socks5` (local) vs `socks5h` (remote) diverge; internal names only resolve proxy-side | Low–Info (recon value) |

Phase 1 answers "open?", Phase 2 answers "credentialed?", Phase 3 turns a
yes into priorities 1–3 with one request each, and Phase 4 tells you
which implementation's defaults you are standing on. Work them in order
on a fresh listener.

## Phase 1 — Method enumeration (is it open?)

**Precondition:** a reachable TCP listener you are authorized to test
(confirm the port is in scope before you touch it). Establish a baseline
first — a bare TCP connect tells you the socket is alive before you
interpret any protocol bytes.

The three-byte raw handshake is the ground truth; one byte of method
offered, no-auth:

```bash
printf '\x05\x01\x00' | nc -nv 198.51.100.10 1080 | xxd
```

`\x05\x01\x00` is: VER=5, NMETHODS=1, METHOD=0x00 (NO AUTHENTICATION).
Pipe through `xxd` (or `hexdump -C`) so you read the reply as bytes, not
as a terminal mangles them.

Reply meanings per RFC 1928 (the server answers with VER + the single
method it selected):

- `\x05\x00` = NO AUTHENTICATION REQUIRED — open relay unless destination
  rules stop you. **Decision point:** go straight to Phase 3 and test reach.
- `\x05\x02` = USERNAME/PASSWORD required (RFC 1929 sub-negotiation
  follows). **Decision point:** go to Phase 2.
- `\x05\xff` = NO ACCEPTABLE METHODS for what you offered. Do not conclude
  "closed" — re-offer with more methods before deciding:

```bash
# offer no-auth AND username/password (NMETHODS=2: 0x00, 0x02)
printf '\x05\x02\x00\x02' | nc -nv 198.51.100.10 1080 | xxd
```

A server that answered `\x05\xff` to no-auth but `\x05\x02` here wants
credentials; one that still says `\x05\xff` may require GSSAPI (0x01) or a
vendor method — record the exact method byte it *does* accept, because
that is the auth posture you are reporting.

**SOCKS4 in the same breath.** SOCKS4 has no method negotiation — the
first message is already a CONNECT request (VER=4, CD=1, 2-byte port,
4-byte IPv4, userid, null). A daemon can accept SOCKS4 while rejecting
SOCKS5, so test both. A SOCKS4 CONNECT to `example.com:80` via the 4a
hostname convention (DSTIP `0.0.0.1`, hostname after the userid null):

```bash
# SOCKS4a CONNECT example.com:80 — VER4 CD1 port=80 ip=0.0.0.1 userid="" \0 host \0
printf '\x04\x01\x00\x50\x00\x00\x00\x01\x00example.com\x00' \
  | nc -nv 198.51.100.10 1080 | xxd
```

SOCKS4 replies start with a null VN byte then CD: `0x5A` (90) = request
granted, `0x5B` (91) = rejected/failed, `0x5C`/`0x5D` = identd failures.
A `0x5A` here is already an open-relay-with-outward-reach finding.

Nmap packages the same questions:

```bash
nmap -p 1080 -sV 198.51.100.10
nmap --script socks-open-proxy -p 1080 198.51.100.10
```

`socks-open-proxy` (categories default/safe) attempts socks4 **and**
socks5 payloads and reports an open proxy when it receives a
Request-Granted response — by default it tries to reach
`www.google.com:80`; override with `--script-args proxy.url=<host>,proxy.pattern=<pattern>`
so the verdict reflects *your* egress/segmentation question rather than
general internet reachability. (`socks-open-proxy`'s portrule, like
`socks-brute`'s, also fires on 9050/tcp and services named
`socks`/`socks5`/`tor-socks`, so point it explicitly where you mean to.)
A socks4-open/socks5-closed split is common on old daemons and worth
recording for the report.

**Expected output (open, no-auth):**

```
PORT     STATE SERVICE
1080/tcp open  socks5
| socks-open-proxy:
|   status: open
|_  versions: socks4, socks5
```

**Evidence to capture:** the raw hex of the method-selection reply
(`\x05\x00` vs `\x05\x02` vs `\x05\xff`), the SOCKS4 CD byte if you
tested it, the nmap `socks-open-proxy` verdict with the `proxy.url` you
chose, and the banner/version from `-sV`. That hex is your ground-truth
artifact — a screenshot of `curl` succeeding can be argued with; the
server's own `\x05\x00` cannot.

## Phase 2 — Credential attacks (when Phase 1 said `\x05\x02`)

**Precondition:** Phase 1 returned `\x05\x02` (RFC 1929 wanted). The
sub-negotiation is its own tiny protocol: client sends VER=`0x01`
(this is the *auth* version, not the SOCKS version), ULEN, username,
PLEN, password; the server replies `0x01 0x00` on success and
`0x01` + any non-zero byte on failure, then closes the connection. A
successful pair is the credential finding; it is also the key to Phase 3.

```bash
nmap --script socks-brute -p 1080 198.51.100.10
nmap --script socks-brute --script-args userdb=users.txt,passdb=rockyou.txt,unpwdb.timelimit=30m -p 1080 198.51.100.10
hydra -L users.txt -P passwords.txt -s 1080 -t 16 198.51.100.10 socks5
```

`socks-brute` takes the standard unpwdb/brute library arguments (userdb,
passdb, timelimit, threads, delays) and reports valid pairs; hydra's
socks5 module does the same with its own pacing.

**Expected output (hit):**

```
| socks-brute:
|   Accounts:
|_    admin:admin - Valid credentials
```

**Decision point:** a valid pair → Phase 3, authenticated. No pair after
a *short, targeted* list → record "auth required, common creds not
found" and stop; this is not where you spend the engagement's budget.

**Scope discipline (read before you run the second command above).**
These are online attacks against a live listener, not offline hash
cracking:

- Prefer a short, targeted list (vendor defaults, `admin:admin`,
  product-specific pairs) over `rockyou`. The `rockyou` example above is
  shown with an explicit `timelimit` precisely because unbounded is the
  wrong default.
- Keep concurrency low (`-t 16` is already generous for a relay you do
  not want to knock over). Watch for lockout and alerting; a SOCKS daemon
  fronting a sensitive segment is likely monitored.
- Heavy guessing belongs in the report only when the program explicitly
  covers it. "No rate limit on the auth sub-negotiation" is itself a
  reportable amplifier — note it with a handful of attempts rather than
  proving it with a flood.

**Evidence to capture:** the valid pair (redacted as the program
requires), the tool invocation and list used, and the response timing/
lockout behavior you observed. Do not stuff credentials at volume to
"confirm" — one successful auth round-trip is the proof.

## Phase 3 — Validate and pivot

**Precondition:** Phase 1 said open, or Phase 2 gave you a pair. This is
where "open relay" becomes a severity. The order matters: egress first
(cheap, low-impact), then *inward*, which is the finding — and the inward
test is a single `CONNECT`, not a scan.

### 3.1 Egress (does the proxy reach the internet at all?)

```bash
curl --socks5-hostname 198.51.100.10:1080 https://ifconfig.me
# -> the proxy host's public IP, not yours = outward reach confirmed
curl --socks5-hostname user:pass@198.51.100.10:1080 https://ifconfig.me
```

Seeing the proxy's IP (not your own) back from `ifconfig.me` is
priority-3 (anonymization abuse) confirmed with one request. Stop there
for egress — do not relay bulk traffic through it.

### 3.2 Inward reach (the finding) — one raw CONNECT

The highest-value test is a single SOCKS5 `CONNECT` to an internal
address, read at the byte level so the REP code tells you exactly what
the relay's ruleset permits. After the `\x05\x00` from Phase 1, send the
request `VER CMD RSV ATYP ADDR PORT`. For `CONNECT` (CMD=0x01) to
`10.0.0.5:3389` (ATYP=0x01 IPv4):

```bash
# \x05\x01\x00  selected no-auth    then
# \x05\x01\x00\x01  VER CONNECT RSV IPv4
# \x0a\x00\x00\x05  10.0.0.5        \x0d\x3b  port 3389
printf '\x05\x01\x00\x05\x01\x00\x01\x0a\x00\x00\x05\x0d\x3b' \
  | nc -nv 198.51.100.10 1080 | xxd
```

The reply's second byte is REP (per the IANA SOCKS reply-code registry,
RFC 1928):

| REP | Meaning | What it tells you |
|---|---|---|
| `0x00` | succeeded | **Inward reach — the pivot.** The relay connected to an internal host. Priority 1. |
| `0x02` | connection not allowed by ruleset | Relay is scoped/ACL'd — it *could* reach but policy forbids this destination. Note the ACL. |
| `0x03` | network unreachable | No route from the proxy to that network. |
| `0x04` | host unreachable | Route exists, host down/filtered. |
| `0x05` | connection refused | **The relay reached the host** and the port was closed/refused — still proves reach. |
| `0x07` | command not supported | `CONNECT`/`BIND`/`UDP ASSOCIATE` disabled. |

**Decision point:** `0x00` or `0x05` against an internal address is the
money finding — the proxy's vantage point *is* the target's inside
position. `0x02` is a more defensible posture worth documenting as the
ACL it is. A `0x00` to `169.254.169.254:80` is priority 2: the relay can
reach cloud instance metadata, and IAM/role credentials are one HTTP
request away — demonstrate reach with the CONNECT, then coordinate the
credential-retrieval step explicitly under scope rather than harvesting
by reflex.

### 3.3 Relayed enumeration (only when a wider map is in scope)

```bash
proxychains4 -q nmap -sT -Pn --top-ports 200 10.0.0.x
```

Full TCP-connect scanning through proxychains (`-sT` only; SYN scans
cannot traverse a circuit proxy — the proxy completes the handshake, so
there is no half-open to send) or simply pointing every TCP tool you own
at the SOCKS listener via its proxy settings. The proxy's vantage point
is the target's inside position: enumerate the ranges reachable *from the
proxy host*, not just single hosts.

Scope discipline: a relayed `nmap` is a scan of someone's internal
network routed through their own device. Enumerate the segment only when
the engagement authorizes internal discovery; otherwise the single
`CONNECT` in 3.2 is sufficient proof of pivot, and a top-200 sweep of one
host you already named is a controlled demonstration, not a sweep of the
range. `socks5h`/`--socks5-hostname` (remote resolution) is the right
default through a pivot: resolving internal names locally both fails and
leaks the query to your own resolver.

**Evidence to capture:** the egress IP from 3.1; the raw CONNECT request
and the REP byte from 3.2 for the one internal destination you proved;
the exact internal host/port you reached and nothing beyond it. For a
pivot finding, one annotated hex round-trip ("CONNECT 10.0.0.5:3389 →
REP 0x00, reached") outweighs any amount of relayed scan output and keeps
your blast radius honest.

## Phase 4 — Know the implementations you will meet

The banner narrows the question from "what does this relay do" to "what
are *this daemon's* defaults, and did the operator change them". Treat
these as config-level failure modes: **check the config, not the
banner** — the same binary spans wide-open to locked-down.

### 4.1 3proxy — the tiny multi-protocol relay

HTTP/HTTPS CONNECT, SOCKS4/5, portmapping, SNI proxy in one binary, with
a plain-text config. A minimal config that turns any host into a dual
listener is literally:

```text
log
nserver 8.8.8.8
nscache 65536
proxy -p3128
socks -p1080
```

With no `auth`/`users` directives above it, those listeners are
unauthenticated relays. The failure mode is ordering: directives in
3proxy apply to the listeners declared *after* them, so an `auth`/`users`
block placed below `socks -p1080` never protects it.

```text
# VULNERABLE — socks listener declared before any auth: open relay
nserver 8.8.8.8
socks -p1080
auth strong
users operator:CL:secret      # too late; applies to nothing after it

# SECURE — auth/users first, then the listener it governs; egress ACL'd
nserver 8.8.8.8
auth strong
users operator:CL:secret
allow operator 198.51.100.0/24   # who may use it
deny * * 10.0.0.0/8,169.254.169.254   # and where they may NOT reach
socks -p1080
```

On a foothold box an open 3proxy is exactly what an attacker wants; on an
internet-facing host it is an open-proxy finding. One current-year wrinkle
to probe: **CVE-2026-109438** — 3proxy 0.9.7–1.0.1 with the external-NAT
option (`-Ne`) leaks uninitialized stack bytes through the SOCKS4 reply
path when a client probe fails the SOCKS version check, exposing high
bytes of a userspace pointer (ASLR weakening). If you see a 3proxy banner
in that version range, a malformed SOCKS4 probe whose reply carries
non-deterministic trailing bytes is the tell (fixed in 1.0.2; see 7.1).

### 4.2 Dante (danted / sockd) — the classic full-featured Unix SOCKS server

Banner says Dante; the questions remain Phase 1/Phase 3 (which methods
accepted, which destinations reachable), and the answers all live in the
config (`/etc/danted.conf` on Debian/Ubuntu, `/etc/sockd.conf` upstream).
Two keywords decide the auth posture, and knowing their defaults tells you
what a *missing* line means:

- `clientmethod` — checked right after a client connects, before SOCKS
  negotiation. Values include `none`, `rfc931` (ident), `pam.address`,
  `pam.any`.
- `socksmethod` — the methods accepted during negotiation, applied in the
  `pass`/`block` rules. **Its default is an empty list, which blocks all
  SOCKS requests** — so a Dante that relays at all has a `socksmethod`
  set somewhere; `socksmethod: none` is the line that makes it an
  unauthenticated relay.

```text
# VULNERABLE — no auth, and a rule that passes everything everywhere
clientmethod: none
socksmethod: none
client pass { from: 0.0.0.0/0 to: 0.0.0.0/0 }
socks pass  { from: 0.0.0.0/0 to: 0.0.0.0/0 }

# SECURE — username auth, scoped source, no route to internal/metadata
clientmethod: none
socksmethod: username
user.privileged: root
user.unprivileged: sockd
client pass { from: 198.51.100.0/24 to: 0.0.0.0/0 }
socks pass  { from: 198.51.100.0/24 to: 0.0.0.0/0
              socksmethod: username }
socks block { from: 0.0.0.0/0 to: 10.0.0.0/8 }
socks block { from: 0.0.0.0/0 to: 169.254.169.254/32 }
```

Obtain and read `danted.conf`/`sockd.conf` on any host you land — the
rule order (first matching `pass`/`block` wins) and the `socksmethod` on
each rule are the whole authorization story.

### 4.3 MikroTik RouterOS — SOHO/ISP routers exposing a SOCKS interface

RouterOS ships a SOCKS server under `IP → Socks`, default-*off* but
frequently enabled for "troubleshooting" and forgotten — and MikroTik's
own Mēris-botnet guidance flags exactly this `IP → Socks` setting as one
to disable if you do not use it. Mēris reused routers compromised via the
2018 `CVE-2018-14847` WinBox path-traversal auth bypass, then turned on
SOCKS (observed on a non-default port such as 5678) to proxy attack
traffic; the port is operator-chosen, so do not assume 1080 on edge gear
— banner-fingerprint it. Treat an enabled, unauthenticated router SOCKS
as routing-infrastructure compromise adjacent (arbitrary egress through
the edge device), and on an incident look for the companion persistence:
a scheduler script fetching a payload, or an unfamiliar L2TP client.

### 4.4 Triage from banners

Banner strings from internet-wide scans (`3proxy`, `Dante`, `MikroTik`)
are how triage prioritizes: feed masscan/zgrab2 output through Phase 1
rather than port-number assumptions.

Internet-wide discovery (`masscan 0.0.0.0/0 -p1080 --banners` style
sweeping) is an external-attack-surface exercise — only under
authorization that explicitly covers internet-wide scanning, which most
engagements do not. Against a scoped target, the phases above are the
whole job.

## Noise and scope discipline (what NOT to do at volume)

A SOCKS relay tempts volume at every phase; resist it, because each noisy
option is an action against live infrastructure, not a lab.

- **Do not relay bulk traffic** to prove egress. One `ifconfig.me`
  round-trip (3.1) proves outward reach; routing your day's browsing
  through a target's IP puts *their* address in third-party abuse logs
  and is indistinguishable from the abuse you are reporting.
- **Do not scan the internal range** to prove a pivot. One `CONNECT`
  with a decoded REP byte (3.2) is the proof; a relayed `nmap` of the
  segment is a separate, separately-authorized action.
- **Do not brute with `rockyou` unbounded.** Online guessing against a
  live listener trips lockout and alerting; a short default-credential
  list answers the question that matters and a `timelimit` bounds the rest.
- **Do not harvest metadata credentials by reflex.** Proving the relay
  *reaches* `169.254.169.254` is the finding; retrieving and using the
  role credentials is a further, explicitly-gated step.
- **Internet-wide `-p1080` sweeps** are out of scope unless the
  engagement names internet-wide scanning. A scoped target does not need
  one.
- **Treat the proxy as fragile.** Tiny relays (3proxy on a foothold box,
  RouterOS on live edge gear) fall over under concurrency you would shrug
  off against a web app — and knocking an edge router offline is an
  availability incident you will own.

## Verified CVE quick table

Weighted to current-year advisories and to flaws that define a live
technique. Older entries get one line of context. Versions and IDs
verified against the sources in References.

| Component | CVE | Problem (attacker view) | Fixed |
|---|---|---|---|
| 3proxy 0.9.7 – 1.0.1 | CVE-2026-109438 | With external-NAT (`-Ne`) set, a SOCKS4 probe that fails the version check gets a reply padded with **uninitialized stack bytes** — leaks high bytes of a userspace pointer, weakening ASLR. Unauthenticated. CWE-908, CVSS 5.3. | 1.0.2 (commit 206c923) |
| proxychains-ng ≤ 4.17 | CVE-2025-34451 | **Operator-side**, not a server flaw: `proxy_from_string()` length-checks only SOCKS5 entries, so a malicious proxy config with an oversized HTTP username/password (>255 bytes) overflows a stack buffer — DoS and potentially worse. Treat an untrusted `proxychains.conf` as hostile input. CVSS 7.8. | 4.18 (commit cc005b7) |
| curl / libcurl 7.69.0 – 8.3.0 | CVE-2023-38545 | (context, >1 yr) Heap overflow in the SOCKS5 handshake: with `socks5h` and a hostname longer than the download buffer (default 16 kB), a slow handshake makes curl copy the over-long name into an undersized heap buffer. A *client* bug — relevant to your own tooling and to SSRF-through-curl targets. | 8.4.0 |
| MikroTik RouterOS (pre-patch) | CVE-2018-14847 | (context, historical) WinBox path-traversal auth bypass; the entry point Mēris reused before enabling RouterOS SOCKS for attack-traffic relay. Long patched — fingerprint RouterOS version and check whether `IP → Socks` is on. | patched 2018 |

Caveat the table enforces: a widely-shared label calling CVE-2026-109438
an "authentication bypass" is wrong — it is an information leak; cite the
VulnCheck/OpenCVE description, not the aggregator tag. And audit the
*deployed* binary, not a distro's latest: Fedora shipped 3proxy 1.0.2 in
November 2026, but a foothold box may run a years-old build.

## Findings you can write from this surface

- **Open SOCKS relay (no auth + outward reach):** abuse as anonymization
  relay; the host's IP appears in third-party abuse. Evidence: method
  reply `\x05\x00` + one `ifconfig.me` round-trip showing the proxy's IP.
- **Open SOCKS relay with *inward* reach:** full pivot into the segment
  the proxy host sits in — demonstrate with one internal `CONNECT`
  (REP `0x00`/`0x05`) and stop.
- **Open SOCKS relay reaching cloud metadata:** `CONNECT 169.254.169.254`
  succeeds; frame impact as "IAM credentials are one hop from an
  unauthenticated relay" and gate the retrieval step.
- **Weak credentials via socks-brute/hydra:** credential finding plus the
  pivot above. Evidence: one successful auth round-trip, the list used.
- **Implementation info-leak (3proxy `-Ne`, CVE-2026-109438):** malformed
  SOCKS4 probe whose reply carries non-deterministic trailing bytes;
  version-gate it.
- **SOCKS daemon of unexplained provenance on a server:** incident
  indicator, not a config finding — escalate per engagement rules.

Report structure, every finding the same way: impact-first title
("Unauthenticated SOCKS5 relay on 198.51.100.10:1080 pivots to the
10.0.0.0/8 management segment"); preconditions; copy-pasteable PoC with
expected-vs-actual bytes; redacted evidence that proves no more than the
finding; and a remediation paragraph pointing at the specific config line
(the `socksmethod`/`auth` placement, the missing egress `block`).

## Coverage closeout — falsifiable claims

Frame coverage as claims you actively tried to *disprove*. A claim you
attacked and could not break is evidence; a ticked checklist is not. For
each, record the method, the bytes, the result, and the boundary you did
not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The listener relays without credentials | method-selection reply is `\x05\x02` (and SOCKS4 CONNECT returns `0x5B`), i.e. auth is required on both versions |
| Common/default credentials unlock it | a short targeted list yields no valid pair and the auth sub-negotiation shows no obvious rate-limit gap |
| The relay reaches an internal host | every in-scope internal `CONNECT` returns `0x02` (ruleset) or `0x03`/`0x04` (unreachable), never `0x00`/`0x05` |
| The relay reaches cloud metadata | `CONNECT 169.254.169.254:80` returns `0x02`/`0x03`, not `0x00` |
| The relay provides anonymized egress | `ifconfig.me` through the proxy fails or returns your own IP, i.e. no outward relay |
| The implementation leaks memory / is version-vulnerable | banner version is at/above the fixed release (3proxy ≥ 1.0.2), and malformed probes return deterministic replies |
| The daemon's provenance is accounted for | the listener maps to a known, authorized service and config, not an unexplained drop |

The one claim you can rarely close from outside: whether a *scoped* relay
(`0x02` everywhere you tested) has a `pass` rule to some destination you
were not authorized to probe. Name that as residual risk tied to the
config you could not fully read, not as a clean bill.

## Tool appendix (prose)

nmap NSE `socks-open-proxy` and `socks-brute` (both also fire on
9050/tcp and `socks`/`tor-socks` services — aim them explicitly); hydra's
`socks5` module for RFC 1929 guessing; `nc`/`printf`/`xxd` for the raw
handshake and the byte-decoded `CONNECT` that is the strongest single
pivot artifact; curl (`--socks5-hostname`) for egress proof;
`proxychains4` + nmap `-sT` for authorized relayed enumeration (keep
`proxychains.conf` trusted — see CVE-2025-34451); masscan/zgrab2 for
internet-wide banner work only where authorized.

## References

- RFC 1928, SOCKS Protocol Version 5 (method negotiation, CMD, ATYP, REP) — https://www.rfc-editor.org/rfc/rfc1928
- RFC 1929, Username/Password Authentication for SOCKS V5 (VER=0x01 sub-negotiation, STATUS byte) — https://www.rfc-editor.org/rfc/rfc1929
- IANA SOCKS reply-code registry (REP 0x00–0x08) — https://www.iana.org/assignments/socks-methods/socks-methods.xhtml
- nmap NSE, socks-open-proxy (proxy.url/proxy.pattern defaults, www.google.com:80 probe) — https://nmap.org/nsedoc/scripts/socks-open-proxy.html
- nmap NSE, socks-brute (unpwdb/brute args; ports 1080/9050 portrule) — https://nmap.org/nsedoc/scripts/socks-brute.html
- Dante sockd.conf(5) upstream man page (clientmethod/socksmethod, default empty = blocked) — https://www.inet.no/dante/doc/1.4.x/sockd.conf.5.html
- Dante danted.conf(5), Debian (same keywords, Debian path /etc/danted.conf) — https://manpages.debian.org/testing/dante-server/danted.conf.5.en.html
- curl advisory, CVE-2023-38545 (SOCKS5 heap overflow via socks5h over-long hostname; libcurl 7.69.0–8.3.0, fixed 8.4.0) — https://curl.se/docs/CVE-2023-38545.html
- VulnCheck advisory, CVE-2026-109438 (3proxy SOCKS4 uninitialized-stack disclosure via -Ne; 0.9.7–1.0.1, fixed 1.0.2) — https://www.vulncheck.com/advisories/3proxy-uninitialized-stack-memory-disclosure-via-socks4
- OpenCVE, CVE-2026-109438 (CWE-908, CVSS 5.3 / v4 6.3, commit 206c923) — https://app.opencve.io/cve/CVE-2026-109438
- Wiz vulnerability database, CVE-2025-34451 (proxychains-ng proxy_from_string stack overflow; ≤4.17, fixed commit cc005b7) — https://www.wiz.io/vulnerability-database/cve/cve-2025-34451
- NVD, CVE-2025-34451 — https://nvd.nist.gov/vuln/detail/CVE-2025-34451
- MikroTik security advisory, Mēris botnet (IP → Socks setting, reuse of CVE-2018-14847, persistence checklist) — https://mikrotik.com/supportsec/meris-botnet
- Cloudflare, Mēris botnet report (open SOCKS proxies relaying attack traffic) — https://blog.cloudflare.com/meris-botnet
- IETF draft, SOCKS 4A hostname convention (DSTIP 0.0.0.x → read domain name; remote resolution) — https://datatracker.ietf.org/doc/html/draft-vance-socks-v4a-01
