---
technology: Check Point Firewall-1 (Quantum lineage)
kind: bug-bounty-methodology
audience: ai-agent
status: upstream-only
family: network-security
version: "1.1"
source: "enrichment wave 2026-12-02: deepened all phases toward the FastAPI exemplar standard — triage table, expected outputs, decision points, config pairs, CVE table, coverage closeout, references; web-research-verified against vendor advisories and Rapid7 technical analyses"
provenance: "upstream-only; zero corpus evidence by design — version gates and IoC commands transcribed from Check Point sk1000171 / sk182336 / sk181311 and Rapid7's CVE-2026-16232 analysis (chain mechanics, PoC behavior, patched-vs-vulnerable Jumbo-hotfix takes) + rewritten from HackTricks (src/network-services-pentesting/pentesting-264-check-point-firewall-1.md), CC BY-NC 4.0, accessed 2026-11-13; enrichment 2026-12-02 verified against Check Point blog (CVE-2026-93616/85102/85103 advisories), NVD (CVE-2024-24919, CVE-2023-28130, CVE-2004-0039), Rapid7 technical analysis (CVE-2026-16232), CERT-EU SA-2026-012, Singapore CSA AL-2026-121, Check Point R82.10/R82.20 Gaia/Management admin guides, Check Point community port matrix"
last-refresh: 2026-12-02
---

# Check Point Penetration Testing Methodology

**A bug hunter's field guide — v1.1 (2026-12-02)**

Companion pages: [[check-point|Check Point overview]] — the human introduction. The IKE surface is documented separately in [[ipsec-ike-bug-bounty]].

---

**In scope:** Check Point Quantum Security Gateways and their management plane — the pre-auth topology oracle on TCP 264, gateway VPN portals (443, Mobile Access, SSL Extender lineage), the dual-generation management control plane (FWM/CPMI on 18190, CPM/DLE SOAP on 19009, and the surrounding SIC/ICA/CPD services), the authenticated Management API (`mgmt_cli`/`web_api`), the Gaia Portal and Gaia OS (clish/Expert mode), and the Gaia API. Covers Quantum Gateways, Quantum Spark, Security Management Server, Multi-Domain Management (MDS), Log Server, Multi-Domain Log Server, and SmartEvent.

**Out of scope:** CloudGuard SaaS, Harmony Endpoint agent internals, and third-party integrations that happen to sit behind a Check Point gateway. The IKE/IPsec surface (IKEv1 aggressive mode, PSK cracking, auth-flag probes) has its own methodology at [[ipsec-ike-bug-bounty]] — this document does not duplicate it.

**Audience:** bug bounty hunters and red teamers operating under an authorized program. Everything here assumes you have written permission, you respect the program's rules of engagement, and you avoid destructive or high-volume tests (credential stuffing, brute-force login floods, denial-of-service payloads against VPN termination) unless explicitly permitted and monitored. Every technique below is single-request or low-volume, evidence-oriented, and reversible.

**Disclosure context:** Check Point's bug bounty program is private (HackerOne-hosted, narrow scope focused on the Check Point Portal). Their Vulnerability Disclosure Policy (VDP) covers Check Point products without monetary rewards. Coordinated vulnerability reports go to `security-alert@checkpoint.com`. For authorized assessments against customer-owned infrastructure, the program's rules of engagement — not Check Point's VDP — govern.

---

## 1. The Check Point security model in one page

Check Point built stateful inspection in the 1990s, and the architecture carries that history in every port and protocol. The gateway is a perimeter enforcement point; the management server is the policy brain. That split creates the fundamental attacker model: **compromise management and you own every gateway it configures.**

Five structural properties drive findings:

- **The gateway leaks its own management topology pre-auth.** The `FW1_topo` service on TCP 264 hands out the gateway hostname and the management server naming context to any unauthenticated client that asks. This is a feature, not a bug — but it is the starting point of every chain in this methodology.
- **Implied rules, not the visible policy, decide control-plane reachability.** The "Accept Control Connections" implied rule opens management ports (18190, 19009, and others) regardless of what the rulebase says. An operator who reads only the explicit policy believes the management plane is locked down when it is not.
- **Two protocol generations share trust and sessions.** The legacy FWM/CPMI binary service on 18190 and the modern CPM/DLE SOAP service on 19009 coexist. SmartConsole login traverses both. Identity confusion and cross-protocol token reuse — where a token minted by the legacy service is honored by its modern successor — is the recurring bug class (CVE-2026-16232 is the textbook).
- **Expert mode is not a security boundary.** Check Point's own documentation says Expert mode protects against operator mistakes, not against attackers. It grants access to the full Linux shell underneath Gaia, and its password is the last gate between portal-level access and OS command execution.
- **The VPN termination surface processes attacker-controlled certificates before authentication.** Certificate parsing — ASN.1 decoding, format validation — happens on the gateway before the peer proves identity. Memory corruption in that parser is reachable from the internet (CVE-2026-85102, CVE-2026-85103).

The single most productive sentence in this methodology: **the gateway names the management server for you, and the management server is where the critical mass of RCE history lives.** Phase 0 gives you the target; Phases 2–3 are where the highest-severity findings have been.

### Where the money is (triage priority)

| Priority | Class | Typical Check Point shape | Typical severity |
|---|---|---|---|
| 1 | Management server RCE (pre-auth) | Traversal + upload on 19009 (CVE-2026-93616); SOAP auth defects | Critical |
| 2 | Management auth bypass | SIC DN confusion on 18190→19009 chain (CVE-2026-16232); SSO ticket forgery | Critical |
| 3 | Gateway pre-auth RCE | VPN certificate ASN.1 heap overflow (CVE-2026-85103); certificate validation bypass (CVE-2026-85102) | Critical |
| 4 | Gateway pre-auth info disclosure | VPN path traversal leaking local files, credentials, configs (CVE-2024-24919) | High |
| 5 | Authenticated command injection | Gaia Portal hostname injection to OS shell (CVE-2023-28130); any clish/Expert escalation | High |
| 6 | Pre-auth topology/name leak | 264/tcp FW1_topo oracle exposes gateway + management hostnames | Medium–Low (Info in isolation; High as chain enabler) |
| 7 | Management API misconfig | Trusted Clients too broad; management reachable from internet; API sessions without MFA | High |
| 8 | Implied-rule exposure | Control-plane ports open to unexpected network segments via Accept Control Connections | Medium |
| 9 | Configuration weaknesses | Weak Expert password; Gaia Portal exposed; CRL fetch misconfiguration; outdated Jumbo take | Medium |
| 10 | Information disclosure | Version strings, internal IPs in error messages, management audit log leaks | Low–Info |

Phases 0–1 build your target map; Phases 2–4 are where the critical findings live; Phases 5–6 round out coverage once you have credentials. Work them in order on a fresh target.

---

## Phase 0 — Topology oracle on 264/tcp

Goal: confirm the target is Check Point, extract gateway and management hostnames, and fingerprint the VPN stack — all without authentication.

### 0.1 The FW1_topo probe

`FW1_topo` answers unauthenticated topology requests with gateway and management names. Raw probe:

```bash
printf '\x51\x00\x00\x00\x00\x00\x00\x21\x00\x00\x00\x0bsecuremote\x00' \
  | nc -q 1 198.51.100.10 264 | grep -a CN | cut -c 2-
# CN=gw-edge-01,O=mgmt01.example.com
```

`CN` is the gateway object/hostname; `O` maps to the Internal CA / management naming context. Metasploit's `checkpoint_hostname` gather module automates the same exchange and parses out the firewall and SmartCenter hostnames. Feed the names into hostlists and targeted DNS brute-force — the management hostname is usually the most valuable field. A response also fingerprints Check Point software and implies configured remote access, without proving the management server itself is exposed.

**Expected output and decision points:**

| Response | Meaning | Next step |
|---|---|---|
| `CN=<name>,O=<mgmt-name>` | Check Point confirmed; gateway and management names in hand | Record names → resolve management hostname → Phase 1 against both gateway and management IPs |
| Connection refused / timeout on 264 | Port filtered or FW1_topo disabled | Does not rule out Check Point — proceed to 443/VPN fingerprinting and Phase 1 port sweep |
| Response but no CN/O fields | Partial or non-standard response | Try Metasploit module for deeper parsing; check for older FW1 versions |

**Evidence to capture:** the raw binary response (pipe through `xxd` and save), the extracted CN and O fields, and the timestamp. These are your first two hostnames.

```bash
printf '\x51\x00\x00\x00\x00\x00\x00\x21\x00\x00\x00\x0bsecuremote\x00' \
  | nc -q 1 198.51.100.10 264 | xxd > 264_topo_raw.hex
```

### 0.2 VPN portal fingerprinting on 443

If 264 is filtered, the VPN portal on 443 still fingerprints Check Point:

```bash
curl -sk https://198.51.100.10/ -o /dev/null -D - 2>&1 | head -20
# Look for: "Check Point", "SSL Network Extender", "Mobile Access Portal"
# X-UA-Compatible, specific redirect patterns to /sslvpn/

curl -sk https://198.51.100.10/sslvpn/Login/Login -o /dev/null -w '%{http_code}\n'
# 200 or 302 → Mobile Access blade active

curl -sk https://198.51.100.10/clients/ -o /dev/null -w '%{http_code}\n'
# 200 → Endpoint Security VPN client download page exposed
```

Supporting signals: the HTML title mentioning Check Point, specific JavaScript includes, the Mobile Access login page layout, and VPN client download availability.

### 0.3 First 10 minutes checklist

```bash
# 1. Topology oracle
printf '\x51\x00\x00\x00\x00\x00\x00\x21\x00\x00\x00\x0bsecuremote\x00' \
  | nc -q 1 198.51.100.10 264 | grep -a CN

# 2. VPN portal exposed?
curl -sk -o /dev/null -w '%{http_code} https://198.51.100.10/\n' https://198.51.100.10/
curl -sk -o /dev/null -w '%{http_code} https://198.51.100.10/sslvpn/\n' https://198.51.100.10/sslvpn/

# 3. Management ports reachable from your position? (gateway IP first, then management IP if known)
for port in 18190 19009 443 4434; do
  nc -zw2 198.51.100.10 $port && echo "OPEN $port" || echo "CLOSED $port"
done

# 4. IKE responder?
# (see [[ipsec-ike-bug-bounty]] — a responding IKE service confirms VPN and opens the IKE surface)
```

The topology oracle gives you gateway + management names. Management port reachability from your current network position determines whether Phases 2–3 are testable or need a pivot. Record your position (internet, VPN segment, internal VLAN) with every scan — reachability changes at every foothold.

---

## Phase 1 — Control-plane sweep

Goal: map every reachable management and control service. The port list below covers both the gateway and the management server — scan both IPs.

### 1.1 Port sweep

```bash
nmap -Pn -sT -p 264,443,4434,18190,18191,18210,18211,18231,18264,19009 \
  198.51.100.10
# Expected on gateway: 264 (FW1_topo), 443 (VPN/portal), 18264 (CRL fetch)
# Expected on management: 18190 (FWM/CPMI), 19009 (CPM/DLE), 443 (Gaia Portal/web_api)
```

Expect 18190 (FWM/CPMI) and 19009 (CPM/DLE `/cpmws/`) on the management host; CPD, ICA pull/push, policy-server and ICA services ports cluster beside them per the vendor's control-connection port matrix. With **Accept Control Connections** implied rules enabled, several are reachable regardless of the explicit rulebase — rescan from every new foothold (VPN segment, jump host, management VLAN).

### 1.2 Port interpretation matrix

| Port | Service | Protocol | Significance |
|---|---|---|---|
| 264/tcp | FW1_topo | Binary | Pre-auth topology oracle (Phase 0) |
| 443/tcp | VPN portal / Gaia Portal / web_api | HTTPS | Gateway: VPN; Management: admin portal and REST API |
| 4434/tcp | Gaia Portal (alternate) | HTTPS | Some deployments move the portal here |
| 18190/tcp | FWM/CPMI | Binary/SIC | Legacy management; CVE-2026-16232 chain entry |
| 18191/tcp | CPD | Binary | Certificate/key distribution |
| 18210/tcp | SIC ICA pull | SIC | Certificate renewal; SIC trust establishment |
| 18211/tcp | SIC ICA push | SIC | Certificate push from management |
| 18231/tcp | Policy server login | SIC | Policy fetch (gateway ↔ management) |
| 18264/tcp | ICA CRL fetch | HTTPS | Certificate revocation; confirms cert-based VPN in use |
| 19009/tcp | CPM/DLE | SOAP/HTTPS | Modern management; CVE-2026-93616 target |

### 1.3 Accept Control Connections and implied rules

The critical visibility gap: Check Point's implied rules allow management traffic regardless of the explicit rulebase. The "Accept Control Connections" rule opens communication on the management ports (18190, 19009, and others) using the main IP address of the gateway and management objects. An operator who reads only the visible policy may believe management is unreachable when it is not.

**Decision point:** if 18190 or 19009 is open from your scan position, Phases 2–3 are immediately testable. If closed from the internet but you have VPN access or any internal foothold, rescan — implied rules often permit management from internal segments that the explicit policy does not address.

### 1.4 Gaia Portal exposure check

```bash
# Try both common ports
for port in 443 4434; do
  curl -sk -o /dev/null -w "%{http_code} Gaia portal on $port\n" \
    https://198.51.100.20:$port/
done
# 200 with a login page → portal exposed; test for CVE-2023-28130 in Phase 4
```

**Evidence to capture:** the full nmap output (with `-oA` for XML/grepable/normal), every open port mapped to its service, and the network position from which you scanned. This is your Phase 1 deliverable — the attack surface table.

---

## Phase 2 — CVE-2026-93616: unauthenticated traversal + upload on the management server (TCP 19009)

Goal: determine whether the management server is vulnerable to the highest-severity Check Point flaw in the current landscape — pre-auth directory traversal and file upload leading to arbitrary script execution.

### 2.1 Vulnerability overview

Vendor record: directory traversal and file upload allowing arbitrary script execution on Security Management, Multi-Domain Management, Log, Multi-Domain Log, and SmartEvent servers; CVSS 9.8; **exploited in the wild** (CISA KEV, added September 22, 2026). Affected takes (vendor advisory sk1000171): R82.10 Jumbo Hotfix Take ≤44, R82 ≤126, R81.20 ≤166, R81.10 ≤190 (EoS), all R80.x/R81 trains EoS; R82.20 fixed via dedicated Security Hotfix; **LivePatch Take 28/29 does not cover it**. Public research describes the full chain as pairing the traversal with a remote-application authentication defect in the CPM SOAP layer; public patch-checkers fingerprint the fix non-destructively by posting to `/cpmws/UpgradeSvcRemote` with an invalid `targetVersion` and reading the SOAP fault body (a validation fault means patched; dispatch without the validation message means affected) — interpret fault *bodies*, not HTTP status codes.

### 2.2 Non-destructive patch validation

The public patch-checking approach distinguishes patched from vulnerable without uploading anything or triggering exploitation:

```bash
# Post an invalid targetVersion to the upgrade SOAP endpoint
curl -sk https://198.51.100.20:19009/cpmws/UpgradeSvcRemote \
  -H 'Content-Type: text/xml' \
  -d '<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
       xmlns:ws="http://ws.upgrade.cpm.cp.com/">
       <soapenv:Body>
         <ws:getUpgradeInfo>
           <targetVersion>INVALID_CHECK</targetVersion>
         </ws:getUpgradeInfo>
       </soapenv:Body>
     </soapenv:Envelope>'
```

**Decision tree:**

| SOAP response body | Interpretation | Action |
|---|---|---|
| Validation fault rejecting the `targetVersion` value | **Patched** — input validation is in place | Record as not vulnerable; note the response as evidence |
| Dispatch proceeds (no validation fault, different error or success) | **Likely vulnerable** — the pre-validation that the patch adds is absent | Report immediately; do NOT attempt the full chain |
| Connection refused on 19009 | Management not reachable from this position | Note as network-mitigated; rescan from internal positions |
| HTTP 404 or generic error | Service may be disabled or non-standard | Inconclusive; note and move on |

**Critical discipline:** the patch check is the evidence. Do not attempt the actual traversal or upload — that is exploitation, not testing, and writes to the filesystem of a production management server.

### 2.3 Detection (Expert mode, from vendor advisory sk1000171)

If you have Expert-mode access on the suspect management server (post-compromise assessment or authorized internal review):

```bash
grep -nHP "login\(loginRequest=LoginRequest\{authenticationInfo=AuthenticationInfoBase\{username='[^']{1001,}'" "$MDS_FWDIR"/log/cpm.elg*
# Hit = oversized login username in the CPM log → exploitation attempt

grep -E "ERROR.*upgrade\.base\.ReflectionUtils.*Failed to load allResourceFiles map from" "$MDS_FWDIR"/log/cpm.elg*
# Hit = resource-file path containing ../ → traversal attempt
```

A hit on either — oversized login usernames, or resource-file paths containing `../` — plus an `fwm`/`mds` core dump at the same timestamp is a potential-exploitation signal. Mitigation to report: management behind a gateway, TCP 19009 reachable only from trusted IPs, Trusted Clients tightened.

### 2.4 Configuration pair — management exposure

```
# VULNERABLE — management server directly reachable from the internet
# No IP restrictions on SmartConsole connections
# Trusted Clients: Any
# TCP 19009 open to all source IPs
# LivePatch only (does NOT cover CVE-2026-93616)

# SECURE — defense in depth
# Management server behind a Security Gateway (not directly internet-facing)
# Trusted Clients: restricted to specific management workstation IPs
# TCP 18190/19009 ACL'd to trusted management subnet only
# Current Jumbo Hotfix take applied (not LivePatch alone)
# "Accept Control Connections" implied rule reviewed and scoped
```

---

## Phase 3 — CVE-2026-16232: SmartConsole authentication bypass (18190 + 19009 chain)

Goal: determine whether the management server is vulnerable to the SIC DN confusion bypass that grants full SmartConsole administrator access without credentials.

### 3.1 Chain walkthrough

Root cause (Rapid7 analysis): during application binds, the login service preferred an attacker-supplied **SIC distinguished name** carried inside the FwSet body over the TLS-authenticated peer certificate DN. The management server's own SIC DN is exposed during unauthenticated SIC bootstrap, so a remote client replays it: forged certificate-less application bind (claiming e.g. `CPM Server`) → application token accepted as a `DLESESSIONID` by the SOAP side → `gen-sso-token` from the legacy service → redeem the SSO ticket at the SOAP login → full SmartConsole administrator session. Exploited in the wild as a zero-day; Trusted Clients in testing did not restrict GUI clients by default. Fixed takes: the analysis compares vulnerable R81.20 Jumbo Take 146 against patched Take 158; a public PoC script exists and cleanly distinguishes vulnerable from patched targets.

### 3.2 Testing approach

The public PoC cleanly distinguishes vulnerable from patched without completing exploitation — the script attempts the SIC DN replay and reports whether the management server accepts the forged identity or rejects it at the new certificate-binding check.

**Decision tree:**

| PoC result | Interpretation | Action |
|---|---|---|
| Application bind accepted with forged SIC DN | **Vulnerable** — the fix is not applied | Report immediately with the PoC output as evidence |
| Bind rejected ("certificate mismatch" or equivalent) | **Patched** — the fix binds application identity to the TLS certificate | Record as not vulnerable |
| Connection refused on 18190 | Management not reachable | Network-mitigated from this position; note and rescan from other footholds |

### 3.3 Affected versions

Rapid7 reproduced the bypass on R81.20 and R82.10. The fix is confirmed in R81.20 Jumbo Take 158. Affected versions include R81.10, R81.20, R82, and R82.10 at insufficiently patched take levels. CISA added CVE-2026-16232 to KEV.

### 3.4 Reusable review patterns

These patterns apply to any proprietary control plane, not just Check Point:

- Authorization must bind to the transport-authenticated identity, never to a replayable body field.
- Tokens minted by a legacy binary service must not be honored by its modern SOAP/REST successor without re-authentication.
- When two protocol generations share trust boundaries, identity confusion at the handoff point is the first thing to test.
- An unauthenticated bootstrap exchange that reveals internal names (SIC DN, certificate CN) is a precondition for identity replay — the name leak is the enabler, not just information disclosure.

**Evidence to capture:** the PoC output (redacted to remove the actual SIC DN beyond what is necessary to demonstrate the bypass), the management server version/take level, and the network position from which the test was conducted.

---

## Phase 4 — Gateway attack surface

Goal: test the gateway-layer vulnerabilities — VPN information disclosure, VPN certificate processing flaws, and authenticated Gaia Portal injection.

### 4.1 CVE-2024-24919: pre-auth information disclosure on VPN gateways (sk182336)

Information disclosure on Quantum gateways running Remote Access VPN community or the Mobile Access blade; disclosed May 2024 amid observed exploitation (CISA KEV); CVSS 8.6 (path traversal). Pre-auth leakage of local files feeds username discovery and credential attacks. Protected from R81.20 JHF Take 65 / R81.10 Take 150 / R81 Take 99 onward.

**Probe approach:** public PoC tooling sends a crafted request to the VPN endpoint and reads the response for local file content. The classic target files are `/etc/passwd` (username enumeration) and `/etc/shadow` (credential hashes, if readable). The technique is a path traversal through the VPN handler:

```bash
# Conceptual probe structure (do NOT blindly run public exploit scripts against production)
# The request targets the VPN authentication endpoint with a traversal payload
# A 200 with file content = vulnerable; a 400/403/empty = patched or not applicable

curl -sk https://198.51.100.10/clients/MyCRL \
  -o /dev/null -w '%{http_code} %{size_download}\n'
# Baseline: note the status code and body size for a normal CRL request
# Compare against traversal-augmented requests
```

**Decision point:** if the gateway has neither the Remote Access VPN community nor the Mobile Access blade enabled, CVE-2024-24919 does not apply — record as not applicable. If either blade is active and the Jumbo take is below the fix floors, the gateway is a candidate.

**Post-exploitation follow-up:** if file disclosure is confirmed, the prize is local account credentials. Check Point's remediation guidance (sk182336) explicitly recommends changing the LDAP Account Unit password and resetting passwords for all local accounts that use password-only VPN authentication.

### 4.2 CVE-2026-85102 and CVE-2026-85103: VPN certificate processing flaws

Disclosed September 2026 alongside CVE-2026-93616, these are the gateway-side companions:

- **CVE-2026-85102** (sk1000117, CVSS 9.8): improper certificate-data validation in VPN negotiation. Affects gateways running Site-to-Site or Remote Access VPN. R81.20, R82, R82.10, and all end-of-support R80.x/R81.x trains are affected; R82.20 is listed as not affected. Actively exploited on Spark Firewalls as of September 12, 2026.
- **CVE-2026-85103** (sk1000118, CVSS 9.8): heap-based buffer overflow in ASN.1 decoding of VPN certificates. Same affected products; also reaches the Security Management Server. Reachable before peer authentication — no credentials needed.

**Testing discipline:** these are memory corruption bugs in a production perimeter device. The correct testing approach is **version fingerprinting**, not exploitation:

```bash
# If you have clish/Expert access:
clish -c "show version all"
# -> Gaia version, Jumbo Hotfix take number

# From outside: the topology oracle response (Phase 0), VPN portal banners,
# and error responses can hint at the take level
# Cross-reference against the fix floors:
# R81.20 JHF Take >= 166, R82 JHF Take >= 126, R82.10 JHF Take >= 44
```

**Mitigation to recommend:** restrict UDP 500/4500 to known VPN peer IP addresses where possible (this prevents arbitrary internet hosts from reaching the certificate parser, though it does not cover local attackers). Apply the current Jumbo Hotfix.

### 4.3 CVE-2023-28130: authenticated command injection in Gaia Portal (sk181311)

Authenticated command injection in the Gaia Portal **Hosts and DNS** page — the hostname field (`/cgi-bin/hosts_dns.tcl`) reached a shell command chain unsanitized, so delegated portal write access became OS command execution. Fixed in R82 and from R81.20 JHF Take 14 / R81.10 Take 95 / R81 Take 82 / R80.40 Take 198.

**Precondition:** you need authenticated access to the Gaia Portal with at least write permission on the Hosts and DNS feature. This is not a pre-auth bug — but portal credentials obtained via CVE-2024-24919 or weak defaults are the typical chain.

```bash
# If you have Gaia Portal credentials and authorization to test:
# The vulnerable parameter is the hostname field in the Hosts and DNS page
# A semicolon or backtick in the hostname value reaches a shell
# Secure behavior: the fixed version validates the hostname against a strict pattern

# Version check to determine applicability:
# From clish:
clish -c "show version all"
# Compare take number against fix floors above
```

**Decision point:** if the Gaia Portal is not exposed (no 443/4434 access to the management appliance) or you lack portal credentials, this is not testable from outside. Note it as a post-compromise pivot: if CVE-2024-24919 yields credentials, revisit this phase.

### 4.4 Historical context

History worth one paragraph in any report: the NG-era HTTP Security Server format-string flaw (CAN-2004-0039 / CVE-2004-0039, CVSS v2: 10.0) — attacker-controlled error-page formatting in the inspection proxy reached a `sprintf()` call, allowing remote code execution on Firewall-1 NG-AI R54/R55 and NG FP1–FP3. The pattern it established — the firewall's own HTTP parsers as the crash surface — recurs in the 2026 VPN certificate parsing flaws. It demonstrates that Check Point's inspection-engine code has been a viable attack surface for two decades.

---

## Phase 5 — Authenticated management enumeration

Goal: with administrator credentials, map the full estate — gateways, clusters, policies, administrator accounts, and management configuration.

### 5.1 Management API via mgmt_cli

With administrator credentials, move from fingerprinting to structure via the Management API (`mgmt_cli` or HTTPS `web_api` on the management server — distinct from the Gaia API, which manages OS-level configuration on the appliance):

```bash
# Authenticate and capture session ID
mgmt_cli login -u <user> -p '<PASSWORD>' -m 198.51.100.20 > id.txt
# -> session-id file created; all subsequent commands reference it

# Gateway and server inventory — the pivot map
mgmt_cli show gateways-and-servers details-level full -s id.txt --format json \
  | jq '.objects[] | {name, type, ipv4_address}'
# -> every gateway, cluster, management server with IP — your estate map

# Administrator accounts — who has keys to the kingdom
mgmt_cli show administrators details-level full -s id.txt --format json \
  | jq '.objects[] | {name, "auth-method", "multi-domain-profile"}'

# Access rules — the explicit policy (but remember: implied rules are separate)
mgmt_cli show access-rulebase name "Network" details-level standard -s id.txt --format json \
  | jq '.rulebase[] | {number, name, source, destination, service, action}'

# Threat prevention policy status
mgmt_cli show threat-profiles -s id.txt --format json \
  | jq '.profiles[] | {name, "active-protections-performance-impact"}'

# Always log out to release the session
mgmt_cli logout -s id.txt
```

Gateway objects, cluster members, and management IPs fall out in one call — the pivot map for the rest of the estate.

### 5.2 Gaia OS enumeration (clish and Expert mode)

If you have Gaia clish or Expert-mode access on the appliance itself:

```bash
# In clish (restricted shell):
clish -c "show version all"
# -> Gaia version, product version, Jumbo Hotfix take, kernel version

clish -c "show configuration"
# -> full running configuration (interfaces, routes, DNS, NTP, users)

clish -c "show users"
# -> local Gaia OS user accounts

clish -c "show interface all"
# -> all interfaces, IPs, link state

# In Expert mode (full Linux shell — requires Expert password):
expert
cpstat os -f all
# -> CPU, memory, disk, connections — operational health snapshot

fw ver
# -> Check Point product and build version

fw stat
# -> firewall module status and policy name

cplic print
# -> license details including blade activations — confirms which blades are running
```

### 5.3 Audit log review

```bash
# In Expert mode on the management server:
ls -lt "$FWDIR"/log/
# -> log files sorted by modification time

# SmartConsole login events:
grep -i "login" "$FWDIR"/log/SmartConsole_audit.elg* | tail -20
# -> recent SmartConsole logins with timestamps and source IPs

# Look for suspicious application-token auth (CVE-2026-16232 indicator):
grep "Authentication method: application token" "$FWDIR"/log/*.elg*
# Any hit from a non-management host is high-signal
```

**Evidence to capture:** the gateway inventory (names, IPs, versions, take levels), the administrator account list, any anomalous audit events, and the blade activation state (which blades are active determines which CVEs apply). Sanitize internal IPs and hostnames per the program's evidence handling rules.

---

## Phase 6 — Configuration and hardening review

Goal: assess the management and gateway configuration for weaknesses that enable or amplify the vulnerabilities tested in earlier phases.

### 6.1 Trusted Clients configuration

Trusted Clients controls which IP addresses can connect to the management server via SmartConsole. Historically, this did not restrict GUI clients by default — the CVE-2026-16232 disclosure explicitly noted this gap.

```bash
# In SmartConsole or via mgmt_cli:
mgmt_cli show trusted-client-list -s id.txt --format json
# Check: is the list "Any"? Is it restricted to specific management workstation IPs?
```

| Configuration | Risk | Recommendation |
|---|---|---|
| Trusted Clients: Any | Management accessible from any IP that can reach 18190/19009 | Restrict to specific management workstation IPs |
| Trusted Clients: specific IPs | Acceptable if the IP list is current and minimal | Verify list is accurate |
| Management server internet-facing | Maximum exposure for Phases 2–3 | Place behind a gateway; never expose directly |

### 6.2 Implied rules review

```bash
# In SmartConsole: Policy > Implied Rules (or Global Properties > Firewall)
# Check the state of:
# - Accept Control Connections (opens management ports)
# - Accept Remote Access Control Connections (opens VPN management)
# - Accept SmartUpdate Connections
# Each implied rule that is enabled opens ports regardless of the explicit rulebase

# In Expert mode:
implied_yes | grep -i control
# Shows which implied rules are active
```

**What to look for:** "Accept Control Connections" enabled with management ports reachable from unexpected segments. The finding is not that implied rules exist — they are part of the architecture — but that the operator may not have reviewed which segments can reach the management ports they open.

### 6.3 Version and patch level assessment

```bash
# On the management server (Expert mode):
cpinfo -y all
# -> installed hotfixes and take levels

# Or from clish:
clish -c "show installer status"
# -> current Jumbo Hotfix take

# Cross-reference against fix floors:
# CVE-2026-93616: R82.10 Take >44, R82 >126, R81.20 >166 (LivePatch insufficient)
# CVE-2026-16232: R81.20 Take >158 (minimum known patched)
# CVE-2026-85102/85103: R81.20 Take >=166, R82 Take >=126, R82.10 Take >=44
# CVE-2024-24919: R81.20 Take >=65, R81.10 Take >=150, R81 Take >=99
# CVE-2023-28130: R81.20 Take >=14, R81.10 Take >=95, R81 Take >=82, R80.40 Take >=198
```

### 6.4 Expert mode password strength

Expert mode is not a security boundary (Check Point's own documentation says it protects against operator mistakes, not attackers), but its password is the gate between portal-level access and full shell access. If the Expert password is weak, default, or shared across appliances, any authenticated portal user can escalate.

```bash
# No remote test for this — it requires either:
# 1. Trying to enter Expert mode with common/default passwords (authorized testing only)
# 2. Reviewing password policy in Gaia Portal (password complexity settings)
```

---

## 7. Reporting for bug bounty

The report is the product. Structure every finding the same way:

### 7.1 Report structure

1. **Title — impact first.** "Unauthenticated directory traversal on management server allows arbitrary script execution (CVE-2026-93616)" beats "Path traversal found".
2. **Preconditions.** Network position, what must be reachable, what credentials (if any) are required.
3. **Steps / PoC.** Copy-pasteable commands, one request per step, expected vs. actual response. For Check Point findings, include the network position you tested from.
4. **Evidence.** Redacted responses, version/take output, patch-check results. Never include full configuration dumps — extract only the fields that prove the finding.
5. **Remediation.** One paragraph, Check Point-specific — the Jumbo Hotfix take floor, the network restriction, and the configuration change. Cite the sk article number.

### 7.2 Severity calibration

| Finding | Typical severity | Key factors |
|---|---|---|
| Management server pre-auth RCE (CVE-2026-93616) | Critical | Reachable from internet? In-the-wild exploitation confirmed. |
| SmartConsole auth bypass (CVE-2026-16232) | Critical | Management reachable? Trusted Clients unrestricted? |
| Gateway pre-auth RCE via VPN (CVE-2026-85102/85103) | Critical | VPN exposed to internet (almost always yes) |
| Gateway pre-auth file read (CVE-2024-24919) | High | VPN exposed; credential harvesting enables chaining |
| Gaia Portal command injection (CVE-2023-28130) | High | Requires auth; severity depends on how credentials were obtained |
| Topology leak on 264/tcp | Low–Info | Information disclosure; severity increases as chain enabler |
| Management reachable from internet | High (config) | Enables all management-plane attacks |
| Outdated Jumbo take below fix floors | Medium–High (config) | Severity of the unfixed CVEs determines the rating |

### 7.3 Chain reporting

Check Point findings compose into chains. Report the chain, not just the individual links:

- **264 topology leak → management hostname → CVE-2026-93616** (pre-auth management RCE, internet-to-management)
- **CVE-2024-24919 file read → credential harvest → CVE-2023-28130 Gaia command injection** (pre-auth gateway to OS shell)
- **264 topology leak → management hostname → CVE-2026-16232** (pre-auth to full SmartConsole admin)

The chain is the story the triager needs to understand impact.

---

## 8. Known CVE quick table (verified)

| Component | CVE | CVSS | Problem | Fixed | KEV |
|---|---|---|---|---|---|
| Management (19009) | CVE-2026-93616 | 9.8 | Pre-auth traversal + upload → script execution on management server | R82.10 Take >44, R82 >126, R81.20 >166; LivePatch insufficient | Yes |
| Management (18190+19009) | CVE-2026-16232 | 9.1–9.3 | SIC DN confusion → SmartConsole auth bypass; full admin | R81.20 Take ≥158 (Rapid7-confirmed) | Yes |
| Gateway VPN | CVE-2026-85102 | 9.8 | Improper cert validation in VPN negotiation | R81.20 Take ≥166, R82 Take ≥126, R82.10 Take ≥44 | Yes |
| Gateway VPN + Mgmt | CVE-2026-85103 | 9.8 | Heap overflow in ASN.1 cert decoding, pre-auth | R81.20 Take ≥166, R82 Take ≥126, R82.10 Take ≥44 | — |
| Gateway VPN | CVE-2024-24919 | 8.6 | Pre-auth path traversal, local file disclosure (RA VPN / Mobile Access) | R81.20 Take ≥65, R81.10 Take ≥150, R81 Take ≥99 | Yes |
| Gaia Portal | CVE-2023-28130 | 7.2 | Authenticated hostname command injection → OS shell | R82; R81.20 Take ≥14, R81.10 Take ≥95, R81 Take ≥82, R80.40 Take ≥198 | — |
| FW1 HTTP Security Server | CVE-2004-0039 | 10.0 (v2) | Format string in HTTP error pages → RCE (NG-era, historical) | NG-AI hotfix (2004) | — |

**Interpretation:** if the management server's Jumbo take is below the R81.20 Take 166 / R82 Take 126 / R82.10 Take 44 floor, it is simultaneously exposed to CVE-2026-93616, CVE-2026-85102, and CVE-2026-85103. If below R81.20 Take 158, CVE-2026-16232 is also open. The gateway's take level determines CVE-2024-24919 and the VPN cert flaws independently.

---

## 9. Coverage closeout — falsifiable claims

Frame coverage as claims you actively tried to disprove: a claim you attacked hard and could not break is evidence; a checklist you ticked is not. For each claim below, record the method, the result, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The management server is reachable pre-auth from the internet | 18190 and 19009 are filtered from every tested external position |
| The management server is vulnerable to CVE-2026-93616 | The SOAP patch-check returns a validation fault (§2.2) |
| The management server is vulnerable to CVE-2026-16232 | The PoC SIC DN replay is rejected at the certificate-binding check (§3.2) |
| The gateway VPN is vulnerable to CVE-2024-24919 | No file content is returned via the traversal path (§4.1) |
| The gateway VPN stack is below the cert-flaw fix floor | `clish -c "show version all"` reports a take at or above the fix floors (§4.2) |
| Gaia Portal command injection is reachable | Portal is not exposed, or hostname validation rejects injection payloads (§4.3) |
| The topology oracle leaks management names | 264/tcp is filtered or responds without CN/O fields (§0.1) |
| Trusted Clients allows management from untrusted IPs | Trusted Clients list is restricted to specific management workstation IPs (§6.1) |
| Implied rules expose the management plane to unexpected segments | Accept Control Connections is scoped and management ports are closed from every tested non-management position (§6.2) |

**What you cannot close from outside:** the internal segment between gateway and management (whether traffic is encrypted or plaintext on the SIC channel), the Expert-mode password strength, and the implied-rule configuration. Name these as internal-review requirements, not properties you asserted.

---

## Noise/scope discipline — what NOT to do

- **Do not attempt the full CVE-2026-93616 traversal/upload chain.** The patch-check (§2.2) is the evidence. The actual exploit writes to the management server's filesystem — that is destruction, not testing.
- **Do not brute-force VPN credentials.** One or two test logins are enough to demonstrate user enumeration or missing lockout. Credential stuffing against a production VPN gateway causes account lockouts for real users.
- **Do not send crafted certificates to test CVE-2026-85102/85103.** These are heap corruption bugs in a production perimeter device. Version fingerprinting is the correct test. Sending a malformed certificate risks crashing the VPN terminator for the entire organization.
- **Do not flood the topology oracle.** One probe on 264 is enough. Repeated connections generate logs and add no new information.
- **Do not dump full configurations.** Extract only the fields needed to demonstrate the finding (take level, Trusted Clients state, specific rule, specific port). Full configuration exports contain credentials and secrets.
- **Do not exploit Gaia Portal command injection in production.** If you have portal credentials and the take is below the fix floor, the version number plus the sk181311 reference is sufficient evidence. Executing `id` or `whoami` on a production firewall OS is unnecessary risk.
- **Mark your network position in every finding.** Check Point findings are position-dependent — what is reachable from the internet may not match what is reachable from a VPN segment or internal VLAN. Every scan and every test result must include the source IP/segment.

---

## Appendix A — Remediation baseline

The defensive mirror of this methodology; useful in your remediation sections.

```
# Management server
- Place behind a Security Gateway, never internet-facing
- Restrict Trusted Clients to specific management workstation IPs
- Apply current Jumbo Hotfix (not LivePatch alone for CVE-2026-93616)
- Review and scope "Accept Control Connections" implied rules
- Monitor for "Authentication method: application token" audit events from non-management hosts
- Restrict TCP 18190/19009 ACL to trusted management subnet

# Gateway
- Apply current Jumbo Hotfix take (see CVE table for per-flaw floors)
- Restrict UDP 500/4500 to known VPN peer IPs where feasible
- Disable unauthenticated topology requests on 264 if not needed
  (SmartConsole > Gateway Properties > VPN > uncheck "respond to unauthenticated topology requests")
- Restrict Gaia Portal exposure (move to dedicated management interface)
- Change LDAP Account Unit password and local VPN passwords after any CVE-2024-24919 exposure

# General
- Do not rely on Expert-mode password as a security boundary
- Audit the gap between implied rules and the explicit rulebase
- Treat CRL fetch (18264) and SIC (18210/18211) as control-plane ports, not data-plane
```

## Appendix B — Tools in prose

`nc` for the 264 topology probe, `nmap` for control-plane sweeps, Metasploit's `checkpoint_hostname` gather module, `mgmt_cli`/`web_api` for authenticated enumeration, `curl` or Python SOAP tooling for `/cpmws/` interactions, the public CVE-2026-16232 PoC and CVE-2026-93616 checkers for patch validation, and the vendor's Expert-mode `grep` recipes for compromise detection.

Additional tooling: `clish` and Expert-mode shell for version/configuration assessment, `cpinfo -y all` for installed hotfix enumeration, `cpstat` for operational state, `fw ver`/`fw stat`/`cplic print` for version/status/license checks, and `jq` for parsing `mgmt_cli --format json` output.

## References

- Check Point blog: CVE-2026-93616 and CVE-2026-85102 security advisory — https://blog.checkpoint.com/security/security-advisory-action-req
- NVD, CVE-2024-24919 (gateway information disclosure) — https://nvd.nist.gov/vuln/detail/CVE-2024-24919
- Check Point sk182336 (CVE-2024-24919 remediation) — https://support.checkpoint.com/results/sk/sk182336
- Check Point sk181311 (CVE-2023-28130 response) — https://support.checkpoint.com/results/sk/sk181311
- NVD, CVE-2023-28130 (Gaia Portal command injection) — https://nvd.nist.gov/vuln/detail/CVE-2023-28130
- Rapid7 technical analysis, CVE-2026-16232 (SmartConsole auth bypass) — https://www.rapid7.com/blog/post/ra-check-point-smartconsole-authentication-bypass-technical-analysis-cve-2026-16232
- Rapid7 ETR, CVE-2026-16232 (exploited in the wild) — https://rapid7.com/blog/post/etr-cve-2026-16232-critical-check-point-smartconsole-authentication-bypass-exploited-in-the-wild
- NVD, CVE-2026-16232 — https://nvd.nist.gov/vuln/detail/CVE-2026-16232
- CERT-EU Security Advisory 2026-012 (Check Point gateway + management CVEs) — https://cert.europa.eu/publications/security-advisories/2026-012/
- Singapore CSA Advisory AL-2026-121 (Quantum Security Gateway and Management) — https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-121/
- Check Point sk1000117 (CVE-2026-85102) — https://support.checkpoint.com/results/sk/sk1000117
- Check Point sk1000118 (CVE-2026-85103) — https://support.checkpoint.com/results/sk/sk1000118
- NVD, CVE-2004-0039 (HTTP Security Server format string) — https://nvd.nist.gov/vuln/detail/CVE-2004-0039
- CERT/CC VU#790771 (CVE-2004-0039) — https://kb.cert.org/vuls/id/790771
- CISA alert TA04-036A (HTTP parsing vulnerabilities in Firewall-1) — https://cisa.gov/news-events/alerts/2004/02/05/http-parsing-vulnerabilities-check-point-firewall-1
- Check Point R82.10 Gaia Admin Guide (Expert mode) — https://sc1.checkpoint.com/documents/R82.10/WebAdminGuides/EN/CP_R82.10_Gaia_AdminGuide/Content/Topics-GAG/Gaia-Clish-Expert-Mode.htm
- Check Point R82.10 Security Management Admin Guide (mgmt_cli) — https://sc1.checkpoint.com/documents/R82.10/WebAdminGuides/EN/CP_R82.10_SecurityManagement_AdminGuide/Content/Topics-SECMG/CLI/mgmt_cli.htm
- CheckMates community port matrix (R8x control-plane ports) — https://community.checkpoint.com/t5/Security-Gateways/R8x-Ports-Used-for-Communication-by-Various-Check-Point-Modules/td-p/38153
- Check Point Bug Bounty Program Policy — https://www.checkpoint.com/check-point-bug-bounty-program-policy/
- Check Point Vulnerability Disclosure Policy — https://checkpoint.com/vulnerability-disclosure-policy
- SonicWall analysis, CVE-2024-24919 — https://blog.sonicwall.com/en-us/2024/06/critical-path-traversal-vulnerability-in-check-point-security-gateways-cve-2024-24919-2
