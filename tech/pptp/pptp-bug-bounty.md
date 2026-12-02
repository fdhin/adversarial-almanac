---
technology: "PPTP"
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
source: "corpus-grounded THIN (2 writeup files; see internal coverage ledger) + upstream-verified: crack.sh/pptp (chapcrack workflow, DES job types), moxie0/chapcrack, Microsoft Advisory 2743314 (2012), willhackforsushi asleap, nmap pptp-version NSE, RFC 2637, RFC 3079 (MPPE key derivation), Schneier/Mudge/Wagner MS-CHAPv2 cryptanalysis, hashcat modes 5500/14000/27000 + evilmog/ntlmv1-multi + yanncam/ShuckNT, accel-ppp CVE-2026-123205, ppp CVE-2024-58250, 2026-12-02"
provenance: "corpus-grounded: 3 contributing writeups (internal coverage ledger, gate documented in header); upstream CVEs verified against primary sources during enrichment; basis of this page summarized from the unit ledger. Enrichment 2026-12-02 (web-verified against nmap NSE source, RFC 2637/3079, Microsoft Advisory 2743314 + KB 2744850, hashcat forum + evilmog/ntlmv1-multi + ShuckNT, Red Hat/OpenCVE CVE-2026-123205, NVD CVE-2024-58250, and secondary reporting on crack.sh availability): added 'where the money is' triage, deepened every phase with expected-output and evidence, added config VULNERABLE/SECURE pairs, noise/scope discipline, a verified CVE quick table, a falsifiable-claims closeout, and a References trail. CORRECTION recorded: the prior text treated crack.sh as the live DES-solve path; as of late 2025 crack.sh has been offline ('maintenance') for ~2 years per practitioner reporting and a Nov-2025 Mandiant talk — the live DES path is now self-hosted GPU cracking (hashcat -m 14000), so Phase 5 is re-ordered accordingly."
last-refresh: 2026-12-02
---

Companion page: [[pptp|PPTP overview]] — what the protocol is and where you will meet it. Tool reference notes live in the separate tools vault; Appendix A names the relevant tools in prose.

# PPTP Bug Bounty Methodology

**Scope:** PPTP services (1723/tcp control channel + GRE proto-47 data channel) and the MS-CHAPv2 credential-attack family it shares with WPA2-Enterprise and NTLMv1 (crack/credential-reuse side). **Out of scope:** L2TP/IPsec (different protocol), SSTP (TLS-wrapped PPP), plain WPA-PSK cracking (see the wireless toolbox).

**Authorization:** presume written permission. On-path capture and active credential cracking against real users is user-impacting — prefer captured-pcap analysis over live MITM where the objective allows. DESTRUCTIVE flags mark tunnel/auth-mutating steps.

**Reality note:** no observed engagement attacks 1723/GRE directly. The observed evidence is the shared CHAP family (one: MSCHAPv2 capture → hashcat -m 5500; the other: crack.sh NETNTLM → chapcrack). Phases 1-3 below are upstream-carried; Phases 4-6 are engagement-grounded.

**Correction carried from the 2026-12-02 refresh:** the DES-solve step below was written when **crack.sh** was the one-click path. As of late 2025 crack.sh has been offline ("maintenance") for roughly two years (practitioner reporting; a Nov-2025 conference talk cites its absence as the reason to build replacements). Treat crack.sh as *possibly unavailable* and keep a self-hosted GPU DES path (hashcat `-m 14000`) as the primary — see Phase 5. The technique is unchanged; only the service that runs the DES exhaustion moved.

## Where the money is (triage priority)

The surface is small and the single highest-value outcome is always the same — turn one captured MS-CHAPv2 handshake into a reusable password. Work top-down on a fresh target.

| Priority | Class | Typical PPTP shape | Typical severity |
|---|---|---|---|
| 1 | MS-CHAPv2 handshake → password (the single-DES collapse) | Any captured challenge/response (on-path, pcap trove, rogue-AP family transfer) → DES solve → NT hash/password | High–Critical |
| 2 | Credential reuse off the cracked password | VPN password sprayed against SSH/SMB/mail/RRAS/AD — human-chosen, wordlist-adjacent | Critical (domain foothold) |
| 3 | PAP negotiated | Cleartext password on the wire — capture *is* the attack, no crack needed | High |
| 4 | MPPE session decryption | Cracked handshake derives the RC4 keys → recorded GRE data decrypts | High |
| 5 | Pre-auth control-channel info leak | 1723 answers Start-Control-Connection with vendor/firmware before any login — fingerprint + era-dating | Low–Info (chains to CVE match) |
| 6 | Server/stack CVE on the access daemon | accel-ppp / pppd / embedded PPTP servers: DoS and priv-esc (see CVE table) | Medium–High |
| 7 | Config fallback (refuse-pap/chap absent, 40-bit MPPE, MS-CHAPv1) | Negotiation accepts a weaker method than intended | Medium |

Priorities 1–2 are where every payout lives; 3–4 are the same crack from different starting points; 5–7 round out coverage and feed the report's hardening section.

## Decision tree (one screen)

1. `1723/tcp open pptp` → Phase 1 fingerprint (vendor/firmware = era).
2. Auth negotiation observed → PAP (capture, done) vs CHAP/MS-CHAPv1 (legacy weak) vs MS-CHAPv2 (Phase 4 crack path).
3. Handshake already in a pcap (any source) → Phase 5 direct.
4. Same MS-CHAPv2 material seen in Wi-Fi PEAP inner auth or NETNTLM context → Phase 5 applies unchanged (family transfer).

## Phase 1 — Fingerprinting the control channel

**Precondition:** 1723/tcp reachable. GRE (proto 47) is a separate reachability question handled in Phase 6; a TCP-only scan says nothing about it.

```bash
nmap -p1723 -sV 198.51.100.10
nmap -p1723 --script pptp-version 198.51.100.10   # Vendor/Firmware from the control channel
```

How it works: `pptp-version` is a `version`-category NSE script, so `-sV` triggers it on 1723. It sends a single Start-Control-Connection-Request modeled on a captured PPTP exchange and parses the reply per RFC 2637 — a 16-bit **firmware number**, a **hostname**, and a **vendor string**. The script has no heuristics: every field is whatever the device self-reports, so treat it as a lead, not proof.

Expected output shape:

```
PORT     STATE SERVICE VERSION
1723/tcp open  pptp    YAMAHA (Firmware: 32838)
Service Info: Host: RT57i
```

(DrayTek, Cisco, and generic Linux `pptpd` strings are the other common tells.) Read: a dated vendor string (old appliance firmware, old `pptpd` build) frames the era of the auth stack and is your first input to the CVE table below. The control channel carries **no authentication** — this banner is returned before any login, so collecting it is single-request and non-intrusive.

**Evidence to capture:** the raw `nmap -sV` line and the `pptp-version` fields verbatim (firmware integer, hostname, vendor). That triplet is the fingerprint you cite in the report and the key you match against the CVE table.

## Phase 2 — Auth-method fork

**Precondition:** you can observe the PPP LCP/auth negotiation — either on-path, from a client you control connecting to the target, or from a pcap. The fork decides whether you ever need to crack anything.

- **PAP negotiated** → passwords cross the wire cleartext; capture is the attack (Phase 4 capture, skip Phase 5). This is Priority 3 — do not reach for a cracker.
- **CHAP (MD5) / MS-CHAPv1** → legacy; dictionary attacks against the response are cheap (asleap context). MS-CHAPv1 is strictly weaker than v2 and worth flagging on its own.
- **MS-CHAPv2** → the 2012 single-DES collapse applies regardless of password complexity (Phase 5).

Decision point — what the negotiation reveals before a login ever succeeds:

```bash
# watch the LCP Configure-Request/Ack auth-protocol option on a client-initiated connect
tshark -r pptp.pcap -Y 'ppp.lcp' -O ppp     # auth-protocol: 0xc023 PAP / 0xc223 CHAP (algo byte: 0x05 MS-CHAPv1, 0x81 MS-CHAPv2)
```

Expected output: the `Authentication Protocol` LCP option names the method; CHAP's algorithm byte distinguishes MD5 (`0x05`), MS-CHAPv1 (`0x80`), and MS-CHAPv2 (`0x81`). A server that *offers* PAP as a fallback (i.e. does not refuse it) is a finding in its own right — see the config pair below.

**Evidence to capture:** the LCP auth-protocol option bytes and which method the server finally accepted. If the server accepts PAP, capture one cleartext credential frame (minimum needed for proof) and stop.

## Phase 3 — Posture and negotiation quirks

- PPTP has no auth on the control channel itself: call setup, echo, and error codes leak before authentication (set-link-info frames, vendor echo behavior) — fingerprint material even when a login never succeeds.
- MPPE negotiation (RC4-40/RC4-128/stateless) rides the same setup; encryption strength ≠ auth strength — RC4-128 still falls to a handshake crack.
- **40-bit vs 128-bit is a negotiation, not a guarantee.** MPPE supports both key lengths (RFC 3079); a server that does not *require* 128-bit will accept 40-bit if the peer offers only that. Either way the key derives from the MS-CHAPv2 handshake, so the crack in Phase 5 defeats both — the key length only changes how much a passive observer *without* the handshake would have to brute (and nobody should be relying on that margin).

**Evidence to capture:** the CCP/MPPE Configure-Ack showing the negotiated key length and stateless/stateful mode. Note it; it is a hardening line, not a standalone finding.

## Phase 4 — Handshake capture (on-path or pcap trove)

**Precondition:** a position to observe a *completing* MS-CHAPv2 exchange — the authenticator challenge, the peer response, and ideally the authenticator response. Missing the response halves what chapcrack can use.

```bash
# on-host / on-path capture of the control + data flow (single session, not a sustained tap)
tcpdump -i eth0 -w pptp.pcap 'port 1723 or proto 47'
tshark -r pptp.pcap -Y mschapv2     # MS-CHAPv2 challenge/response frames
```

Expected: `tshark` surfaces the `MS-CHAP-V2 Challenge` and `MS-CHAP-V2 Response` frames with the 16-byte authenticator challenge, the 16-byte peer challenge, and the 24-byte NT-Response. Those three fields are the entire crackable artifact — pull them with `-O ppp` / `-V` and record them.

Observed analogues (family transfer, same handshake format): one chain stands up a rogue AP with hostapd-wpe and harvests the MSCHAPv2 exchange of connecting clients (`mschapv2: Mon Apr 20 ...` log lines, `phase2="auth=MSCHAPV2"` in the client profile); the other feeds an existing NETNTLM handshake to a cracking service. Its exact artifact: `crack.sh has successfully completed its attack against your NETNTLM handshake ... can be plugged back into the 'chapcrack' tool`.

Note on the **static challenge**: rogue-AP and responder tooling often pin the server challenge to `1122334455667788`. That constant is what made NTLMv1 captures free on crack.sh and what some precomputed paths key on; a *real* server challenge (or NTLMv1 ESS/SSP, which mixes in fresh entropy) is not that constant and needs the full DES solve.

**Capture discipline (Priority: avoid user impact):** prefer a pcap the program already has, or a single client you control initiating one connection, over a sustained on-path tap of real users. One completed handshake is the whole artifact — you do not need a stream. DESTRUCTIVE / consent-gated: any active MITM that forces real users onto your responder.

**Evidence to capture:** the pcap (or the extracted challenge/response/NT-Response triplet), the capture method, and a note on provenance (your own client vs. observed third party) — triagers weigh self-captured handshakes very differently from harvested-user ones.

## Phase 5 — Credential attack (the crack fork)

The target is the NT hash behind the MS-CHAPv2 response, which is encoded under three DES keys where the third is derived from known constants — so the exchange carries the strength of *one* DES key against the full password space (Marlinspike & Hulton, Def Con 20, 2012; Schneier/Mudge/Wagner laid the groundwork in 1999). Two routes: **brute the DES keyspace** (guaranteed, time-bound) or **dictionary the password** (fast, only for weak passwords).

1. **chapcrack — parse the handshake into DES jobs (unchanged).** `chapcrack parse` splits the captured response into its DES components and emits the crackable material (and, historically, a crack.sh-ready token). This step still runs; it is the formatting front-end regardless of where the DES work happens.

2. **DES solve — self-hosted GPU is now the primary path.** With crack.sh offline (see the correction at the top), run the DES exhaustion yourself: format the handshake for **hashcat mode 14000** (DES; `evilmog/ntlmv1-multi`, now merged into hashcat-utils, produces the `-m 14000` string and `deskey_to_ntlm` converts the recovered DES keys back to the NT hash). Full single-DES keyspace is tractable on commodity GPUs — practitioners report the entire space in ~24h on ~14x RTX 4090-class cards; fewer cards, proportionally longer. This route has a **100% success guarantee** independent of password strength — it is the one that beats a strong password.

```bash
# format + brute the DES keyspace (guaranteed, time-bound)
# ntlmv1-multi emits the -m 14000 line from challenge/response; mode 14000 brutes DES
hashcat -m 14000 -a 3 ntlmv1.14000 -1 charsets/DES_full.charset '?1?1?1?1?1?1?1?1'
# recovered DES keys -> NT hash
# deskey_to_ntlm <key1> <key2>   -> NT hash, then crack the NT hash or pass it where NTLM is accepted
```

3. **hashcat -m 5500 (NetNTLMv1) — the dictionary first pass.** Mode 5500 is the same DES-based exchange taken straight to plaintext against a wordlist (observed: one engagement writes the NETNTLM hash to a file and runs `-m 5500` against rockyou-class lists). Dictionary-fast for weak passwords; it *fails* on strong ones, where route 2 is the answer. Mode **27000** "shucks" NetNTLMv1 toward the NT hash (wordlist-dependent); **ShuckNT** (`yanncam/ShuckNT`) checks the recovered NT hash against Have-I-Been-Pwned and prepares the hashcat/crack.sh formats in one pass.

```bash
# dictionary pass first — cheap, only wins on weak passwords
hashcat -m 5500 hash /usr/share/wordlists/rockyou.txt
```

4. **asleap (dictionary attacks against CHAP-family exchanges):** built for Cisco LEAP, "which uses a variant of MS-CHAPv2" — feed it the capture and a wordlist; good first pass before committing GPU time to a DES solve.

5. **john** handles the same NetNTLMv1 formats where you prefer it in the cracking pipeline.

**Order of operations:** dictionary pass (5500/asleap, minutes) → if it fails, DES solve (14000, hours, guaranteed). Only pay crack.sh's pricing/queue if the service is actually reachable *and* you lack GPU time; do not assume it is up.

Validate the recovered credential against the service itself (a successful control-channel login) before claiming tunnel access. DESTRUCTIVE: a successful PPTP login creates real session state on the appliance.

**Evidence to capture:** the recovered NT hash and/or password, the route that recovered it (dictionary vs DES), and one validated authentication (redacted). Never submit the same handshake to an external service more than needed, and never exfiltrate tunnel traffic beyond the single frame that proves access.

## Phase 6 — Aftermath: GRE/MPPE

**Precondition:** a cracked MS-CHAPv2 handshake *and* a capture of the GRE (proto 47) data session you want to read.

- Cracked MS-CHAPv2 → derive MPPE keys → decrypt recorded GRE data sessions. The MPPE master key is derived from the NT-hash-of-the-NT-hash plus the NT-Response (RFC 3079 `GetMasterKey`), and the send/receive session keys fall out of that — so **the handshake capture is also the decryption key**. No separate secret protects the data channel.
- GRE reachability through your relay fails on NAT paths (proto 47 has no ports for NAT to rewrite) — if the target's PPTP works through a NAT box, that box runs a GRE-aware helper worth mapping; if your capture only has 1723 and no proto-47, you have the auth but not the data to decrypt.
- The password itself: spray it — VPN credential reuse against SSH/SMB/mail/RRAS/AD is the standard follow-through and usually outranks the tunnel in impact (family context: one observed chain reuses cracked material immediately; PPTP passwords are human-chosen, wordlist-adjacent). This is Priority 2 and frequently the real finding.

**Evidence to capture:** for MPPE decryption, the derived keys and one decrypted application-layer frame (minimum proof). For reuse, one successful authentication to a *second* service with the same credential — framed as the business impact, not as a second raw login.

## Noise and scope discipline — what NOT to do at volume

The surface rewards precision; volume here is both noisy and user-impacting.

- **No control-channel floods.** One Start-Control-Connection-Request fingerprints the device; repeated connection setup/teardown is a DoS pattern against call tables and lights up defender telemetry for nothing.
- **No sustained live MITM of real users.** One client you control, or an existing pcap, yields the whole handshake. Forcing real users onto a rogue responder is DESTRUCTIVE and consent-gated.
- **No crack-service hammering.** Submit a handshake once; prefer local GPU. Repeated external submissions leak the artifact and the target context off-net.
- **No proto-47 / internal port-scanning off the back of a cracked tunnel** unless explicitly in scope — tunnel access is not authorization to map the internal network.
- **No credential spray at stuffing volume.** Validate the *one* cracked credential against in-scope services; a lockout storm is a different (and unwelcome) engagement.
- **No destructive CVE PoCs against production.** The accel-ppp/pppd DoS and priv-esc issues below are demonstrated by version match and a lab reproduction, not by crashing the target.

## Configuration failure modes — VULNERABLE / SECURE pairs

PPTP's bugs are mostly *configuration* bugs on the access server and client. The honest SECURE answer is "do not run PPTP/MS-CHAPv2"; the pairs below show the least-bad hardening when migration is pending, and are what your remediation section should point at.

**Server (`pppd` / `pptpd`, e.g. `/etc/ppp/options.pptpd`):**

```ini
# VULNERABLE — accepts weak and fallback auth; crackable MPPE
#   no refuse-pap / refuse-chap  -> PAP cleartext and MS-CHAPv1 fallback both negotiable
#   require-mschap-v2            -> still the single-DES collapse, regardless of password
#   (no require-mppe-128)        -> 40-bit RC4 acceptable if peer offers only that

# LEAST-BAD (MS-CHAPv2 still fundamentally broken; this only closes the easy extras)
refuse-pap
refuse-chap
refuse-mschap          # drop MS-CHAPv1 entirely
require-mschap-v2
require-mppe-128       # refuse 40-bit; do NOT allow stateless-only downgrade
# SECURE: retire PPTP. Move to IKEv2/IPsec or TLS tunnels with certificate (EAP-TLS) auth.
```

**Windows RRAS / NPS (prose):** per Microsoft Advisory 2743314 (2012) and KB 2744850, the fix is to wrap authentication in TLS — configure the network policy to accept **PEAP-MS-CHAPv2 only** and clear the plain MS-CHAPv2 checkbox, or move the tunnel to L2TP/IKEv2/SSTP with EAP-MS-CHAPv2. Note the caveat third parties raised at the time: PEAP changes the *authentication* wrapping, not the tunnel's own weak properties — the durable fix is leaving PPTP.

**Client profile:**

```ini
# VULNERABLE — client will hand its MS-CHAPv2 response to any responder
#   phase2="auth=MSCHAPV2"   (rogue-AP / rogue-concentrator harvests the handshake)

# SECURE — certificate inner auth; nothing crackable crosses the wire
#   phase2="auth=TLS"        + a pinned CA; the client authenticates the server first
```

## Phase 7 — Defense and validation notes

- **Finding shape:** fingerprint (pptp-version output) + capture provenance + cracked credential + one authenticated connection screenshot. Lead the report with impact (credential reuse into the domain), not with "PPTP is enabled".
- **Defender telemetry to note and avoid:** control-connection floods, GRE from unmanaged peers, MS-CHAPv2 handshakes completing against rogue responders, and repeated failed logins from credential validation.
- **Hardening for the report:** PPTP is end-of-life guidance everywhere — migrate to modern IPsec/IKEv2 or TLS-based tunnels; where PPTP must persist, force EAP-TLS (certificate) inner auth, never MS-CHAPv2 (Microsoft's own 2743314 posture). Point remediation at the config pairs above.

## Verified CVE quick table

Weighted to current-year advisories on the *implementations* (the protocol's own break is the 2012 MS-CHAPv2 collapse, which is a design property, not a CVE). Match against the Phase 1 fingerprint; demonstrate by version match + lab reproduction, never by crashing production.

| Component | CVE | Problem (attacker view) | Fixed |
|---|---|---|---|
| accel-ppp < 1.15.0 | CVE-2026-123205 | Heap-based overflow via **oversized log lines** in the `log_tcp`/`log_syslog`/`log_pgsql` paths → unauthenticated remote DoS crashing the PPTP/L2TP/SSTP access daemon (CWE-122; CVSS 3.1 6.5 / 4.0 8.3; published 2026-11-05). Mitigation if unpatched: `verbose=0`, drop the tcp/syslog/pgsql log targets. | 1.15.0 (PR #374) |
| ppp (pppd) < 2.5.2 | CVE-2024-58250 | `passprompt` plugin mishandles privileges → **local privilege escalation** on the access server (CVSS 3.1 9.3). Not PPTP-specific but ships in the same daemon. | 2.5.2 |
| Mercury MIPC552W (embedded) | CVE-2025-25526 | Buffer overflow in the device's **PPTP server configuration** handling — a reminder that embedded PPTP concentrators carry their own memory-safety bugs behind the 1723 banner. | vendor firmware |
| ppp (pppd) 2.4.2–2.4.8 | CVE-2020-8597 | *One line of context:* pre-auth stack buffer overflow in the **EAP** `rhostname` handling — historically the most serious pppd bug; patched in 2.4.9. Relevant only on very old stacks. | 2.4.9 |

The protocol-level break (any MS-CHAPv2 handshake → single-DES → NT hash) needs no CVE and applies to every version — it is Priority 1 above, not a row here.

## Coverage closeout — falsifiable claims

Frame coverage as claims you *tried to disprove and could not*, with the method and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| 1723 hands out device identity before auth | `pptp-version` returns no vendor/firmware/hostname (rare; most stacks answer) |
| The server accepts a weaker auth method than intended | negotiation refuses PAP, MS-CHAPv1, and CHAP-MD5 — only MS-CHAPv2 (or better) is offered |
| A captured MS-CHAPv2 handshake yields the password | DES solve (`-m 14000`) exhausts the keyspace without recovering the NT hash — i.e. never (the guarantee is 100%); the only honest "secure" here is *no MS-CHAPv2 handshake is obtainable* |
| MPPE protects recorded GRE independently of the handshake | decryption fails with correctly derived keys — i.e. never, by RFC 3079; the secure state is *no GRE capture obtainable* |
| The cracked password unlocks a second service | every in-scope service rejects the credential (no reuse) |
| The access daemon is exposed to a known CVE | fingerprinted version is at or above the fixed release in the table |

The claims you cannot close from outside: whether MS-CHAPv2 is *cryptographically* safe (it is not — state it as a design fact, not a test result) and whether the operator will migrate off PPTP (a customer action, not an application property).

## Appendix A — Tooling (named in prose)

- **nmap** with the **pptp-version** NSE script — vendor/firmware/hostname fingerprint on 1723 (version category, `-sV`-triggered; self-reported fields, no heuristics).
- **tcpdump / tshark / Wireshark** — capture and dissect the control channel and MS-CHAPv2 frames (`-Y mschapv2`; proto 47 for GRE).
- **chapcrack** (Moxie Marlinspike) — parses MS-CHAPv2 handshakes into DES components / crack-service tokens.
- **crack.sh** — cloud/FPGA DES-cracking service that advertised PPTP VPNs, LM/NTLMv1, and WPA-Enterprise as job types. **Availability caveat:** reported offline ("maintenance") since ~2023; do not assume it is reachable.
- **hashcat** — mode **5500** (NetNTLMv1 → plaintext, dictionary), mode **27000** (shuck NetNTLMv1 → NT hash), mode **14000** (DES keyspace brute, the guaranteed self-hosted DES solve).
- **evilmog/ntlmv1-multi** — formats NTLMv1/ESS/MSCHAPv2 for `-m 14000` and converts DES keys back to the NT hash (`deskey_to_ntlm`); merged into hashcat-utils.
- **yanncam/ShuckNT** — NetNTLMv1 "shucking" helper: HIBP check on the recovered NT hash, plus hashcat/crack.sh format prep.
- **asleap** — LEAP/MS-CHAPv2 dictionary attacker (willhackforsushi; superseded upstream but still serviceable).
- **john** — NetNTLMv1 cracking alternative.
- **hostapd-wpe** — rogue-AP harvesting of MS-CHAPv2 inner auth (the Wi-Fi-side source of the same handshakes).
- References: RFC 2637; RFC 3079 (MPPE key derivation); nmap NSE docs for pptp-version; Microsoft Advisory 2743314 + KB 2744850; the 2012 Def Con 20 "Practical Attacks against MS-CHAPv2" research and the 1999 Schneier/Mudge/Wagner cryptanalysis (all verified below).

## Appendix B — Quick reference

```bash
# fingerprint (single request, pre-auth banner)
nmap -p1723 --script pptp-version 198.51.100.10
# capture the family handshake (PPTP, or any MS-CHAPv2 source)
tcpdump -i eth0 -w pptp.pcap 'port 1723 or proto 47'
tshark -r pptp.pcap -Y mschapv2
# auth-method fork (what did LCP negotiate?)
tshark -r pptp.pcap -Y 'ppp.lcp' -O ppp
# dictionary pass first (weak passwords only)
hashcat -m 5500 hash /usr/share/wordlists/rockyou.txt
# guaranteed DES solve (strong passwords; self-hosted, replaces crack.sh)
# ntlmv1-multi -> -m 14000 string -> hashcat -m 14000 -a 3 ... -> deskey_to_ntlm -> NT hash -> validate login
```

## References

- Nmap `pptp-version.nse` source (version-category script, RFC 2637 reply parse) — https://svn.nmap.org/nmap/scripts/pptp-version.nse
- Nmap `pptp-version` NSEDoc (example output: YAMAHA firmware 32838, host RT57i) — https://nmap.org/nsedoc/scripts/pptp-version.html
- RFC 2637 — Point-to-Point Tunneling Protocol (PPTP) — https://www.rfc-editor.org/rfc/rfc2637
- RFC 3079 — Deriving Keys for use with Microsoft Point-to-Point Encryption (MPPE); `GetMasterKey` derivation — https://www.rfc-editor.org/rfc/rfc3079
- Schneier, Mudge, Wagner — Cryptanalysis of Microsoft's PPTP Authentication Extensions (MS-CHAPv2), 1999 — https://people.eecs.berkeley.edu/~daw/papers/pptpv2.pdf
- Schneier blog — "Breaking Microsoft's PPTP Protocol" (chapcrack / crack.sh, Def Con 20 2012) — https://www.schneier.com/blog/archives/2012/08/breaking_micros.html
- moxie0/chapcrack (MS-CHAPv2 handshake parser) — https://github.com/clopez/chapcrack
- Microsoft Security Advisory 2743314 — Unencapsulated MS-CHAP v2 may enable information disclosure (2012-08-20) — https://learn.microsoft.com/en-us/security-updates/SecurityAdvisories/2012/2743314
- Microsoft MSRC — "Weaknesses in MS-CHAPv2 authentication" — https://msrc.microsoft.com/blog/2012/08/weaknesses-in-ms-chapv2-authentication
- hashcat forum — reversing MS-CHAPv2/NetNTLMv1, mode 5500/27000 shucking and crack.sh static challenge `1122334455667788` — https://hashcat.net/forum/post-40247.html
- evilmog/ntlmv1-multi (NTLMv1/ESS/MSCHAPv2 → `-m 14000`, `deskey_to_ntlm`) — https://github.com/evilmog/ntlmv1-multi
- yanncam/ShuckNT (NetNTLMv1 shucking, HIBP + crack.sh/hashcat format prep) — https://github.com/yanncam/ShuckNT
- Okiok — "An NTLMv1 hash, a hundred dollars and a dream" (crack.sh workflow; service-availability context) — https://www.okiok.com/an-ntlmv1-hash-a-hundred-dollars-and-a-dream/amp/
- Red Hat — CVE-2026-123205 (accel-ppp heap overflow via oversized log lines, unauthenticated DoS) — https://access.redhat.com/security/cve/CVE-2026-123205
- OpenCVE — CVE-2026-123205 (affected < 1.15.0; log_tcp/log_syslog/log_pgsql; CWE-122) — https://app.opencve.io/cve/CVE-2026-123205
- Rapid7 — CVE-2024-58250 (pppd `passprompt` privilege management; ppp < 2.5.2) — https://www.rapid7.com/db/vulnerabilities/cve-2024-58250/
- INCIBE — CVE-2025-25526 (Mercury MIPC552W PPTP server config buffer overflow) — https://www.incibe.es/en/incibe-cert/early-warning/vulnerabilities/cve-2025-25526
