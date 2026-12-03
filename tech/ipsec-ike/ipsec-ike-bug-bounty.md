---
technology: "IPsec/IKE VPN"
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
last-refresh: "2026-12-03"
family: network-services
layer: "VPN key exchange and network-layer crypto (IKE/ISAKMP on UDP 500, NAT-T UDP 4500, ESP/AH payloads)"
standards: "RFC 2409 (IKEv1), RFC 7296 (IKEv2), RFC 3947 (NAT-T), RFC 7383 (IKEv2 fragmentation)"
status: "upstream-only — bucket-2 new-unit, zero corpus evidence by design"
ht-source:
  - "rewritten from HackTricks (src/network-services-pentesting/ipsec-ike-vpn-pentesting.md), CC BY-NC 4.0, accessed 2026-11-13"
provenance: "upstream-only: rewritten from HackTricks per the third-party-reference rule, with every load-bearing claim re-verified against primary sources — NVD/CERT VU#857035 + Felsch et al., USENIX Security 2018 for CVE-2018-5389 and the IKEv1 Bleichenbacher CVE family; Check Point sk185033 for CVE-2026-50751; ZDI/TrendAI advisory for CVE-2026-33824; ikeforce flag semantics grounded against the tools vault ikeforce note. Zero corpus evidence by design (new-unit wave 3, 2026-11-13). Enriched 2026-12-03 to the FastAPI methodology standard (triage table, VULNERABLE/HARDENED config pairs, per-phase evidence and decision points, verified current-year CVE quick table, coverage-closeout and a references trail); current-year advisories re-verified against primary sources — strongSwan security blog (CVE-2026-78135 / -78133 / -25075, CVE-2025-62291), ZDI + NVD (CVE-2026-33824), Check Point blog + sk185033 + NVD (CVE-2026-50751), WatchGuard PSIRT + Rapid7 + NVD (CVE-2025-9242 / -14733, CVE-2026-19317), Libreswan via osv.dev / Red Hat (CVE-2026-12413, CVE-2026-94453, CVE-2024-2357). Corrected one verifiable error: CVE-2018-5389 CVSS 8.8 → NVD/Tenable v3 base 5.9. No companion overview file (ipsec-ike.md) present at enrichment time; the methodology file was edited in place only."
---

# IPsec/IKE VPN pentesting

Target model: an IKE daemon answering on UDP 500 (and UDP 4500 once NAT
traversal kicks in) — site-to-site concentrators, remote-access VPN
gateways, firewall VPN blades. Everything here is about the VPN
**endpoint and its key exchange**, not about breaking ESP after the fact.
This is the IPsec world: not [[openvpn]] (TLS-based, X.509-centric, its
own unit) and not [[pptp]] (PPP over GRE with MS-CHAPv2) — see the
contrast section at the bottom before cross-applying techniques.

Related pivoting pages once a tunnel is up: [[socks-bug-bounty|SOCKS]]
and [[turn-bug-bounty|TURN relay]].

## Transit vs endpoint — pick your attack frame first

An IPsec target can be approached three ways, and confusing them wastes
engagement time:

1. **Transit (on-path).** You can observe or intercept the wire: capture
   an IKEv1 Aggressive Mode exchange and crack the PSK offline; stand up
   a fake responder to harvest XAuth usernames/passwords. Precondition:
   a position between client and gateway (authorized only, always).
2. **Endpoint (the gateway itself).** Pre-auth parsing bugs in the IKE
   daemon: Vendor ID handling, IDi/certificate payload parsing in
   IKE_SA_AUTH, fragment reassembly. This is memory-corruption territory
   (see CVE-2026-33824 below) and needs appliance-version intelligence.
3. **Post-auth (the inner network).** The VPN's real prize is the
   network behind it. A working group name + PSK + user credential set
   is a foothold: treat a successful connection as the start of internal
   enumeration, not the finish line.

## Where the money is (triage priority)

| Priority | Class | Typical IPsec/IKE shape | Typical severity |
|---|---|---|---|
| 1 | Pre-auth memory corruption in the IKE daemon | Fragment reassembly, VID/cert/IDi payload parsing (CVE-2026-33824 Windows IKEEXT; WatchGuard `iked`; Libreswan `pluto`) | Critical (RCE / SYSTEM) |
| 2 | Authentication bypass | IKEv1 legacy-client bypass (CVE-2026-50751); state-machine gaps accepting CREATE_CHILD_SA before auth (CVE-2026-78135) | Critical–High |
| 3 | Aggressive-mode PSK capture + offline crack | `AUTH=PSK` accepted in aggressive mode; weak group PSK | High (tunnel access) |
| 4 | Main-mode PSK offline crack | Active DH interference (CVE-2018-5389) + weak PSK | High |
| 5 | XAuth credential capture / online guessing | Fake responder (fiked) on-path; directory-backed guessing | High |
| 6 | Pre-auth DoS of the IKE daemon | Malformed-fragment / REKEY crashes (CVE-2026-19317, CVE-2026-12413, CVE-2026-25075) | Medium–High |
| 7 | Weak-crypto / legacy-config disclosure | 3DES / MD5 / DH-1,2 accepted; IKEv1 enabled where IKEv2 suffices | Low–Medium (hardening) |
| 8 | Information disclosure | VID version leak, group-name enumeration oracle, ID-in-clear (aggressive mode) | Low–Medium |

The map: Phases 0–2 build the target model (service, transform, group);
Phases 3–5 are the credential/tunnel path where most engagement value
lands; the endpoint parser bugs (priorities 1–2, 6) are version-gated and
need the Phase 1 fingerprint *before* you send a single exploit packet.

### Noise and scope discipline

Everything here is single-handshake and low-volume by default. What *not*
to do at volume on a production gateway:

- **The full transform walk** (Phase 1) is thousands of proposals,
  including museum-piece algorithms — rate-limit it, run it only where
  authorized, and stop at the first accepted SA you need.
- **Group-name and XAuth guessing** (Phases 2, 4) are live authentication
  traffic: honor lockout policy, never parallelize, prefer credentials you
  already hold over blind guessing.
- **Malformed / fragmented packet probes** against a daemon are potential
  crashers — one packet, observe, stop; a crash-and-respawn is the proof,
  a flood is an outage.
- **Version-gated RCE** is report-and-stop: confirm the build and cite the
  advisory rather than firing the exploit.

A UDP service that goes silent may be rate-limiting, not down — back off
rather than escalating the probe rate.

## Phase 0 — Confirm the service

```bash
nmap -sU -p 500,4500 198.51.100.10
nmap -sU -p 500 --script ike-version 198.51.100.10
```

UDP 500 open is ISAKMP; UDP 4500 means NAT-T is in play and some
gateways answer *only* there — probe both. Silence on 500/4500 is not
proof of absence: aggressive rate limiting and drop-on-bad-proposal
behavior look identical to no service.

Expected signal and evidence to capture:

- `500/udp open ike` (or `open|filtered`) with an `ike-version` block
  naming the vendor / VID lines confirms a live daemon. Save the full NSE
  output verbatim — the VID list seeds Phase 1 fingerprinting.
- `open|filtered` on both ports with no NSE response is the ambiguous
  case; resolve it with an active `ike-scan -M` probe (Phase 1) before
  judging — a bare UDP `open|filtered` is weak evidence on its own, so
  pair it in the report with the Phase 1 handshake that proves the
  service.

**Decision point.** If only 4500 answers, run every later
`ike-scan`/`ikeforce` command against 4500 with NAT-T encapsulation
(`ike-scan --nat-t`); a daemon that answers only on 4500 silently drops
500 and will read as "no service" to a 500-only probe. Record the exact
`nmap`/`ike-scan` line, timestamp, and source IP — UDP scan results are
easy to dispute without them.

## Phase 1 — Find a valid transform (IKEv1)

An IKEv1 policy accepts only specific transform combinations
(encryption, hash, auth method, DH group, lifetime). Until you name one
the gateway accepts, most further work stalls. The classic tool is
ike-scan: by default it sends main mode with a single proposal carrying
eight transforms and prints what comes back.

```bash
ike-scan -M 198.51.100.10
```

Read the summary line at the end of the run:

- `1 returned handshake; 0 returned notify` — the gateway negotiates
  IKE and at least one proposed transform was acceptable; the accepted
  SA line (Enc/Hash/Group/Auth) is your transform.
- `0 returned handshake; 1 returned notify` — IKE is alive but every
  transform was rejected; enumerate proposals one by one.
- `0 returned handshake; 0 returned notify` — inconclusive: filtering,
  loss, rate limiting, or a silent-drop implementation. Do not call this
  "no VPN".

Generate proposal space and walk it (rate-limit this — it is a huge
probe set and includes museum-piece algorithms; use only where
authorized):

```bash
for ENC in 1 2 3 4 5 6 7/128 7/192 7/256 8; do
  for HASH in 1 2 3 4 5 6; do
    for AUTH in 1 2 3 4 5 6 7 8 64221 64222 64223 64224 65001 65002 65003 65004 65005 65006 65007 65008 65009 65010; do
      for GROUP in 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18; do
        echo "--trans=$ENC,$HASH,$AUTH,$GROUP"
      done
    done
  done
done > ike-dict.txt

while read t; do
  (echo "hit: $t" && sudo ike-scan -M $t 198.51.100.10) \
    | grep -B14 "1 returned handshake" | grep "hit:"
done < ike-dict.txt
```

If main mode stays silent even for sane transforms, retry the same walk
in aggressive mode:

```bash
while read t; do
  (echo "hit: $t" && ike-scan -M --aggressive -P aggr.txt $t 198.51.100.10) \
    | grep -B7 "SA=" | grep "hit:"
done < ike-dict.txt
```

Transform notation is `--trans=$Enc,$Hash,$Auth,$DH`. DH groups worth
knowing by number: 1 = 768-bit MODP, 2 = 1024-bit, 14 = 2048-bit,
15 = 3072-bit. Groups 1 and 2 are obsolete; seeing them accepted
identifies an appliance from another era and predicts the rest of its
security posture. `AUTH=PSK` in the response is the finding that makes
the whole aggressive-mode crack chain (Phase 3) available.

ikeforce automates the same discovery and more (flag semantics grounded
against the tools vault ikeforce note): `ikeforce 198.51.100.10 -a -s 1`
cycles accepted transform sets and prints them; feed one back as
`-t <enc> <hash> <auth> <dh>` in later phases. The isaudits `iker.py`
script drives ike-scan through the same loops if you prefer that
harness.

**Evidence to capture:** the accepted SA line verbatim
(`Enc=3DES Hash=SHA1 Group=2 Auth=PSK`), the exact `--trans=` string that
produced it, and the gateway's response packet (`ike-scan -v` or a pcap).
That one line is both a finding (which weak transforms the policy accepts)
and the key material that selects your Phase 2–3 path.

```
# VULNERABLE — strongSwan/ipsec.conf accepting museum-piece proposals + aggressive mode
conn remote-access
    keyexchange=ikev1
    aggressive=yes                 # ID + PSK hash exposed pre-auth (Phase 3)
    ike=3des-sha1-modp1024         # 3DES / SHA-1 / DH-2 — crackable, pre-quantum
    authby=secret                  # shared group PSK, often low-entropy

# HARDENED — IKEv2, strong transforms, no aggressive mode, no weak DH
conn remote-access
    keyexchange=ikev2              # IKEv2 has no aggressive mode at all
    ike=aes256-sha384-modp3072     # DH-15+, SHA-2
    esp=aes256gcm16-modp3072
    authby=rsasig                  # certificate/EAP auth; avoid a bare group PSK
```

An accepted SA using DH-1/DH-2, 3DES, or MD5/SHA-1 is a reportable
hardening finding on its own, and it predicts the rest of the appliance's
posture. `AUTH=PSK` returned in aggressive mode is the specific finding
that unlocks Phase 3.

### Fingerprint the implementation

Retransmission backoff timing plus Vendor ID (VID) payloads usually
identify the vendor:

```bash
ike-scan -M --showbackoff 198.51.100.10
```

The backoff-pattern table ends in an implementation guess (e.g. a Cisco
concentrator); treat it as a hypothesis to corroborate, since firmware,
proxies and packet loss distort timings. nmap's `ike-version` NSE gives
a second opinion.

Vendor quirk worth knowing: some IKEv2 daemons embed appliance version
data in non-standard VID payloads of the IKE_SA_INIT response — one
WatchGuard Fireware format is a 32-byte hash followed by base64 that
decodes to `VN=<version> BN=<build>`. Single-packet, pre-auth version
disclosure:

```bash
echo 'Vk49MTIuMTEuMyBCTj03MTk4OTQ=' | base64 -d   # -> VN=12.11.3 BN=719894
```

Not an RFC behavior — a vendor fingerprint you can use to scope
vulnerable builds before sending any exploit traffic.

## Phase 2 — Find the group name (ID)

With a transform in hand, the next unknown for remote-access VPNs is the
identity/group name the gateway expects. This is only enumerable where
the gateway behaves differently for valid and invalid IDs — many
deliberately do not, and then this phase is dead; move to sniffing or
credentials you already hold.

```bash
# Does a fake ID produce a hash at all?
ike-scan -P -M -A -n fakeID 198.51.100.10
```

If random IDs get no hash but some candidate does, that difference is
your oracle. Walk a group-name wordlist (SecLists carries an
ike-groupid.txt; the ikeforce repo ships groupnames.dic):

```bash
while read id; do
  (echo "Found ID: $id" && sudo ike-scan -M -A -n $id 198.51.100.10) \
    | grep -B14 "1 returned handshake" | grep "Found ID:"
done < ike-groupid.txt
```

ikeforce's enumeration mode (`ikeforce 198.51.100.10 -e -w groupnames.txt -s 1`)
tries several behavioral distinguishers of its own — Cisco Dead Peer
Detection responses, response-count differences, `INVALID-ID-INFORMATION`
notifications — after first characterizing the server with random IDs.
Expect false positives/negatives; the ike-scan loop above is the more
conservative instrument.

The cheap alternative when you are on-path: **sniff the ID**. In
aggressive mode the client's identity goes out in the clear in message 1
(Network Security Assessment, 3rd ed.), so a capture of a real client
connection hands you the group name without touching the gateway.

**Scope discipline and evidence.** Group-name brute force is live traffic
against a production gateway: rate-limit hard (`-s 1` in ikeforce, a
`sleep` in the ike-scan loop), cap the wordlist to plausible tokens
(company / product / site names), and never parallelize. A found ID is
low-value by itself — capture it alongside the response that distinguished
it (the hash-vs-no-hash or notify diff), because the oracle *behavior* is
the reportable finding, not just the name you recovered.

## Phase 3 — Capture and crack the PSK (aggressive mode)

Aggressive mode + PSK + a valid group name = an offline-crackable hash,
today exactly as in the original ERNW pskattack writeup:

```bash
ike-scan -M -A -n <group_id> --pskcrack=hash.txt 198.51.100.10
psk-crack -d wordlist.txt hash.txt          # ike-scan's own cracker
# or: convert with ikescan2john and run john, or hashcat directly:
hashcat -m 5400 hash.txt wordlist.txt       # IKE-PSK SHA-1
hashcat -m 5300 hash.txt wordlist.txt       # IKE-PSK MD5 — match the negotiated hash
```

Aggressive mode also leaks the *client's* identity pre-auth (the ID must
travel in the clear so the gateway can pick the right PSK when multiple
groups/users exist) — check captured or elicited handshakes for
`ID(Type=ID_USER_FQDN, ...)` lines.

A cracked group PSK is a shared secret, not a user password: record it
as reusable key material and test it against other services only if the
rules of engagement cover credential reuse.

**Evidence and discipline.** Capture the raw `hash.txt`, the *negotiated*
hash algorithm (it decides hashcat mode 5300 vs 5400 — a mismatch wastes
the whole crack run), and the recovered PSK only as a redacted prefix in
the report. The crack is offline — zero traffic to the target — so the one
on-wire step is the single aggressive-mode handshake that produced the
hash. One handshake is enough; do not loop it. The finding stands even if
the PSK resists your authorized wordlist: *aggressive mode offering a
PSK-authenticated SA at all* is the reportable weakness, and the crack
difficulty is a severity modifier, not the finding.

### Main mode is not safe either: CVE-2018-5389

The belief that only aggressive mode falls to offline dictionary attacks
was disproved in 2018. CVE-2018-5389 (CVSS v3 5.9, CERT VU#857035; Felsch,
Grothe, Schwenk et al., USENIX Security 2018, "The Dangers of Key
Reuse"): an **active** attacker who interferes with the DH exchange —
acting as a responder and waiting for the victim initiator to connect —
obtains a MAC value computed from public session data, the DH shared
secret and the PSK, and can grind the PSK offline. The same key-pair
**reuse across versions and modes of IKE** additionally enables
cross-protocol authentication bypasses (impersonating a host or network).
The paper's Bleichenbacher-oracle family broke the RSA-encryption IKEv1
modes (PKE/RPKE) and, through cross-protocol reuse, RSA-signature auth
in IKEv1 and IKEv2: Cisco (CVE-2018-0131), Huawei (CVE-2017-17305),
Clavister (CVE-2018-8753), ZyXEL (CVE-2018-9129). Defensive consequence
worth reporting: high-entropy PSKs *and* disabling PKE/RPKE modes are
both required; either alone leaves a door open. (Upstream-history
context — not corpus-grounded.)

## Phase 4 — XAuth: the user layer behind the group PSK

PSK typically authenticates the *group*; XAuth (a vendor extension
between phase 1 and 2, usually backed by AD/RADIUS) authenticates the
*user*. IKEv2 replaces XAuth with EAP. Two attacks:

- **On-path credential capture.** Redirect IKE traffic (ARP spoofing)
  into a fake VPN endpoint — fiked is the classic fake-IKE daemon — and
  read the XAuth username/password pairs as clients connect. Blocking
  UDP 500/4500 should make a correct client fail closed; traffic that
  silently falls back to a non-VPN path is a separate fail-open finding.
- **Online guessing** once group ID + PSK are known
  (`ikeforce 198.51.100.10 -b -i <group_id> -u <user> -k <PSK> -w passwords.txt -s 1`,
  or `-U` with a user list). This is live authentication guessing
  against a directory-backed service: respect lockout policy and the
  engagement's rate constraints.

**Lockout discipline and evidence.** `ikeforce -b` is live authentication
against AD/RADIUS — it locks accounts. Confirm the engagement permits
credential guessing, learn the lockout threshold, stay well under it, and
prefer credentials you already hold. Capture the request/response pair
that distinguishes a valid user (XAuth status, retry behavior) as the
enumeration evidence, and stop the moment the oracle is demonstrated.

```
# VULNERABLE — group PSK + XAuth, legacy clients, no machine certificate
conn roadwarrior
    keyexchange=ikev1
    authby=secret                  # shared group PSK (crackable, Phase 3)
    xauth=server                   # user layer, but gated only behind the PSK
    # no rightca / device-certificate requirement

# HARDENED — device certificate required, IKEv2 + EAP, no shared group PSK
conn roadwarrior
    keyexchange=ikev2
    leftauth=pubkey
    rightauth=pubkey               # machine/device certificate (first factor)
    rightauth2=eap-mschapv2        # AND a user factor
```

This shape is the direct mitigation for CVE-2026-50751: that Check Point
bypass is reachable **only** where legacy clients are accepted and machine
certificates are not mandatory. Requiring a device certificate closes both
the auth-bypass path and the bare-group-PSK crack path at once.

## Phase 5 — Connect (vpnc)

With group ID, PSK and XAuth credentials, establish the tunnel and pivot
(`/etc/vpnc/<profile>.conf` with `IPSec gateway`, `IPSec ID`,
`IPSec secret`, `IKE Authmode psk`, `Xauth username/password`; run
`vpnc <profile>`). From here the engagement is internal enumeration
through a new interface — the gateway stopped being the target.

## Appliance-era CVEs to check against fingerprints

- **Check Point CVE-2026-50751** (sk185033, severity High, exploited in
  the wild): user-authentication bypass in Remote Access / Mobile Access
  IKEv1. Reachable only when **all** of: remote access enabled, IKEv1
  enabled for remote access, legacy clients accepted, machine
  certificates not mandatory. Fixes ship as Jumbo Hotfix takes across
  R81.10–R82.10. If fingerprinting lands on a Check Point gateway, the
  presence of legacy-client support is itself a reportable configuration
  finding even where the hotfix is installed.
- **Windows IKEEXT CVE-2026-33824** (ZDI/TrendAI): pre-auth double free
  in IKEv2 fragment reassembly — a Security Realm Vendor ID blob
  allocated during IKE_SA_INIT is shallow-copied into a queued work item
  for a reassembled fragmented IKE_AUTH and freed twice (packet-context
  teardown, then SA teardown). Unauthenticated, UDP 500/4500, crash to
  potential code execution. Vendor guidance: block inbound 500/4500
  where IKE is not needed; restrict to known peers otherwise. The audit
  pattern generalizes: **fragment reassembly + reinjection + async work
  queues are one attack surface** — deep-copy vs shallow-copy field
  audits of queued packet contexts find this class.
- WatchGuard Fireware IKEv2 has had pre-auth parsing research published
  (2025, watchTowr) — version-gate via the VID trick above before
  touching exploit paths.

Default-proposal intelligence for scoping: appliances that still accept
3DES/SHA-1/DH-2 proposals are telling you their config predates modern
guidance; on IKEv2-only endpoints expect AES-256/SHA-2 with DH 14+ and
treat anything weaker in an accepted SA as a hardening finding.

### Verified CVE quick table (fingerprint-gated, current-year weighted)

Match these against the vendor/version from Phase 1. Memory-corruption
rows are **report-and-stop** on an authorized engagement: confirm the
build, cite the advisory, do not send the exploit.

| Product | CVE | Class (attacker view) | Reach | Fixed |
|---|---|---|---|---|
| Windows IKEEXT | CVE-2026-33824 | Double-free in IKEv2 fragment reassembly → RCE as SYSTEM (CVSS 9.8) | Pre-auth, UDP 500/4500, fragmented IKE_AUTH (SKF payloads) | Apr 2026 Patch Tuesday (KB5083769 for Win11 24H2/25H2) |
| Check Point RA / Mobile Access | CVE-2026-50751 | IKEv1 user-auth bypass — CVSS 9.3, exploited in the wild, CISA KEV | Pre-auth; needs IKEv1 + legacy clients + no mandatory machine cert | Jumbo Hotfix per sk185033 (R81.20 Take 142+, R82, R82.10) |
| WatchGuard Fireware `iked` | CVE-2025-9242 | OOB write in cert handling → RCE (CVSS 9.3, CISA KEV 2025-11-12) | Pre-auth IKEv2 | 12.11.4 / 2025.1.1 / 12.5.13 |
| WatchGuard Fireware `iked` | CVE-2025-14733 | OOB write in `iked` → RCE (active exploitation attempts) | Pre-auth IKEv2; persists if a BOVPN to a static peer remains after IKEv2 config removal | WGSA-2025-00027 releases |
| WatchGuard Fireware `iked` | CVE-2026-19317 | OOB read → `iked` crash / VPN DoS (CVSS 8.7) | Pre-auth, malformed IKEv2 | 2026.2.2 / 12.12.2 / 12.5.20 |
| strongSwan libcharon | CVE-2026-78135 | Accepts CREATE_CHILD_SA on an unestablished IKE SA → Child SA without completing auth | Unauthenticated IKEv2 | 6.1.0 (affects ≥ 5.9.7) |
| strongSwan libcharon | CVE-2026-78133 | Use-after-free in IKEv2 rekey-collision handling → possible RCE | IKEv2 | 6.1.0 (affects ≥ 6.0.0) |
| strongSwan libcharon | CVE-2026-25075 | Integer underflow in EAP-TTLS AVP parser → charon crash | Unauthenticated, during IKEv2 auth | 6.0.5 (affects ≥ 4.5.0) |
| strongSwan libcharon | CVE-2025-62291 | Heap overflow on EAP-MSCHAPv2 Failure Request → RCE | **Client-side** (malicious/fake responder) | affects ≥ 4.2.12 |
| Libreswan pluto | CVE-2026-12413 | Malformed IKEv2 fragment overflows the fixed digest array → pluto crash | Pre-auth IKEv2 (any config allowing IKEv2 without `fragmentation=no`) | 5.3.1 |
| Libreswan pluto | CVE-2026-94453 | Use-after-free in IKE-over-TCP → daemon crash before peer auth | Pre-auth | per Red Hat advisory |
| Libreswan pluto | CVE-2024-2357 | IKEv2 retransmission + PSK with no matching secret → repeated restart DoS | Config-dependent (`auto=` start) | patched; workaround: catch-all `ipsec.secrets` entry |

Two cross-cutting reads of this table:

- **IKEv2 fragment reassembly is the live surface.** Windows IKEEXT,
  Libreswan pluto, and (by class) the WatchGuard `iked` parsers all fail
  in the reassemble-then-process path. The reusable audit primitive is
  deep-copy-vs-shallow-copy of queued packet contexts and bounds on the
  reassembly arrays — exactly the CVE-2026-33824 and CVE-2026-12413 root
  causes. Black-box, a single well-formed-but-fragmented IKE_AUTH that
  elicits a crash-and-respawn is the DoS proof; stop there and report the
  version.
- **Not every IKE bug is server-side.** CVE-2025-62291 (strongSwan
  EAP-MSCHAPv2) triggers on the *client* from a malicious responder — it
  belongs to the Phase 4 fake-endpoint frame, not to gateway scanning.
  And CVE-2026-78135 is a *state-machine* gap, not a parser bug: the
  daemon answers a CREATE_CHILD_SA before authentication is complete.
  Model the direction and the state before you aim.

## Distinguishing IPsec/IKE from OpenVPN

| Signal | IPsec/IKE | [[openvpn]] |
|---|---|---|
| Ports | UDP 500/4500 (NAT-T), ESP | UDP 1194 typically, TCP variants exist |
| Handshake | ISAKMP binary; transforms, DH groups, VIDs | TLS; certificates or static keys |
| Credential attack | Aggressive-mode PSK hash capture (ike-scan), group-name enumeration, XAuth layer | TLS client-cert / user-pass via auth plugin; no transform hunting |
| Endpoint bugs | Daemon parser memory corruption (VID, IDi, fragmentation) | OpenVPN server/plugin CVEs, management interface |
| Finding shape | Weak PSK + aggressive mode + group guess | Weak user creds, cert handling, privileged helper bugs |

Cross-applying tools (trying ike-scan against an OpenVPN box or vice
versa) only burns time — fingerprint first.

## Tool appendix (prose)

ike-scan (transform discovery, backoff fingerprinting, PSK-hash capture,
ships psk-crack); ikeforce (transform/group enumeration, XAuth brute
force, full negotiation; Python 2 era, unmaintained upstream); iker.py
(isaudits; ike-scan driver); hashcat modes 5300/5400 and john with
ikescan2john; fiked (fake IKE endpoint for XAuth capture); vpnc (client);
nmap NSE ike-version.

## CTF vs bounty framing

The same IPsec target rewards very different moves depending on the arena:

- **CTF:** the flag is usually *through* the tunnel. Aggressive-mode PSK
  crack, a planted weak group secret, or a known-vulnerable appliance
  build is the intended path; chain to `vpnc` and enumerate the inner
  network. Speed over discipline — rate limits and lockouts rarely matter.
- **Bug bounty / assessment:** the *configuration* is often the finding.
  Aggressive mode enabled, a weak PSK, IKEv1 left on, DH-1/DH-2 accepted,
  or a build exposed to a current CVE are each reportable without ever
  completing the tunnel. Discipline is mandatory: single handshakes, no
  account lockout, version-gated RCE is report-and-stop. Note the common
  scope split — the *crack* may be out of scope while the weak-PSK
  *configuration* that enables it is in.

## Coverage closeout — falsifiable claims

Frame coverage as claims you tried to *disprove*. A claim you attacked and
could not break is evidence; a ticked checklist is not. For each, record
the method, the exact probes, the result, and the boundary you did not
cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The gateway accepts a weak transform (3DES/MD5/DH-1,2) | every weak `--trans=` is rejected; only AES-256/SHA-2/DH-14+ negotiate |
| Aggressive mode is available with PSK auth | main mode only; aggressive mode returns no SA, or PSK auth is absent |
| A captured PSK hash is crackable | the recovered-key space resists your authorized wordlist/rules budget |
| The group-name oracle distinguishes valid IDs | valid and invalid IDs are behaviorally identical (no hash / notify diff) |
| IKEv1 / legacy clients are reachable | the endpoint is IKEv2-only and rejects IKEv1 negotiation |
| The daemon build is exposed to a current CVE | the fingerprint lands on a patched build above the advisory floor |
| A single malformed/fragmented packet crashes the daemon | the daemon parses or drops it with no crash-and-respawn |
| XAuth credentials can be guessed or captured | lockout holds under authorized attempts; no fake-endpoint fallback |

The claim you can rarely close from outside: the exact daemon build when
the gateway suppresses VID and backoff tells. Name residual RCE risk as a
"confirm the patch level" action on the asset owner, not as a property you
proved absent.

## Reporting

Structure every finding impact-first:

1. **Title — impact first.** "Unauthenticated attacker recovers the
   remote-access group PSK via IKEv1 aggressive mode" beats "weak VPN
   config".
2. **Preconditions.** On-path vs. direct-to-gateway, IKE version, whether
   a group name was required.
3. **PoC.** The exact `ike-scan`/`ikeforce` line, the accepted SA or
   captured hash (redacted), expected vs. actual. One handshake per step.
4. **Evidence.** pcap excerpt or tool output; redact recovered secrets to
   a prefix; reuse a cracked PSK against other services only if the rules
   of engagement cover credential reuse; note that the PSK is group, not
   user, key material.
5. **Remediation.** Point at the hardened config pair above (IKEv2, strong
   DH, no aggressive mode, mandatory device certificate) and the patch
   floor from the CVE table.

Severity rules of thumb: pre-auth RCE on the daemon — Critical; auth
bypass or PSK recovery granting tunnel access — High/Critical; pre-auth
daemon DoS — Medium–High; weak-transform / legacy-config / version
disclosure — Low–Medium (hardening).

## References

- NVD, CVE-2018-5389 (IKEv1 PSK offline dictionary / key reuse; CVSS v3 5.9) — https://nvd.nist.gov/vuln/detail/CVE-2018-5389
- CERT/CC VU#857035 — https://kb.cert.org/vuls/id/857035
- Felsch, Grothe, Schwenk et al., "The Dangers of Key Reuse: Practical Attacks on IPsec IKE," USENIX Security 2018 — https://www.usenix.org/conference/usenixsecurity18/presentation/felsch
- Check Point, CVE-2026-50751 advisory (IKEv1 VPN auth bypass, exploited) — https://blog.checkpoint.com/security/check-point-releases-important-hotfix-for-vulnerabilities-in-deprecated-ikev1-vpn-protocol/
- NVD, CVE-2026-50751 — https://nvd.nist.gov/vuln/detail/CVE-2026-50751
- Check Point sk185033 (hotfix procedure) — https://support.checkpoint.com/results/sk/sk185033
- ZDI, "CVE-2026-33824: Remote Code Execution in Windows IKEv2" — https://thezdi.com/blog/2026/4/22/cve-2026-33824-remote-code-execution-in-windows-ikev2
- NVD, CVE-2026-33824 — https://nvd.nist.gov/vuln/detail/CVE-2026-33824
- strongSwan advisory, CVE-2026-78135 (CREATE_CHILD_SA on unestablished IKE SA) — https://strongswan.org/blog/2026/09/07/strongswan-vulnerability-(cve-2026-78135).html
- strongSwan advisory, CVE-2026-78133 (IKEv2 rekey use-after-free) — https://strongswan.org/blog/2026/09/07/strongswan-vulnerability-(cve-2026-78133).html
- strongSwan advisory, CVE-2026-25075 (EAP-TTLS AVP integer underflow) — https://strongswan.org/blog/2026/03/23/strongswan-vulnerability-(cve-2026-25075).html
- strongSwan advisory, CVE-2025-62291 (EAP-MSCHAPv2 client heap overflow) — https://strongswan.org/blog/2025/10/27/strongswan-vulnerability-(cve-2025-62291).html
- strongSwan 6.1.0 release notes — https://strongswan.org/blog/2026/09/07/strongswan-6.1.0-released.html
- WatchGuard PSIRT, WGSA-2025-00015 / CVE-2025-9242 (`iked` OOB write, CISA KEV) — https://www.watchguard.com/wgrd-psirt/advisory/wgsa-2025-00015
- NVD, CVE-2025-9242 — https://nvd.nist.gov/vuln/detail/CVE-2025-9242
- Rapid7, CVE-2025-14733 (`iked` OOB write) — https://www.rapid7.com/db/vulnerabilities/cve-2025-14733/
- WatchGuard PSIRT, CVE-2026-19317 (`iked` OOB read DoS) — https://psirt.watchguard.com/CVE-2026-19317
- osv.dev, CVE-2026-12413 (Libreswan IKEv2 fragment digest overflow; fixed 5.3.1) — https://osv.dev/vulnerability/CVE-2026-12413
- Red Hat, CVE-2026-94453 (Libreswan IKE-over-TCP use-after-free) — https://access.redhat.com/security/cve/CVE-2026-94453
- Red Hat, CVE-2024-2357 (Libreswan IKEv2 retransmission restart DoS) — https://access.redhat.com/security/cve/CVE-2024-2357
- RFC 7296 (IKEv2) — https://www.rfc-editor.org/rfc/rfc7296
- RFC 7383 (IKEv2 fragmentation) — https://www.rfc-editor.org/rfc/rfc7383
- Source basis: HackTricks, IPsec/IKE VPN pentesting (CC BY-NC 4.0) — https://book.hacktricks.xyz/network-services-pentesting/ipsec-ike-vpn-pentesting
