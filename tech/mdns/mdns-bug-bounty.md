---
technology: "mDNS"
kind: bug-bounty-methodology
audience: ai-agent
family: network-services
version: 1.1
source: "corpus writeups + RFC 6762/6763/8828 + Avahi 2025–2026 advisory cluster + NETSCOUT/NCSC-IE reflection data"
last-refresh: 2026-12-03
provenance: "corpus-grounded (5 writeups: Responder MDNS poisoner in capture workflows (4 files); mDNS broadcast auto-discovery as delivery for CUPS exploitation (1 file)) + upstream-verified (RFC 6762 — multicast group/port, legacy unicast response rule §6.7, trust-the-link security model). Thin corpus; upstream supplies protocol mechanics. Companion overview: [[mdns|mDNS]]. Enrichment pass 1, 2026-11-12. Phase 5 additions: rewritten from HackTricks (hacktricks/src/network-services-pentesting/5353-udp-multicast-dns-mdns.md), CC BY-NC 4.0, accessed 2026-11-13 — nmap DNS-SD script names verified against the nmap repo (which also disproved this page's earlier 'broadcast-mdns-discover' — corrected 2026-11-13), Pholus flags verified against its README, zerogod commands against bettercap's module docs, Avahi CVEs against Ubuntu USN-6487-1, Cisco CVE-2024-20303 against GHSA-jfv4-r4r3-xx7w, Apple CVEs against support.apple.com advisories 121250/122716. HT's CVE-2023-1981 not carried (not verified within budget); HT's 'zerogod.show-full' not carried (absent from current module docs). Enrichment pass 2, 2026-12-03: added 'where the money is' priority ordering, per-phase preconditions/expected-output/decision-point deepening, Avahi config VULNERABLE/SECURE pairs, noise/scope discipline, a current-year CVE table, a detection/defender note, and a coverage-closeout section. Verified this pass against RFC 6762 §8 (probing 3×250ms), §6.7 (legacy unicast), §11 (security considerations); RFC 8828 (mDNS ICE candidates); the Avahi 2025–2026 DoS cluster — CVE-2025-59529 (simple-protocol-server unlimited connections → socket/fd exhaustion, local, CVSS 5.5, candidate fix PR 808/975, no released fix as of this pass; Ubuntu tracker + openwall oss-security 2025-12-19), CVE-2025-68471 (unsolicited-CNAME crash, ≤0.9-rc2, Red Hat bugzilla 2428717), CVE-2026-24401 (recursive-CNAME stack exhaustion reachable by one unsolicited mDNS response via nss-mdns resolvers, network, CVSS 6.5, fixed 0.9-rc3), CVE-2026-34933 (D-Bus conflicting-publish-flags reachable assertion, local, CVSS 5.5, fixed 0.9-rc4, GHSA-w65r-6gxh-vhvc); reflection figures (NETSCOUT 2H2024 threat report ~4.35:1 / ~1.79M reflectors; NCSC-IE recorded 9.51× / 428-byte max reply; Seaman 2015 original research, up to ~975% lab); and the detection/defender note against Vindicate (LLMNR/NBNS/mDNS spoofing detector) and MITRE ATT&CK T1557.001."
---

# mDNS bug bounty methodology

Target model: 5353/udp, multicast 224.0.0.251/ff02::fb, `.local` namespace, DNS-SD
service types. Requires a segment position (same L2) for full play; internet-exposed
5353/udp is a separate reflection check.

## Where the money is (triage priority)

mDNS pays out in one of two postures, and knowing which you are in decides everything else. **On-segment** (you have an L2 position): the value is credential capture and service hijack — poisoning `.local` lookups into Responder's hash machinery (Phase 1) and answering browse queries to become a client's "printer"/"share" (Phase 2) are the two that actually convert to High findings, because they chain into [[smb]] relay and [[cups]]. Everything else on-segment is recon or persistence that supports those two. **Off-segment** (internet-facing 5353/udp): there is exactly one durable finding — the host answers legacy-unicast queries from outside its link, which is simultaneously a reflection/amplification vector and an internal-name disclosure (Phase 3); you *report* it, you do not run reflection. The current-year Avahi DoS cluster (Phase 6 table) is triage *context* — a single crafted packet crashing discovery (CVE-2026-24401) is a real adjacent-network lever, but DoS, not access.

Work the table top-down on a fresh target: enumerate (Phase 0) always; then, if you have a segment position, run poisoning and spoofed-advertisement before anything else, because those are where the payouts are.

## Triage table

| Surface | Gate | Pre-auth? | Payoff |
|---|---|---|---|
| Service/host enumeration | any segment position, avahi tools or nmap scripts | yes | Host + service inventory — recon |
| mDNS poisoning (Responder MDNS) | segment position + clients doing .local lookups | yes | NTLM hash capture (with LLMNR/NBT-NS) — High |
| Spoofed service advertisement | clients auto-discovering services (print/IPP) | yes | Client connections to attacker services — High |
| Reflection/amplification | internet-exposed 5353/udp answering legacy unicast | yes (spoofed source) | DDoS reflection — report, don't run |
| Rogue responder registration | announcing names no one contests | yes | Persistent name hijack on segment — Medium |

## Phase 0 — Enumerate the segment

```bash
# from a foothold on the same segment:
avahi-browse -ar               # all advertised services, resolved (hosts, IPs, ports, TXT)
avahi-resolve -n printer.local # targeted name resolution
nmap -sn 198.51.100.0/24 --script broadcast-dns-service-discovery   # nmap's DNS-SD segment sweep
sudo tcpdump -i eth0 udp port 5353 -w mdns.pcap   # passive: catalog from chatter alone
```

DNS-SD types worth grepping from avahi-browse output: `_ipp._tcp`/`_ipps._tcp`
(printers — CUPS chain entry), `_smb._tcp`/`_adisk._tcp` (file shares, TimeMachine),
`_http._tcp` (admin panels), `_workstation._tcp` (hostnames + OS hints). The TXT records
carry model strings and path hints — pre-auth inventory with zero packets sent by you
(passive tap).

**Precondition:** an L2 position on the target segment (foothold host, a drop, or an authorized
tap port). mDNS is scoped to the link by design — `224.0.0.251`/`ff02::fb` carry a TTL of 1 and
routers do not forward them — so an off-segment scanner sees nothing unless a host is misconfigured
to answer unicast from off-link (that is the Phase 3 condition, not this one).

**Expected output to recognize.** `avahi-browse -ar` prints one `=` resolved line per instance with
host, IPv4/IPv6, port, and TXT; the leading `+` lines are unresolved announcements. A segment with
*zero* lines means either no mDNS speakers or (more often) avahi-daemon is not installed on your
foothold — fall back to the passive tap, which needs no local daemon:

```bash
sudo tcpdump -ni eth0 udp port 5353 -c 50        # 50 packets is enough to confirm chatter
# QM (multicast) queries + responses = a live mDNS segment; silence = dead segment or wrong VLAN
```

**Decision point.** Chatter present → proceed to Phase 1/2 (there are clients making lookups to
poison and browses to answer). Announcements but no *queries* → the segment advertises but its hosts
resolve elsewhere; poisoning yield will be low, pivot to spoofed advertisement (Phase 2) against the
auto-discovery clients instead. No L2 position at all → this is a Phase 3 reflection check only.

**Evidence to capture:** the `avahi-browse -ar` table (or a trimmed pcap) as the segment inventory,
with a timestamp and the interface/VLAN. This is a non-intrusive recon artifact — note in the report
that it was obtained passively, no packets injected.

## Phase 1 — Poison with Responder (observed pattern)

```bash
sudo responder -I eth0          # poisoners: LLMNR [ON], NBT-NS [ON], MDNS [ON]
# all four observed capture workflows show this exact banner; MDNS poisoning
# answers .local queries for contended names; SMB file actions trigger lookups
```

Workflow: start Responder → induce name lookups (open file share, print dialog, browse
network in Explorer) → captured NTLMv2 hashes land in Responder's logs → crack/relay
(relay paths continue in [[smb]]). mDNS adds value exactly where LLMNR/NBT-NS are
disabled by policy — Unix-heavy and macOS segments still resolve `.local`.

**Analyze before you poison.** Responder's `-A` (analyze) mode listens and logs who queries what
*without* answering a single packet — run it first to confirm there are contended `.local` lookups
worth poisoning and to scope blast radius, then flip to active:

```bash
sudo responder -I eth0 -A        # passive: logs LLMNR/NBT-NS/MDNS queries, injects nothing
# read Responder/logs/ for repeated .local name queries -> those are your poisoning targets
```

**Decision point.** Analyze shows real `.local` queries for names you can contend → active
poisoning will capture. Analyze shows only each host querying *its own* registered name → nothing to
poison (every name is already owned/announced), skip to Phase 2. Windows-only segment with LLMNR and
NBT-NS still enabled → mDNS is the least of three poisoners; its unique value is precisely the
LLMNR/NBT-NS-*disabled* and macOS/Linux cases.

**Scope discipline.** Active poisoning answers for *any* contended name on the segment, so it is
inherently broad — one poisoner can redirect every workstation's mistyped share. Keep the window
short, prefer a specific target name over blanket answering where the engagement allows, and never
run it on a segment carrying production name resolution you were not scoped to disrupt. On
state-changing terrain (poisoning is state-changing: you are answering for names you do not own),
confirm the rules of engagement permit it before the first active packet.

**Evidence to capture:** the captured NTLMv2 hash from `Responder/logs/`, the query that triggered it
(victim IP, queried name), and a timestamp. Report the hash as redacted proof of capture — do not
crack-and-reuse beyond what the PoC needs, and clear the test accounts/hashes at closeout. Relay
paths continue in [[smb]]; SMB signing on the target is the control that breaks the relay half.

## Phase 2 — Spoofed service advertisement

Answer browse queries instead of name queries: advertise `_ipp._tcp.local` or
`_http._tcp.local` pointing at your listener and clients' auto-discovery connects to you
(observed context: broadcast mDNS discovery is how victims found the malicious
printer). Non-destructive verify: advertise a service with a canary name, watch the
client connect, capture the handshake, stop. This is also the rogue-printer phishing
primitive — document the acceptance, don't exfiltrate print jobs.

**Minimal canary verify.** The non-destructive proof is a uniquely-named service that only your test
can have produced, advertised briefly, with the client's connection captured and then torn down:

```bash
# advertise a canary IPP service on your listener; -s = publish a service record
avahi-publish -s "canary-98765" _ipp._tcp 6310 "txtvers=1" &     # background, note the PID
sudo tcpdump -ni eth0 "tcp port 6310 or udp port 5353" -w canary.pcap   # capture the browse + connect
# ...wait for one client to auto-discover and connect, then stop both and kill the publish
```

**Expected output / decision point.** A client resolving `canary-98765._ipp._tcp.local` and opening a
TCP connection to your port 6310 proves auto-discovery trusts attacker-advertised services — that is
the finding. No connection within a few minutes means the segment's clients are not browsing that
service type (or browse on a schedule); widen to `_http._tcp`/`_smb._tcp` or confirm via the Phase 0
capture which browse queries actually fly. The uniqueness of `canary-98765` is what lets you assert in
the report that the connection was caused by *your* advertisement and not a pre-existing device.

**Evidence to capture:** the `canary.pcap` showing the browse query, your response, and the client's
inbound connection; the client IP; the service type. Stop at handshake — becoming a rogue printer and
collecting print jobs (or a rogue share and collecting SMB auth) is the *next* chain
([[cups]]/[[smb]]), gated separately and only with explicit authorization. For the industrial form of
this phase, bettercap's `zerogod.impersonate` (Phase 5) automates the advertisement; the canary
discipline still applies — advertise distinctively, prove the connection, do not harvest payloads.

## Phase 3 — Reflection check (internet-facing 5353/udp)

RFC 6762 §6.7: a query whose source port is not 5353 is a "legacy" querier, and the
responder MUST send a unicast reply to the packet's source address. A spoofable source +
a chatty responder = reflection. Test only against owned infrastructure: send a
legacy-style query (source port e.g. 53 or random) and observe the unicast reply's size
ratio; report exposed 5353/udp as the finding (amplification vector + internal name
disclosure to outsiders) without participating in actual reflection attacks.

**The single-packet proof (against owned/in-scope infrastructure only).** One legacy-style query to
the exposed host, from a source port ≠5353, and you read the unicast answer — size and content are
the whole finding, no flooding required:

```bash
# one QM query for the service-type list, from an ephemeral source port, unicast reply observed:
nmap -sU -p 5353 --script dns-service-discovery 198.51.100.10
# or hand-roll: a single dig to 5353 with the mDNS question and read the answer size
dig @198.51.100.10 -p 5353 _services._dns-sd._udp.local PTR +notcp
```

**Expected magnitudes (for framing the report, not a target to hit).** Real-world mDNS reflection is
modest but real: NETSCOUT's 2H-2024 vector data puts the aggregate amplification near **4.35:1**
across roughly **1.79 million** internet-exposed reflectors; NCSC-IE recorded a single attack where a
45-byte query drew a 428-byte reply (**9.51×**); the 2015 original research saw up to ~975% in the
lab. The number varies entirely with how much the host advertises — a chatty host that dumps its full
service list on one query is the worst offender and also discloses the most internal naming.

**Decision point.** Unicast answer returns to your off-link source → exposed-5353 finding (reflection
+ disclosure). No answer, or only a QU-bit-respecting reply to on-link queriers → the host is behaving
per spec and off-link exposure is not demonstrable; report the open port as hardening only. **Scope
gate:** send the probe *only* to infrastructure you own or that the program explicitly lists — a
spoofed-source reflection test against a third party is participating in the attack, out of bounds.

**Evidence to capture:** the single query packet and the unicast response (with byte sizes for the
amplification ratio), the responder's source address, and the internal names/service types disclosed.
That is a complete report without ever generating attack volume.

## Phase 4 — Persistence and cleanup

A rogue responder can also *claim* names (probe three times per RFC 6762's tie-breaking,
then announce) — on segments where the real host is asleep/off, your announcement stands.
Cleanup discipline on engagements: stop advertising, confirm with a final avahi-browse
that your records aged out (TTL-driven), note any client caches that persisted.

**The mechanics that make a claim stick (RFC 6762 §8).** To claim a unique name a responder *probes*
— three queries 250 ms apart (§8.1) — and on simultaneous probes the lexicographically-greater rdata
wins the tiebreak (§8.2); then it *announces* (§8.3). A squatter that probes and announces for a name
whose real owner is asleep, off, or on a different VLAN simply wins by being present. The hostile
variant is answering *other* hosts' probes to deny them their names — Pholus `-afre` (Phase 5)
automates this name-conflict forgery, which blocks devices from registering at all: a segment-wide
registration DoS, strictly a lab/maintenance-window technique, never a production bounty move.

**Decision point.** Real owner absent/asleep → your announcement stands and clients resolve the name to
you (persistent hijack, Medium). Real owner present and also announcing → you are in a conflict the RFC
resolves by rename/backoff; sustained contention is just noise that defenders will notice. Choose the
former only.

**Evidence to capture:** before/after `avahi-browse` showing the name resolving to your address during
the window and aged out after; the announcement packets; confirmation at cleanup that no client cache
retained the mapping (re-query from a second host). Record the exact stop time — a persistence finding
has to be bounded in the report, not left live.

## Phase 5 — Upstream tooling additions (2026-11-13)

**Enumeration from off-avahi hosts** — nmap carries two DNS-SD scripts: `dns-service-discovery`
runs against one target (`nmap -sU -p 5353 --script dns-service-discovery <target>`, the
QU-bit unicast-reply trick gets you an answer from a single host), while
`broadcast-dns-service-discovery` shouts at the segment and aggregates every responder's
service types and instances. On macOS, the native dns-sd client does the same interactively:
`dns-sd -B _services._dns-sd._udp` enumerates service types, `dns-sd -B _http._tcp` browses
one type, `dns-sd -L "Name" _ipp._tcp local.` resolves an instance to its SRV/TXT/A records.
For captures, tshark's mdns display filter beats raw tcpdump reading: `tshark -i <iface> -f
"udp port 5353" -Y mdns`, or `-Y 'dns.qry.name == "_services._dns-sd._udp.local"'` to watch
only service-list queries (a sudden surge in those is the impersonation indicator to
report).

**Pholus** (active mDNS/DNS-SD toolkit, python3 lineage — confirm flags against your
checkout): passive listen with a time budget (`pholus3.py <iface> -stimeout 60`), service
enumeration (`-sscan`), an explicit mDNS request (`--request`), and a reverse sweep that
resolves a whole subnet over mDNS (`-rdns_scanning 198.51.100.0/24`). Its `-afre` mode
auto-forges name-conflict responses during other hosts' probing — a name-squatting DoS that
blocks devices from registering: strictly a lab/maintenance-window technique.

**bettercap's zerogod module** is the industrial form of Phase 2's spoofed advertisement:
`zerogod.discovery on` catalogs services; `zerogod.show <ip>` dumps a host's advertisements;
`zerogod.impersonate <ip>` answers for a target host's services automatically; with
`zerogod.ipp.save_path` set, impersonating a printer writes incoming IPP jobs to disk
(evidence capture — hold to the Phase 2 discipline on print-job handling); `zerogod.save` /
`zerogod.advertise` replay captured service sets later.

**WebRTC note**: browsers replace local IPs in WebRTC ICE candidates with ephemeral mDNS
names; a `.local` candidate seen in signaling or a capture resolves only from the same link
and within that browser session's lifetime — treat it as a same-segment corroboration
signal, not a durable hostname.

**Implementation CVE notes (verified; DoS/local class — triage context, not remote
primitives):** Avahi reachable-assertion crashes CVE-2023-38469 through CVE-2023-38473
(Ubuntu USN-6487-1) kill avahi-daemon per-packet with recovery on restart — a nuisance-DoS
lever on discovery-dependent segments. Cisco IOS XE Wireless LAN Controller mDNS gateway
CVE-2024-20303 (GHSA-jfv4-r4r3-xx7w, high) lets an unauthenticated adjacent WLAN client
sustain CPU exhaustion that can tear down AP tunnels. Apple mDNSResponder CVE-2024-44183
(fixed iOS/iPadOS 18) and CVE-2025-31222 (fixed macOS 15.5) are local-impact issues on the
device, not remote mDNS attack surface.

(The WebRTC `.local` candidate behaviour above is standardized in RFC 8828 — browsers mint an
ephemeral `<uuid>.local` name per ICE gathering precisely so the real host IP never appears in
signaling; it resolves only on-link, which is why a `.local` candidate is a same-segment tell.)

## Phase 6 — Responder/resolver failure modes and the current-year CVE surface

mDNS has no application code of its own, but the daemons that implement it do, and their *configuration*
is where a segment-local protocol gets turned into something wider. The two config mistakes that matter
are reflecting mDNS across subnets (multiplying the trust oracle) and binding the daemon to interfaces
it should never answer on.

```ini
# VULNERABLE — avahi-daemon.conf that widens the blast radius
[server]
allow-interfaces=                 # empty = answer on every interface, including the WAN-facing one
[reflector]
enable-reflector=yes              # relays mDNS between subnets: a one-segment oracle becomes many
[publish]
disable-publishing=no             # host advertises its own names/services to anyone who browses
```

```ini
# SECURE — scoped to the trusted segment, resolver-only where advertisement isn't needed
[server]
allow-interfaces=eth0             # answer only on the internal interface; never the uplink
[reflector]
enable-reflector=no               # no cross-subnet relay — keep the TTL-1 link-local boundary
[publish]
disable-publishing=yes            # pure resolver: queries .local, advertises nothing
```

`enable-reflector=yes` is the one to hunt for on multi-homed appliances and gateways: it is what lets a
query on one VLAN draw answers (and disclosure) from another, and it is how an internet-facing interface
ends up answering 5353/udp at all. The parallel OS-resolver misconfig is a hybrid resolver that forwards
`.local` to unicast DNS on port 53 (systemd-resolved with `MulticastDNS=` and a `.local` search domain,
or a split-horizon resolver) — a `.local` query arriving at your authoritative/recursive 53 is itself a
reportable leak: the segment's private naming is escaping its link.

### Verified CVE quick table (current-year weighted)

All of these are **DoS / availability** class — mDNS implementations are memory-safe-ish parsers whose
failure mode is a crash or exhaustion, not RCE. Weight them as *triage context*: the network-reachable
ones (one crafted packet from an adjacent position kills discovery) are the only ones that are a live
on-engagement lever; the local ones require a shell already.

| Component | CVE | Reach | Mechanism | Fixed |
|---|---|---|---|---|
| Avahi ≤ 0.9-rc2 (nss-mdns resolvers) | **CVE-2026-24401** (CVSS 6.5) | **adjacent/network** | One unsolicited mDNS response with a *recursive CNAME* → unbounded recursion → stack exhaustion/segfault in any record browser with `AVAHI_LOOKUP_USE_MULTICAST` (what nss-mdns uses). Single packet, whole segment. | 0.9-rc3 |
| avahi-daemon ≤ 0.9-rc2 | **CVE-2025-68471** (Red Hat: medium) | **adjacent** | Two unsolicited announcements carrying CNAME records, 2 s apart → daemon crash. | check distro tracker (NEW at disclosure) |
| avahi-daemon ≤ 0.9-rc2 | **CVE-2025-68468** | **adjacent** | Unsolicited CNAME announcement pointing at short-TTL records → crash when the TTLs expire. | check distro tracker |
| avahi-daemon ≤ 0.9-rc2 | **CVE-2025-59529** (CVSS 5.5) | local | Simple-protocol server ignores `CLIENTS_MAX` and `accept()`s unlimited UNIX-socket connections → memory/fd exhaustion, system-wide discovery DoS. No released fix as of this pass; candidate PR 808/975. | — |
| avahi-daemon ≤ 0.9-rc3 | **CVE-2026-34933** (CVSS 5.5) | local (D-Bus) | Conflicting publish flags in a D-Bus call trip a reachable assertion in `transport_flags_from_domain()` → one call crashes the daemon. | 0.9-rc4 |
| Cisco IOS XE WLC mDNS gateway | CVE-2024-20303 (high) | adjacent (WLAN) | Sustained CPU exhaustion that can tear down AP tunnels — one line of prior-year context. | patched |

Practical use: on a discovery-dependent segment (thin clients finding print servers, IoT finding hubs),
**CVE-2026-24401** is a single-packet way to black out name resolution for every nss-mdns host — report
it as an availability finding, demonstrate with *one* packet against an in-scope host, never loop it. The
local Avahi rows are post-exploitation/hardening notes, not entry points. Audit the *deployed* Avahi
version, not the distro's headline package — long-term releases pin old 0.8.x wheels that predate the
entire 2025–2026 fix line.

## Noise and scope discipline (what NOT to do at volume)

mDNS tests are easy to run loud and that loudness is both detectable and disruptive:

- **Do not blanket-poison a production segment.** Active Responder answers for every contended name;
  on a live office LAN that redirects real users' lookups. Analyze-mode first (Phase 1), target a
  specific name where possible, keep the window minutes not hours.
- **Do not run `-afre`/name-conflict forgery or connection-exhaustion (CVE-2025-59529-style) on a
  production segment** — these are registration/discovery DoS; lab or an agreed maintenance window only.
- **Do not loop the reflection or crash probes.** One legacy-unicast query proves exposure
  (Phase 3); one crafted packet proves CVE-2026-24401. Repetition adds no evidence and crosses into
  actual DoS / actual reflection participation.
- **Never send a spoofed-source reflection test at a third party.** That is the attack, not a test —
  owned/in-scope infrastructure only.
- **Keep it single-segment.** Do not chase `enable-reflector` relays into other subnets you were not
  scoped for just because the protocol will carry you there.

## Detection and defender view (so you can predict what trips)

Useful both for reporting remediation and for knowing when you will be caught. Active poisoning is
visible: a host answering `.local`/LLMNR/NBT-NS queries for names it does not own is exactly what
spoofing detectors flag — **Vindicate** (an LLMNR/NBNS/mDNS spoofing-detection toolkit for admins)
issues benign bait queries and alarms on a responder that answers them, and MITRE ATT&CK **T1557.001**
(Name Resolution Poisoning / SMB Relay) is the catalogued technique with its own detection analytics. A
sudden surge of `_services._dns-sd._udp.local` browse queries, or multiple distinct answers for one
name, is the on-the-wire signature (the Phase 5 tshark filter surfaces it). The durable defenses to cite
in remediation: disable mDNS/LLMNR/NBT-NS where unneeded (host policy), SMB signing to break the relay
half of the capture chain, and firewalling 5353/udp at any segment/WAN boundary so reflection and
off-link disclosure are impossible by construction.

## Coverage closeout — falsifiable claims

Frame coverage as claims you tried to *disprove* and could not. For each, record the method, the
payload, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| An attacker on the segment can redirect a `.local` lookup to themselves | analyze-mode shows no contended queries, or active poisoning draws no client (every name already owned/announced) |
| A client auto-discovers and connects to an attacker-advertised service | the canary service (Phase 2) draws no connection across the browse types clients actually query |
| A rogue responder can persistently claim a live name | the real owner is present and wins/contends every probe; no clean hijack window exists |
| The host answers mDNS to off-link queriers | a legacy-unicast query from an off-link source gets no reply (QU/scope enforced) — reflection + disclosure not demonstrable |
| `.local` naming escapes the segment | no `.local` query reaches unicast DNS 53; no `enable-reflector` relay carries it to another subnet |
| A single packet can deny discovery on the segment | the deployed Avahi is ≥ 0.9-rc3/rc4 (past the 2025–2026 CNAME/assertion fixes) and absorbs the crafted CNAME probe |

The claim you usually cannot close from a bounty posture is the reflection one against infrastructure you
do not own: state it as "exposed 5353/udp observed; off-link answer confirmed against the in-scope host
only" and leave third-party reflectors as a scope note, not a tested path.

## References

- RFC 6762 (Multicast DNS) — §6.7 legacy unicast, §8 probing/announcing, §9 conflict resolution, §11 security considerations — https://www.rfc-editor.org/rfc/rfc6762
- RFC 6763 (DNS-Based Service Discovery) — https://www.rfc-editor.org/rfc/rfc6763
- RFC 8828 (WebRTC IP Address Handling / mDNS ICE candidates) — https://www.rfc-editor.org/rfc/rfc8828
- CVE-2026-24401, Avahi recursive-CNAME stack exhaustion via nss-mdns resolvers (fixed 0.9-rc3) — https://nvd.nist.gov/vuln/detail/CVE-2026-24401
- CVE-2026-34933, Avahi D-Bus reachable assertion DoS (GHSA-w65r-6gxh-vhvc, fixed 0.9-rc4) — https://nvd.nist.gov/vuln/detail/CVE-2026-34933
- CVE-2025-68471, Avahi unsolicited-CNAME crash (Red Hat bugzilla 2428717) — https://bugzilla.redhat.com/show_bug.cgi?id=2428717
- CVE-2025-59529, Avahi simple-protocol-server connection exhaustion (oss-security, 2025-12-19; candidate PR 808) — https://ubuntu.com/security/CVE-2025-59529
- Cisco IOS XE WLC mDNS gateway CPU exhaustion, CVE-2024-20303 (GHSA-jfv4-r4r3-xx7w) — https://github.com/advisories/GHSA-jfv4-r4r3-xx7w
- mDNS reflection/amplification vector data — NETSCOUT 2H-2024 DDoS threat report — https://www.netscout.com/threatreport/2h2024/ddos-attack-vectors/
- Openly accessible mDNS servers (recorded 9.51× amplification) — NCSC-IE — https://ncsc.gov.ie/emailsfrom/reports/ddos/mdns/
- MITRE ATT&CK T1557.001, Name Resolution Poisoning and SMB Relay — https://attack.mitre.org/techniques/T1557/001/
- Vindicate, LLMNR/NBNS/mDNS spoofing-detection toolkit — https://github.com/Rushyo/VindicateTool

## Command quick reference

```bash
avahi-browse -ar ; avahi-resolve -n NAME.local
nmap --script broadcast-dns-service-discovery -sn SUBNET
sudo responder -I IFACE
tcpdump -i IFACE udp port 5353
```

## Tool mapping (prose)

avahi-browse and avahi-resolve for enumeration from Linux footholds; nmap's
dns-service-discovery and broadcast-dns-service-discovery scripts for targeted and
segment-wide DNS-SD sweeps; Responder for poisoning (its
MDNS engine runs with the LLMNR/NBT-NS poisoners); tcpdump/Wireshark for passive
chatter cataloging. Tools vault owns per-tool pages.
