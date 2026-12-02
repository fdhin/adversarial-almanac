---
technology: "ICS engagement method"
kind: bug-bounty-methodology
version: 1.1
audience: ai-agent
family: network-services
role: area-methodology
layer: protocol-agnostic OT/ICS assessment runbook (applies to Modbus, DNP3, IEC-104, IEC 61850 MMS, EtherNet/IP, BACnet, PROFINET, OPC UA)
standards: "NIST SP 800-82 Rev. 3 (OT security) as the doctrine reference"
status: upstream-only
last-refresh: "2026-12-02"
source: "rewritten from HackTricks (src/industrial-control-systems/README.md and the eight ICS protocol pages under src/network-services-pentesting/), CC BY-NC 4.0, accessed 2026-11-13"
provenance: "upstream-only (HackTricks + primary sources); zero corpus evidence by design. Justification for a protocol-common methodology file: every protocol in the area shares the same engagement method — passive-first capture, unauthenticated process-model enumeration, write-surface mapping without writes, and authorization-gated write validation — the same bar an anonymous-access method clears for any FTP daemon; upstream maintains the doctrine as a protocol-independent page (assessment priorities), which is the model for this file. Bucket-2 new-unit wave 1, 2026-11-13. Enrichment 2026-12-02 toward the FastAPI methodology standard (impact-triage table, per-phase command/expected-output blocks with decision points and evidence, deployment VULNERABLE/SECURE pairs, current-year advisory table, falsifiable-claims closeout, References trail): consulted CISA/FBI/NSA joint advisory AA26-097A (Iranian-affiliated actors targeting OT ports 502/102/2222/44818, published 2026-04-07, updated 2026-07-22); the June-2026 automatic-tank-gauge advisory and Veeder-Root CVE-2025-58428; CISA ICS advisory ICSA-26-260-04 (Schneider Electric Modicon M340 and comms modules); the open62541 August-2026 advisory cluster (CVE-2026-67855/-67856/-67860/-67861/-67863, CVE-2026-18784, fixed 1.5.6); OPC UA .NET-stack CVE-2024-42512/-42513; the f0rw4rd/oida tool docs (github + getoida.dev) — corrected the Phase 1 pcap command from the undocumented `--protocols ics` to the documented `--category ics`; IEC 61850 GOOSE stNum-spoofing research (arXiv:2505.24021, arXiv:2507.18249) and the SEL GOOSE mitigation paper. Primary-source URLs in References."
---

# ICS engagement runbook (protocol-common)

Agent-facing method for any ICS/OT target, independent of protocol. The router
([[ics|ICS area router]]) decides WHICH protocol you are facing and links the per-protocol
pages; this file is the safety contract and the phased method that govern all of them. The
per-protocol pages repeat the gates inline — when they conflict with this file, the stricter
rule wins.

## Where the money is (impact triage)

ICS has no "bounty severity" — severity is *process consequence*. Rank targets by what a
finding lets you do to the physical process, not by CVSS. Work this list top-down on any OT
target; most of it is reachable read-only (Phases 1–2) before any write window opens.

| Priority | Class | Protocol-common shape | Why it ranks here |
|---|---|---|---|
| 1 | Unauthenticated write / actuation | A write function code reaches a field device: Modbus FC 5/6/15/16, DNP3 Direct-Operate/Operate, IEC-104 `C_SC`/`C_DC`, BACnet WriteProperty, CIP Set_Attribute/Write-Tag, OPC UA Write/Call, MMS write under `CO`/`SP` | the write IS the valve/breaker/pump — physical, irreversible, safety-relevant; **gated to the authorized window** |
| 2 | Availability primitives as native verbs | stop-application, cold/warm-restart, disable-unsolicited, DeviceCommunicationControl, CPU STOP, DCP Set / factory-reset | an outage with no exploit — one legitimate FC drops the device out of control |
| 3 | Process-model disclosure (free, unauth) | register walk, DNP3 Class-0 poll, IEC-104 general interrogation, BACnet object-list, CIP tag table, OPC UA Browse, MMS GetNameList | the point map is the kill-chain input — Industroyer / INCONTROLLER hardcoded exactly this |
| 4 | Cleartext credential capture | BACnet DCC / Reinitialize passwords, MMS ACSE `Authentication-value`, OPC UA `ActivateSession` password over a `None` channel, vendor web / eng-station creds | recovered from a capture alone; replayable; often the lateral pivot |
| 5 | Config / file exfiltration | DNP3 Group 70 files, BACnet File objects, CIP File Object, MMS file services (`.scd`/`.icd`/`.cid` SCL) | the SCL file IS the whole substation model — map every IED offline, no further probing |
| 6 | Integrity: replay / forged telemetry / on-path | no base protocol signs or sequences against an attacker; GOOSE accepts any higher `stNum`; CRCs are recomputable | blind the operator, spoof a trip, freeze an HMI on stale values |
| 7 | Dual-stack plaintext sibling | 802 / 19998 / 3782 / 4843 secure port open, but the legacy port still answers reads and writes | the security profile is cosmetic if the plaintext path is live |
| 8 | Segmentation / exposure path | flat IT↔OT routing, L2 VLAN bleed (`0x8892`/`0x88B8` seen from corporate), Shodan-indexed port | the entry, and usually the only durable fix |
| 9 | Stack DoS via malformed input | a fragile parser crashes on an unexpected frame | real, but **lab / authorized-resilience only** — never a routine probe |

Phases 1–2 produce priorities 3–8 without sending a write; priorities 1–2 are validated only
inside the authorized window (Phase 4); priority 9 is off the table outside an explicit
resilience authorization.

## The safety contract (non-negotiable, before phase 0)

1. **Understand the controlled process before touching it**: what the plant does, what a
   wrong value does physically, which devices are safety-rated. Same device types serve
   different functions per site — no assumptions from previous engagements.
2. **Scope in writing**: approved test plan naming targets, windows, recovery procedures, and
   STOP conditions; process owner reachable during testing. Anything not in the plan does not
   get probed, however harmless it looks.
3. **Passive-first doctrine**: capture and engineering documentation before any active frame.
   Plaintext ICS protocols usually surrender inventory, point maps, addresses, and even
   credentials (BACnet DCC passwords, MMS ACSE values, OPC UA ActivateSession passwords) to a
   SPAN/tap alone.
4. **Never send write function codes to field devices outside the approved window.** Not for
   "one quick test", not same-value, not on a device you believe is lab gear unless the plan
   says so. A write here is a physical actuation (valve, breaker, heater, pump).
5. **Fragility is the default**: OT stacks crash on unexpected input, and availability is a
   safety property. Rate-limit discovery; no fuzzing outside a lab or an explicit resilience
   authorization.
6. **Restore and log**: before/after values for any accepted write; roll back; note broadcast
   addressing (DNP3 `0xFFFF`, IEC-104 `CASDU=0xFFFF`, BACnet broadcasts) so one command is
   never N effects by accident.

## Phase 0 — Identify the protocol (dispatch)

Map each open port through the [[ics|router dispatch table]]: 502 Modbus, 20000 DNP3,
2404 IEC-104, 44818 EtherNet/IP, 4840 OPC UA (+vendor ports), 47808/udp BACnet, 102 MMS-or-
S7comm (check payload: BER = MMS), plus the portless Layer-2 surfaces (PROFINET `0x8892`,
GOOSE `0x88B8`, SV `0x88BA` — reachable only with segment access, never over routed scan).
Confirmation rules: IEC-104 needs `STARTDT` before it speaks; BACnet is UDP — only a parsed
reply counts; a wrong-protocol probe is itself an impact event on fragile stacks, so send the
protocol-correct handshake, not a generic one.

One protocol-correct probe per host — the reply that confirms each:

```bash
# Modbus TCP — Read Device Identification (FC 43/14), non-aggressive
nmap -Pn -p502 --script modbus-discover \
  --script-args 'modbus-discover.aggressive=false' 198.51.100.10
# -> | modbus-discover: sid 0x1: Device identification: <vendor> <product> <rev>

# EtherNet/IP — 24-byte ListIdentity (TCP/UDP 44818)
nmap -Pn -p44818 --script enip-info 198.51.100.11
# -> | enip-info: Vendor / Product name / Serial / Device type / Revision

# IEC 60870-5-104 — nothing flows until a STARTDT U-frame; identify probe
nmap -Pn -p2404 --script iec-identify 198.51.100.12
# -> | iec-identify: ASDU/CASDU address (a PARSED reply — a bare TCP open is not a hit)

# BACnet/IP — UDP; only a parsed I-Am / ReadProperty reply proves life
nmap -Pn -sU -p47808 --script bacnet-info 198.51.100.13
# -> | bacnet-info: Vendor / Object-identifier / Firmware

# OPC UA — GetEndpoints is pre-auth and hands over the whole security posture
#   (no NSE script exists; use an OPC UA client / oida)
oida opcua 198.51.100.14 -i
# -> SecurityPolicy URIs + UserTokenPolicies (watch for '#None' alongside 'Anonymous')

# 102/tcp — MMS vs Siemens S7comm on the shared TPKT/COTP transport:
#   ASN.1 BER-encoded payload = MMS; S7 protocol id 0x32 = S7comm
```

Decision point: a bare TCP connect on 2404 or an open 47808/udp is **not** a hit — IEC-104
gates data behind `STARTDT`, BACnet is UDP, so only a parsed reply is signal. If the
protocol-correct handshake does not confirm, stop and re-check the port mapping rather than
escalating probe aggression — raising intensity against a fragile stack is how you cause the
outage you came to assess.

Evidence to capture: the raw identification reply (vendor / product / firmware / serial)
verbatim — it is both the dispatch proof and the input to advisory matching (Phase "verified
advisory table") — timestamped and sourced to the single probe you sent.

## Phase 1 — Passive recon (preferred entry)

- Capture at the OT boundary or on the control segment (SPAN/tap); do not inject.
- One-pass decode: `oida pcap capture.pcap --category ics` covers every ICS listener at once;
  per-protocol tshark filters are in each variant page.
- Extract, per protocol: device identities (vendor/firmware/serial), address spaces (unit IDs,
  link addresses, CASDU/IOA, object lists, tag tables), the master/HMI polling patterns,
  write/control activity, and cleartext credentials where present.
- Pull existing engineering documentation (network diagrams, register maps, SCL files) before
  generating your own.

```bash
# Capture at the OT boundary / SPAN — observe only, never inject
tcpdump -i eth1 -s0 -w ics-$(date +%s).pcap \
  'tcp port 502 or tcp port 20000 or tcp port 2404 or tcp port 44818 \
   or tcp port 4840 or tcp port 102 or udp port 47808'
# One-pass offline decode of every ICS listener in the capture (no live access)
oida pcap ics-1733140000.pcap --category ics --json-log findings.ndjson
# Per-protocol spot checks with tshark, read-only
tshark -r ics-1733140000.pcap -Y mbtcp -T fields -e modbus.func_code -e mbtcp.unit_id
tshark -r ics-1733140000.pcap -Y bacnet -T fields -e bacapp.objectType -e bacapp.instance_number
```

Decision point: if the capture already yields the device inventory, address space, polling
pattern, and any cleartext credential, you may have finished recon without sending a frame —
prefer that outcome. Move to Phase 2 only for the gaps the passive capture could not fill.

Evidence to capture: the pcap itself (hash it), the extracted inventory table (unit IDs / IOAs
/ object lists / tag names), and any cleartext credential tied to the exact frame it came from.
Record the master/HMI polling cadence — it tells you which writes are legitimate traffic you
must not disrupt in later phases.

## Phase 2 — Read-only interrogation

Unauthenticated reads are the recon product; none of them write. Order of operations that
generalizes across the family:

1. **Identity**: device identification / ListIdentity / GetEndpoints / Identify service —
   version and vendor for advisory matching.
2. **Model**: the process point map — Modbus register walk, DNP3 Class-0 integrity poll,
   IEC-104 general interrogation, BACnet object-list walk, CIP object/tag enumeration,
   OPC UA Browse + namespace table, MMS GetNameList.
3. **File surface where it exists** (DNP3 Group 70, BACnet File objects, CIP File Object,
   MMS file services incl. SCL configs): config and logs, frequently ungated.
4. **Security posture**: which security profile is claimed, whether the plaintext sibling
   still answers, SAv5/62351/CIP Security/BACnet-SC actually enforced.

```bash
# Identity (unauthenticated) — version/vendor for advisory matching
oida modbus 198.51.100.10 -i
# Process model — read without writing (typed holding-register window)
oida modbus 198.51.100.10 -r 0-100 -d u16
oida opcua 198.51.100.14 --dump          # Browse the address space + namespace table
# File surface where it exists (config/logs, frequently ungated):
#   DNP3 Group 70 · BACnet File objects · CIP File Object · MMS ObtainFile/.scd
```

Decision point: name the security posture before touching any write surface — is a secure
profile *claimed* (802 / IEC 62351 / CIP Security / BACnet-SC / OPC UA `Sign&Encrypt`), and
does the plaintext sibling still answer? A `#None` endpoint listed next to `Sign&Encrypt`, or
an open 502 beside an open 802, means the profile is not enforced — that is a priority-7 finding
on its own, logged here before you ever reach Phase 3.

Evidence to capture: the enumerated point map (addresses → meaning where you can infer it), the
device identity string, the file listing if a file service answered, and a one-line posture
verdict (profile *claimed* vs. profile *enforced*).

Rate-limit everything; a discovery sweep that floods a fragile segment is a finding against
you, not the target.

## Phase 3 — Write-surface mapping WITHOUT writing

Prefer primitives that prove writability without changing state:

- Access metadata: OPC UA `UserAccessLevel` bits (`--scan-writable`), BACnet commandable
  objects + priority arrays, IEC 61850 `ctlModel`, Logix External Access.
- Control-model identification: Direct Operate vs Select-Before-Operate (DNP3, IEC-104,
  IEC 61850) — SBO is an operator interlock; note it, do not treat it as resistance.
- Same-value write-back (`--test-write` style) is the least-destructive ACTIVE validation:
  still a live write, still gated by the safety contract, executed only in the approved
  window.

```bash
# Prove writability from metadata, NOT from a write
oida opcua 198.51.100.14 --scan-writable     # UserAccessLevel 'CurrentWrite' bits
# BACnet: read the priority array + confirm a commandable object (present-value writable)
# IEC 61850: read ctlModel (CF) — 0 status-only · 1 direct · 2/3/4 Select-Before-Operate
# DNP3 / IEC-104: identify Direct-Operate vs SBO from the Phase-1 capture, not by probing
```

Decision point: Select-Before-Operate is an **operator interlock, not a security control** —
note it, do not read it as resistance (an attacker simply sends Select then Operate). The
least-destructive ACTIVE proof, a same-value write-back, is still a live write — it belongs in
the Phase-4 window, never in read-only recon. If you cannot prove writability without writing,
the honest deliverable is "writable per access metadata, unvalidated" — say exactly that.

Evidence to capture: for each writable point, the access-metadata bits that prove writability,
the control model (Direct vs SBO), and the mapped process consequence ("AO on IOA 200 → the
transformer tap changer"). Writability proven without changing state is the product of this
phase.

## Phase 4 — Gated write validation (authorized window only)

With the process owner on the loop: least-destructive first (acceptance probes like IEC-104
`--test-commands`), then a single chosen point, logged before/after, restored immediately.
Never: clock/time-sync operations (evidence and logic corruption), restart/stop/disable
primitives, DCP Set operations, fuzzing — these are outage and equipment-risk actions beyond
even an authorized write window unless individually specified in the plan.

Preconditions (all required, in writing, before a single write): process owner on the loop and
reachable; maintenance/test window open; the specific point, its safe range, and the rollback
value agreed; STOP conditions defined. Missing any one → do not write; report the surface as
proven-from-metadata (Phase 3) instead.

Evidence to capture: the before-value (read), the exact write frame sent, the after-value
(read), the restore write, and the post-restore read — all timestamped. Report the full
before/after/restore sequence as proof; never leave the point in the written state.

## Deployment failure modes — VULNERABLE vs SECURE patterns

ICS "code-level" bugs are overwhelmingly *deployment*-level: the protocol works as designed and
the exposure is a network/config decision. These are the patterns to recognize on the wire and
the fixes to recommend — each maps to the reporting-frame durable fix (segmentation + the
standard's security profile, not a patch to a 1979 protocol).

**Write authorization — the core pattern.**

```text
# VULNERABLE — any host on the segment actuates the process
PLC on plaintext 502, control model Direct-Operate, reachable from the corporate VLAN;
no registered-master restriction; write FCs accepted from any source IP.

# SECURE — deny-by-default path to the write primitive
Control port reachable only from the engineering-workstation subnet (L3 firewall, default deny);
Modbus/TCP Security (802) with client-certificate auth, OR a data-diode / read-only gateway for
monitoring; write FCs disabled on data concentrators and historian-facing copies.
```

**OPC UA — the one protocol with real knobs, usually switched off.**

```text
# VULNERABLE — GetEndpoints advertises SecurityPolicy '#None' + an Anonymous UserTokenPolicy;
#   a client connects with no channel security and ActivateSession with no password.

# SECURE — '#None' endpoints removed; Basic256Sha256 Sign&Encrypt required on the channel;
#   user tokens are X.509 or Username over the encrypted channel; Anonymous rejected;
#   the server application-instance certificate is validated against a managed trust list.
```

**IEC 61850 / GOOSE — L2 protection messaging.**

```text
# VULNERABLE — GOOSE ('0x88B8') published on a VLAN reachable from the routed network;
#   subscribers accept any frame with a higher stNum; no IEC 62351-6 signatures.

# SECURE — process/station bus isolated at L2 (no routed path); IEC 62351-6 signing enabled;
#   subscriber validates stNum/sqNum continuity against last-good state.
```

**Dual-stack plaintext sibling.**

```text
# VULNERABLE — device advertises a TLS port (802 / 19998 / 3782 / 4843) but the legacy plaintext
#   port still answers both reads and writes — the secure profile is cosmetic.

# SECURE — the legacy plaintext listener is disabled once the secure profile is fielded and verified.
```

## Never-do list (outside explicit per-action authorization)

Write function codes to field devices · broadcast-addressed sends · clock writes ·
restart/stop/factory-reset/disable-reporting primitives · DCP station-name/IP changes ·
forward-open or subscription flooding · fuzzing production · unthrottled subnet-wide sweeps ·
any action against safety-instrumented systems (fire/gas, protection relays, e-stop chains)
beyond passive capture.

## Noise and scope discipline (volume is the risk)

The danger here is rarely a clever exploit — it is ordinary scanning done at IT volume against
stacks that fault on it.

- **One probe per host, protocol-correct.** A generic nmap `-sV` or a mass connect-scan across
  an OT segment is itself an impact event; use the per-protocol NSE/handshake from Phase 0,
  rate-limited (`oida … -R 10`, nmap `--max-rate`), and never `modbus-discover.aggressive=true`.
- **Never fuzz production.** `oida fuzz …`, Metasploit ICS aux modules in brute mode, and any
  resilience test belong in a lab or an explicitly authorized resilience window — not routine
  enumeration.
- **Count the blast radius before any broadcast.** BACnet Who-Is to the local broadcast, DNP3
  `0xFFFF`, IEC-104 `CASDU=0xFFFF`, and PROFINET DCP Identify-All each fan one frame across every
  device on the segment — treat broadcast sends as N× impact.
- **Capture before you connect.** Passive-first is not just safer, it is usually sufficient:
  most of triage priorities 3–8 come off the SPAN port with nothing transmitted.

## Reporting frame

Every finding gets both halves: the cybersecurity impact AND the process consequence
("writable analog output on IOA 200 controls the transformer tap changer"). Report the
protocol trust model (no auth/integrity by design), the compensating controls absent
(segmentation, security profiles, registered-master restrictions), and the exposure path that
got you there — the durable fixes are network isolation and the standards' security profiles,
not patches to a 1979 protocol.

## Verified advisory quick table (current-year weighted)

Device/stack advisories matter here only where they define a *live technique* on a reachable
surface. Match the Phase-2 identity string against these before hunting anything older; pre-2025
ICS CVEs get one line of context at most, because the durable finding is almost always the
unauthenticated-by-design protocol, not a patchable bug.

| Target | Advisory | Technique it enables | Status / fix |
|---|---|---|---|
| OT field devices (Rockwell; update adds Siemens/Schneider) | CISA/FBI/NSA **AA26-097A** — pub. 2026-04-07, updated 2026-07-22 | State-actor targeting of unauthenticated OT ports **502 / 102 / 2222 / 44818** — the exact passive→write path this runbook maps; use the IOCs to scope your own exposure | active exploitation; mitigation = segmentation + credentials |
| Veeder-Root ATG (TLS4B SOAP) | **CVE-2025-58428** + CISA/FBI/NSA ATG advisory, 2026-06 | Auth bypass / hardcoded creds → OS command injection → tank-limit and pump-control manipulation on internet-exposed gauges | vendor fix; most exposure is the internet reachability |
| Schneider Modicon M340 + comms modules | CISA **ICSA-26-260-04** (2026) | Advisory on the controller family terminating Modbus / EtherNet/IP / DNP3 / IEC-104 — identity-match your target before probing | vendor fix per advisory |
| open62541 ≤ 1.5.5 (OPC UA SDK) | **CVE-2026-67856 / -67860 / -67861 / -67863 / -18784** (Aug 2026 cluster) | Remote DoS / heap overflow via crafted CreateSubscription/Publish, HistoryRead, and client attribute reads — a malformed-frame outage against an OPC UA stack | 1.5.6 |
| open62541 (GDS PushManagement builds) | **CVE-2026-67855** (2026) | Heap use-after-free in the certificate-update workflow → remote DoS (only when `UA_ENABLE_GDS_PUSHMANAGEMENT`) | fixed upstream |
| OPC UA .NET standard stack | CVE-2024-42512 / -42513 (2024) | One line: endpoint / user-token-policy handling in the reference stack — re-check posture, do not rely on version alone | vendor fix |

Caveat before you report: a blog claiming a "critical unauthenticated RCE in <protocol>" is
extraordinary — demand a primary advisory (CISA `ICSA-*`, a vendor PSIRT, or a GHSA) link, and
gate the fixed-version on the authoritative advisory, not the blog. ICS CVE IDs are frequently
miscited across aggregators.

## Coverage closeout — falsifiable claims

Frame OT coverage as claims you actively tried to *disprove* — and record the boundary you did
not cross, because in ICS the boundary (the write you did not send) is the safety contract, not
a gap in rigor.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| An unauthenticated host on the segment can read the full process model | enumeration requires credentials, or is blocked by segmentation, on every protocol present |
| A write function code reaches a field device from your position | every write surface is proven writable only from metadata (Phase 3); no path to an actual write exists outside the gated window |
| A claimed security profile is not actually enforced | the plaintext sibling is closed and the secure channel rejects `None` / Anonymous / unsigned frames |
| Cleartext credentials or config files cross the wire | the passive capture surfaced no DCC/ACSE/ActivateSession secret and no ungated SCL / file service |
| Telemetry or control can be replayed / forged / spoofed on-path | the segment carries IEC 62351 / signed GOOSE / TLS and you cannot inject a frame a subscriber accepts |
| Layer-2 ICS frames cross the IT/OT boundary | no `0x8892` / `0x88B8` / `0x88BA` frame is observable from the corporate segment |

The claim you can rarely close from outside OT: that no legitimate-looking write path exists for
an insider already on the control segment — the trust model is *whoever reaches the port*, so
name segmentation as a customer deployment requirement, not an application property you verified.

## References

- CISA/FBI/NSA et al., AA26-097A — Iranian-affiliated actors exploiting OT devices on ports 502/102/2222/44818 (pub. 2026-04-07, updated 2026-07-22) — https://www.ic3.gov/CSA/2026/260407.pdf
- CISA et al., automatic-tank-gauge (ATG) advisory (June 2026) and CVE-2025-58428 (Veeder-Root TLS4B) — https://www.cisa.gov/news-events/cybersecurity-advisories
- CISA ICS advisory ICSA-26-260-04, Schneider Electric Modicon M340 and communication modules — https://www.cisa.gov/news-events/ics-advisories
- open62541 security advisories (Aug 2026 cluster: CVE-2026-67855/-67856/-67860/-67861/-67863, CVE-2026-18784; fixed 1.5.6) — https://github.com/open62541/open62541/security/advisories
- NVD, CVE-2024-42512 / CVE-2024-42513 (OPC UA .NET standard stack) — https://nvd.nist.gov/vuln/detail/CVE-2024-42512
- NIST SP 800-82 Rev. 3, Guide to Operational Technology (OT) Security — https://doi.org/10.6028/NIST.SP.800-82r3
- f0rw4rd/oida — OT/ICS assessment CLI (passive pcap `--category ics`, read defaults, `--confirm`-gated writes) — https://github.com/f0rw4rd/oida and https://getoida.dev/
- nmap NSE: modbus-discover, enip-info, iec-identify, bacnet-info, multicast-profinet-discovery, profinet-cm-lookup — https://nmap.org/nsedoc/
- IEC 61850 GOOSE `stNum` spoofing — testbed / IDS research, arXiv:2505.24021 and arXiv:2507.18249 — https://arxiv.org/abs/2505.24021
- SEL, *IEC 61850 Network Cybersecurity: Mitigating GOOSE Message Vulnerabilities* — https://cdn.selinc.com/assets/Literature/Publications/Technical%20Papers/6921_IEC61850Network_MS_20190712_Web.pdf

## Per-protocol pointers

[[ics-modbus|Modbus]] · [[ics-dnp3|DNP3]] · [[ics-iec-60870-5-104|IEC 60870-5-104]] ·
[[ics-bacnet|BACnet]] · [[ics-ethernetip|EtherNet/IP]] · [[ics-opc-ua|OPC UA]] · PROFINET and
IEC 61850 MMS live as sections of the [[ics|router]].
