---
technology: "TURN relay (STUN/TURN, coturn)"
kind: bug-bounty-methodology
audience: ai-agent
family: network-services
layer: "WebRTC media relay (TURN on UDP/TCP 3478, TLS/DTLS 5349; STUN binding; RFC 5766/6062/6156)"
status: "upstream-only — bucket-2 new-unit, zero corpus evidence by design"
version: 1.1
last-refresh: 2026-12-03
ht-source:
  - "rewritten from HackTricks (src/network-services-pentesting/3478-pentesting-turn.md), CC BY-NC 4.0, accessed 2026-11-13"
provenance: "upstream-only: rewritten from HackTricks per the third-party-reference rule; load-bearing facts verified against coturn's own example turnserver.conf and project wiki (REST-API credential formula, allow-loopback-peers/no-multicast-peers/no-tcp-relay semantics, denied/allowed-peer-ip precedence), coturn advisory GHSA-6g6j-r9rf-cm7p / CVE-2020-26262 (loopback bypass via 0.0.0.0 and IPv6 forms, patched 4.5.2), and the firefart/stunner README (subcommand and flag semantics). Zero corpus evidence by design (new-unit wave 3, 2026-11-13). Enrichment (2026-12-03): expanded to the methodology standard (triage table, scope discipline, Phase 0 fingerprinting, VULNERABLE/SECURE turnserver.conf pairs, verified CVE table, falsifiable-claims closeout, References). Current-year coturn advisories verified against GitHub Security Advisories / OSV — CVE-2026-27624 (GHSA-j8mm-mpf8-gvjg, IPv4-mapped IPv6 `::ffff:0:0/96` ACL bypass, fixed 4.9.0), CVE-2026-73213 (GHSA-4v97-rxjj-4f99, non-prefix-aligned IPv6 range bypass via component-wise addr_less_eq(), fixed 4.16.0), CVE-2026-68554 (GHSA-5538-7cxj-5jcc, attribute injection past MESSAGE-INTEGRITY on plaintext transports, fixed 4.15.0), CVE-2026-68555 (GHSA-hpq3-g7x4-h7xx, --mobility allocation-resume exhaustion, fixed 4.16.0), plus CVE-2026-68553/62959/43994/40613; REST-API credential formula and denied/allowed-peer-ip semantics re-confirmed against the coturn man page and shipped turnserver.conf."
---

# TURN relay (3478) — testing and pivoting

Target model: the TURN server behind a WebRTC application (voice/video
calls, screen sharing, meetings). When two browsers cannot connect
directly, media flows through this relay — and the relay decides, per
allocation, which *peer* addresses it will forward to. That policy
decision is the entire attack surface: **TURN is an authenticated SOCKS
proxy at the TCP/UDP layer**, and a misconfigured peer policy turns any
credentialed user into a pivot into the server's own network — loopback
services, RFC1918 space, and link-local targets like the cloud metadata
service at `169.254.169.254`. An SSRF finding, but not limited to HTTP
targets. Sibling pivot surfaces: [[socks-bug-bounty|SOCKS]],
[[http-proxy]] and [[squid]] for the HTTP-layer equivalents.

Mechanics (RFC 5766; TCP relays RFC 6062): the client authenticates,
requests an allocation (a relay address), authorizes a peer
(`CreatePermission`/`ChannelBind` for UDP; a `Connect` request carrying
`XOR-PEER-ADDRESS` plus `ConnectionBind` for TCP), and the server
forwards. Local policy is supposed to answer `403 (Forbidden)` for
disallowed peers.

## Where the money is (triage priority)

One question dominates a TURN engagement: **will this relay forward to an
address it should refuse?** Everything below is ordered by how directly it
answers that, and by payout. Work it top-down on a fresh target.

| Priority | Class | TURN/coturn shape | Typical severity |
|---|---|---|---|
| 1 | **Internal pivot / SSRF through the relay** | A credentialed `CreatePermission`/`ChannelBind` (UDP) or `Connect`/`ConnectionBind` (TCP) to RFC1918, loopback, or `169.254.169.254` is accepted and data flows | High–Critical |
| 2 | **Peer-filter bypass by address encoding** | Plain deny holds, but `0.0.0.0`, `[::]`, `[::1]`, `::ffff:127.0.0.1`, or a non-prefix-aligned IPv6 range slips the ACL (CVE-2020-26262, CVE-2026-27624, CVE-2026-73213) | High–Critical |
| 3 | **Leaked REST shared secret** | `static-auth-secret` recovered from a client bundle, mobile app, source, or readable config → mint unlimited credentials for any userid, any future timestamp | High–Critical |
| 4 | **Default / example credentials** | `username1`/`password1` or the `ninefingers` account shipped in the example `turnserver.conf` still accepted | Medium–High |
| 5 | **Unauthenticated or anonymous relay** | Server grants allocations and forwards without a real credential boundary (open relay, or auth that is pure rate-limiting) | High |
| 6 | **Allocation / resource exhaustion** | One user holds many simultaneous allocations; `--mobility` resume-link leak grows memory past quota (CVE-2026-68555) | Medium |
| 7 | **Crash / memory-disclosure surface** | OAuth-token stack overflow (CVE-2026-43994), format string into Redis (CVE-2026-68553), single-packet ARM64 crash (CVE-2026-40613), ACME heap leak (CVE-2026-62959) | Medium–High |
| 8 | **Plaintext transport / on-path tamper** | No TLS/DTLS: credentials and relayed data in the clear; attribute injection past MESSAGE-INTEGRITY (CVE-2026-68554) | Low–Medium |

Priorities 1–2 are the whole reason TURN is interesting; 3–5 are how you get
in the door to reach them; 6–8 round out coverage and matter most in an
authorized assessment rather than a bounty.

## Scope and noise discipline (what NOT to do at volume)

TURN testing is loud by nature — you are asking a production media relay to
proxy traffic — so the discipline is strict:

- **One allocation at a time, a handful at most.** Demonstrating that a single
  user *can* hold several simultaneous allocations is the quota finding; a
  flood of allocations is a denial-of-service against a live calling platform.
  Prove the property, do not exercise it.
- **One harmless relayed request as proof.** A single metadata document or one
  internal service banner *is* the SSRF PoC. Do not port-scan an internal
  `/16` through the relay, and do not pull data beyond what the proof needs.
- **Never brute the REST shared secret online.** It is HMAC-SHA1 keyed by a
  high-entropy secret; the realistic path is leakage, not cracking. Online
  guessing is noise that buys nothing.
- **Do not send the memory/crash payloads at a production relay.** The
  exhaustion, format-string, and overflow CVEs below are version-matching and
  reporting material. Trigger them only against a lab build you control, or
  with explicit, monitored authorization.
- **Prefer `info`/`range-scan` (read-only policy probes) before `socks`
  (actually relaying).** Learn the policy, then demonstrate exactly the one
  pivot that proves it.

## Phase 0 — Discover and fingerprint the relay

Preconditions: a target host/port, or a WebRTC app whose relay you have not yet
located. Goal: confirm a STUN/TURN service, learn which transports and TLS
endpoints are live, and capture a baseline you can diff later.

```bash
# Standard listeners: 3478 (STUN/TURN over UDP+TCP), 5349 (TURN over TLS/DTLS)
nmap -sU -sV -p 3478 turn.example.com            # UDP STUN service + version banner
nmap -sT -sV -p 3478,5349 turn.example.com       # TCP TURN / TLS-TURN

# Software string and supported attributes straight from a STUN Binding response
stunner info -s turn.example.com:3478

# Is the TLS endpoint real, and what does its cert say about the operator?
openssl s_client -connect turn.example.com:5349 </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

Expected signals: a STUN Binding response echoing your reflexive
`XOR-MAPPED-ADDRESS`, and — on coturn — a `SOFTWARE` attribute of the form
`Coturn-<version> '<codename>'`. **That version string is the single most
valuable artifact of this phase:** it maps directly onto the CVE table below
(a build before 4.9.0 is pre-CVE-2026-27624; before 4.16.0 is
pre-CVE-2026-73213; and so on). Record it verbatim.

Decision point: if 5349 is absent or `openssl s_client` fails, the deployment
is **plaintext-only** — credentials and relayed media cross the wire in the
clear, and the on-path tamper class (CVE-2026-68554) is in play. Note it now;
it is a hardening finding on its own and a precondition for others.

If TURN runs on a nonstandard port, decode a client capture as STUN in
Wireshark to confirm the protocol and read the `USERNAME`/`SOFTWARE`
attributes before proceeding.

## Phase 1 — Get valid credentials from the application

The browser receives its TURN configuration from the web app before a
call starts, inside the `RTCPeerConnection` `iceServers` argument
(`urls`, `username`, `credential`):

```javascript
new RTCPeerConnection({
  iceServers: [{ urls: "turn:turn.example.com:3478?transport=tcp",
                 username: "1716900000:user42", credential: "base64hmac==" }]
})
```

Join or start a call through your intercepting proxy and search the HTTP
history **and WebSocket messages** for `3478`, `credential`, `username`,
`password`. If TURN runs on a nonstandard port, decode a capture as STUN
in Wireshark to learn the username, then search the proxy history for
that username. Note what the credential *is* before assuming it is
secret: in the widespread coturn "TURN REST API" scheme the username is
`timestamp:userid` and the password is
`base64(hmac-sha1(temporary-username, shared-secret))` — short-lived,
but issued to **every** participant. On a platform where anyone can
register or join anonymously, TURN authentication is not a security
boundary; it is rate limiting.

**The shared secret is the real crown.** Anything that leaks the REST
secret (client bundles where the app mints credentials server-side but
the secret also shipped into a mobile app, source disclosure, a readable
config) lets you mint valid credentials for any userid with any future
timestamp — unbounded, permanent TURN access that survives password
resets of real users.

Two coturn-deployment habits produce outright default-credential
findings: servers still running the credential pair used throughout
coturn's own documentation examples (`username1`/`password1`), and
configs carrying the `ninefingers` account straight from the commented
example block in the shipped `turnserver.conf` (both the hashed
`0xbc807...` form and the plaintext `youhavetoberealistic` variant).
Test both before anything clever.

**Credential model (verified against the coturn man page).** In the
`use-auth-secret` / `static-auth-secret` scheme the client credential is
derived, not stored: the username is `timestamp:userid` (the timestamp is the
Unix expiry), and the password is
`base64(hmac_sha1(key = static-auth-secret, msg = username))`. So if you
recover the secret, you own the service. Verify a leaked secret and mint a
fresh, long-lived credential in two lines — a credential whose expiry you
choose:

```bash
# Given SECRET (the recovered static-auth-secret), forge a credential good for a year
USER="$(( $(date +%s) + 31536000 )):pentest"
PASS="$(printf '%s' "$USER" | openssl dgst -sha1 -hmac "$SECRET" -binary | base64)"
echo "username=$USER  credential=$PASS"
```

Then confirm it against the live server before relying on it:

```bash
stunner info -s turn.example.com:3478 -u "$USER" -p "$PASS"   # authenticates = secret is valid
```

Argument-order caveat: coturn keys the HMAC with the secret over the username
string as shown above; some older client snippets reversed the two. If your
forged credential is rejected but default/example creds work, re-check the
order against your target's version rather than assuming the secret is wrong.

**Evidence to capture in Phase 1:** the exact source of the credential (HTTP
response, WebSocket frame, mobile bundle path, config file), the credential
*type* (short-lived REST vs. static long-term vs. default/example), and — if
you recovered the secret — one minted-and-accepted credential as proof, with
the secret itself redacted in the report. Decision point: a leaked
`static-auth-secret` or a working default credential is already a reportable
finding; the relay-policy phases below establish its *impact*.

## Phase 2 — Probe the relay policy with stunner

stunner (firefart; Go) is purpose-built for this. Verified subcommands
and flags below (`-s host:port`, `-u`, `-p`, `--tls`, `--protocol tcp|udp`):

```bash
stunner info -s turn.example.com:3478          # software string, attributes
stunner range-scan -s turn.example.com:3478 -u "$U" -p "$P" --protocol tcp
stunner range-scan -s turn.example.com:3478 -u "$U" -p "$P" --protocol udp
stunner brute-transports -s turn.example.com:3478 -u "$U" -p "$P"
```

`range-scan` reports which private and restricted ranges the server will
relay to — it is the one-command answer to "is this a pivot". Run it for
**both** transports: a gateway can forbid TCP `Connect` while allowing
UDP permissions, or vice versa. Expected refusal on a hardened server:
`403` on `Connect`/`CreatePermission` for special-purpose ranges.

Precondition: a valid credential (`$U`/`$P`) from Phase 1. Read the result as
a verdict, not a dump:

- **A range reported reachable** — the server accepted the permission/connect
  for an address in RFC1918, loopback, or link-local space — means the relay
  is a pivot. Go to Phase 3 and prove exactly one path.
- **Every special-purpose range refused (`403`)** on both transports means the
  deny list is doing its job *for the plain encodings*. Do not stop: go to
  Phase 4, because the filter — not the policy — is the usual bug.
- **A transport asymmetry** (UDP permissions allowed, TCP `Connect` denied, or
  the reverse) is itself worth a line in the report and changes which pivot
  technique in Phase 3 will work.

Distinguish two outcomes that look alike: a *permission granted* response is
not the same as *data relayed*. A server can accept `CreatePermission`/`Connect`
for a peer and still fail to move bytes (relay-socket binding, routing). Only
the second is the SSRF; record which one you observed.

**Evidence:** the per-range, per-transport verdict table from `range-scan`,
plus the raw `403` (or success) for one representative special-purpose address
in each transport. Capture the coturn version string from Phase 0 alongside it
— it tells the triager which filter bugs are even possible on this build.

## Phase 3 — Pivot through the relay

stunner's socks mode opens a local SOCKS5 listener (default
`127.0.0.1:1080`) that relays TCP through the TURN allocation; its `-x`
flag (on by default) drops requests to public IPs so you stay on
internal targets:

```bash
stunner socks -s turn.example.com:3478 -u "$U" -p "$P"
sudo proxychains nmap -sT -p 80,443,8443 -sV 10.0.0.x   # internal target pattern form
curl --socks5-hostname 127.0.0.1:1080 http://169.254.169.254/latest/meta-data/
```

Caveats: socks mode relays **TCP only**, and names are resolved locally
— use IP literals for internal targets. A relayed response (metadata
document, an internal service's error page) is the vulnerability
demonstrated; prefer one harmless request and stop. Real-world impact of
this class, from public bug-bounty disclosure: TURN relays that exposed
cloud metadata credentials, loopback-only admin services, and a whole
internal `/16` to any registered user. Also check quota behavior —
whether one user can hold many simultaneous allocations (resource
exhaustion, ASVS V17) — with a *small* number of allocations, not a flood.

Expected output distinguishes success from refusal unambiguously. A working
pivot to the cloud metadata service looks like a normal HTTP 200 with the
metadata document in the body:

```text
$ curl --socks5-hostname 127.0.0.1:1080 http://169.254.169.254/latest/meta-data/
ami-id
hostname
iam/
instance-id
...
```

A relay that correctly refuses the peer yields a SOCKS-level failure instead —
curl reports `Can't complete SOCKS5 connection` (the relay answered the
underlying `Connect`/permission with `403`), not an HTTP error from the target.
Learn to read the difference: an HTTP body = the relay forwarded; a SOCKS
connect failure = the policy held.

Decision point and evidence: the *single* relayed response — one metadata
document, or one internal banner — is the complete PoC. Capture it (redacting
any live credential it contains, e.g. IAM keys), note the exact internal IP
and port reached, and stop. Do not iterate across the subnet; one proven hop
establishes the vulnerability, and the report's severity comes from *what* was
reachable, not *how much* you pulled.

## Phase 4 — Retest peer filters with alternate address encodings

When plain addresses get `403`, the filter, not the policy, is often the
bug. Verified history: coturn versions before 4.5.2 denied loopback
*ranges* but still accepted the peer address `0.0.0.0` — and, with the
default IPv6 listener, `[::1]` and `[::]` — reaching the local host
(CVE-2020-26262, GHSA-6g6j-r9rf-cm7p; the advisory's own reproduction is
a socks5 curl through stunner to `http://127.0.0.1` via `0.0.0.0`).
Later coturn advisories extended the same lesson to IPv4-mapped IPv6
forms (`[::ffff:127.0.0.1]`-style peers slipping past IPv4 deny rules).

So on any version, encode the same destination several ways and retry
both the UDP permission path and the TCP `Connect` path: `0.0.0.0`,
`[::]`, `[::1]`, IPv4-mapped IPv6 of loopback and metadata addresses,
and — where the host has NAT64 routing — embedded-IPv6 forms that an
IPv4-only deny list cannot match. A mapped peer can be *accepted* while
relayed data still fails (relay-socket binding), so distinguish
"permission granted" from "data flowed" in your report.

**Two current-year coturn advisories make this the live, highest-value
phase — match them to the version string from Phase 0:**

- **CVE-2026-27624 (GHSA-j8mm-mpf8-gvjg, fixed 4.9.0).** The IPv4-mapped range
  `::ffff:0:0/96` was not covered by coturn's loopback/zero/range checks, so a
  `CreatePermission`/`ChannelBind` carrying `XOR-PEER-ADDRESS = ::ffff:127.0.0.1`
  (or `::ffff:169.254.169.254`) reaches the mapped IPv4 target despite a
  `127.0.0.0/8` / link-local deny. This is the modern, CVE-backed form of the
  `::ffff:` encoding trick: on any build **before 4.9.0** it is a near-certain
  bypass of an IPv4-only deny list. CVSS 7.2.
- **CVE-2026-73213 (GHSA-4v97-rxjj-4f99, fixed 4.16.0).** A subtler bug that
  defeats even an IPv6-aware deny list: `addr_less_eq()` compared IPv6 range
  endpoints **component-by-component instead of numerically**, so an address
  that is *numerically inside* a `denied-peer-ip` min–max interval can be
  judged *outside* it — but only when the interval is **not aligned to a
  standard prefix boundary**. An authenticated client relays to the
  "denied" IPv6 peer. CVSS 5.8. The practical tell: operators who wrote custom
  min–max IPv6 ranges (rather than CIDR-aligned ones) on a build before 4.16.0
  are exposed; an IPv6 peer that `range-scan` flagged as denied but a direct
  `Connect` nonetheless relays confirms it.

Concretely, for each sensitive destination (loopback, `169.254.169.254`, an
internal host) walk this encoding list through *both* the UDP permission path
and the TCP `Connect` path, and compare each result against the plain-form
`403` baseline from Phase 2:

```text
127.0.0.1                 ::1                 [::1]
0.0.0.0                   ::                  [::]
::ffff:127.0.0.1          ::ffff:169.254.169.254     ::ffff:10.0.0.5   # CVE-2026-27624
2130706433                017700000001        0x7f000001              # int / octal / hex IPv4 forms
64:ff9b::7f00:1           64:ff9b::a9fe:a9fe                          # NAT64-embedded, where routed
```

A single encoding that turns a plain-form `403` into an accepted permission —
or, better, into relayed data — is the finding. Report the exact
`XOR-PEER-ADDRESS` bytes, the transport, the before/after responses, and the
coturn version so the triager can line it up against the advisory.

**Evidence and gating:** encoding retries are read-only policy probes; they do
not move attacker data by themselves, so they are safe to run at low volume.
The moment one is accepted, switch to a *single* relayed request (Phase 3
discipline) to prove data flow, then stop.

## Phase 5 — Beyond the pivot: integrity, resource, and crash surface

Once the pivot question is answered, the remaining TURN attack surface is
version-gated and, for several items, destructive — so this phase is mostly
*fingerprint-and-report* (match the Phase 0 version string to the table below)
rather than live exploitation. Trigger anything stateful only against a lab
build or under explicit, monitored authorization.

**Plaintext transport → on-path tampering (CVE-2026-68554, fixed 4.15.0).**
On a plaintext UDP/TCP listener, coturn's parser kept reading STUN attributes
*after* `MESSAGE-INTEGRITY` — whose HMAC only covers the message up to itself —
so an on-path attacker could append a trailing `LIFETIME`, `XOR-PEER-ADDRESS`,
or `ORIGIN`, fix up the header length and `FINGERPRINT`, and have the original
HMAC still validate. TLS/DTLS deployments are immune because the modification
cannot happen in transit. Low CVSS (2.3), but it is the concrete reason "no
TLS endpoint" (Phase 0) is more than a hygiene note. Report it as: plaintext
listener present + build < 4.15.0 → authenticated requests are tamperable by
anyone on the path.

**Allocation / quota exhaustion (CVE-2026-68555, fixed 4.16.0).** With
`--mobility` enabled, an authenticated user can repeatedly *resume* one
allocation from fresh UDP 5-tuples; the single pending-resume link is
overwritten and its timeout disarmed, and a quota-increment failure is ignored,
so memory grows even under `--user-quota=1`. The *technique-level* check that is
safe to demonstrate is the general one: hold a small number of simultaneous
allocations as one user and confirm the server does not cap them. Do **not**
drive the mobility resume loop against production — that is the DoS itself.

**Crash and memory-disclosure surface (lab/authorized only).** These are
single-request version checks, not things to fire blindly at a live relay:

- **CVE-2026-43994 (fixed 4.10.0)** — stack buffer overflow in the OAuth token
  decoder; potential RCE. The highest-impact row; its mere presence on an
  OAuth-enabled build < 4.10.0 is report-worthy.
- **CVE-2026-68553 (fixed 4.13.0)** — format-string bug lets an authenticated
  user crash the server or leak stack memory into the Redis log sink.
- **CVE-2026-62959 (fixed 4.15.0)** — heap memory disclosure, but only when run
  with `--acme-redirect` *and* a plaintext TCP listener (4.5.2–4.14.0).
- **CVE-2026-40613 (fixed 4.10.0)** — a single crafted UDP packet crashes
  coturn on ARM64 builds; a reminder that "which architecture" is part of the
  fingerprint.

**Evidence for this phase is the version match itself.** State the observed
`Coturn-<version>` string, the specific option flags you could infer were
enabled (plaintext listener, `--mobility`, `--acme-redirect`, OAuth), and the
CVE each implies — and gate any actual trigger behind written authorization.

## Hardening checklist (what a fix should look like)

coturn specifics (option semantics verified against the shipped example
config and wiki): loopback peers are denied unless `--allow-loopback-peers`
is set (documented for testing only — flag its presence in production);
`no-multicast-peers` blocks multicast/broadcast peers; `no-tcp-relay`
disables RFC 6062 TCP relays if unneeded; and in
`denied-peer-ip`/`allowed-peer-ip` lists **allow wins over deny** — an
address present in both is allowed, so allowlist-only setups without a
deny catch-all are misconfigurations, and every `allowed-peer-ip` entry
deserves scrutiny. Deny lists should cover, at minimum, `0.0.0.0/8`,
loopback, RFC1918, link-local (metadata), the IPv4-mapped `::ffff:0:0/96`
range, and NAT64/embedded forms — the encodings of Phase 4 are exactly
the gaps a bare IPv4 list leaves open.

```text
no-multicast-peers
denied-peer-ip=0.0.0.0-0.255.255.255
denied-peer-ip=10.0.0.0-10.255.255.255
denied-peer-ip=127.0.0.0-127.255.255.255
denied-peer-ip=169.254.0.0-169.254.255.255
denied-peer-ip=172.16.0.0-172.31.255.255
denied-peer-ip=192.168.0.0-192.168.255.255
denied-peer-ip=::ffff:0.0.0.0-::ffff:255.255.255.255
denied-peer-ip=64:ff9b::-64:ff9b::ffff:ffff
denied-peer-ip=fc00::-fdff:ffff:ffff:ffff:ffff:ffff:ffff:ffff
denied-peer-ip=fe80::-febf:ffff:ffff:ffff:ffff:ffff:ffff:ffff
```

(The RFC1918/multicast constants here are the *policy content itself* —
the ranges a relay must refuse.)

### VULNERABLE vs SECURE config (the code-level failure modes)

The relay's "code" is its `turnserver.conf`; the recurring bugs are
configuration shapes, and each maps to a phase above.

```text
# VULNERABLE — allowlist only, no deny catch-all. Because allow wins over
# deny AND allowed-peer-ip does not implicitly deny the rest, every address
# NOT listed is reachable — including loopback and metadata.
use-auth-secret
static-auth-secret=s3cr3t
allowed-peer-ip=203.0.113.10          # the intended media peer
# ...and nothing else: 127.0.0.1, 169.254.169.254, 10.0.0.0/8 all relayable
```

```text
# SECURE — deny the world, then allow only what the service needs. The
# catch-all must be present because allowed-peer-ip is not self-denying.
use-auth-secret
static-auth-secret=<high-entropy-unique-secret>
no-multicast-peers
no-tcp-relay                          # if RFC 6062 TCP relays are unneeded
denied-peer-ip=0.0.0.0-0.255.255.255
denied-peer-ip=10.0.0.0-10.255.255.255
denied-peer-ip=127.0.0.0-127.255.255.255
denied-peer-ip=169.254.0.0-169.254.255.255
denied-peer-ip=172.16.0.0-172.31.255.255
denied-peer-ip=192.168.0.0-192.168.255.255
denied-peer-ip=::ffff:0.0.0.0-::ffff:255.255.255.255   # close the CVE-2026-27624 gap
denied-peer-ip=64:ff9b::-64:ff9b::ffff:ffff
denied-peer-ip=fc00::-fdff:ffff:ffff:ffff:ffff:ffff:ffff:ffff   # fc00::/7, prefix-aligned
denied-peer-ip=fe80::-febf:ffff:ffff:ffff:ffff:ffff:ffff:ffff   # fe80::/10, prefix-aligned
allowed-peer-ip=203.0.113.10          # explicit, and still inside the deny perimeter
```

Two subtleties the secure form encodes. First, the IPv6 deny ranges above are
written on **standard prefix boundaries** (`fc00::/7`, `fe80::/10`) rather than
arbitrary min–max intervals — that is what sidesteps CVE-2026-73213, where a
non-prefix-aligned range was mis-evaluated by `addr_less_eq()`; on builds
before 4.16.0 a custom range like `denied-peer-ip=2001:db8::5-2001:db8::a` is
exactly the kind of interval that bug let through. Second:

```text
# VULNERABLE — testing flag left on in production: loopback peers reachable
allow-loopback-peers

# SECURE — omit it entirely; loopback is denied by default. If you see it in a
# live config, that alone is a finding (Phase 3 loopback pivot is now in scope).
```

A reviewer's/attacker's reading of any live config: look for the missing deny
catch-all, any `allowed-peer-ip` that is broader than one host, non-CIDR IPv6
ranges on a pre-4.16.0 build, `allow-loopback-peers`, a plaintext-only listener
(no `tls-listening-port`), and a `static-auth-secret` that is shared,
guessable, or shipped to clients.

## Evidence and reporting

Structure every TURN finding impact-first and single-request:

1. **Title — impact first.** "Any registered user can reach the cloud metadata
   service through the TURN relay (SSRF via `CreatePermission` to
   `169.254.169.254`)" beats "TURN misconfiguration".
2. **Preconditions.** How you got a credential (registered account, leaked REST
   secret, default creds), and nothing more exotic than that.
3. **PoC.** The exact `XOR-PEER-ADDRESS` / encoding, the transport
   (UDP permission vs TCP `Connect`), and the one relayed response — with any
   live secret in that response redacted.
4. **Scope honesty.** State that you proved one hop and deliberately did not
   enumerate further; name the internal IP/port reached and stop there.
5. **Remediation.** Point at the SECURE config above and the specific gap
   (missing deny catch-all, encoding bypass, version behind the fix).

Severity rules of thumb: relayed reach to cloud metadata or an internal admin
service — High–Critical; peer-filter encoding bypass that reaches loopback/
link-local — High; leaked `static-auth-secret` or working default credential —
High (it is the key to all of the above); quota/resource exhaustion — Medium;
plaintext-transport / on-path tamper — Low–Medium.

## Coverage closeout — falsifiable claims

Frame "done" as claims you actively tried to *disprove* and could not. For each,
record the method, the encodings/transports tried, and the boundary you did not
cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The relay forwards to a special-purpose address | every special-purpose range returns `403` on **both** UDP permission and TCP `Connect` (Phase 2) |
| An encoding slips the peer filter | every form in the Phase 4 list (`0.0.0.0`, `[::1]`, `::ffff:…`, octal/hex IPv4, NAT64) is refused on a build at/after the relevant fix |
| A non-prefix-aligned IPv6 deny range is mis-evaluated | build ≥ 4.16.0, or all IPv6 deny ranges are CIDR-aligned (CVE-2026-73213) |
| Credentials are a real boundary | the secret is server-side only, not shipped to clients; no default/example creds accepted |
| One user can exhaust relay resources | simultaneous allocations are capped per user and `--mobility` is absent or ≥ 4.16.0 |
| Credentials/media cross the wire in clear | a TLS/DTLS listener exists and the app uses it (Phase 0) |

The claim you can rarely close from outside: whether relayed *data* truly flows
for an accepted permission on a path you cannot complete — distinguish
"permission granted" from "data relayed," and say which you demonstrated.

## Tool appendix (prose)

stunner (info/range-scan/brute-transports/socks; the purpose-built
instrument); curl and proxychains for relay validation; Wireshark's STUN
dissector for credential harvesting from captures; Burp for the
iceServers hunt in HTTP and WebSocket traffic. coturn's own
turnutils_uclient/turnutils_peer can drive allocation behavior checks
without a browser stack.

## Verified CVE quick table (coturn)

Weighted to current-year advisories. Match the Phase 0 version string against
this; the IPv6/ACL rows are the ones that define live techniques, the rest are
version-and-report. "Fixed" is the first release carrying the fix.

| CVE | Problem (attacker view) | Affected | Fixed |
|---|---|---|---|
| CVE-2026-73213 (GHSA-4v97-rxjj-4f99) | `addr_less_eq()` compares IPv6 range endpoints component-wise, not numerically → a peer numerically inside a **non-prefix-aligned** `denied-peer-ip` range is judged outside it; authenticated relay to a "denied" IPv6 peer (SSRF). CVSS 5.8 | ≤ 4.15.0 | 4.16.0 |
| CVE-2026-27624 (GHSA-j8mm-mpf8-gvjg) | IPv4-mapped `::ffff:0:0/96` not covered by loopback/zero/range checks → `::ffff:127.0.0.1` / `::ffff:169.254.169.254` peer bypasses an IPv4 deny list. CVSS 7.2 | < 4.9.0 | 4.9.0 |
| CVE-2026-68554 (GHSA-5538-7cxj-5jcc) | Parser reads STUN attributes past `MESSAGE-INTEGRITY`; on-path attacker appends `LIFETIME`/`XOR-PEER-ADDRESS`/`ORIGIN` to an authenticated request and the HMAC still validates. Plaintext UDP/TCP only; TLS/DTLS immune. CVSS 2.3 | < 4.15.0 | 4.15.0 |
| CVE-2026-68555 (GHSA-hpq3-g7x4-h7xx) | With `--mobility`, repeated allocation resume from fresh UDP 5-tuples leaks the pending-resume link and ignores quota failure → memory growth past `--user-quota=1`. CVSS 6.5 | 4.15.0 | 4.16.0 |
| CVE-2026-62959 | Heap memory disclosure when run with `--acme-redirect` + a plaintext TCP listener | 4.5.2–4.14.0 | 4.15.0 |
| CVE-2026-68553 | Format-string bug: authenticated user crashes the server or leaks stack memory into the Redis log sink | < 4.13.0 | 4.13.0 |
| CVE-2026-43994 | Stack buffer overflow in the OAuth-token decoder; potential RCE | < 4.10.0 | 4.10.0 |
| CVE-2026-40613 | Single crafted UDP packet crashes coturn on ARM64 builds | < 4.10.0 | 4.10.0 |
| CVE-2020-26262 (GHSA-6g6j-r9rf-cm7p) | Loopback deny bypass via `0.0.0.0` and, with the default IPv6 listener, `[::1]`/`[::]` — the original peer-encoding bug | < 4.5.2 | 4.5.2 |

Practical upshot: any coturn before 4.9.0 is a near-certain Phase 4 bypass
(CVE-2026-27624); before 4.16.0, custom non-CIDR IPv6 deny ranges are suspect
(CVE-2026-73213); a plaintext listener on any build is both an on-path-tamper
finding and a precondition for the ACME heap leak. Audit the *deployed* build
(the `SOFTWARE` string), not a distro's claimed package version — long-term
distro packages carry old coturn with security backports, so confirm behavior
rather than trusting a version number alone.

## References

- coturn `turnserver.conf` example (shipped config: `denied-peer-ip`/`allowed-peer-ip`, `no-multicast-peers`, `ninefingers`) — https://sources.debian.org/src/coturn/4.6.1-2/examples/etc/turnserver.conf
- coturn man page (REST-API credential formula, `--allow-loopback-peers` testing-only warning, option semantics) — https://manpages.ubuntu.com/manpages/noble/man1/coturn.1.html
- draft-uberti-behave-turn-rest (TURN REST API: `timestamp:username`, base64 HMAC) — https://datatracker.ietf.org/doc/html/draft-uberti-behave-turn-rest
- enablesecurity, coturn security configuration guide (`allowed-peer-ip` does not implicitly deny; catch-all required) — https://www.enablesecurity.com/blog/coturn-security-configuration-guide/
- RFC 5766 — Traversal Using Relays around NAT (TURN) — https://www.rfc-editor.org/rfc/rfc5766
- RFC 6062 — TURN extensions for TCP allocations (`Connect`/`ConnectionBind`) — https://www.rfc-editor.org/rfc/rfc6062
- RFC 6156 — TURN extension for IPv6 — https://www.rfc-editor.org/rfc/rfc6156
- GHSA-4v97-rxjj-4f99 — CVE-2026-73213, IPv6 non-prefix-aligned range bypass (`addr_less_eq`) — https://github.com/coturn/coturn/security/advisories/GHSA-4v97-rxjj-4f99
- CVE-2026-27624 — IPv4-mapped IPv6 `::ffff:0:0/96` denied-peer-ip bypass (GHSA-j8mm-mpf8-gvjg) — https://osv.dev/vulnerability/CVE-2026-27624
- CVE-2026-68554 — attribute injection past MESSAGE-INTEGRITY on plaintext transports (GHSA-5538-7cxj-5jcc) — https://osv.dev/vulnerability/CVE-2026-68554
- CVE-2026-68555 — `--mobility` allocation-resume memory exhaustion (GHSA-hpq3-g7x4-h7xx) — https://osv.dev/vulnerability/CVE-2026-68555
- CVE-2026-62959 — ACME-redirect heap disclosure — https://cve.threatint.com/CVE/CVE-2026-62959
- CVE-2026-68553 — format-string crash / Redis stack leak — https://app.opencve.io/cve/CVE-2026-68553
- CVE-2026-43994 — OAuth-token decoder stack overflow — https://app.opencve.io/cve/CVE-2026-43994
- CVE-2026-40613 — ARM64 single-packet crash — https://app.opencve.io/cve/CVE-2026-40613
- GHSA-6g6j-r9rf-cm7p — CVE-2020-26262, loopback bypass via `0.0.0.0`/IPv6 forms (fixed 4.5.2) — https://github.com/coturn/coturn/security/advisories/GHSA-6g6j-r9rf-cm7p
- stunner (firefart) — TURN pentest tool (`info`/`range-scan`/`brute-transports`/`socks`) — https://github.com/firefart/stunner
