---
technology: "NTP"
kind: bug-bounty-methodology
audience: ai-agent
family: network-services
version: 1.1
source: "corpus-grounded methodology v1.0 (2026-11-13), enriched toward the FastAPI methodology standard (2026-12-03)"
last-refresh: 2026-12-03
provenance: "corpus-grounded (1 chain — the corpus's only real NTP attack chain: nmap 123/udp confirm -> netexec 'nxc smb dc -k -M timeroast' harvesting RID:$sntp-ms$salt$hash lines -> crack machine-account passwords; plus 18 writeups of ntpdate client sync as context, 4 banner-only sightings) + upstream-verified (NVD CVE-2013-5211 monlist/REQ_MON_GETLIST amplification, pre-4.2.7p26, in-the-wild Dec 2013; ntpq(1) mode 6 semantics — readvar/rv associd 0, peers/-p, mrulist; CISA TA14-017A NTP BAF 556.9; Timeroasting: Secura/Tom Tervoort whitepaper + hashcat mode 31300 $sntp-ms$ format). Thin on corpus, upstream-heavy by design. Companion overview: [[ntp|NTP]]. Enrichment pass 2 (2026-12-03): expanded toward the FastAPI methodology standard — added a scope/noise-discipline section, VULNERABLE/SECURE ntp.conf and chrony.conf config pairs, a verified markdown CVE quick table, a coverage-closeout falsifiable-claims section, and a References verification trail; deepened Phase 1.5 and Phase 2. Sources consulted this pass: NVD + GHSA-4855-q42w-5vr4 + X41-2025-002 for CVE-2025-58066 (ntpd-rs server response-loop DoS, 1.2.0–1.6.1, fixed 1.6.2, firewall workaround); Gentoo GLSA 202507-05 (ntpq mstolfp CVE-2023-26551..26554 fixed 4.2.8p16, 4.2.8p18 latest stable); the NTPsec 2026 NTS-parsing cluster via NVD/Red Hat/Debian trackers (CVE-2026-102483 reachable-assertion daemon-terminate on excess NTS Cookie Placeholder fields, 1.1.4–1.2.5, fixed 1.2.6, CVSS 7.5; CVE-2026-121505/121506 NTS-KE/client parsing; CVE-2026-18321 Zyfer refclock); SUSE-SU-2025:3794-1 chronyc socket-creation race local privesc (chrony->root); Secura Timeroasting whitepaper + Huntress detection write-up (hashcat 31300 needs hashcat >=7.0.0, computer + gMSA accounts answer MS-SNTP, MSA/dMSA/user accounts do not, detection = one host emitting many MS-SNTP requests with varying RIDs); ntp.org Access Control Options + Red Hat NTP guide (restrict noquery/limited/kod, disable monitor semantics)."
ht-source:
  - "rewritten from HackTricks (src/network-services-pentesting/pentesting-ntp.md), CC BY-NC 4.0, accessed 2026-11-13"
---

# NTP bug bounty methodology

Target model: ntpd or chronyd on UDP/123 (or a Windows DC's w32time). All probes are pre-auth UDP;
keep them scoped — this protocol is a reflection vector and your traffic looks like abuse. On AD
targets treat 123/udp as an identity-surface, not a time service. Authorization assumed; the only
state-changing step anywhere here is nothing — every phase is read/craft-only, but Timeroasting
generates one datagram per RID: rate-limit against production DCs.

## Triage table

| Surface | Gate | Pre-auth? | Payoff |
|---|---|---|---|
| Version/OS leak (readvar) | mode 6 enabled (no `restrict noquery`) | yes | daemon version, processor, OS — Info |
| Peer/topology enum (peers, lpeers) | mode 6 enabled | yes | Upstream time map, internal hosts — Info/Low |
| monlist client census | ntpd < 4.2.7p26 (CVE-2013-5211) | yes | Recent-client IP list — Low/Medium |
| Amplification exposure | internet-facing + monlist answering | yes (abuse) | ~556.9x reflector (CISA TA14-017A) — Medium/High infra |
| Timeroasting (MS-SNTP RID walk) | AD DC answering 123/udp | yes | Machine/trust-account hash oracle — High (Critical on crack) |

Work order on a fresh target: Phase 0 confirms and dates the daemon; Phase 1/1.5 map topology and the command plane; then branch on what the daemon *is* — a DC goes straight to Phase 2 (Timeroasting, the one chain in the corpus that reaches domain compromise), an internet-facing legacy ntpd goes to the amplification finding in Phase 1, and a modern/NTS stack goes to Phases 3–5 (daemon-family CVEs, the 4460/tcp key surface, time-integrity attacks). The version string from Phase 0 is the gate for almost every row below — capture it first, claim nothing the string does not support.

## Scope and noise discipline

Every probe here is read/craft-only, but NTP is a reflection protocol and two of these techniques have a distinctive on-wire signature — stay single-request and deliberate:

- **Never reflect at a third party.** The amplification finding (Phase 1) is evidenced by a byte-count ratio between *your own* unicast probe and its response. A forged-source `monlist` aimed at any address you do not control is an actual DoS, not a test — a size comparison is complete evidence, so there is never a reason to send one.
- **Rate-limit the Timeroasting RID walk.** The harvest is one UDP datagram per RID, and against production DCs a full sequential walk is exactly the detection signature defenders hunt: a single host emitting many MS-SNTP client requests with incrementing/varying RIDs (Huntress's documented indicator). Walk a bounded RID range, pace it, and prefer the RIDs you can map to real accounts over a blind 1→N sweep.
- **Do not fuzz the daemon at volume.** The live 2025–2026 DoS classes (ntpd-rs response loop, NTPsec NTS-parsing crashes) are *demonstrated with one crafted packet and an observed restart/loop*, never a flood. One packet, capture the effect, stop — a parser crash reproduced once is the report; a sustained flood is an outage you caused.
- **Monlist/mrulist census is client data.** The address list is in-scope recon on an authorized engagement, but it is other people's IPs — treat it as sensitive evidence, redact in reports, and never re-scan the harvested addresses outside your authorization boundary.

## Phase 0 — Confirm and fingerprint

```bash
nmap -sU -p 123 -sV 198.51.100.40
# 123/udp open  ntp   (observed form; chronyd usually says so too)
ntpq -c readvar 198.51.100.40
# system variables incl. version="4.2.6p5", processor=, system="Linux", stratum=...
```

`readvar` (alias `rv`, associd 0 = system namespace per ntpq(1)) is the banner. Record the version
string verbatim: **< 4.2.7p26 means the monlist class (CVE-2013-5211) applies**. chronyd does not
speak ntpq's mode-6 protocol on 123/udp at all — its command surface is a different protocol on a
different port (323/udp, Phase 1.5), loopback-only by default, so "no mode-6 answer" ≠ closed.
*(corrected 2026-11-13 — the previous text claimed chronyc needs local access, which the chrony
documentation contradicts: remote command access is default-off but admin-exposable; see Phase 1.5)*

## Phase 1 — Topology and client enumeration

```bash
ntpq -c peers 198.51.100.40        # tally remote refid st — who this daemon syncs to
ntpq -c lpeers 198.51.100.40       # peers AND clients (associations incl. clients)
# legacy census (old ntpd only — modern answers with mrulist instead):
ntpq -c monlist 198.51.100.40      # last ~600 source addresses the daemon heard from
```

`peers`/`lpeers` give internal host lists and the stratum chain (pivot hints: upstream time
servers, core routers). `monlist` output — remote address, last-seen, packet counts — is a
pre-auth census of the daemon's clients: internal recon gold on engagements, and on an
internet-facing host it is simultaneously your **amplification finding**: the response to a tiny
 forged-source request is huge (CISA TA14-017A: BAF 556.9 via REQ_MON_GETLIST/GETLIST_1,
 CVE-2013-5211, exploited in the wild December 2013). Evidence the exposure with a
 request/response byte count of your own unicast probe; never actually reflect at a third party.
 Modern daemons (`mrulist`, nonce-gated) are not vulnerable — a clean `mrulist` handshake is
 itself a version tell.

Legacy mode-7 companion (added 2026-11-13, rewritten from HackTricks): the
older `ntpdc` client speaks the private mode-7 protocol —
`ntpdc -c monlist`, `-c listpeers`, `-c sysinfo` — and reaches daemons that
ignore ntpq. Newer ntpd builds restrict or disable mode 7 by default, so a
mode-7 answer is itself a version tell pointing at the amplification era.

## Phase 1.5 — The chrony command surface: UDP/323 (added 2026-11-13)

chronyd's monitoring protocol is NOT on 123: `chronyc` talks to UDP/323 by
default, over a Unix socket locally and IP remotely. Facts verified against
chronyc(1):

- Two access paths: the Unix domain socket (`/var/run/chrony/chronyd.sock`,
  root/chrony only) and the network — remote command access is **off by
  default** (commands accepted only from localhost) but an administrator
  exposing it needs a non-loopback `bindcmdaddress` plus a matching
  `cmdallow`; `cmdport` changes the port, `cmdratelimit` rate-limits it.
- Even when exposed, only a fixed set of *monitoring* commands is
  network-allowed: `activity`, `manual list`, `rtcdata`, `smoothing`,
  `sourcename`, `sources`, `sourcestats`, `tracking`, `waitsync`. Further
  monitoring commands can be opened with `opencommands`. **Everything that
  changes daemon behavior stays Unix-socket-only** — sent over the network
  (even from localhost) the answer is `Not authorised`.
- What the reports still leak on an exposed box: `sources`/`tracking`
  (upstream time topology, clock quality), `clients`/`serverstats` (who
  syncs to this host, rate-limit state) — recon value comparable to ntpq's
  peers/monlist, on a port nobody scans for it.

```bash
nmap -sU -sV -p 323 198.51.100.40            # is the command port even exposed?
chronyc -n -h 198.51.100.40 tracking          # remote read if cmdallow covers you
chronyc -n -h 198.51.100.40 sources -v
```

Config-audit pointers when you land on the host: `bindcmdaddress`,
`cmdport`, `cmdallow`/`cmddeny`, `opencommands`, `cmdratelimit` in
`/etc/chrony/chrony.conf` — and remember `allow` (NTP service) is
independent of `cmdallow` (command protocol).

Post-foothold local-privesc lane (added 2026-12-03): if you already have
code execution as the `chrony` service account, note the 2025 chronyc
socket-creation race (SUSE-SU-2025:3794-1, the same class as CVE-2020-14367):
a race while `chronyc` creates its client socket under `/run/chrony` can be
abused to escalate from the `chrony` user to root. This is a
privilege-escalation primitive once you are on the box, not a network
probe — relevant when 123/udp recon pivots into a shell on the time host.

## Phase 2 — Timeroasting on Active Directory (observed chain)

MS-SNTP: a DC's NTP responses carry a MAC keyed by the requesting computer account's NT hash —
keyed by an RID the requester chooses, with no authentication of the requester (Secura /
Tom Tervoort, 2024). The harvest is offline-crackable `MD5(NT-hash || 48-byte NTP-response)`.

```bash
# observed form — netexec module against the DC:
nxc smb dc.example.com -k -M timeroast
# TIMEROAST 1000:$sntp-ms$f53a0ae3...$1c0111e900000000...
# RID:hash per line — every machine/trust account, one datagram each

# standalone: Secura's timeroast.py / timeroast.ps1 do the same RID walk
# crack with hashcat mode 31300 (MS SNTP), --username to keep RIDs:
# mode 31300 lands in mainline hashcat 7.0.0 — on older builds it is beta-only or absent,
# so confirm `hashcat --version` >= 7.0.0 before claiming "uncrackable" from a null result:
hashcat -m 31300 -a 0 --username hashes.txt wordlists/machine-names.txt
```

Who answers the oracle (precondition, verified against the Secura whitepaper and field tooling):
**computer accounts and group-managed service accounts (gMSA) respond to MS-SNTP**; standalone
MSA, delegated MSA (dMSA), and ordinary user accounts do **not** — so the RID set that yields
hashes is the machine/gMSA population, not every principal in the domain. Map that before you
report coverage; an empty response for a RID can mean "not a computer account," not "no such RID."

What cracks: pre-created / pre-Windows-2000 machine accounts whose password equals their name,
admin-reset "convenient" passwords, and trust accounts — the classic wordlists are
computer-name-derived (lowercased hostname, hostname$). Map cracked RIDs to names afterward via
NULL-session SMB or any authenticated lookup (Secura notes the hashes themselves carry no names).
A cracked machine account is an identity: Kerberos/NTLM as that machine, RBCD and AD-CS chains
downstream. Report as Critical when a password falls, High as exposure otherwise — the oracle
itself is one UDP packet per machine account, invisible to auth logging.

## Phase 3 — Version-history CVE lane (verify before claiming)

Beyond CVE-2013-5211, ntpd carries a known remote-CVE tail (buffer overflows in mode 7 handling
on ancient 4.2.x, crypto-NAK/zero-origin time-shifting DoS classes). Rule: only claim what the
Phase 0 version string supports, checked against NVD — the observed record has zero exploitation evidence
for these, and old-daemon monlist almost always pays before memory bugs do. On defense-facing
reports, the version leak itself (Phase 0) is the finding that justifies the upgrade push.

Verified additions to the CVE lane (2026-11-13, rewritten from HackTricks;
each checked against the primary record):

- **CVE-2023-26551 … CVE-2023-26554 (ntp 4.2.8p15 and earlier; fixed
  4.2.8p16)** — out-of-bounds writes in `libntp/mstolfp.c` (ntp.org Sec 3806,
  confirmed in the 4.2.8-series changelog). Direction matters: the records
  describe a **malicious server attacking the client-side `ntpq` process**,
  not ntpd. The operator exposure is your own tooling — never point an
  unpatched diagnostic `ntpq` at arbitrary Internet hosts; the 2023 group
  also includes **CVE-2023-26555** (`praecis_parse()` in the Palisade
  reference-clock driver, Sec 3807), which needs a manipulated
  reference-clock input path, not the network port.
- **CVE-2023-33192 (ntpd-rs before 0.3.3)** — the Rust implementation does
  not validate NTS-cookie length in received packets; one crafted packet
  **crashes the server, including deployments not configured for NTS**
  (CVE record, GitHub CNA). Port-123 DoS on a modern stack — check the
  daemon family, not just the port.
- **CVE-2025-58066 / GHSA-4855-q42w-5vr4 (ntpd-rs 1.2.0–1.6.1, server
  mode)** — a response/request validation error: the server replies even to
  *other servers' response* packets, so one spoofed packet naming server B
  can make two exposed ntpd-rs servers loop replies at each other
  indefinitely (a self-sustaining two-node storm — a different primitive
  from spoofed-source amplification). Fixed in 1.6.2; client-only configs
  unaffected. Detection shape on a monitored network: alternating UDP/123
  traffic between two servers with no client requests in sight. Vendor
  (X41-2025-002) interim workaround worth citing in the report: firewall
  packets arriving from unprivileged source ports toward the daemon.
- **NTPsec 2026 NTS-parsing cluster (the live DoS class this year)** — NTPsec
  is the third daemon family (an ntpd fork), and its 2026 advisories are all
  NTS-extension parsing crashes, the same bug *class* as the ntpd-rs
  CVE-2023-33192 cookie-length crash one family over. The load-bearing one is
  **CVE-2026-102483** (NTPsec ntpd 1.1.4–1.2.5, fixed 1.2.6): a reachable
  assertion (CWE-617, CVSS 7.5, `AV:N/PR:N/.../A:H`) lets a **remote,
  pre-auth** attacker terminate the daemon with a single NTS request carrying
  an excess of NTS Cookie Placeholder extension fields — one crafted packet,
  observe the restart, stop. Siblings in the same release: CVE-2026-121505
  (malicious NTS-KE *server* over-declaring a record length — info leak, needs
  you to be the upstream time source, Low), CVE-2026-121506 (out-of-bounds in
  NTS *client* extension parsing, CVSS ~7.4 — malicious-server direction), and
  CVE-2026-18321 (Zyfer reference-clock buffer overflow — local refclock path,
  not the network port). Operator takeaway: **branch on the daemon family, not
  just the port** — "123/udp open" could be ntpd, chronyd, ntpd-rs, or NTPsec,
  and the live 2026 finding (a one-packet NTS crash) exists only on specific
  families and versions. Interim mitigation to cite: restrict inbound NTP/NTS
  to trusted hosts at the firewall; fix is the version bump.

## Phase 4 — NTS and the 4460/tcp key-establishment surface (added 2026-11-13)

Network Time Security (RFC 8915) moves the crypto to a separate
**TLS 1.3 channel on 4460/tcp** (`ntske/1` via ALPN) that keys authenticated
NTP packets. For recon it is a TLS endpoint like any other:

```bash
nmap -sV -p 4460 --script ssl-enum-ciphers,ssl-cert 198.51.100.40
openssl s_client -connect 198.51.100.40:4460 -alpn ntske/1 -tls1_3 -ign_eof
```

Read it like a TLS assessment: weak/legacy cipher negotiation, certificate
validation failures, unexpected trust anchors, a missing `ntske/1` ALPN
answer, and parser robustness (CVE-2023-33192 above is the worked example
of NTS-adjacent code crashing a daemon). One conceptual anchor for reports:
NTS authenticates the *source* of time — it cannot make a genuinely trusted
but malicious server truthful (see Phase 5).

## Phase 5 — Attacking time itself: malicious sources, shifting, pools (added 2026-11-13)

Amplification and hash-oracles are not the only lanes; the integrity of time
is the target on authenticated deployments too:

- **Time-shift/delay attacks.** An on-path attacker can drop or delay
  packets even against authenticated NTP; RFC 9523's **Khronos** mechanism
  (robust selection over a large diverse pool) is the standardized defense.
  chrony's `maxdistance`, `maxjitter`, and `minsources` are the practical
  source-selection safeguards to audit — configuration controls, not a
  Khronos implementation.
- **Malicious time source vs SNTP clients.** Steer an unauthenticated SNTP
  client to a server you control (config, DHCP, DNS) and it accepts shifted
  mode-4 replies — the reply must copy the request's transmit timestamp
  into its origin field (RFC 5905 mechanics), so this is a malicious-*source*
  attack, not blind spoofing. A 2025 client study (SIDN Labs) found tested
  `systemd-timesyncd`, macOS, and W32Time clients accepting malicious time
  under this prerequisite while full NTP clients rejected the tested
  offsets — check the actual client before claiming universal impact. A
  shifted clock breaks Kerberos and every time-bound control downstream
  ([[kerberos]]); in a lab, a minimal mode-4 responder or a `chronyd`
  config with `local stratum 8` + `allow` demonstrates the effect cleanly,
  then restore the clock.
- **Pool concentration.** Authentication diversity is illusory when the
  "independent" servers share an operator: a 2026 NDSS measurement of the
  NTP Pool found most active servers cluster under a small fraction of
  independent operators, and well-placed high-capacity registrations could
  capture the bulk of country-zone traffic. On assessment, resolve pool
  names repeatedly from multiple vantage points and group answers by
  operator/ASN/prefix — four addresses are not four trust domains. For
  critical clients the recommendation writes itself: pinned, independently
  administered NTS sources.

Config-audit pointers beyond chrony: `/etc/ntp.conf` (`restrict`/`kod`,
`disable monitor`, `nts enable`), `/etc/chrony/chrony.conf`, and
`/etc/systemd/timesyncd.conf` (client-side server steering — the Phase 5
prey).

## Config-level failure modes — VULNERABLE/SECURE pairs

NTP has almost no application code on the operator's side; its failure modes
live in the daemon config. These are the pairs to recognize on an engagement
and to hand back in remediation. Every directive below is verified against the
ntp.org Access Control Options page and the Red Hat NTP guide.

**ntpd — the `restrict` lines (the monlist/amplification gate).** The default
reflex is `restrict` without `noquery`, which leaves mode-6/mode-7 queries
(readvar, peers, and on old builds monlist) answering the whole internet:

```conf
# VULNERABLE — queries open to the world; on pre-4.2.7p26 this is the 556.9x reflector
restrict default nomodify notrap          # no noquery -> readvar/peers/monlist answer anyone
# (and no `disable monitor`, so monlist keeps a client census)

# SECURE — default-deny queries, rate-limit + KoD, monitor off, loopback kept open
restrict default limited kod nomodify notrap nopeer noquery
restrict -6 default limited kod nomodify notrap nopeer noquery
restrict 127.0.0.1                          # local management stays usable
restrict ::1
disable monitor                            # kills the monlist census (CVE-2013-5211 class)
```

Facts that make the secure line work: `noquery` denies ntpq/ntpdc queries
while leaving *time service* untouched (clients still sync), so it is safe to
set on a pure time server; `kod` (send a Kiss-o'-Death rate-limit packet)
requires `limited` to function; `disable monitor` removes the monlist data
structure that is both the client census and the amplifier. Red Hat's guidance
is explicit: **do not remove `noquery` from the default restrict line on any
publicly reachable NTP host** — that is the amplification exposure. `ignore`
is the blunt instrument (drops everything, including time service).

**chronyd — the command plane (`cmdallow`/`bindcmdaddress`).** The equivalent
mistake is exposing the 323/udp command protocol to the network (Phase 1.5):

```conf
# VULNERABLE — command port bound to all interfaces and allowed from a wide range
bindcmdaddress 0.0.0.0
cmdallow 198.51.100.0/24                    # remote chronyc monitoring to a whole subnet

# SECURE — command plane stays on loopback (the default); NTP service allow is separate
# (no bindcmdaddress / no cmdallow line = localhost + Unix-socket only)
allow 198.51.100.0/24                       # this grants TIME service only, not commands
cmdratelimit                               # rate-limit the command port if it must be exposed
```

The trap is conflating `allow` (who may use the NTP time service) with
`cmdallow` (who may issue `chronyc` monitoring commands) — they are
independent, and an admin who opens `allow` for legitimate clients has not
opened the command plane unless they *also* set `bindcmdaddress` to a
non-loopback address plus a matching `cmdallow`. Report the exposed-command
case as an information-disclosure finding (sources/clients/serverstats leak),
not as a time-service issue.

## Operational note — your own clock

Kerberos fails on skew: before any AD attack in this chain, sync to the target's time service
(`ntpdate dc.example.com` — the line 18 observed engagements carry as tooling). The DC's NTP answer
also confirms 123/udp reachability before you commit to the Timeroasting walk.

## Reporting notes

- Version/peer leaks: Info, bundled; monlist census: Low/Medium with the client list as impact.
- Internet-facing monlist: High infrastructure finding — cite CVE-2013-5211, measured byte ratio,
  remediation (upgrade past 4.2.7p26 / disable monlist / `restrict ... noquery` / BCP 38 ingress
  filtering for the spoofing substrate).
- Timeroasting: High (oracle) / Critical (cracked account) — include RID range, hash format,
  cracked account name/password, and downstream abuse proof; remediation is rotating machine
  passwords (which breaks nothing when done right) plus treating 123/udp exposure on DCs as a
  decision, not a default.
- Never demonstrate reflection toward third parties; a size comparison between your probe and the
  response is complete evidence.

## CVE quick table (verified)

Weighted to what defines a *live* technique now; older entries carry one line
of context. Each row was checked against the primary record (NVD / GHSA /
vendor advisory) at this refresh — the `## References` trail lists the URLs.
Gate every claim on the Phase 0 version string **and** the daemon family.

| Daemon / pkg | CVE | Versions | Problem (attacker view) | Fixed |
|---|---|---|---|---|
| ntpd | CVE-2013-5211 | < 4.2.7p26 | monlist (`REQ_MON_GETLIST`) answers a forged-source request with a ~556.9x-larger reply — the classic reflector; in-the-wild Dec 2013 | 4.2.7p26 |
| NTPsec ntpd | **CVE-2026-102483** | 1.1.4 – 1.2.5 | **Remote pre-auth daemon kill**: one NTS request with excess NTS Cookie Placeholder extension fields hits a reachable assertion (CWE-617, CVSS 7.5) — one packet, daemon exits | 1.2.6 |
| NTPsec ntpd | CVE-2026-121506 | ≤ 1.2.5 | Out-of-bounds in NTS *client* extension parsing (CVSS ~7.4) — malicious-server direction | 1.2.6 |
| NTPsec ntpd | CVE-2026-121505 | ≤ 1.2.5 | Malicious NTS-KE *server* over-declares a record length → client info leak; needs you to be the upstream source (Low) | 1.2.6 |
| NTPsec ntpd | CVE-2026-18321 | ≤ 1.2.5 | Buffer overflow in the Zyfer reference-clock driver → DoS; local refclock path, not the network port | 1.2.6 |
| ntpd-rs (server) | **CVE-2025-58066** | 1.2.0 – 1.6.1 | Server replies to *other servers' responses* → two spoofed-named servers loop replies forever (self-sustaining storm); workaround = firewall unprivileged source ports | 1.6.2 |
| ntpd-rs | CVE-2023-33192 | < 0.3.3 | One crafted packet with an invalid NTS-cookie length crashes the server — even on deployments not configured for NTS | 0.3.3 |
| ntpq (client) | CVE-2023-26551 … 26554 | ntp ≤ 4.2.8p15 | OOB writes in `libntp/mstolfp.c` — a **malicious server attacks your own `ntpq`**, not ntpd; don't point an unpatched ntpq at arbitrary hosts (Gentoo GLSA 202507-05) | 4.2.8p16 |
| ntpd (refclock) | CVE-2023-26555 | ntp ≤ 4.2.8p15 | `praecis_parse()` in the Palisade reference-clock driver — needs a manipulated refclock input path | 4.2.8p16 |
| chronyc (local) | SUSE-SU-2025:3794-1 | — | Socket-creation race under `/run/chrony` escalates `chrony`→root (CVE-2020-14367 class); post-foothold only | vendor update |

Theme to carry into reports: in 2025–2026 the live network-reachable DoS class
is **NTS / response-validation parsing** (NTPsec CVE-2026-102483, ntpd-rs
CVE-2025-58066 and CVE-2023-33192), not the memory bugs of the 4.2.x era — but
old-daemon monlist (CVE-2013-5211) still pays before any of them on an
internet-facing legacy host, and on a DC Timeroasting (no CVE — a design abuse
of MS-SNTP) outranks everything.

## Appendix — Tool map

- **nmap** (`-sU -p 123 -sV`; `ntp-info`/`ntp-monlist` scripts) — Phases 0-1.
- **ntpq** (`-c readvar`, `-c peers`, `-c monlist`, `-c mrulist`) — Phases 0-1.
- **ntpdate** — engagement-side clock sync (tooling, not attack) — operational note.
- **netexec (nxc)** — `-M timeroast` module: the field's harvest form — Phase 2.
- **timeroast.py / timeroast.ps1 (Secura)** — standalone RID walk — Phase 2.
- **hashcat** — mode 31300 (MS SNTP) with `--username` — Phase 2.
- Tools vault companions by name: nmap, netexec, hashcat.

CVE index: CVE-2013-5211 (ntpd monlist REQ_MON_GETLIST/REQ_MON_GETLIST_1 traffic amplification,
pre-4.2.7p26, in-the-wild Dec 2013 — NVD; amplification class tracked under CISA TA14-017A,
NTP BAF 556.9). Timeroasting is a design abuse of MS-SNTP, not a CVE — cite the Secura whitepaper.
Added 2026-11-13: CVE-2023-26551–26554 (client-side ntpq/mstolfp OOB, fixed 4.2.8p16 — ntp.org
Sec 3806) and CVE-2023-26555 (Palisade driver praecis_parse, Sec 3807); CVE-2023-33192
(ntpd-rs NTS-cookie crash, pre-0.3.3); CVE-2025-58066 / GHSA-4855-q42w-5vr4 (ntpd-rs
1.2.0–1.6.1 server response-loop storm, fixed 1.6.2). Added 2026-12-03: the NTPsec 2026
NTS-parsing cluster (CVE-2026-102483 reachable-assertion daemon kill 1.1.4–1.2.5 fixed 1.2.6;
CVE-2026-121505/121506 NTS-KE/client parsing; CVE-2026-18321 Zyfer refclock). See the CVE quick
table above for the version/family gates.

## Coverage closeout — falsifiable claims

Know when you are done and be able to defend it. Frame coverage as claims you
actively tried to *disprove*: a claim you attacked and could not break is
evidence; a ticked checklist is not. For each, record the method, the exact
probe, the result, and the boundary you did not cross so any residual-risk
line stays honest.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| 123/udp answers mode-6 queries to an unauthenticated caller | `readvar`/`peers` return nothing remotely (`restrict ... noquery` in force), only time service answers (Phase 0/1) |
| The daemon is a monlist amplifier | `monlist`/mode-7 refused or `disable monitor` set; a modern nonce-gated `mrulist` handshake is the version tell that closes it (Phase 1) |
| The daemon family/version carries a network-reachable CVE | Phase 0 version string + family checked against the CVE quick table; no row applies, or the fixed version is deployed (Phase 3) |
| A single crafted NTS packet crashes or loops the daemon | one-packet probe observed no restart/loop (not on an affected NTPsec/ntpd-rs version) — tested with one packet, never a flood (Phase 3/4) |
| A DC leaks machine-account hashes over 123/udp | a bounded RID range returns no `$sntp-ms$` material; remember only computer/gMSA accounts answer (Phase 2) |
| A harvested hash cracks to a usable credential | the bounded machine-name/wordlist run on hashcat ≥ 7.0.0 mode 31300 yields nothing — state the wordlist and that stronger passwords may still fall (Phase 2) |
| chrony's command plane is exposed on the network | 323/udp refused or `Not authorised`; `cmdallow`/`bindcmdaddress` keep it loopback-only (Phase 1.5) |
| The 4460/tcp NTS-KE channel has a TLS weakness | cipher/cert/ALPN enumeration shows TLS 1.3, valid chain, `ntske/1` answered (Phase 4) |
| An unauthenticated SNTP client accepts a shifted clock | the specific tested client (systemd-timesyncd / W32Time / full ntpd) rejected the offset under the malicious-source prerequisite — name the client, do not generalize (Phase 5) |

The claim you can rarely close from the network alone: whether weak
machine-account passwords exist behind a Timeroasting oracle you could not
crack — name it as residual risk gated on the customer's password policy, not
as a clean result.

## References

Primary records consulted for this methodology; each load-bearing version
gate, flag, and protocol behavior above traces to one of these.

- NVD, CVE-2013-5211 (ntpd monlist amplification) — https://nvd.nist.gov/vuln/detail/CVE-2013-5211
- CISA TA14-017A (UDP amplification, NTP BAF 556.9) — https://www.cisa.gov/news-events/alerts/2014/01/17/udp-based-amplification-attacks
- GHSA-4855-q42w-5vr4 / CVE-2025-58066 (ntpd-rs server response loop) — https://github.com/advisories/GHSA-4855-q42w-5vr4
- X41 D-Sec advisory X41-2025-002 (ntpd-rs DoS, firewall workaround) — https://x41-dsec.de/lab/advisories/x41-2025-002-ntpdrs/
- NVD, CVE-2023-33192 (ntpd-rs NTS-cookie length crash) — https://nvd.nist.gov/vuln/detail/CVE-2023-33192
- Debian tracker, CVE-2026-102483 (NTPsec NTS Cookie Placeholder daemon terminate) — https://security-tracker.debian.org/tracker/CVE-2026-102483
- Red Hat, CVE-2026-121505 (NTPsec malicious NTS-KE record-length info leak) — https://access.redhat.com/security/cve/CVE-2026-121505
- Red Hat, CVE-2026-121506 (NTPsec NTS client extension OOB) — https://access.redhat.com/security/cve/CVE-2026-121506
- Red Hat Bugzilla, CVE-2026-18321 (NTPsec Zyfer refclock overflow) — https://bugzilla.redhat.com/show_bug.cgi?id=2509863
- Gentoo GLSA 202507-05 (NTP multiple vulnerabilities, 4.2.8p16; ntpq-only CVEs) — https://security.gentoo.org/glsa/202507-05
- SUSE-SU-2025:3794-1 (chronyc socket-creation race, local privesc) — https://www.suse.com/support/update/announcement/2025/suse-su-20253794-1/
- Secura whitepaper, "Timeroasting, Trustroasting and Computer Spraying" (Tom Tervoort) — https://www.secura.com/uploads/whitepapers/Secura-WP-Timeroasting-v3.pdf
- SecuraBV/Timeroast (tooling; RID walk) — https://github.com/SecuraBV/Timeroast
- Huntress, "Detecting Timeroasting" (detection signature) — https://www.huntress.com/blog/detecting-timeroasting
- ntp.org, Access Control Options (`restrict`, `noquery`, `limited`, `kod`, `disable monitor`) — https://ntp.org/documentation/4.2.0/accopt
- Red Hat, Configure NTP (don't remove `noquery` on public hosts) — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/deployment_guide/s1-configure_ntp
- chronyc(1) / chrony.conf(5) (command plane: `bindcmdaddress`, `cmdallow`, `cmdratelimit`, `opencommands`) — https://chrony-project.org/documentation.html
- RFC 8915, Network Time Security (NTS-KE on 4460/tcp, ALPN `ntske/1`) — https://www.rfc-editor.org/rfc/rfc8915
- RFC 5905, NTPv4 (origin-timestamp mechanics behind Phase 5) — https://www.rfc-editor.org/rfc/rfc5905
- RFC 9523, Khronos (robust source selection vs time-shift) — https://www.rfc-editor.org/rfc/rfc9523
- hashcat, example hashes (mode 31300 `$sntp-ms$`) — https://hashcat.net/wiki/doku.php?id=example_hashes
