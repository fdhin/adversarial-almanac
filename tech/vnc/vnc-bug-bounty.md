---
technology: "VNC (RFB)"
kind: bug-bounty-methodology
audience: ai-agent
family: network-services
version: 1.1
source: "enrichment of the 2026-11-12 evidence-grounded unit toward the FastAPI methodology standard"
provenance: "evidence-grounded (1 file: TightVNC 'VNC Install.reg' registry backup, Password hex 6BCF2A4B6E5ACA0F-style blob decrypted via Metasploit's Rex::Proto::RFB::Cipher.decrypt to the VNC password; the structure pass's 10-file count was base64/port collisions — see [[vnc|overview]] gate note). Thin unit: upstream supplies the rest — RFC 6143 auth handshake, NVD CVE-2006-2369, NVD CVE-2018-20022. Companion overview: [[vnc|VNC]]. Enrichment pass 1, 2026-11-12. Enrichment pass 2, 2026-12-03: expanded to the FastAPI methodology standard (triage framing, phased command→expected-output blocks, config VULNERABLE/SECURE pairs, noise/scope discipline, 2026 CVE quick table, falsifiable-claim closeout, References). Current-year advisories verified against primary sources: Red Hat CVE-2026-32853 (LibVNCServer UltraZip HandleUltraZipBPP heap OOB read), CIRCL/securin CVE-2026-7829/-7830/-7831/-7838/-7839/-7840 (UltraVNC Viewer + Repeater cluster, through 1.8.2.2), CIRCL CVE-2026-34352 (TigerVNC x0vncserver Image.cxx permissions, fixed 1.16.2), NVD/Miggo CVE-2025-32428 (jupyter-remote-desktop-proxy), Shielder writeup for CVE-2017-18635 (noVNC status-field XSS, fixed 0.6.2)."
last-refresh: 2026-12-03
ht-source:
  - "rewritten from HackTricks (src/network-services-pentesting/pentesting-vnc.md), CC BY-NC 4.0, accessed 2026-11-13"
---

# VNC bug bounty methodology

Target model: 5900+N/tcp (each display N its own auth), RFB 3.3/3.7/3.8. Server families:
TightVNC, RealVNC, TigerVNC, x11vnc, UltraVNC, LibVNCServer-based appliances. Companion
overview: [[vnc|VNC]].

**In scope:** the RFB wire protocol (RFC 6143) and the server/viewer/repeater software that
speaks it — version handshake, security-type negotiation, VNC/TLS/VeNCrypt authentication,
stored-password formats, the framebuffer session, and the web/Java viewer siblings on
**5800+N**. The attack surface is three-sided: a weak **server** you authenticate to, a weak
**client/viewer** a hostile server attacks back, and a weak **front-end/repeater** that proxies
RFB without enforcing the gate it advertises.

**Out of scope:** RDP, SPICE, X11-direct, and vendor remote-support suites that merely embed a
VNC transport inside a larger protocol — those have their own auth planes. The desktop you reach
over RFB is in scope; the OS and applications on it are a separate engagement boundary.

**Audience & discipline:** operators under written authorization. VNC gives you a live human's
desktop — treat every connection as potential session theft. Everything here is single-request
or single-connection, view-only by default, and state-change-gated: you do not move a mouse,
type a keystroke, or kick an existing session on a production desktop without explicit
permission. The weakest-looking VNC daemon is frequently someone's unlocked workstation.

## Triage table

| Surface | Gate | Pre-auth? | Payoff |
|---|---|---|---|
| Type 1 (None) offered or accepted | security-type list contains 1 / CVE-2006-2369 build | **yes** | Instant desktop — Critical |
| Stored password recovery | file read reaching VNC config/registry | file read | Plaintext-equivalent password — High |
| Challenge-response crack | on-path capture of challenge+response | capture | Password (≤8 chars) offline — High |
| Default/weak credentials | appliance/managed deployments | credentialed | Desktop session — High |
| Unencrypted session interference | on-path, base security types | capture | View + inject keystrokes — High |
| Front-end/repeater bypass | wrapper binds backend RFB on the network | varies | Desktop behind an "authenticated" proxy — High–Critical |
| Repeater pre-auth RCE (UltraVNC) | reachable repeater HTTP admin (default 80) | **yes** | Code execution on the repeater host — Critical |
| CVE-2018-20022 / 2026 viewer bugs | outdated viewer connecting to hostile server | n/a (client) | Stack/heap disclosure → RCE as the viewer user |

Priority on a fresh target follows the gate column: **Phase 0** (fingerprint posture) is free and
non-invasive, so always first. A `1` in the offered types (or a CVE-2006-2369 build) ends the hunt
at Phase 1 — instant desktop. Absent that, **Phase 2** (stored-password recovery from any file-read
foothold) and **Phase 3** (weak/default creds, multi-display sweep) are the highest-yield server-side
plays; **Phase 4** (on-path capture) depends on position; **Phase 5** (hostile-server client bugs) and
**Phase 6** (front-end/repeater boundary) are where the current-year advisories concentrate. Work them
in order.

## Phase 0 — Fingerprint auth posture

**Preconditions:** TCP reachability to one or more 590x ports. Nothing here authenticates or sends
input — it reads the pre-auth handshake and the negotiated security types only.

```bash
nmap -sV -p 5900-5920 198.51.100.10     # which displays exist; "VNC protocol 3.8" + product hints
telnet 198.51.100.10 5900               # banner: "RFB 003.008" (pre-auth)
# read the offered security types: nmap vnc-info NSE or a raw RFB client prints them
nmap --script vnc-info,vnc-title -p 5900 198.51.100.10   # desktop title leaks the account/desktop
```

Expected output and what it means:

```text
PORT     STATE SERVICE  VERSION
5900/tcp open  vnc      VNC (protocol 3.8)          # banner names protocol, NOT product
5901/tcp open  vnc      VNC (protocol 3.8)          # a second display = a second auth context
| vnc-info:
|   Protocol version: 3.8
|   Security types:
|     VNC Authentication (2)                        # <- the negotiated gate
| vnc-title:
|_  NULL                                            # desktop name; non-NULL leaks the account
```

Types offered: `[1]` = no auth (stop, you are done — connect with any viewer); `[2]` =
classic VNC auth (continue below); `[16,17]` = Tight/Ultra auth; `[18,19]` = TLS/VeNCrypt
(modern; password attacks move to the credential plane). The vnc-title NSE reads the
desktop name post-negotiation on permissive servers — free target intelligence.

**Decision point:** `1` present → Phase 1/direct connect. `2` only → Phases 2–4. `16/17` →
Tight/Ultra auth, and note UltraVNC's MS-Logon variants (Phase 4 crypto note). `18/19` → read
the *subtype* before calling it secure (below). Multiple 590x ports → enumerate each separately;
the weakest display is the way in.

Automated none-auth companions (added 2026-11-13, rewritten from HackTricks):
nmap's `realvnc-auth-bypass` NSE tests the CVE-2006-2369 negotiation flaw
from the scan itself, and Metasploit's
`auxiliary/scanner/vnc/vnc_none_auth` reports whether a server accepts the
`None` security type — chain either behind `vnc-info`:

```bash
nmap -sV --script vnc-info,realvnc-auth-bypass,vnc-title -p 5900 198.51.100.10
msf> use auxiliary/scanner/vnc/vnc_none_auth
```

### Reading the negotiation properly: force one scheme at a time (added 2026-11-13)

Do not stop at the product banner or the outer type list. For RFB 3.7+ the
server sends the security-type numbers and the client picks — so *make the
client pick, one scheme per connection*, and read what actually negotiates.
TigerVNC's vncviewer is the instrument (flags verified against its man
page): `-SecurityTypes=` accepts `None`, `VncAuth`, `Plain`, `TLSNone`,
`TLSVnc`, `TLSPlain`, `X509None`, `X509Vnc`, `X509Plain` (plus the
RA2 family); `-ViewOnly` suppresses your keyboard/pointer events, `-Shared`
asks the server to keep existing connections instead of kicking them — the
low-impact validation pair. Verbose negotiation lands on stderr:

```bash
# confirm an advertised no-authentication path WITHOUT sending input:
vncviewer -Log '*:stderr:100' -Shared -ViewOnly -SecurityTypes=None 198.51.100.10::5900
# classic VNC auth on its own:
vncviewer -Log '*:stderr:100' -Shared -ViewOnly -SecurityTypes=VncAuth 198.51.100.10::5900
# walk the TLS/X.509 container subtypes separately:
vncviewer -Log '*:stderr:100' -Shared -ViewOnly -SecurityTypes=TLSNone,TLSVnc,TLSPlain,X509None,X509Vnc,X509Plain 198.51.100.10::5900
```

The subtype reading is the point: `VeNCrypt (19)` outer is not enough to
call the service authenticated *or* encrypted — `Plain` carries credentials
in the clear with no TLS, `TLSNone`/`X509None` encrypt the channel but
perform no client authentication, and the certificate-validation result
matters as much as the cipher. Record the selected subtype and cert verdict
from the verbose output, not the banner. Also sweep **5800-5801** while you
are there: the HTTP/Java viewer siblings can expose the same desktop with
their own (often weaker) gate.

**Evidence to capture (Phase 0):** the raw `RFB 003.00N` banner, the full offered security-type
list, the per-scheme negotiation transcript (stderr), the TLS/X.509 subtype and certificate verdict
where types 18/19 appear, and the desktop name from `vnc-title`/ServerInit. These are your baseline;
every later claim ("the server accepted None", "the proxy exposed the backend") diffs against them.

## Phase 1 — CVE-2006-2369 verify recipe (RealVNC 4.1.x Type-1 bypass)

NVD: RealVNC 4.1.1 (and products embedding it — AdderLink IP, Cisco CallManager era)
accepts a client-selected security Type 1 "None" **even when not offered**. Verify:
connect raw, read `RFB 003.008`, send `0x01` as the security-type choice; if the server
proceeds to SecurityResult/init instead of closing, it is vulnerable — capture the
transcript, do not hijack production sessions. Fixed in 4.1.2+; the pattern (client
picks an unoffered type) is worth re-testing on embedded forks that never took the patch.

**Preconditions & decision point:** a Type-2-only server (Phase 0 showed no `1` in the offered
list) is the interesting case — the bypass is only a finding if the server *did not* offer None but
accepts it anyway. If Phase 0 already showed `1`, there is nothing to bypass; you connect.

```text
# a non-vulnerable Type-2 server, forced to None, closes the connection:
$ vncviewer -Log '*:stderr:100' -SecurityTypes=None 198.51.100.10::5900
... CConn: Server supports RFB protocol version 3.8
... CConnection: Choosing security type None(1)
... main: End of stream / connection closed      # <- SECURE: server refused the unoffered type

# a CVE-2006-2369 build proceeds to SecurityResult(OK) and ServerInit:
... CConnection: Choosing security type None(1)
... CConn: Using pixel format ... / Desktop name "..."   # <- VULNERABLE: desktop handed over
```

**Evidence to capture:** the full negotiation transcript showing the offered types (no `1`) and the
server accepting `0x01` through to ServerInit, plus the product/version from Phase 0. Stop at the
desktop-name line — you have proved access; do not interact with the live session. Report the version
gate (RealVNC 4.1.1, fixed 4.1.2) and re-flag embedded forks separately.

## Phase 2 — Stored password decryption (observed chain)

VNC servers persist the DES-encrypted password; the storage uses the fixed VNC key, so
recovery = instant plaintext:

```text
Windows (TightVNC/RealVNC): HKCU\Software\TightVNC\Server / ORL\RealVNC "Password"
  → hex blob (e.g. 16 hex chars) in a .reg backup, config share, or backup exec dump
Linux: ~/.vnc/passwd (8 obfuscated bytes)
```

Observed: an SMB-accessible user folder held `VNC Install.reg` (registry export);
its `Password` value `6BCF2A4B6E5ACA0F` decrypted with one call — Metasploit's
`Rex::Proto::RFB::Cipher.decrypt ["6BCF2A4B6E5ACA0F"].pack('H*'), key` (the tooling
exists in metasploit-framework; the fixed key is public in RFB implementations). Then
`vncviewer 198.51.100.10:0` with the password.

**Preconditions:** any file-read primitive that reaches a VNC config — SMB share, backup dump,
`.reg` export, misconfigured web root, a traversal bug elsewhere, or a second-stage foothold. The
decryption is deterministic and offline; there is no server interaction until you connect.

Password-file locations and tooling (added 2026-11-13, rewritten from
HackTricks; paths verified against TigerVNC's vncviewer(1)): check the
legacy path **and** the XDG migration — current TigerVNC writes
`$XDG_CONFIG_HOME/tigervnc/passwd`, falling back to
`~/.config/tigervnc/passwd`, while older servers keep `~/.vnc/passwd`. The
standalone decryptor **vncpwd** (jeroennijhof) recovers the plaintext from
the legacy fixed-key DES format (`vncpwd <passwd-file>`; the Windows build
also enumerates stored VNC passwords in the registry and accepts raw or hex
blobs) — the no-Metasploit alternative to the Rex cipher call.

```text
# expected vncpwd output on a recovered legacy blob:
$ vncpwd ~/.vnc/passwd
Password: hunter8          # <- note: silently truncated to 8 chars at creation time
```

**Decision point:** a recovered password is only useful where the account reuses it. Map the
decrypted secret to the display(s) from Phase 0 before connecting, and prefer `-ViewOnly` for the
proof-of-access screenshot.

**Evidence to capture:** the source file and its access path (how a read primitive reached it — this
is the finding, not the DES weakness itself), the encrypted blob, the single decryption call, and a
redacted `-ViewOnly` connection confirming the password works. Do not store the plaintext in the
report body; reference it as recovered and redact.

## Phase 3 — Weak/default credentials and multi-display sweep

No lockout on most VNC daemons; per-display auth is independent. Sweep every open 590x
port with a viewer-driven or hydra-style list (`hydra -P vnc-passes.txt vnc://198.51.100.10:5901`).
Defaults seen in the wild: appliance docs' shipped passwords, blank on debug builds,
`password`/`vnc`/vendor names. Cross-protocol: hypervisor/IPMI consoles often expose the
same desktop via VNC on 5900 with the BMC's credentials (see [[ipmi]]).

**Preconditions & discipline:** the ≤8-char key cap (RFC 6143 §7.2.2) bounds your wordlist — generate
candidates ≤8 chars; longer entries are wasted because both ends truncate. "No lockout" is a reason for
*restraint*, not volume: a handful of candidates per display demonstrates the weakness; a credential
flood hammers a live daemon, fills logs, and risks locking out the real user on the few builds that do
throttle. Confirm the program permits credential testing before running `hydra` at all.

```bash
# low-volume, explicit list — NOT rockyou against a production console:
hydra -s 5901 -P vnc-short-passes.txt vnc://198.51.100.10
# expected: a hit prints the password; a miss is silent — do not escalate volume on a miss
```

**Decision point:** a run of 5901-590x ports is several distinct desktops (often several distinct
users). Enumerate and test each separately — a default on display `:3` is as good as one on `:0`. For
appliance/BMC targets, try the device's documented default and the BMC credential before any wordlist.

**Evidence to capture:** which display, which credential (redacted/referenced), and a `-ViewOnly`
screenshot proving the session. Note the absence of lockout as a severity amplifier in the report, not
as a license to brute-force.

## Phase 4 — On-path: crack the challenge, then the session

Capture a handshake: server sends 16-byte challenge, client returns DES(challenge,
pwd-key). RFC 6143 bounds the key to 8 password bytes — crack the pair offline
(hashtooling for DES-RFB, or metasploit's vnc_password capture modes). With base
security types the session itself is unencrypted: an on-path attacker watches the
framebuffer stream and injects pointer/keyboard events — treat any VNC over untrusted
transit as shared, and prefer finding the TLS-typed servers' creds instead.

**Preconditions & scope gate:** on-path capture requires an authorized observation position on a
segment you are permitted to tap. This is explicitly gated — do not assert a network position you were
not granted. Capture passively first; injection is a separate, higher-impact action that needs its own
sign-off.

```bash
# capture the VNC auth exchange for offline cracking (authorized segment only):
tcpdump -i eth0 -w vnc-auth.pcap 'tcp port 5900'
# in Wireshark: follow the TCP stream, extract the 16-byte challenge + 16-byte response
# crack offline — the key is the ≤8-byte password, DES-RFB keying
```

**MS-Logon II weak-crypto note (CVE-2026-7830, added 2026-12-03):** UltraVNC's legacy MS-Logon II
authentication (security types 16/17 territory) negotiates a **64-bit Diffie-Hellman** key seeded by a
weak PRNG. Per the advisory (through UltraVNC 1.8.2.2; CVSS 7.4), "a 64-bit DH key can be broken by
Pollard's rho algorithm in under one second on current hardware" — so an on-path observer of an MS-Logon
II handshake recovers the username *and* password, not merely a challenge-response pair to crack. MS-Logon
III (X25519 + AES-256-GCM) is unaffected. If Phase 0 showed Tight/Ultra auth, fingerprint which MS-Logon
version is in use: MS-Logon II on an observable segment is full credential disclosure.

**Decision point:** base types (2) unencrypted → the whole desktop stream is readable/injectable; report
the session-confidentiality failure even without cracking the password. TLS/X.509 types that *validate*
the cert → the on-path play is closed; pivot to stored-password (Phase 2) or default creds (Phase 3).

**Evidence to capture:** the pcap showing cleartext framebuffer data (or the MS-Logon II DH parameters),
the cracked/recovered credential referenced-not-printed, and an explicit statement of the authorized
capture position. Frame impact as "anyone on this segment sees and controls the desktop," the deployment
property the scanner cannot assert for you.

## Phase 5 — Client-side: hostile-server bugs against your viewer (CVE-2018-20022 class)

NVD: LibVNC/LibVNCServer before 0.9.12 (commit 2f5b2ad) — CWE-665 improper
initialization in **client** code reads stack memory (info disclosure; ASLR-bypass
partner for other bugs). Engagement angle: targets running stale vncviewer/LibVNC-based
tools can be fed a hostile "VNC server"; check installed versions before connecting your
own tooling to unknown servers, and flag stale embedded viewers on the target.

**The surface, restated:** the RFB *client* parses attacker-controlled bytes the instant it connects —
ServerInit (desktop name, pixel format), SecurityResult failure reasons, and every encoding handler. A
viewer pointed at a server you do not control is parsing hostile input. Two live engagement modes:
(1) **your own tooling** — do not connect a stale viewer to an unknown/untrusted server; fingerprint your
viewer first; and (2) **the target's viewers** — a stale embedded VNC client on the target is a finding,
and in a red-team frame a hostile server you stand up is the delivery vector.

Current-year viewer/client advisories that define this technique (all verified 2026-12-03):

| CVE | Component | Trigger from a malicious server | Impact / gate |
|---|---|---|---|
| CVE-2026-7838 | UltraVNC Viewer ≤ 1.8.2.2 | Integer overflow in the connection-failure *reason length*: `reasonLen+1` wraps `0xFFFFFFFF`→0, a 256-byte buffer is filled with a ~4 GiB copy | Heap OOB write → potential **RCE as the viewer user**; CVSS 8.8; malicious server *or* MITM |
| CVE-2026-7831 | UltraVNC Viewer ≤ 1.8.2.2 | Server advertises a **desktop name of length 2024** in ServerInit; off-by-one NUL write past a stack buffer | Stack corruption / crash (DoS on /GS builds); CVSS 7.5; UI (connecting) required |
| CVE-2026-32853 | LibVNCServer | Malicious server sends crafted **UltraZip** subrectangle header counts; `HandleUltraZipBPP()` reads past the heap buffer | OOB read → info disclosure / DoS; CVSS Red Hat 5.4 / NVD 8.1 (CWE-125) |
| CVE-2018-20022 | LibVNC/LibVNCServer < 0.9.12 | Improper initialization in client code | Stack-memory disclosure; ASLR-bypass partner |

**Technique:** fingerprint the viewer version before connecting anything to a server you do not own.

```bash
vncviewer --version                      # TigerVNC build/version on stderr
# Windows UltraVNC: Help -> About, or the vncviewer.exe file version
# grep installed packages / embedded binaries on the target for LibVNCServer < 0.9.12
```

**Decision point:** stale UltraVNC viewer (≤ 1.8.2.2) or LibVNCServer (< 0.9.12) on the target → a
hostile-server chain is credible; report the version gate and the connection path (what makes the viewer
reach an attacker-influenced server — a repeater, a "support" link, a notebook proxy). Your own tooling
stale → patch before touching unknown servers; a disclosure bug in *your* viewer leaks *your* process
memory.

**Evidence to capture:** the viewer product+version, the exact CVE and its version gate, and the realistic
path by which the target's viewer meets a server an attacker controls. If you demonstrate a crash in a lab,
capture it in an isolated environment — never crash a production operator's live viewer.

## Phase 6 — Front-ends, repeaters, and the real bind boundary (added 2026-11-13, expanded 2026-12-03)

Modern deployments wrap VNC in an authenticated front-end (web gateways,
per-user proxies, notebook/desktop services) — the attack is to skip the
gate and talk RFB to the backend directly. The pattern is real, not
theoretical: **CVE-2025-32428 / GHSA-vrq4-9hc3-cgp7** (jupyter-remote-desktop-proxy,
fixed 3.0.1; record verified via the CVE/GHSA entries) — the proxy was
designed around per-user Unix sockets from 3.0.0 on, but its TigerVNC
backend stayed reachable over the network (TurboVNC deployments were not
affected). Front-end authentication that the backend never enforces is the
finding.

Two checks, from two positions:

```bash
# on the host (any foothold): what did the wrapper ACTUALLY bind?
ss -ltnp '( sport >= :5800 and sport <= :5999 )'
# from the segment that should NOT have direct VNC access:
nmap -Pn -sV -p 5800-5999 198.51.100.10
```

```text
# the finding signal — a backend the compose file thought was "socket-only":
LISTEN 0 5 0.0.0.0:5901 0.0.0.0:*  users:(("Xtigervnc",pid=...))   # wildcard, not 127.0.0.1
# vs. the intended, non-reachable posture:
LISTEN 0 5 127.0.0.1:5901 127.0.0.1:*                              # loopback only
```

Treat a wrapper's "socket-only" or "authenticated proxy" claim as a
hypothesis: loopback-only, wildcard, container, and host-network listeners
have very different reachability, and container/bridge networking routinely
re-exposes what the compose file thought was private. Document the boundary
you actually connected through — backend RFB with no front-end auth is the
evidence.

### The UltraVNC Repeater as its own target (added 2026-12-03)

The repeater is the other front-end shape — a relay that brokers viewer↔server connections, and in
UltraVNC it ships an embedded HTTP admin server (default **TCP 80**). The 2026 cluster (through 1.8.2.2;
fix shipped in the subsequent 1.8.2.x line — Datto references 1.8.2.4) makes the repeater a pre-auth
target in its own right:

| CVE | Bug | Gate | Impact |
|---|---|---|---|
| CVE-2026-7840 | Global buffer overflow: a request URI ≥ ~1500 bytes overruns a 1000-byte header buffer **before any auth check** | pre-auth, network | Unauthenticated **RCE on the repeater host**; CVSS 9.8 |
| CVE-2026-7839 | Hard-coded default admin password (`adminadmi2`) on a fresh install with no `settings2.txt`; no rate-limit/lockout | pre-auth, network | Admin takeover of the repeater; CVSS 9.1 |
| CVE-2026-7829 | OOB write in the allow/deny rule parser (token into a 25/16-byte stack array) | post-auth (chains from -7839) | Code execution on the repeater host; CVSS 7.2 |

```bash
# fingerprint an UltraVNC repeater's admin surface (do NOT send an overflow at a live host):
curl -sI http://198.51.100.10/                 # embedded admin server banner on TCP 80
```

**Decision point:** a reachable repeater admin port → test the hardcoded-credential path first
(single authenticated request, non-destructive) before anything memory-corrupting; the overflow is a
crash-class action and stays in an authorized, isolated test only. A repeater listening on a segment it
should not reach is itself a reportable exposure.

### Web/Java viewer siblings (5800+N) and noVNC

The **5800+N** ports are the HTTP/Java viewer siblings (`5800 + display`); an auth-less web viewer
sidesteps RFB authentication entirely. noVNC has one historically instructive client bug — CVE-2017-18635
(fixed 0.6.2): a malicious VNC server injected HTML into the noVNC page because the status field was set via
`innerHTML`, i.e. a hostile *server* XSSing the *viewer's* browser. It is old (one line of context), but the
class — server-controlled strings rendered unescaped in a web console — recurs in cloud/OpenStack console
embeds that pin a stale noVNC.

**Evidence to capture (Phase 6):** the exact listener (`ss` line with address+port), the position you
connected from, the front-end's stated vs. actual boundary, and — for the repeater — the admin banner and
the version gate. The finding is always the boundary that did not hold, not the bytes.

## Phase 7 — Server-side configuration failure modes (added 2026-12-03)

VNC is a service, not a framework, so its "code-level" failures live in how the daemon is invoked and
bound. These config pairs are the ones worth grepping for in any accessible deployment (systemd units,
init scripts, `x11vnc`/`x0vncserver` command lines, container entrypoints).

**No authentication / no encryption on a network-bound server:**

```bash
# VULNERABLE — x11vnc with no password, bound to all interfaces, forever
x11vnc -display :0 -forever -nopw -rfbport 5900
#   -nopw: security type None; -rfbport without -localhost: reachable off-box = instant desktop

# SECURE — password + loopback-only + require a real security type; front with SSH/TLS
x11vnc -display :0 -localhost -rfbauth ~/.vnc/passwd -ssl SAVE -rfbport 5900
#   -localhost: only the SSH/TLS terminator on the box can reach it; -ssl: encrypted channel
```

**Viewer that accepts whatever the server offers (the None surprise):**

```bash
# VULNERABLE — no pinned scheme: a downgrading/hostile server can negotiate None silently
vncviewer 198.51.100.10::5900

# SECURE — pin the expected scheme so a None/downgrade attempt fails closed
vncviewer -SecurityTypes=VncAuth 198.51.100.10::5900          # or TLSVnc/X509Vnc where deployed
```

**Local exposure of a shared display (CVE-2026-34352 class):** TigerVNC's `x0vncserver` before 1.16.2
set incorrect permissions on `Image.cxx`, letting *other local users* on the same host observe or
manipulate the screen (CWE-732; fixed 1.16.2). The lesson for a config review: a display-sharing server
is a local privilege boundary too — a world-readable framebuffer resource is a finding even when the
network gate is sound.

```text
# VULNERABLE: x0vncserver < 1.16.2 — another local account reads/writes the shared screen
# SECURE:     x0vncserver >= 1.16.2, display resources owned/permissioned to the session user only
```

**Evidence to capture (Phase 7):** the exact invocation (unit file / command line), the bind address, the
negotiated security type, and the version where a version-gated bug (like CVE-2026-34352) applies. A
VULNERABLE invocation plus a proof-of-reachability (Phase 0/6) is the report.

## Noise and scope discipline — what NOT to do at volume

VNC hands you a live desktop; the failure modes of *testing* it are as serious as the bugs.

- **Do not interact with a live session.** Default to `-ViewOnly`; a proof-of-access screenshot is
  enough. Moving the mouse or typing on a production desktop is a visible, disruptive action — gate it
  explicitly.
- **Do not kick existing connections.** Use `-Shared` so you join rather than evict; a non-shared connect
  can disconnect the real user mid-work.
- **Do not credential-flood.** "No lockout" invites restraint, not a `rockyou` run — a handful of ≤8-char
  candidates per display demonstrates weak auth; volume just fills logs and risks the few throttling builds.
- **Do not fire memory-corruption payloads at live hosts.** The repeater/viewer overflow CVEs are
  crash-class; demonstrate them in an isolated lab, report the version gate against production.
- **Do not assume an on-path position you were not granted.** Passive capture and especially event
  injection need their own authorization; state the position explicitly.
- **Do not port-scan a backend network from an SSRF/foothold beyond the agreed scope.** One targeted
  reachability check per hypothesis, not a sweep.

## Verified CVE quick table

Weighted to current-year advisories that define a live technique; older entries are one-line context only.
Verify affected/fixed ranges against the primary advisory for the exact build in front of you.

| Software | CVE | Side | Problem | Fixed |
|---|---|---|---|---|
| UltraVNC Viewer | CVE-2026-7838 | client | Integer overflow → heap OOB write on the connection-failure reason length; malicious server or MITM → potential RCE as the viewer user (CVSS 8.8) | 1.8.2.x (> 1.8.2.2) |
| UltraVNC Viewer | CVE-2026-7831 | client | Off-by-one NUL write: a ServerInit desktop name of length 2024 overruns a stack buffer → crash/corruption (CVSS 7.5) | 1.8.2.x (> 1.8.2.2) |
| LibVNCServer (viewer path) | CVE-2026-32853 | client | `HandleUltraZipBPP()` heap OOB read from crafted UltraZip subrectangle counts → info disclosure/DoS (Red Hat 5.4 / NVD 8.1) | per distro; track upstream |
| UltraVNC Repeater | CVE-2026-7840 | server | Pre-auth global buffer overflow via a long HTTP URI to the admin server (default TCP 80) → unauthenticated RCE on the repeater host (CVSS 9.8) | 1.8.2.x (> 1.8.2.2) |
| UltraVNC Repeater | CVE-2026-7839 | server | Hard-coded default admin password (`adminadmi2`) on a fresh install; no lockout (CVSS 9.1) | 1.8.2.x (> 1.8.2.2) |
| UltraVNC Repeater | CVE-2026-7829 | server | Post-auth OOB write in the allow/deny rule parser → code execution (chains from -7839; CVSS 7.2) | 1.8.2.x (> 1.8.2.2) |
| UltraVNC MS-Logon II | CVE-2026-7830 | on-path | 64-bit DH + weak PRNG → an observer recovers username+password in under a second; use MS-Logon III (CVSS 7.4) | 1.8.2.x (> 1.8.2.2) |
| TigerVNC x0vncserver | CVE-2026-34352 | local | `Image.cxx` incorrect permissions → other local users observe/manipulate the shared screen (CWE-732) | 1.16.2 |
| jupyter-remote-desktop-proxy | CVE-2025-32428 | front-end | TigerVNC backend reachable over the network despite the per-user-socket design → front-end auth bypass | 3.0.1 |
| LibVNC/LibVNCServer | CVE-2018-20022 | client | Improper initialization in client code → stack-memory disclosure (one-line context) | 0.9.12 |
| RealVNC 4.1.1 | CVE-2006-2369 | server | Client-selected security Type 1 "None" accepted when not offered → auth bypass (one-line context) | 4.1.2 |
| noVNC | CVE-2017-18635 | client (web) | Status field set via `innerHTML` → a malicious server XSSes the viewer's browser (one-line context) | 0.6.2 |

## Coverage closeout — falsifiable claims

Frame coverage as claims you actively tried to *disprove*. A claim you attacked and could not break is
evidence; a ticked checklist is not. For each, record the method, the inputs, the result, and the boundary
you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The server accepts "no authentication" | every forced `-SecurityTypes=None` connection is refused before ServerInit (Phase 0/1) |
| A client-selected unoffered type is accepted (CVE-2006-2369) | forcing None on a Type-2-only server closes the stream, not reaches ServerInit (Phase 1) |
| A stored password is recoverable to plaintext | no file-read primitive reaches a VNC config/registry/`passwd` blob (Phase 2) |
| A display answers to a weak/default/≤8-char credential | a small authorized candidate list fails on every open 590x port (Phase 3) |
| The session (or MS-Logon II handshake) is readable on-path | the negotiated type is TLS/X.509 with a *validated* cert, or MS-Logon III, on every observable segment (Phase 4) |
| A hostile server can corrupt the connecting viewer | viewer builds are patched past the Phase-5 gates (UltraVNC > 1.8.2.2, LibVNCServer ≥ 0.9.12) |
| The backend RFB is reachable past its front-end/repeater | every 580x/590x listener is loopback/socket-bound or the proxy auth is actually enforced (Phase 6) |
| A local user can read the shared framebuffer | `x0vncserver` ≥ 1.16.2 and display resources are permissioned to the session user (Phase 7) |

The claim you can rarely close from outside: **session confidentiality when VNC rides untrusted transit in a
base security type.** Name it as a deployment requirement (tunnel it, or use a validated TLS/X.509 type) — a
property of the deployment, not something the application asserts for you.

## Command quick reference

```bash
nmap -sV --script vnc-info,vnc-title -p 5900-5910 TARGET
vncviewer TARGET:0 -SecurityTypes VncAuth    # force the auth type explicitly (avoid None surprises)
vncviewer -Log '*:stderr:100' -Shared -ViewOnly -SecurityTypes=None TARGET::5900  # confirm None, no input
hydra -P wordlist vnc://TARGET:5900          # low volume, ≤8-char list, authorized only
vncpwd ~/.vnc/passwd                         # decrypt a recovered legacy password blob (no Metasploit)
ss -ltnp '( sport >= :5800 and sport <= :5999 )'   # what the host ACTUALLY bound (Phase 6)
tcpdump -i eth0 -w vnc-auth.pcap 'tcp port 5900'   # authorized capture position only (Phase 4)
```

## Tool mapping (prose)

nmap vnc-info/vnc-title scripts for posture and titles; vncviewer (TigerVNC/RealVNC
clients) for session access; hydra for credential attacks; Metasploit's
vnc_login/vnc_password tooling and Rex RFB cipher for stored-password decryption
(observed in Phase 2); vncpwd for the Metasploit-free decryption path; Wireshark/tcpdump for
handshake and session capture; `ss`/`nmap` for the bind-boundary and repeater checks of Phase 6.
Tools vault owns per-tool pages.

## References

Primary and authoritative sources consulted for this methodology (enrichment pass 2, 2026-12-03):

- RFC 6143, The Remote Framebuffer Protocol (RFB 3.8), §7.2.2 VNC Authentication — https://www.rfc-editor.org/rfc/rfc6143
- NVD, CVE-2006-2369 (RealVNC 4.1.1 Type-1 None bypass) — https://nvd.nist.gov/vuln/detail/CVE-2006-2369
- NVD, CVE-2018-20022 (LibVNC/LibVNCServer client improper initialization) — https://nvd.nist.gov/vuln/detail/CVE-2018-20022
- Red Hat, CVE-2026-32853 (LibVNCServer UltraZip `HandleUltraZipBPP()` heap OOB read) — https://access.redhat.com/security/cve/CVE-2026-32853
- CIRCL, CVE-2026-7831 (UltraVNC Viewer ServerInit off-by-one) — https://cve.circl.lu/cve/CVE-2026-7831
- CIRCL, CVE-2026-7838 (UltraVNC Viewer connection-failure integer→heap overflow) — https://cve.circl.lu/cve/CVE-2026-7838
- CIRCL, CVE-2026-7840 (UltraVNC Repeater pre-auth buffer overflow) — https://cve.circl.lu/cve/CVE-2026-7840
- CIRCL, CVE-2026-7839 (UltraVNC Repeater hardcoded admin password) — https://cve.circl.lu/cve/CVE-2026-7839
- CIRCL, CVE-2026-7829 (UltraVNC Repeater allow/deny parser OOB write) — https://cve.circl.lu/cve/CVE-2026-7829
- CIRCL, CVE-2026-7830 (UltraVNC MS-Logon II weak DH / PRNG) — https://cve.circl.lu/cve/CVE-2026-7830
- Datto, UltraVNC CVE applicability (fix line 1.8.2.4) — https://rmm.datto.com/help/de/Content/Troubleshooting/Agent/UltraVNCCVE.htm
- CIRCL, CVE-2026-34352 (TigerVNC x0vncserver `Image.cxx` permissions, fixed 1.16.2) — https://cve.circl.lu/cve/CVE-2026-34352
- NVD / Miggo, CVE-2025-32428 (jupyter-remote-desktop-proxy network-reachable TigerVNC backend) — https://www.miggo.io/vulnerability-database/cve/CVE-2025-32428
- Shielder, exploiting noVNC XSS CVE-2017-18635 in OpenStack (status-field `innerHTML`, fixed 0.6.2) — https://www.shielder.com/blog/2019/10/exploiting-an-old-novnc-xss-cve-2017-18635-in-openstack/
- TigerVNC vncviewer(1) man page — `-SecurityTypes`, `-ViewOnly`, `-Shared`, XDG `passwd` path (verified enrichment pass 1)
