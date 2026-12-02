---
technology: "SIP (Session Initiation Protocol)"
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
source: "evidence-grounded THIN (2 files, fingerprint-tier only; see internal coverage ledger) + upstream-verified: RFC 3261, EnableSecurity SIPVicious OSS README + SVCrack wiki page, nmap NSE sip-methods/sip-enum-users docs, hashcat mode 11400 (SIP digest MD5), Asterisk res_pjsip / chan_sip configuration docs (alwaysauthreject, allow_guest), 2026-11-12; enrichment 2026-12-02 added current-year advisories (Asterisk PJSIP CVE-2026-57185/57187, Kamailio CVE-2026-39863/39864/52022, OpenSIPS CVE-2026-46334, FreePBX CVE-2025-57819 CISA-KEV) and the SIP identity-confusion spoofing technique (NDSS 2026 SIPConfusion, IETF sipcore identity-confusion BCP draft). Every attack step below is upstream-derived; no evidence-base exemplar exists yet"
provenance: "corpus-grounded: 3 contributing writeups (internal coverage ledger, gate documented in header); upstream CVEs verified against primary sources during enrichment; basis of this page summarized from the unit ledger. Enrichment 2026-12-02 (Claude Opus 4.8 + web research): expanded to the FastAPI-tier standard — triage table, VULNERABLE/SECURE config pairs, current-year CVE table, noise/scope discipline, coverage closeout, References. Sources consulted: RFC 3261 §22 (digest), nmap sip-enum-users NSE, hashcat forum (mode 11400 $sip$ format), Asterisk community + res_pjsip docs (alwaysauthreject default-yes since 1.8, PJSIP always-reject, allow_guest), NDSS 2026 SIPConfusion paper, IETF draft-sip-identity-confusion-bcp, RFC 3325/4474, vendor advisories (Asterisk/Kamailio/OpenSIPS GHSA + NVD), Beazley/CISA-KEV FreePBX CVE-2025-57819, Shadowserver SIP amplification report, Elastic SIP-enumeration detection rule."
last-refresh: 2026-12-02
---

Companion page: [[sip|SIP overview]] — what the technology is and where you will meet it. Tool reference notes live in the separate tools vault; Appendix A names the relevant tools in prose.

# SIP Bug Bounty Methodology

**Scope:** SIP over UDP/TCP 5060 (TLS 5061) against PBX registrars/proxies (Asterisk-family and proprietary). **Out of scope:** RTP media interception (different tooling), the PBX's web/AMI/SSH management planes (treat as separate Linux/web surfaces once reached), WebRTC.

**Authorization:** presumes written permission, and VoIP needs it spelled out: a successful registration can place billable calls. **DESTRUCTIVE** flags anything that can place calls, leave registrations, or lock accounts. Toll fraud liability is real — many programs exclude it; check before Phase 4.

**Honest-evidence note:** the evidence base carries fingerprint-tier SIP evidence only. The chain below is the upstream-standard VoIP audit (SIPVicious toolset, RFC 3261 semantics); treat expected outputs as documented behavior, not observed behavior.

## Where the money is (triage priority)

VoIP programs pay for a narrow set of outcomes. The surface is small — a registrar, a digit string, a digest challenge — so prioritize ruthlessly. The single most productive sentence here: **a registered extension is a telephone the attacker owns, and the PBX will bill its calls to the victim.** Everything below is a path to, or an amplifier of, that fact.

| Priority | Class | Typical SIP shape | Typical severity |
|---|---|---|---|
| 1 | Weak/default digest credential | Extension password = extension number, 4-digit PIN, or appliance default; registrable line | High–Critical (toll fraud) |
| 2 | Unauthenticated call routing (open relay) | `allowguest=yes` / `allow_guest=yes`, or an INVITE accepted without a 401 challenge, reaching an outbound dialplan context | Critical |
| 3 | Extension enumeration oracle | 401-vs-404 (or timing) divergence on REGISTER/INVITE/OPTIONS → the user directory | Medium (amplifier for #1) |
| 4 | Caller-ID / identity spoofing | `From` / `P-Asserted-Identity` / `Remote-Party-ID` trusted without verification; header-parsing confusion | Medium–High |
| 5 | Pre-auth crash / DoS in the SIP stack | Malformed SDP/NOTIFY/Range/registration crashes Asterisk/Kamailio/OpenSIPS worker | Medium–High (scope-gated) |
| 6 | Management-plane takeover on the appliance | FreePBX endpoint SQLi→RCE, AMI/ARI default creds, exposed admin UI | Critical (but a web/Linux surface) |
| 7 | Transport exposure | SIP + RTP in plaintext on a segment you can observe; TLS only on paper | Low–Medium (hardening) |

Phase 1 builds the map; Phases 2–3 are where most payouts originate; Phase 4 is the STOP line; Phase 5 is adjacent surface. Work them in order on a fresh target.

## Decision tree (one screen)

1. UDP/TCP 5060 answers a probe → Phase 1 (discover + method surface).
2. Registrar answers REGISTER with 401 → Phase 2 (extension enumeration).
3. Extensions known → Phase 3 (digest cracking: dictionary / numeric range / defaults).
4. Valid extension + password → STOP unless calls are explicitly in scope (Phase 4 note).
5. TLS-only on 5061 → same chain, transport-wrapped; point the tools with the TLS flag.
6. INVITE accepted **without** a 401 challenge → open-relay / guest-calling path (Phase 4 config pair) — note the misconfiguration; do not place the call.
7. A single crafted message crashes the service, or a `Server:`/`User-Agent:` banner matches a vulnerable build → Phase 5 CVE table; one request, authorized DoS only.

Each branch below states its **precondition** (what must already be true), the **command**, the **expected output shape**, the **decision** it drives, and the **evidence** to capture.

## Phase 1 — Discovery and method surface

**Precondition:** a host or range in scope with UDP/TCP 5060 (or 5061) potentially open. SIP over UDP is connectionless — absence of a reply is not proof of absence; retry TCP and 5061 before concluding the port is closed.

```bash
nmap -sU -sV -p5060 198.51.100.10          # observed: 'Asterisk PBX' flagged on default port
nmap -sU --script sip-methods -p5060 198.51.100.10
# output shape (upstream doc):
#   5060/udp open  sip
#   | sip-methods: INVITE, ACK, CANCEL, OPTIONS, BYE, REFER, SUBSCRIBE, NOTIFY, INFO
sipvicious_svmap 198.51.100.0/24           # ranged SIP server discovery (console-script name; legacy: svmap)
sipvicious_svmap -p 5060,5061,8080-8100 198.51.100.10   # port ranges per README
```

**How the method probe works (upstream):** nmap `sip-methods` sends a single `OPTIONS` and reads the `Allow:` header from the response — that header *is* the method map. A single OPTIONS also returns a `Server:` or `User-Agent:` banner (`Asterisk PBX 20.x`, `kamailio`, `FPBX`, a FRITZ!Box string), which drives the Phase 5 CVE match. Capture the full response, not just the status line.

**Read the response:**
- `REGISTER` present in `Allow:` = registrar → Phase 2 applies.
- `INVITE` accepted without an auth challenge = open-relay hint (fraud surface — **note, don't exercise**; confirmation belongs to Phase 4).
- A realm string in any 401 (`Digest realm="asterisk"`) fingerprints the PBX family for free.
- Banner → build version → Phase 5 table. A missing banner does not mean hardened; many stacks suppress it by default.

**Decision:** registrar → Phase 2. Proxy-only (no REGISTER) → still test INVITE routing (Phase 4 open-relay) and the Phase 5 proxy CVEs (Kamailio/OpenSIPS). TLS-only on 5061 → re-run every tool with its TLS transport flag; the chain is identical, transport-wrapped.

**Evidence to capture:** the raw OPTIONS response (method list + banner + realm), the port/transport that answered, and the discovery range used. One probe per host — `svmap` across a CIDR is noisy (Phase "Noise and scope discipline"); rate-limit when stealth matters.

## Phase 2 — Extension enumeration (svwar)

**Precondition:** a confirmed registrar (Phase 1). You are mapping the user directory *without* touching any password.

```bash
sipvicious_svwar -e100-999 198.51.100.10          # numeric extension range
sipvicious_svwar -e100-999 198.51.100.10 -s extenum   # save session (resumable)
nmap -sU --script sip-enum-users --script-args 'sip-enum-users.minext=100,sip-enum-users.maxext=999' -p5060 198.51.100.10
```

**Mechanism (upstream README + nmap NSE):** svwar "identifies working extension lines on a PBX — a working extension is one that can be registered" and reports whether each requires authentication. The oracle is **response-code divergence**: exists-but-needs-auth (`401`/`407` + challenge) versus not-present (`404`). The nmap `sip-enum-users` script first sends a REGISTER for a *random* extension to establish the "not-present" baseline, then diffs every candidate against it — mirror that discipline manually so a catch-all route does not produce a false all-valid result. No password attempts are made, so this phase is low-risk.

**Decision point — is the oracle even open?** The 401-vs-404 divergence is an *implementation property*, not a law of SIP, and current stacks close it:

```ini
; VULNERABLE (chan_sip) — leaks which extensions exist
[general]
alwaysauthreject=no        ; 404 for unknown user, 401 for known → enumeration oracle

; SECURE (chan_sip) — identical rejection for known and unknown
[general]
alwaysauthreject=yes       ; DEFAULT since Asterisk 1.8; unknown and bad-password look the same
```

On PJSIP (`res_pjsip`) there is **no `alwaysauthreject` option — the always-reject behavior is permanent**, so a modern Asterisk gives uniform 401s and defeats the code-divergence oracle outright. When codes do not divide, fall back to **timing** (a known user's challenge computation vs. an instant reject) and **behavioral** channels (does OPTIONS to the extension differ, does a provisioning path leak the directory), and record that the status-code oracle was closed rather than forcing it. Elastic and similar detections flag exactly the svwar pattern — one source, many extensions, short window — so a closed oracle plus a noisy scan is the worst of both.

**Expected result:** an extension list with auth-required flags. Unauthenticated-registerable extensions (`200 OK` to a bare REGISTER) are immediate findings — someone left a line open.

**Session hygiene:** `-s name` saves the session (README), letting you resume (`--resume`) — keep scans resumable so the engagement can pause.

**Evidence to capture:** the svwar list (extension → auth-required), the random-baseline response proving the oracle is real for this target, and the exact range swept. Redact nothing here — extension numbers are directory structure, not secrets; the credential is what you guard later.

## Phase 3 — Digest authentication cracking (svcrack)

**Precondition:** at least one confirmed extension (Phase 2) and explicit authorization to attempt authentication. Guessing is volume by nature — confirm the program permits online guessing, or go offline (below).

```bash
sipvicious_svcrack -u100 -d dictionary.txt udp://198.51.100.10:5060   # dictionary against extension 100
sipvicious_svcrack -u100 -r1-9999 -z4 198.51.100.10                  # numeric range, 4-digit zero-padded
sipvicious_svcrack -u100 -D 198.51.100.10                            # default/weak password scan (--enabledefaults)
sipvicious_svcrack -u 100 -n 198.51.100.10                           # nonce-reuse speedup (wiki)
```

**Upstream-verified modes (SVCrack wiki):** `-u` target username/extension; `-d` dictionary (or `-` stdin); `-r` numeric ranges (`100-200,300-310,400`) with `-z` zero-padding; `-D` enable-defaults; `-n` nonce reuse (replay-based speedup — valid only where the device accepts a reused nonce, which the man page notes "speeds up the cracking"); `-p` destination port/ranges; `-t` throttle. svcrack works against registrar and proxy servers per the README.

**Order of attempts (fewest requests first):** defaults (`-D`) → the extension's own number and short zero-padded PINs matching the extension plan (`-z4`/`-z6`) → curated dictionary. Appliances ship documented defaults and installers reuse the extension as the password constantly; both land in a handful of requests, well under any brute-force threshold.

**Decision point — online vs offline.** The response oracle is clean: `200 OK` = correct, `401`/`403` = wrong. But online guessing trips fail2ban-style lockouts and shows up as repeated 401s to one extension. Where the program prohibits online guessing, or after one or two careful attempts, go offline.

**Offline path (one capture, zero further server load):** make a single REGISTER attempt against a known extension, capture the `WWW-Authenticate` challenge and your `Authorization` response (Wireshark SIP dissector, or svcrack's own exchange), and reassemble the fields into hashcat's `$sip$` format for **mode 11400 (SIP digest, MD5)**:

```bash
# $sip$*<server>*<client>*<user>*<realm>*<method>*<uri-proto>*<uri-host>*<uri-port>*<nonce>*<cnonce>*<nc>*<qop>*MD5*<response>
# empty fields are left as consecutive asterisks; the URI must match the capture byte-for-byte
hashcat -m 11400 -a 0 sip.hash dictionary.txt
```

Field order and which fields the server actually folds into the digest depend on the implementation (Asterisk vs. a web-auth gateway differ on `qop`/`cnonce`), so build the hash from *your own captured exchange*, not a template — a wrong URI (`;transport=UDP` included or not) is the usual reason a correct password will not crack. `sipcrack` is the classic alternative (Appendix A) and consumes the same captured material.

**Evidence to capture:** for an online hit, the `200 OK` registration response for the extension (password redacted in the report body). For the offline path, the single captured challenge/response pair and the fact that it was *your own* attempt — never a sniffed third-party credential. Report the credential's existence and weakness; do not proceed to place calls here.

## Phase 4 — Post-credential boundaries (STOP-and-check)

**Precondition:** a valid extension/password, or a registrar that routed an INVITE without authenticating you.

With a valid extension/password you can REGISTER and place calls. **DESTRUCTIVE and usually out of scope**: billing starts at the first INVITE out. The reportable finding is the credential itself plus (if permitted) a single controlled voicemail access or internal extension-to-extension call. Do not dial out, do not leave registrations active, do not touch auto-attendants. Toll-fraud validation belongs to the client's fraud team, not the tester.

**The open-relay / guest-calling finding is a config bug, demonstrable without a call.** The highest-value VoIP finding is often not a cracked password at all but a PBX that routes unauthenticated INVITEs straight into an outbound dialplan context:

```ini
; VULNERABLE (chan_sip) — unauthenticated INVITE reaches a dialable context
[general]
allowguest=yes                 ; guest calls accepted with no 401 challenge
[default]
context=outbound-intl          ; and the guest context can reach the PSTN → toll fraud

; SECURE (chan_sip)
[general]
allowguest=no                  ; every INVITE must authenticate

; SECURE (PJSIP, pjsip.conf [global])
[global]
allow_guest=no                 ; the PJSIP equivalent; guest calls disabled
```

Guest calling is "the single biggest security hole in most Asterisk installations" (community hardening guidance): `allowguest=yes` lets an unauthenticated SIP request hit the dialplan, and if any reachable context contains outbound/international patterns, the trunk is open. **Confirm it without completing a call:** send an INVITE to an obviously internal or non-routable test target and read the response — a `100 Trying`/`401`-free progression toward call setup proves the guest path exists. A `407`/`401` challenge means guest calling is off. Do **not** dial a premium or international number to "prove" fraud — the misconfiguration (challenge-free acceptance) is the evidence; the toll is the client's to measure.

**Evidence to capture:** the challenge-free INVITE response sequence (proving no authentication was required), the config class it implies, and an explicit statement that no billable call was completed. Severity framing: "an unauthenticated attacker can place calls charged to the victim," not "I made a call."

## Phase 5 — Adjacent surfaces and the implementation attack surface

Once the PBX host is interesting, two distinct surfaces open: the **SIP stack itself** (crashable by crafted messages) and the **management plane** (a web/Linux target).

- **The SIP stack — pre/post-auth crashes.** Current-year advisories (see the CVE table) turn a single crafted message into a worker crash or use-after-free. These are DoS by nature: gate them behind explicit DoS authorization, send **one** crafted message, and watch for a dropped registration/503 rather than flooding. Asterisk PJSIP's 2026 crashes (`CVE-2026-57185` NOTIFY/MWI over-read, `CVE-2026-57187` TCP/SDP use-after-free) require an **authenticated** session — reachable only after Phase 3, which bounds their impact; Kamailio's `CVE-2026-39863` (crafted TCP packet) and the IMS P-CSCF `CVE-2026-52022` are **unauthenticated**, so they apply the moment a vulnerable proxy answers.
- **Asterisk manager interface (AMI) / ARI** on the appliance — a separate authenticated TCP service (config files: `manager.conf`, `sip.conf`/`pjsip.conf`, `extensions.conf` on the host). Default/weak AMI credentials are a direct path to call control and config read; treat as post-shell target material and as its own credential check.
- **Web admin panels (FreePBX-style)** — standard web methodology, but weight it: `CVE-2025-57819` (unauthenticated SQLi→RCE in the Endpoint Manager `brand` parameter of `/admin/ajax.php`) is **on CISA KEV / actively exploited**, so an exposed FreePBX admin below the patched builds is a pre-auth appliance takeover, not a theoretical web bug. Confirm the version, then follow the program's web rules.
- **Desk phones** — individual handsets run SIP stacks and web configs with their own defaults; the same digest logic applies per-line, and the handset's web UI is often the weakest link.
- **No forced cross-links:** SIP digest cracking is self-contained. There is no relay-to-Kerberos analogy worth claiming — NTLM relay belongs to [[ntlm]] and ticket attacks to [[kerberos]]; SIP authenticates with digest challenges, not NTLM/Kerberos tickets, so those chains do not transfer.

### Caller-ID and identity spoofing (a live technique, not CVE archaeology)

SIP identity headers are self-asserted. RFC 4474 states the recipient "has no way to verify that the `From` header was legitimately populated," and RFC 3325's `P-Asserted-Identity` is explicitly "not cryptographically certified" — it is trusted only because a trusted proxy is *supposed* to insert it after authenticating the user. Where a program's trust boundary lets you reach the registrar/proxy with your own headers, test identity forgery:

- Set `From:` and display name to an arbitrary internal extension or external number and see whether the callee's device or the CDR shows the spoofed identity.
- Inject `P-Asserted-Identity` / `P-Preferred-Identity` / `Remote-Party-ID` and check whether a downstream element trusts them without having inserted them itself — a boundary-element that forwards a caller-supplied PAI is the classic failure.
- **Header-parsing confusion (current research).** The NDSS 2026 "SIPConfusion" work shows that merely changing the caller-ID number no longer works against hardened deployments, but *ambiguity* in how different elements parse the identity headers still yields spoofing (and spoofed RCS SMS) even with TLS and authentication correctly deployed; the IETF `sipcore` identity-confusion BCP draft (2026) is the mitigation side. Where it is in scope, craft structurally-ambiguous identity headers and compare what each hop in the path believes the caller to be.

**Evidence to capture:** the sent request (headers verbatim), and the callee/CDR/billing view showing the identity the system attributed to the call. Impact framing: fraud enablement (vishing from the company's own number), not a cosmetic display bug.

## Phase 6 — Defense and validation notes

- **Extension-enum finding:** the svwar list + response-code divergence shown for a few lines, plus the random-baseline proof the oracle is real.
- **Cracked credential finding:** extension + evidence of the 200 OK registration, with the password redacted in the report body.
- **Open-relay finding:** the challenge-free INVITE response sequence; no completed call.
- **Detection telemetry defenders should have (note and avoid):** OPTIONS/REGISTER bursts from single sources, 404 storms (enumeration signature), repeated 401s to one extension, registrations from unknown IPs/ASNs, and INVITEs toward high-cost destinations.
- **Hardening for the report:** strong per-extension secrets (long random, not extension-derived), `alwaysauthreject=yes` / PJSIP (always on), `allowguest=no` / `allow_guest=no`, fail2ban-style lockouts on 401 thresholds, restrict 5060 to the voice VLAN/trunks, disable unauthenticated registrations, TLS (5061) with digest over it, separate inbound/outbound auth, international-call caps and destination allowlists for fraud containment, and patched SIP stacks (Phase 5 table).

## Noise and scope discipline (what NOT to do at volume)

SIP's statelessness makes abuse cheap and conspicuous — the discipline is the methodology.

- **Do not place outbound calls to prove toll fraud.** The config/auth bypass is the evidence; a real dialed number is a billable, possibly criminal act. Gate every call-placing action on explicit written scope.
- **Do not flood.** One OPTIONS per host for discovery; one REGISTER per baseline; a handful of credential attempts, not a brute-force run, unless online guessing is explicitly permitted and monitored. svmap across a CIDR and svwar across a wide extension range are *loud* — they light up every SIP IDS/SBC rule (Shadowserver, Elastic, SBC vendors all ship exactly these signatures).
- **Never use SIP as a reflector.** SIP is a known UDP amplifier abused for reflected DDoS (Shadowserver's scan found a ~28× average amplification factor). Never spoof a source IP or point responses at a third party — that is an attack on an uninvolved victim, out of scope on every program.
- **DoS/crash CVEs are opt-in only.** Send one crafted message to demonstrate the crash condition, capture the single-request effect, and stop; do not loop a crash to keep the service down.
- **Credentials and call content are sensitive.** Never crack or report a third party's sniffed credential; use only your own authorized exchange. Redact passwords and PINs in reports; clean up any test registration you leave.

## Verified CVE quick table

Current-year advisories that define a live technique or a direct check. Confirm the deployed build (Phase 1 banner, or a scoped repo/package pin) before asserting any row — banners can be suppressed or spoofed, and appliance images pin stale builds long after a changelog looks clean.

| Component | CVE | Auth | Problem | Fixed |
|---|---|---|---|---|
| FreePBX (Endpoint Manager) 15/16/17 | **CVE-2025-57819** | **none** | Unauth SQLi via the `brand` parameter in `/admin/ajax.php` → admin access → RCE; **CISA KEV, actively exploited** | 15.0.66 / 16.0.89 / 17.0.3 |
| Asterisk PJSIP (`res_pjsip`) | **CVE-2026-57187** | auth | Heap use-after-free in TCP/SDP handling when the TCP connection closes during SDP processing → crash | 20.20.1 / 21.12.3 / 22.10.1 / 23.4.1 (+ cert builds) |
| Asterisk PJSIP (`res_pjsip`) | **CVE-2026-57185** | auth | Buffer over-read in the MWI/NOTIFY body parser → crash (DoS) | same release set as above |
| Kamailio core (TCP/TLS) | **CVE-2026-39863** | none | Out-of-bounds access on a crafted TCP packet → process crash; affects TCP/TLS listeners | 5.8.8 / 6.0.6 (+ 5.1.1 line) |
| Kamailio `auth` module | **CVE-2026-39864** | — | Out-of-bounds read in the auth module | 5.8.7 / 6.0.5 |
| Kamailio (IMS P-CSCF) | **CVE-2026-52022** | none | Crash via registration handling; ≤ 6.1.1 | see vendor advisory |
| OpenSIPS | **CVE-2026-46334** | — | Corrupted SDP state crashes the worker when dialog/QoS processing clones it | see vendor advisory |

Context (≤ one line each, older): `CVE-2011-2666` was the original Asterisk extension-enumeration disclosure that made `alwaysauthreject=yes` the default in 1.8 — the root of the Phase 2 oracle discussion.

## Coverage closeout — falsifiable claims

Frame coverage as claims you actively tried to *disprove*. A claim you attacked and could not break is evidence; a ticked checklist is not. Record the method, the payloads, the result, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The registrar leaks which extensions exist | known and unknown extensions return identical rejections (Phase 2: `alwaysauthreject=yes` / PJSIP), and timing does not divide them |
| An extension carries a weak or default secret | defaults, extension-as-password, and short PINs all fail to register; a curated dictionary (within scope) does not land (Phase 3) |
| The PBX routes calls without authentication | every INVITE is challenged (`401`/`407`); `allowguest`/`allow_guest` is off (Phase 4) |
| A caller can forge their identity to the callee/CDR | `From`/PAI/Remote-Party-ID are verified or stripped at the trust boundary; no header-confusion variant changes the attributed identity (Phase 5) |
| A single crafted message degrades the service | the stack is patched past the Phase 5 CVEs for its build, and one crafted NOTIFY/SDP/TCP packet does not crash or stall it |
| Signaling or media crosses a readable segment in the clear | 5060/5061 and RTP are TLS/SRTP on every segment you are authorized to observe (the one claim rarely closable from outside — name it as a deployment requirement on the customer) |
| The management plane is reachable and unpatched | FreePBX/AMI/ARI are not exposed, are above the patched builds, and carry no default credentials (Phase 5) |

## Appendix A — Tooling (named in prose)

- **SIPVicious OSS (EnableSecurity)** — svmap (server discovery over ranges/ports), svwar (extension enumeration), svcrack (digest cracking: dictionary/numeric/defaults, nonce reuse), svreport (session export), svcrash; Python 3, installs `sipvicious_*` console scripts (upstream README).
- **nmap** — `-sU` UDP service detection plus the `sip-methods` NSE (Allow-header enumeration, default/safe category) and `sip-enum-users` (REGISTER-based extension enumeration with a random-baseline false-positive screen); sip-brute and related NSEs exist for credential work at volume.
- **hashcat** — mode **11400** (SIP digest authentication, MD5) consumes the `$sip$`-formatted challenge/response reassembled from a captured exchange; the offline path of Phase 3.
- **sipcrack** — classic offline digest-auth cracker for captured SIP challenge/response exchanges (wordlist-driven); pair with a capture of your own REGISTER attempt.
- **Wireshark / tshark** — SIP dissector for reading the 401 challenge fields (realm/nonce/algorithm/qop), building the `$sip$` hash, and verifying your probes on-path; also the passive-observation tool for the transport-exposure claim.
- **Asterisk CLI** — on-box `asterisk -rx "sip show peers"` / `pjsip show endpoints` verification when host access is in scope.
- References: RFC 3261; SIPVicious README and SVCrack usage wiki; nmap NSE sip-methods / sip-enum-users docs; hashcat mode 11400 (all upstream-verified for this page).

## Appendix B — Quick reference

```bash
# discover + methods + banner
nmap -sU -sV -p5060 198.51.100.10 ; nmap -sU --script sip-methods -p5060 198.51.100.10
sipvicious_svmap 198.51.100.0/24
# extensions (save a resumable session; mirror the random-baseline screen)
sipvicious_svwar -e100-999 198.51.100.10 -s extenum
# digest crack: defaults -> range -> dictionary
sipvicious_svcrack -u100 -D 198.51.100.10
sipvicious_svcrack -u100 -r1-9999 -z4 198.51.100.10
sipvicious_svcrack -u100 -d dictionary.txt udp://198.51.100.10:5060
# offline: build $sip$ from a captured exchange, crack with mode 11400
hashcat -m 11400 -a 0 sip.hash dictionary.txt
```

## References

- RFC 3261 — SIP (methods, registration, §22 digest authentication) — https://datatracker.ietf.org/doc/html/rfc3261
- RFC 3325 — P-Asserted-Identity (not cryptographically certified) — https://www.rfc-editor.org/rfc/rfc3325
- RFC 4474 — SIP Identity (From is unverifiable without a signature) — https://www.rfc-editor.org/rfc/inline-errata/rfc4474.html
- nmap `sip-enum-users` NSE (REGISTER 401/407 vs 404 oracle, random-baseline screen) — https://nmap.org/nsedoc/scripts/sip-enum-users.html
- SIPVicious OSS (EnableSecurity) — https://github.com/EnableSecurity/sipvicious
- svcrack(1) man page (nonce-reuse / `-n`) — https://dyn.manpages.debian.org/testing/sipvicious/svcrack.1.en.html
- hashcat mode 11400 ($sip$ SIP digest MD5) — hashcat example-hashes / forum thread 6571 — https://hashcat.net/forum/thread-6571.html
- Asterisk `alwaysauthreject` (default yes since 1.8; PJSIP always-reject) — https://community.asterisk.org/t/alwaysauthreject/67458
- Asterisk `res_pjsip` configuration reference (`allow_guest`) — https://docs.asterisk.org/Latest_API/API_Documentation/Module_Configuration/res_pjsip/
- Asterisk PJSIP MWI/NOTIFY over-read (CVE-2026-57185) — https://github.com/asterisk/asterisk/security/advisories/GHSA-8jw3-ccr9-xrmf
- Asterisk PJSIP TCP/SDP use-after-free (CVE-2026-57187) — https://osv.dev/vulnerability/CVE-2026-57187
- Kamailio core TCP/TLS OOB (CVE-2026-39863) — https://nvd.nist.gov/vuln/detail/CVE-2026-39863
- Kamailio auth-module OOB read (CVE-2026-39864) — https://nvd.nist.gov/vuln/detail/CVE-2026-39864
- Kamailio IMS P-CSCF registration crash (CVE-2026-52022) — https://app.opencve.io/cve/CVE-2026-52022
- OpenSIPS SDP-state worker crash (CVE-2026-46334) — https://www.incibe.es/en/incibe-cert/early-warning/vulnerabilities/cve-2026-46334
- FreePBX Endpoint Manager unauth SQLi→RCE (CVE-2025-57819, CISA KEV) — https://labs.beazley.security/advisories/BSL-A1129
- FreePBX CVE-2025-57819 (OSV) — https://osv.dev/vulnerability/CVE-2025-57819
- NDSS 2026 "SIPConfusion" (identity-header spoofing under TLS+auth) — https://www.ndss-symposium.org/wp-content/uploads/2026-s116-paper.pdf
- IETF draft — SIP identity-confusion BCP (mitigation) — https://ftp.kaist.ac.kr/ietf/draft-sip-identity-confusion-bcp-00.xml
- Shadowserver — SIP as a UDP amplifier (reflected DDoS, ~28× factor; Accessible SIP report) — https://www.shadowserver.org/
- Elastic — potential SIP extension-enumeration detection rule — https://www.elastic.co/docs/reference/security/prebuilt-rules/rules/network/discovery_potential_sip_extension_enumeration
