---
technology: "Telnet"
kind: bug-bounty-methodology
audience: ai-agent
family: network-services
version: 1.1
last-refresh: 2026-12-03
provenance: "evidence-grounded (FTP-leaked creds → telnet logon; JetDirect password via SNMP; CVE-2026-24061 reproduction) + upstream-verified (NVD CVE-2026-24061 record and CISA KEV listing, GNU inetutils 2.8 release note). Thin evidence (5 files) — upstream supplies daemon behavior and credential tables. Companion overview: [[telnet|Telnet]]. Phase 5 additions: rewritten from HackTricks (hacktricks/src/network-services-pentesting/pentesting-telnet.md), CC BY-NC 4.0, accessed 2026-11-13 — NSE script names verified against the nmap repo; metasploit module names verified against the metasploit repo (HT's 'brute_telnet' does not exist — the real module is telnet_login; HT's netgear_telnetenable module likewise absent); D-Link CVEs verified against D-Link SAP10412/TWCERT, CVE-2023-40478 against ZDI-23-1163 + NETGEAR PSV-2023-0002, CVE-2022-39028 against the Debian security tracker. Enrichment pass 2 (2026-12-03) to the FastAPI methodology standard: CVE-2026-24061 re-verified against NVD JSON (published 2026-01-21, CVSS 9.8, CWE-88, CISA KEV add 2026-01-26) and the Rapid7 Metasploit module page (exploit/linux/telnet/gnu_inetutils_auth_bypass); fix-version nuance (upstream 2.8 vs distro backports such as Debian inetutils 2.7-2) cross-checked against OffSec's write-up and the upstream codeberg fix commits; current-year device-telnet CVEs (CVE-2026-7193 Dbit T-CPE301K, CVE-2026-10045 Kangda Xin DR300, CVE-2026-42372 D-Link DIR-605L) verified against NVD JSON records. Added: noise/scope discipline, VULNERABLE/SECURE daemon-config pairs, a verified CVE quick table, falsifiable-claims closeout, and a References trail."
source: "six2dez/pentest-book (enumeration/ports.md, no license — rewritten with attribution), accessed 2026-11-13; enrichment sources in References"
---

# Telnet bug bounty methodology

Target model: 23/tcp (or a device-specific telnet stub), plaintext login, daemon
families: GNU inetutils telnetd, BSD-derived telnetd, BusyBox telnetd, vendor stubs
(HP JetDirect), Windows telnet service. Authorization assumed; the CVE-2026-24061 check
below has a non-destructive verify.

## Triage table

| Surface | Gate | Pre-auth? | Payoff |
|---|---|---|---|
| inetutils telnetd auth bypass (CVE-2026-24061) | GNU inetutils ≤ 2.7 | yes | Root shell, zero credentials — Critical |
| Default/vendor credentials | device stubs, printers, IoT | credentialed | Admin shell — Critical |
| Credential reuse from adjacent leaks | any telnet with local users | credentialed | Interactive shell — High |
| Plaintext capture | any position on-path | n/a (capture) | Credentials + session data — High |
| JetDirect password via SNMP | HP printers, default community | yes (SNMP) | Printer admin → internal data — Medium |

Rows are listed in payoff order. Work the phases in sequence on a fresh target: Phase 0 fingerprints and tells you which rows are live; Phase 1 is the single highest-value check when the daemon is GNU inetutils; Phases 2–3 are the bread-and-butter of credentialed and on-path telnet work. The current-year shift worth internalising: the richest telnet findings in 2026 are no longer "weak password on a telnet you saw in the scan" but **telnet that the port scan did not show you** — device backdoors and web-service toggles that stand a telnetd up on demand (see the verified CVE table below). Fingerprint for a *latent* telnet daemon, not just an open 23/tcp.

## Scope and noise discipline (read before you touch the target)

Telnet is the one service where the tempting move and the destructive move are the same keystroke, so gate yourself up front:

- **No lockout ≠ permission to flood.** Device stubs rarely lock accounts, which means a credential list runs unbounded — and a flood is exactly what an IoT device's tiny control plane cannot absorb. Run the *vendor-default* table (tens of entries) before any dictionary, and keep concurrency at 1 with a `-t 1`-style single thread. A telnetd that shares a CPU with a PLC or print engine can brown out under load you would not notice against a Linux server.
- **The option-parser DoS CVEs are proofs, not exploits to run at volume.** CVE-2022-39028's `0xff 0xf7` crash (Phase 5) *recovers* on a single hit via inetd but tips inetd into "server failing (looping), service terminated" on rapid repeats. Demonstrate byte-level parser control with **one** crafted packet and stop; repeating it is a denial-of-service you were not scoped for.
- **Captured credentials are live credentials.** A Phase 3 plaintext capture hands you real passwords. Record them as evidence, do not replay them beyond what the authorization covers, and redact them in the report body.
- **State-changing actions are gated.** Enabling a latent telnetd (the D-Link web-toggle class), writing persistence into `inittab`/`rcS`, or changing a device password are all state changes — name them explicitly in your plan and get sign-off before executing, exactly as you would a destructive web request.

**Evidence standard, every phase:** capture the raw transcript (banner, prompts, and the exact bytes you sent), the daemon fingerprint that gates the finding (version string or banner), and a single-request proof-of-concept. Telnet findings live or die on the transcript — a no-password-prompt session landing at a root shell *is* the report.

## Phase 0 — Fingerprint the daemon

```bash
nmap -p 23 -sV 198.51.100.10
# 23/tcp open  telnet  → greet and read: "HP JetDirect", "Welcome to Microsoft Telnet Service",
#   a login: prompt, or a BusyBox shell — each routes to a different row of the triage table
telnet 198.51.100.10        # interact: banner, prompt shapes, login banner text
```

Version oracles: the pre-auth banner names the product on most stubs; GNU inetutils
telnetd exposes its version through the greeting or package evidence (one observed chain read
`telnet --version` → GNU inetutils 2.7 from a foothold before using the CVE). If you
hold any shell on the host, `telnetd --version` / package manager pins the family and
build — do this before claiming CVE-2026-24061.

**Decision point — which row am I on?** Read the greeting and route:

| What you see | Daemon / device | Go to |
|---|---|---|
| `login:` / `Password:`, `GNU` or Debian/Ubuntu banner | GNU inetutils telnetd | Phase 1 first, then Phase 2 |
| `Welcome to Microsoft Telnet Service`, `Username:` | Windows telnet service | Phase 2 (patator `Username:` prompt) |
| `HP JetDirect`, printer model string | vendor stub | Phase 2 SNMP-password chain |
| BusyBox banner or a bare `/bin/sh` prompt | BusyBox telnetd (IoT/router) | Phase 2 default-cred + config pair |
| 23/tcp filtered on the scan, but the device has a web UI / WAN port | **latent** telnetd | verified CVE table — a toggle or backdoor may stand it up |

Expected `nmap -sV` line for an open service is literally `23/tcp open  telnet` plus a product/version guess; treat the guess as a lead, not proof — confirm the family from the interactive banner or on-host version before you attach a CVE to it.

**Evidence to capture:** the `nmap -sV` line, the full interactive banner (paste the raw transcript), and — if you have a foothold — the `telnetd --version`/package-manager output. These three establish *which* daemon you are talking to, which is the precondition for every finding below.

## Phase 1 — CVE-2026-24061 (inetutils telnetd, ≤ 2.7)

Mechanism (NVD, CWE-88 argument injection): telnetd passes the client's USER
environment value to `login(1)`; a value of `-f root` makes login execute
`login -f root`, which **skips authentication** for that account. Pre-auth, any
network-reachable victim, root access without a password. CISA listed it in the KEV
catalog 2026-01-26; GNU inetutils 2.8 (2026-04) is the fixed release.

Observed reproduction (from a local shell on the victim host):

```bash
USER="-f root" telnet -a 127.0.0.1
# Connected → no password prompt → root@target shell
```

Remote variant: the USER variable rides the TELNET ENVIRON option (RFC 1572), so a client
that sends environment variables (or a crafted raw session) delivers it pre-auth. Verify
non-destructively by connecting with `USER="-f id-probe"`: if the session lands at a
shell without any password exchange, capture the transcript and stop — that is the
finding. Patched 2.8+ ignores/scrubs the option. (Distro backports carry the same fix
under their own version strings — e.g. Debian's `inetutils 2.7-2` — so gate on the
package's security status, not only the upstream `2.7` boundary.)

Metasploit packages the remote delivery as `exploit/linux/telnet/gnu_inetutils_auth_bypass`
(privileged, "Great" rank — it sends the ENVIRON `USER=-f root` and returns a root shell):

```bash
msfconsole -q -x "use exploit/linux/telnet/gnu_inetutils_auth_bypass; \
  set RHOSTS 198.51.100.10; show options"
# the module injects USER=-f root over the ENVIRON option → root session, no password
```

**Decision point:** the check is binary. A session that reaches a shell prompt with **no**
`Password:` exchange is the finding; a session that still prompts for a password is either
patched (≥2.8 / backport) or not inetutils — fall through to Phase 2. Do not brute a host
that just handed you a free root shell.

The mechanism is a configuration/handoff failure, not a memory bug — the fix lives in how
telnetd calls `login(1)`:

```text
# VULNERABLE (≤2.7) — client-supplied USER passed through to login's argv unsanitised
telnetd: execv("/usr/bin/login", ["login", <USER value from ENVIRON>])
         # USER="-f root"  →  login -f root  →  authentication skipped (CWE-88)

# SECURE (2.8+ / backport) — the option value can never become an argv flag
telnetd: execv("/usr/bin/login", ["login", "--", <USER value>])   # "--" ends option parsing
         # or: the ENVIRON USER option is dropped and login prompts normally
```

The portable takeaway for any telnetd variant: **a daemon that forwards a client-controlled
string into another program's argument vector is an argument-injection candidate.** If you
hold source or a foothold, grep the daemon's `exec*` call sites for client-derived values
reaching argv without a `--` terminator.

**Evidence to capture:** the version/banner proving the daemon is inetutils ≤2.7, the exact
`USER` value you sent, and the no-password-prompt transcript ending at `id`/`whoami` output
showing `uid=0(root)`. Severity Critical (KEV-listed, pre-auth, root).

## Phase 2 — Default and vendor credentials

**Precondition:** you have a daemon that presents a `login:`/`Username:` prompt (Phase 0),
and the program's rules permit credential testing. No lockout on device stubs; run the
vendor table — single-threaded — before any dictionary:

```bash
hydra -l admin -P vendor-defaults.txt -t 1 -f telnet://198.51.100.10
# -t 1 one thread (device-safe), -f stop on first hit
# also: root/blank, admin/admin, admin/password, vendor names (cisco, hp, mikrotik)
# expected on success: [23][telnet] host: 198.51.100.10  login: admin  password: <hit>
```

Reading hydra's output against a telnet daemon is error-prone — telnet has no clean
"auth failed" status code, so hydra matches on prompt strings and false positives are
common. Confirm every reported hit by hand with a single `telnet` session before you
report it; an unconfirmed hydra line is not evidence.

Observed pattern that beats brute force: **harvest the credential from an adjacent
protocol**. HP JetDirect: the printer's telnet password is stored in SNMP —

```bash
snmpwalk -v 2c -c public 198.51.100.10 .1.3.6.1.4.1.11.2.3.9.1.1.13.0
# hex blob → decode (e.g. python binascii.unhexlify) → telnet password
telnet 198.51.100.10
```

One Windows target: credentials extracted from files on the anonymous FTP share (an
access-control zip / mdb) replayed against the telnet logon — the telnet service was
fine; the credential reuse was the finding. Note for Windows targets: a telnet logon
carries the **Interactive** SID in the token, which changes what the session may access
(quoting that engagement's own analysis).

The worst device configuration skips authentication entirely — BusyBox telnetd started
with `-l /bin/sh` drops straight to a root shell with no credential at all, which is why
"debug firmware" telnet is a root takeaway rather than a credential hunt:

```text
# VULNERABLE — telnetd hands every connection a shell, no login program in the path
/usr/sbin/telnetd -l /bin/sh -p 23      # (inittab/rcS) → anyone on 23 gets uid=0, no prompt

# SECURE — telnet retired for SSH; if it must exist, it goes through login + a host gate
# /etc/inetd.conf
#   telnet stream tcp nowait root /usr/sbin/tcpd /usr/sbin/in.telnetd   # tcpd = hosts.allow gate
# and /etc/hosts.allow:  in.telnetd: 198.51.100.0/24                    # source allowlist
```

**Decision point:** if the banner is a bare `/bin/sh`/`#` with no login prompt, you already
have the shell — do not run a credential list; capture the transcript and move to Phase 4
hygiene. If a prompt appears, the vendor table applies.

**Evidence to capture (Phase 2):** the credential source (vendor-default name used, the SNMP
OID and decoded blob for JetDirect, or the adjacent-leak file for reuse) and a hand-verified
login transcript showing the admin surface reached. Name the vendor default used and the
exact access gained — "admin/admin → printer admin console" is a finding; "hydra reported a
hit" is not.

## Phase 3 — Plaintext capture

Any on-path position (shared segment, ARP/DNS spoofing, traffic-redirect foothold,
passive taps during internal testing) records telnet credentials and sessions verbatim:

```bash
# with a capture position: credentials appear as plaintext in the stream
tcpdump -i tap0 -A port 23
# expected: login name echoes one byte per packet (telnet char-at-a-time);
#   the password does NOT echo but still crosses in cleartext in the C→S stream.
#   Reassemble the stream (Wireshark "Follow TCP Stream", or the Phase 5 filter
#   tcp.port == 23 && telnet.data) to read the typed password in order.
```

No verify needed — the capture is the evidence. Report alongside the segment diagram;
the fix (retire telnet) is organizational, so frame severity by what the sessions touch
(admin interfaces, PLC commands).

## Phase 4 — Post-shell hygiene

- Telnet sessions are terminal-limited: upgrade via a web-delivered stage or a second
  channel rather than fighting line-editing (one observed chain spawned a separate channel
  precisely because the telnet session locked up on wide output).
- On BusyBox telnetd roots, persistence is config (inittab/rcS re-spawn) — document
  before modifying anything.

## Phase 5 — Enumeration add-ons and recent CVE history (upstream additions, 2026-11-13)

**NSE battery beyond `-sV`**: `nmap -n -sV -Pn --script "*telnet* and safe" -p 23 <target>`
runs the safe subset in one pass. The scripts that matter: telnet-ntlm-info (against a
Windows telnet service with NTLM enabled it discloses NetBIOS/DNS domain and OS-build
metadata pre-auth — free fingerprinting for the Phase 2 credential table), telnet-brute
(`userdb=`/`passdb=` NSE alternative to hydra when you want results as nmap output), and
telnet-encryption (reports whether the ENCRYPT option is supported — historically
bug-rich parsing surface; support alone is not a finding). Metasploit complements with
`auxiliary/scanner/telnet/telnet_version` (banner/options), `telnet_login` (the actual
brute module), plus the family scanners brocade_enable_login, telnet_ruggedcom, and
telnet_encrypt_overflow (the Solaris 9/10 ENCRYPT-overflow check).

**Capture filters for Phase 3**: Wireshark's `tcp.port == 23 && (telnet.data ||
telnet.option)` splits session bytes from option negotiation — credentials land in
telnet.data; the IAC option stream is daemon-behavior evidence.

**Post-foothold config locations**: /etc/inetd.conf, /etc/xinetd.d/telnet and
/etc/xinetd.d/stelnet name the daemon, its flags, and whether a wrapper (TCP
wrappers/hosts.allow) gates it.

**Recent CVE history (each verified against the vendor/CNA advisory):**

- **D-Link DIR-X4860 cluster (D-Link SAP10412, TWCERT, fixed 1.04B05)** — CVE-2024-45696:
  an unauthenticated web-service packet forcibly ENABLES the telnet service with
  hard-coded credentials (LAN-only); CVE-2024-45697: telnet comes on by itself when the
  WAN port is plugged in, hard-coded credentials, remotely reachable; CVE-2024-45698:
  improper input validation in the telnet service — hard-coded-credential login plus OS
  command injection. The "telnet you did not see in the port scan" pattern: on this
  family, probe for a telnet daemon that the web service can switch on.
- **CVE-2023-40478 — NETGEAR RAX30 (ZDI-23-1163, fixed 1.0.10.94)**: stack overflow in
  the telnet CLI `passwd` command (TCP 23); network-adjacent, authentication required but
  bypassable, code execution as root. On a credentialed LAN foothold this is a direct
  device takeover.
- **CVE-2022-39028 — GNU inetutils telnetd (≤2.3) and MIT krb5-appl (≤1.0.3)**: a
  two-byte `0xff 0xf7` / `0xff 0xf8` sequence null-derefs telnetd; single hits crash and
  recover via inetd, but rapid repeats push inetd into "server failing (looping), service
  terminated" — a cheap, noisy DoS that also proves byte-level option-parser control.

Mirai lineage context: internet-wide port-23 scanning with tiny default-credential
dictionaries is still the volume channel for IoT botnets — expect weak-credential telnet
on anything consumer-grade to have been probed before you got there.

## Phase 6 — Multi-prompt brute force with patator (ports cheat-sheet addition, 2026-11-13)

From six2dez/pentest-book enumeration/ports.md (no license — rewritten with attribution);
the `telnet_login` module's options verified against patator's own source. Hydra (Phase 2)
assumes a protocol-level grammar; telnet credentials ride an interactive terminal dialogue,
and patator is built for that shape — it feeds a sequence of inputs and matches each prompt
by regex instead of expecting a fixed exchange:

```bash
patator telnet_login host=198.51.100.10 inputs='FILE0\nFILE1' 0=logins.txt \
  1=passwords.txt persistent=0 prompt_re='Username: |Password: '
```

Two option semantics decide success on real daemons: `prompt_re` routes each input to its
prompt — read the daemon's actual strings off one manual session first (Windows-flavored
telnetds ask `Username:`, Unix ones `login:`) and mirror them exactly — and `persistent=0`
opens a fresh connection per attempt, because a half-authenticated session desyncs the
input sequence. Once you know the rejection text, add the usual patator action form
(`-x ignore:fgrep='Login incorrect'` style) so only hits surface.

## Verified CVE quick table (weighted to current-year advisories)

Each row verified against the NVD JSON record or vendor/CNA advisory named. The pattern that
dominates 2026 is **latent telnet**: a daemon that is off (or filtered) until a backdoor
credential, a default-on WAN toggle, or a web-service packet brings it up — which is why
Phase 0 fingerprints for a telnetd that *can* exist, not only one the scan already shows.

| CVE | Affected | Mechanism (attacker view) | Pre-auth? | Severity |
|---|---|---|---|---|
| **CVE-2026-24061** | GNU inetutils telnetd ≤ 2.7 | `USER="-f root"` over ENVIRON → `login -f root` skips auth → root (CWE-88). KEV 2026-01-26 | yes | 9.8 Critical |
| **CVE-2026-42372** | D-Link DIR-605L rev A1 (EOL, no fix) | Hardcoded telnet backdoor: telnetd starts at boot, fixed user/pass from config, `strcmp()` login check → root shell, LAN-adjacent | yes | 8.8 High |
| **CVE-2026-10045** | Shenzhen Kangda Xin DR300 (2.1.2.121) | Hardcoded credentials **and telnet enabled by default on WAN and LAN** → memory read/write, firmware modify | yes | 9.8 Critical |
| **CVE-2026-7193** | Dbit T-CPE301K 4G mini-router | Predefined/static credentials on the telnet service (23/tcp) → full root on the same network | credentialed (static) | 8.6 High |
| CVE-2024-45696/45697/45698 | D-Link DIR-X4860 (fixed 1.04B05) | Web-service packet force-ENABLES telnet with hard-coded creds (45696, LAN); telnet self-enables on WAN plug-in (45697, remote); hard-coded login + OS command injection (45698) | yes | High–Critical |
| CVE-2023-40478 | NETGEAR RAX30 (fixed 1.0.10.94) | Stack overflow in the telnet CLI `passwd` command → RCE as root; auth required but bypassable | network-adjacent | High |
| CVE-2022-39028 | GNU inetutils telnetd ≤2.3, MIT krb5-appl ≤1.0.3 | `0xff 0xf7`/`0xf8` two-byte sequence null-derefs telnetd; rapid repeats loop inetd into service termination | yes | DoS |

Older context, one line each (do not lead a report with these): **CVE-2020-10188** — utility.c
buffer overflow in Fedora/inetutils-adjacent telnetd, pre-auth RCE, the archetype for treating
any unpatched legacy telnetd as remotely exploitable; **CVE-2001-0554** — BSD telnetd
option-negotiation buffer overflow (CERT VU#745371) — justifies treating any 1990s-stamped
telnetd as unpatched until proven otherwise.

The device rows change your recon, not just your exploit list: on any consumer router/CPE,
probe for a telnet daemon that a web request can switch on or that a WAN cable brings up —
a clean port-23 scan does not clear the target.

## Reporting notes

CVE-2026-24061: quote the banner/version evidence, the USER value, and the no-password
transcript; severity Critical (KEV-listed, pre-auth root). Default credentials: name the
vendor default used and the admin surface gained. Capture findings: cite the position
and the exact credential strings observed, and note protocol-level remediation is
telnet removal (SSH), not a patch.

## CTF vs bounty — same protocol, different objective

- **CTF:** telnet is usually a *foothold or a flag channel*. A bare `/bin/sh` BusyBox telnet,
  a default `admin/admin`, or an inetutils box set up for CVE-2026-24061 is the intended path
  in; grab it, enumerate, pivot. Brute force is fair game, banners often name the next step,
  and there is no device to brown out. Speed over discipline.
- **Bounty / authorized assessment:** telnet is almost always a *hardening or exposure*
  finding, and the value is in framing. A plaintext-credential capture, a default-cred admin
  surface, or a latent-telnet backdoor is reportable, but severity is set by what the session
  touches (admin console, PLC, print engine) and by reachability (LAN-only vs WAN). Single
  request, confirm by hand, redact captured secrets, and recommend protocol removal (SSH) —
  a telnet daemon is a design decision, not a patchable bug, except where a specific CVE
  (inetutils, NETGEAR) has a fixed version to cite.

The constant across both: the transcript is the proof. The difference is volume and blast
radius — a CTF rewards the fast path; a bounty punishes the noisy one.

## Coverage closeout — falsifiable claims

Frame coverage as claims you actively tried to *disprove*. A claim you attacked and could not
break is evidence; a ticked checklist is not. For each, record the method, what you sent, the
result, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| A latent telnetd exists behind the clean port-23 scan | no web toggle, WAN-plug behavior, or backdoor brings up 23/tcp on the device (CVE table) |
| The daemon is inetutils ≤2.7 and bypassable | `USER="-f root"` still yields a `Password:` prompt — patched or not inetutils |
| A vendor-default or blank credential logs in | the default table (hand-confirmed) is rejected on every account |
| A credential for this host leaks from an adjacent protocol | SNMP/FTP/config stores expose no telnet password (JetDirect OID empty, shares clean) |
| Credentials or session data cross a segment in the clear | no capture position yields plaintext (service is TLS-fronted or telnet is absent) |
| The option parser is driveable past a single crash | one `0xff 0xf7` packet does not corrupt state — and you did **not** repeat it to prove a DoS |

The claim you can rarely close from outside: whether the device stands up a telnetd under a
condition you cannot trigger in scope (a specific WAN state, a vendor support mode). Name it
as residual risk tied to the device's firmware, not as a cleared item.

## Appendix — Tool map

- **nmap** (`-sV`, telnet-encryption NSE where present) — Phase 0.
- **telnet / nc** — raw interaction — Phases 0-1.
- **hydra / medusa / patator** — credentialed checks (`telnet_login` for prompt-driven daemons) — Phases 2, 6.
- **metasploit** — `exploit/linux/telnet/gnu_inetutils_auth_bypass` (Phase 1), `auxiliary/scanner/telnet/telnet_version` and `telnet_login` (Phases 0, 2).
- **snmpwalk** — JetDirect password OID — Phase 2 (companion: the snmp unit's page).
- **tcpdump / Wireshark** — plaintext capture and stream reassembly — Phase 3.
- Tools vault companions by name: nmap, hydra, netcat, tcpdump, snmpwalk (net-snmp).

CVE-2026-24061 (GNU inetutils telnetd ≤2.7, USER `-f root` auth bypass via
login(1), CWE-88, KEV 2026-01-26, fixed 2.8) · historical: BSD-based telnetd
option-negotiation buffer overflow (CVE-2001-0554, CERT VU#745371) justifies treating any
1990s-stamped telnetd as unpatched until proven otherwise.

## References

Primary sources consulted for the 2026-12-03 enrichment pass (version, default-behavior, and
flag-semantic claims above are grounded here; items unverifiable against a primary source were
omitted rather than guessed):

- NVD, CVE-2026-24061 (inetutils telnetd auth bypass) — https://nvd.nist.gov/vuln/detail/CVE-2026-24061 (JSON: published 2026-01-21, CVSS 3.1 base 9.8 `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`, CWE-88, `cisaExploitAdd` 2026-01-26)
- Rapid7 Metasploit module, GNU inetutils auth bypass — https://www.rapid7.com/db/modules/exploit/linux/telnet/gnu_inetutils_auth_bypass/ (module path, privileged root shell, sends `USER=-f root` over ENVIRON)
- OffSec, CVE-2026-24061 write-up — https://www.offsec.com/blog/cve-2026-24061/ (mechanism; fix guidance "update to 2.7-2 or later"/disable telnetd; upstream fix commits on codeberg.org/inetutils/inetutils)
- RFC 854/855 (TELNET protocol and options) and RFC 1572 (TELNET ENVIRON option — the channel that carries the USER value) — https://www.rfc-editor.org/rfc/rfc1572
- NVD, CVE-2026-42372 (D-Link DIR-605L hardcoded telnet backdoor) — https://nvd.nist.gov/vuln/detail/CVE-2026-42372 (published 2026-05-04, CVSS 3.1 8.8 `AV:A`, CWE-798; telnetd at boot, `strcmp()` login check, EOL)
- NVD, CVE-2026-10045 (Kangda Xin DR300 hardcoded creds + default-on telnet WAN/LAN) — https://nvd.nist.gov/vuln/detail/CVE-2026-10045 (published 2026-06-09, CVSS 3.1 9.8)
- NVD, CVE-2026-7193 (Dbit T-CPE301K static telnet credentials, 23/tcp) — https://nvd.nist.gov/vuln/detail/CVE-2026-7193 (published 2026-09-29, CVSS 4.0 8.6, CWE-798)
- NVD, CVE-2022-39028 (inetutils/krb5-appl telnetd null-deref DoS) — https://nvd.nist.gov/vuln/detail/CVE-2022-39028
- NVD, CVE-2023-40478 (NETGEAR RAX30 telnet `passwd` stack overflow) — https://nvd.nist.gov/vuln/detail/CVE-2023-40478
- D-Link SAP10412 (DIR-X4860 CVE-2024-45696/45697/45698 web-toggle + hard-coded telnet) — https://supportannouncement.us.dlink.com/security/publication.aspx?name=SAP10412

Prior-pass sources (retained): six2dez/pentest-book enumeration/ports.md (patator options); HackTricks pentesting-telnet (NSE/Metasploit battery, CC BY-NC 4.0); nmap and metasploit-framework repos (script/module name verification).
