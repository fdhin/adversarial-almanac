---
technology: "TFTP"
kind: bug-bounty-methodology
audience: ai-agent
family: network-services
version: 1.1
source: "evidence-grounded field methodology; 2026-12-03 enrichment pass to the FastAPI standard"
last-refresh: 2026-12-03
provenance: "evidence-grounded on 1 full chain + 1 detection sighting (command-context gate 2026-11-12): full chain — 69/udp open 'SolarWinds Free tftpd', nc -u verification, tftp client 'get /windows/system32/eula.txt' (absolute-path read), 'binary' mode, 'put update.exe /windows/system32/update.exe' and 'put telemetry.mof /windows/system32/wbem/mof/telemetry.mof' (msfvenom meterpreter EXE + WBEM MOF -> WMI auto-compile -> SYSTEM); sighting — '69/udp open|filtered tftp' in nmap only (real chain via SNMP). Upstream: RFC 1350 (RRQ/WRQ/DATA/ACK/ERROR formats, 512-byte blocks, error codes 0-7, no auth/no listing); nmap tftp-enum NSE docs (built-in 255-entry list + generated A.B.C.X-confg; filelist arg; reimplementation of tftptheft) and nmap's nselib/data/tftplist.txt contents; tftpd-hpa tftpd(8) (--create existing-files-only default, world-rw created files, --ro, --max-upload/RFC 2349 tsize, -s chroot); metasploit auxiliary/scanner/tftp/tftpbrute.rb existence. Thin unit, first-class per standing rule. Companion overview: [[tftp|TFTP]]. Phase 6 additions: rewritten from HackTricks (hacktricks/src/network-services-pentesting/69-udp-tftp.md), CC BY-NC 4.0, accessed 2026-11-13 — tftp_transfer_util verified in the metasploit repo, tftpy API verified against its source. CORRECTION (2026-12-03): the earlier pass recorded the Erlang/OTP TFTP traversal advisory GHSA-hmrc-prh3-rpvp as 'verified ABSENT / phantom' — that is wrong. It is REAL: CVE-2026-21620, GHSA-hmrc-prh3-rpvp (published 2026-02-20), confirmed this pass against the GitHub Security Advisory, OSV (EEF-CVE-2026-21620), MITRE CVE record, the Erlang OTP 26.2.5.17 release announcement, and Debian/Ubuntu/SUSE/Red Hat trackers; now carried as a live technique (root_dir path traversal). 2026-12-03 enrichment consulted: RFC 1350 + RFC 2347/2348/2349; Debian in.tftpd(8) manpage (tftpd-hpa --secure/--create/--permissive defaults re-verified); CVE-2026-21620/GHSA-hmrc-prh3-rpvp; CVE-2026-93006 (dnsmasq TFTP get_block() UAF, Red Hat); CVE-2026-30817 (TP-Link Archer AX53 dnsmasq TFTP GET read, Talos); CVE-2025-53880 (SUSE tftpsync); CVE-2025-49162 (Arris VIP1113); CVE-2009-1730 (NetDecision, one-line legacy context)."
---

# TFTP bug bounty methodology

Target model: a TFTP daemon on UDP/69 — network-device config store, VoIP/printer/ICS provisioning root, PXE boot
dir, or a stray Windows freeware tftpd. No authentication exists in the protocol; the daemon's root discipline and
write policy are the only boundaries. Reads are generally safe; WRQs change state and MOF/config writes weaponize
consumer systems — explicit authorization for every write.

## Triage table

| Surface | Gate | Pre-auth? | Payoff |
|---|---|---|---|
| UDP/69 liveness | answers RRQ | yes | Service confirmed beyond open|filtered — Info |
| Dictionary enumeration (tftp-enum) | any read rights | yes | Configs/firmware/provisioning files — Medium/High |
| Absolute/traversal reads | no chroot (freeware daemons) | yes | Whole-filesystem read — Critical |
| WRQ write probing | daemon upload policy | yes | Error-2 = fenced; ACK 0 = write primitive — gate |
| Firmware/config substitution | write into a boot/pulled path | yes | Persistent device/system compromise — Critical |
| TFTP as exfil channel | attacker-side tftpd with uploads | n/a | Blended UDP exfil/pivot — High (impact) |

Work the rows top-down on a fresh target: liveness → enumeration → read reach → write policy → weaponization. Rows 1–3 are
pre-auth and low-noise (reads are the protocol working as designed); row 4 onward changes target state and needs written
authorization per target. **Reads are reconnaissance; every WRQ is an action.** See *Noise and scope discipline* before you
send a single write.

## Phase 0 — Detect (UDP reality check)

```bash
nmap -sU -p 69 -sV 198.51.100.40
# 69/udp open  tftp  SolarWinds Free tftpd      (or: tftpd-hpa / atftpd banners, or open|filtered)
```

UDP scans overstate certainty: `open|filtered` (the observed sighting state) means no answer — resolve it with a real
request. The observed verification is the template:

```bash
printf '\x00\x01eula.txt\x00octet\x00' | timeout 5 nc -u 198.51.100.40 69 | xxd | head
# opcode \x00\x01 = RRQ; any DATA (\x00\x03) back = live; ICMP port-unreachable or silence = filtered
```

Note the banner tells you the *class* of daemon: tftpd-hpa/atftpd on Linux (expect chroot + upload policy),
SolarWinds-class freeware on Windows (historically no chroot — Phase 2 escalation likely), dnsmasq's built-in TFTP on
routers/IoT (GET-reachable filesystem on some firmware — CVE-2026-30817 class), or an Erlang/OTP `tftp`/`inets` service
(root_dir traversal, CVE-2026-21620 — see Phase 6/CVE table).

**Decision point.** Three outcomes, three next moves: DATA (`\x00\x03`) back → live, go to Phase 1. ERROR (`\x00\x05`)
back → live and answering, go to Phase 1 (an ERROR is still a response). Silence or ICMP port-unreachable → either filtered
or genuinely closed; *do not* conclude "no service" from a UDP scan alone — one unanswered RRQ is not proof. **Evidence to
capture:** the raw hex of the first response packet (the opcode byte pair is the proof of life), the `-sV` banner string,
and the source port the server answered from (a *new* high port confirms real TFTP semantics and tells you what a
69-only firewall will later break).

## Phase 1 — Dictionary enumeration

```bash
nmap -sU -p 69 --script tftp-enum 198.51.100.40
# | tftp-enum:
# |_  bootrom.ld
nmap -sU -p 69 --script tftp-enum --script-args tftp-enum.filelist=custom.txt 198.51.100.40
```

tftp-enum (discovery/intrusive) probes the built-in 255-entry list plus per-target Cisco config names
(`A.B.C.X-confg` for every X in 0..255 against target A.B.C.D). Build custom lists from the target's identity,
mirroring the built-in list's classes:

- **Network device configs**: `admin-confg`, `backup-config`, `boot-config`, `<hostname>-confg`, `cisco-confg`,
  `startup-config`, `running-config`, `<A.B.C.X>-confg` (per nmap's generated pattern).
- **VoIP provisioning**: `OS79XX.TXT`, `P003-08-x-00.bin`/`P0S3-*` loads, `SEP<MAC>.cnf.xml`, `{mac}.cfg`,
  `000000000000.cfg`, `000000000000-directory.xml`, `46xxsettings.txt`.
- **Firmware/boot**: `bootrom.ld`, `CFE.bin`, `TEImage.bin`/`TECfg.bin`, `*.bin` loads, `kickstart`/`image` names.
- **Traversal probe** (the built-in list ships one — `..\..\..\..\..\..\..\boot.ini`): on Windows daemons test
  `../../` forms and absolute paths (`/windows/system32/...`); on chrooted daemons expect error 1/2.

For deeper name-hunting, metasploit carries auxiliary/scanner/tftp/tftpbrute (same dictionary principle); a
sniffed legitimate RRQ from the wire (a phone booting, a router saving) is worth more than any wordlist.

**Evidence to capture:** the exact list of names that returned DATA vs ERROR 1 (file-not-found) vs ERROR 2 (access
violation) — that three-way split is your whole enumeration result, and it also fingerprints the chroot (a path that
yields ERROR 2 where a sibling yields ERROR 1 means the daemon resolved the path and *refused* it). Keep the probe scoped
to names the target's identity justifies; the generated `A.B.C.X-confg` sweep is 256 probes per class — run it once, record
the hits, and do not loop it. Each recovered file is reportable data on its own (configs → credentials, firmware →
versions, provisioning files → internal topology), so hash and timestamp everything you pull.

## Phase 2 — Read primitive and its reach

```bash
tftp 198.51.100.40
tftp> binary                     # octet mode — always, for anything non-text
tftp> get eula.txt
tftp> get /windows/system32/eula.txt      # absolute path — worked verbatim on the observed SolarWinds box
Received 41543 bytes in 8.8 seconds
```

Findings discipline: file-not-found is ERROR 1, access violation is ERROR 2 — record which you get per path class;
ERROR 2 on `../` forms means a chroot boundary, ERROR 1 means the path resolved and missed. Everything recovered is
reportable data: device configs → enable/WiFi/SIP credentials; firmware → version identification; provisioning
files → internal hostnames and VLANs. `octet` mode for binaries, `netascii` only for text, or you corrupt files
silently.

**Traversal/absolute-read decision matrix** — walk these path classes in order and read the oracle:

| Path sent | ERROR 1 | ERROR 2 | DATA returned |
|---|---|---|---|
| `eula.txt` (bare, in-root) | name missing | file not o+r (non-`--permissive` daemon) | baseline read works |
| `/windows/system32/...` (absolute) | resolved, missing | absolute denied | **no chroot — whole-FS read (freeware class)** |
| `../../../../etc/passwd` | traversal normalized away then missed | **chroot/root_dir fence held** | **traversal escapes the root (CVE-2026-21620 / NetDecision class)** |
| `A.B.C.X-confg` (per-target) | that index unused | present but fenced | **device config — pivot fuel** |

A single DATA on the absolute or traversal row is a Critical read primitive; capture the returned bytes (or just the first
block + total length if the file is large/sensitive — you need proof, not the whole file). The Erlang/OTP `root_dir`
bug (Phase 6) is the modern incarnation of the traversal row: the server concatenates your filename onto its serving
directory with no `../` check, so the same `../`-prefixed RRQ reads outside it (and a WRQ *writes* outside it) as the VM's
OS user, no auth. **Evidence to capture:** the exact path string, the opcode/error-code of the response, and for a
successful read the file length + a hash — never exfiltrate more than the proof needs.

## Phase 3 — Write probing (WRQ policy oracle)

```bash
tftp> put test.txt newname.txt     # WRQ for a NEW filename
# ERROR 2 "Access violation"  -> tftpd-hpa default: existing files only (or --ro)
# ACK 0                        -> --create (or freeware): the write primitive exists
tftp> put test.txt existing.cfg    # overwrite attempt — default tftpd-hpa allows overwrites of existing files
```

Read the daemon's flags when you can see process lines (`ps`/service config on a foothold): `-c/--create` creates
new files **world-read-writable** unless `--umask`/`--permissive` were set (re-verified against the Debian in.tftpd(8)
manual: without `--create` the daemon accepts uploads *only of files that already exist*, and the created-file umask is
zero — world read/write — unless `--permissive` inherits the invoking process's umask); `--ro` denies all WRQs;
`--max-upload N` enforces a size cap via the RFC 2349 tsize option; `-s DIR` is the chroot fence (requires starting as
root). Every WRQ you send alters the target — probe with a single small file and clean up.

**Decision point / evidence.** ACK 0 to a *new* filename → the write primitive exists (go to Phase 4 only under written
authorization). ERROR 2 to a new name but ACK 0 to an *existing* name → tftpd-hpa default (existing-files-only): you can
still *overwrite*, which is the dangerous case for a consumer directory. ERROR 2 to both → `--ro` or a locked daemon.
Capture: the filename you wrote, the ACK/ERROR response, the created file's resulting permissions if you can later read
them back, and the cleanup confirmation. There is no TFTP delete (Phase 6) — name your canary unmistakably (e.g.
`zz-authz-probe-<date>.txt`) and arrange removal with the asset owner *before* you write it.

## Phase 4 — Weaponization (the observed chain, generalized)

With a write primitive, the payoff is the consumer of the directory:

1. **Windows + whole-filesystem write (observed chain, verbatim)**: `binary` mode; PUT a meterpreter EXE to
   `/windows/system32/update.exe`, then PUT a MOF to `/windows/system32/wbem/mof/telemetry.mof` — WMI's MOF
   auto-compiler executes it as SYSTEM. The 250 KB EXE crawled over lock-step 512-byte blocks (~2 KB/s in the
   observed evidence) — size payloads for patience.
2. **Firmware substitution**: overwrite a phone/printer/ICS firmware load the device pulls at boot
   (`OS79XX.TXT` pointing at images, `*.bin` staging) — persistent device-level code execution, no disk
   artifacts on any server.
3. **Config poisoning**: rewrite a provisioning file (`{mac}.cfg`, `46xxsettings.txt`) to point devices at your
   SIP/log/syslog host — credential capture from booting phones.
4. **PXE boot dirs**: replace a boot image or menu file — next deployment boots your code.

## Phase 5 — TFTP as exfil / pivot

Outbound blend: stand up your own tftpd with uploads enabled (tftpd-hpa `--create`, or atftpd `--daemon`) and WRQ
staged files to it from the target segment — UDP, tiny, and indistinguishable from provisioning on OT/print
networks. Pivot form: a readable device config (`A.B.C.X-confg`, SNMP-backed estate maps — see [[snmp]]) yields
the next layer of credentials; a read-write PXE root yields the next subnet. Report exposure either way: an
unauthenticated, unencrypted file service reachable beyond its management VLAN is a finding on its own.

## Phase 6 — Client tooling and protocol notes (upstream additions, 2026-11-13)

- **Metasploit transfer utility**: `auxiliary/admin/tftp/tftp_transfer_util` wraps the
  same GET/PUT against a target (set `RHOSTS`, `REMOTE_FILENAME`, action Download/Upload)
  — handy when you want the transfer logged in the msf session rather than a shell.
- **Scripted exact-name transfers**: the Python tftpy library drives RRQ/WRQ directly
  (`TftpClient("<host>", 69)` then `client.download("<remote>", "<local>")` /
  `client.upload(...)`), which beats interactive clients when walking a long candidate
  list of exact pathnames.
- **Error codes beyond the oracle pair**: the Phase 2/3 oracle rests on ERROR 1 vs 2, but
  two more RFC 1350 codes carry signal — ERROR 6 "file already exists" answers a WRQ for
  a name that is taken (confirms the name without reading it), and ERROR 5 "unknown
  transfer ID" typically means a firewall or NAT broke the negotiated flow mid-transfer.
- **Mid-transfer failure diagnosis**: when 69/udp answers but every transfer stalls,
  capture all UDP to the host (`tcpdump -ni any 'udp and host <target>'`) and check
  whether the negotiated server-source-port flow is being dropped — the classic
  allow-69-only firewall mistake.
- **There is no delete request**: TFTP cannot remove a file it wrote; whatever you PUT
  stays until someone cleans it up, so probe with one small canary and plan cleanup with
  the owner from the start.
- **Shodan**: `port:69` surfaces internet-exposed daemons (expect ISP/IoT provisioning
  boxes and forgotten print servers).

  *Correction to the prior pass (2026-12-03):* an earlier enrichment recorded the
  Erlang/OTP TFTP advisory GHSA-hmrc-prh3-rpvp as a "phantom" that did not exist upstream.
  **That was wrong — it is real and live.** GHSA-hmrc-prh3-rpvp = **CVE-2026-21620**,
  published 2026-02-20, confirmed this pass against the GitHub Security Advisory, OSV
  (EEF-CVE-2026-21620), the MITRE CVE record, the OTP 26.2.5.17 release announcement, and
  Debian/Ubuntu/SUSE/Red Hat trackers. The bug: when an Erlang/OTP `tftp`/`inets` server
  is configured with the `{root_dir, Dir}` callback option, filenames are concatenated onto
  `Dir` with **no `../` normalization**, so a path-traversal RRQ reads — and a WRQ *writes* —
  outside the root as the OS user running the Erlang VM, **with no authentication**. Affected
  from OTP 17.0; fixed in OTP 26.2.5.17 / 27.3.4.8 / 28.3.2 (tftp app 1.1.1.1 / 1.2.2.1 /
  1.2.4). It scores low on CVSS (2.3) only because it is gated on the operator having set
  `root_dir` under the wrong assumption that it fences the daemon — but where that condition
  holds it is a pre-auth read/write-anywhere primitive. Test it with the Phase 2 traversal
  rows; the general lesson (any TFTP server that path-joins the client filename without
  canonicalizing is the same bug) is the point, not the one CVE.

## Server-side failure modes (VULNERABLE / SECURE)

TFTP's security is daemon behavior, so the code-level bugs live in the server's path handling and write policy. Two pairs
cover almost every finding above; use them to recognize the shape on a foothold and to write accurate remediation.

**Path resolution — the traversal/absolute-read class (CVE-2026-21620, NetDecision, freeware tftpd).** The whole bug is
joining the client-supplied filename onto a serving root without normalizing it:

```python
# VULNERABLE — filename concatenated onto the root, no normalization (the CVE-2026-21620 shape)
full = root_dir + "/" + request.filename          # "../../etc/shadow" or "/windows/system32/..." escapes root_dir
return open(full, mode)                             # RRQ reads it; WRQ writes it — no auth, ever

# SECURE — canonicalize first, then prove the result stays under the root
import os
base = os.path.realpath(root_dir)
full = os.path.realpath(os.path.join(base, request.filename))
if not (full == base or full.startswith(base + os.sep)):
    return send_error(2, "Access violation")        # ERROR 2 on any escape
# defense in depth: chroot the daemon (tftpd-hpa -s), drop privileges, reject absolute paths outright
```

**Write policy — the fence that turns a file service into code execution.** A WRQ is file upload; the *directory it lands
in* decides whether it is also code execution (PXE, firmware staging, Windows `wbem\mof`):

```python
# VULNERABLE — any WRQ accepted, new files created world-writable, no size cap
def on_wrq(name):
    return open(os.path.join(root, name), "wb")     # no existing-file gate, no umask, no tsize check

# SECURE — writes off unless required; if required, existing-files-only + strict umask + size cap
def on_wrq(name):
    if read_only:                 return send_error(2)              # tftpd-hpa --ro / Erlang {reject, write}
    if not create and not exists(os.path.join(root, name)):
                                  return send_error(1)              # default: upload only pre-existing files
    os.umask(0o077)                                                 # not world-rw (the --permissive default is world-rw)
    enforce_tsize_cap(max_upload)                                   # RFC 2349 tsize, like tftpd-hpa --max-upload
    return open(os.path.join(root, name), "wb")
```

On a black-box target you infer which branch the daemon took from the Phase 2/3 error oracle; on a foothold you read the
flags directly. Either way, the remediation sentence is the same: *chroot + reject-writes-by-default + canonicalize the
filename*, and no serving root should overlap a directory whose contents are auto-executed.

## Verified CVE quick table (current-year weighted)

Techniques above are the product; this table exists so a banner or version pin turns into a check. Everything is verified
against primary advisories (see References); pre-~1-year entries get one line of context only.

| Server / stack | CVE | Technique it enables | Fixed |
|---|---|---|---|
| Erlang/OTP `tftp`/`inets` (`root_dir` set) | **CVE-2026-21620** (GHSA-hmrc-prh3-rpvp) | Pre-auth path-traversal RRQ **read** and WRQ **write** outside the root as the VM user — no `../` check on the joined filename | OTP 26.2.5.17 / 27.3.4.8 / 28.3.2; tftp 1.1.1.1 / 1.2.2.1 / 1.2.4 |
| dnsmasq (`--enable-tftp`) | **CVE-2026-93006** | Use-after-free / cache-key confusion in the TFTP prefetch `get_block()` path — a later client is served **another client's file bytes** (cross-request content disclosure) | no upstream fix yet; mitigate with `--tftp-interface=` or disable TFTP |
| TP-Link Archer AX53 (dnsmasq TFTP) | **CVE-2026-30817** | TFTP **GET** reads most of the device filesystem given a known path (no PUT) — embodied arbitrary-read class on IoT firmware | vendor firmware |
| SUSE `tftpsync` add/delete scripts | CVE-2025-53880 | `../` traversal in sync scripts → **write/delete** arbitrary files as `wwwrun` from an adjacent host (CVSS 8.7) | distro update |
| Arris VIP1113 | CVE-2025-49162 | TFTP filename handling allows **file overwrite** (local/provisioning-network position) | vendor firmware |
| Windows freeware tftpd class (e.g. NetMechanica NetDecision 4.2) | CVE-2009-1730 | *Legacy context:* the archetypal no-chroot freeware shape — `../` in GET/PUT reads or writes anywhere. Still the mental model for the SolarWinds-class boxes in the evidence base | vendor |

The two 2026 dnsmasq rows are the live ones to weight: `--enable-tftp` is common on consumer routers and PXE appliances,
and CVE-2026-93006 needs *no traversal and no write* — just two sequential GETs that come back with each other's contents,
which is also the cleanest single-request PoC on the table. Audit the *deployed* firmware/package version, not the vendor's
changelog: embedded images pin stale dnsmasq and OTP builds for years.

## Noise and scope discipline (what NOT to do at volume)

TFTP is quiet by design, which makes it easy to be careless with. Hold these lines:

- **Reads are recon; writes are actions.** Dictionary enumeration and reads are pre-auth and low-impact, but they are not
  free — scope name lists to the target's identity rather than blasting a merged 60k-entry wordlist. The generated
  `A.B.C.X-confg` sweep is 256+ probes per class: one pass, capture hits, stop.
- **One canary per write.** Every WRQ changes state and **TFTP has no delete** — you cannot clean up over the protocol.
  Write a single, obviously-named probe file, under written authorization, with owner-side cleanup arranged in advance.
  Never iterate writes to "map" the writable tree.
- **No flooding, no parser fuzzing of UDP/69 without explicit, monitored authorization.** Old daemons crash on malformed
  requests (the dnsmasq NULL-deref / heap-overflow lineage, CVE-2009-2957/2958) and the UAF in CVE-2026-93006 is a
  memory-corruption bug — volume here risks a denial of service, not a finding.
- **Weaponization is the most sensitive action in the engagement.** MOF-into-`wbem\mof`, firmware substitution, PXE boot
  replacement and config poisoning (Phase 4) all execute code on consumers of the directory. Each is explicitly gated on
  written, target-specific authorization; demonstrate the *write primitive* (Phase 3 canary) and describe the chain rather
  than detonating it, unless the ROE say otherwise.
- **Don't exfiltrate more than the proof needs.** A first block plus total length proves a readable sensitive file; you do
  not need to pull a 50 MB firmware image to report the read.

## Coverage closeout — falsifiable claims

Know when you are done, and defend it as claims you *tried to disprove and could not* — not a ticked checklist. For each,
record the method, the exact paths/names, the oracle response, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| UDP/69 is a live TFTP service (beyond `open\|filtered`) | a well-formed RRQ returns neither DATA nor ERROR (truly filtered/closed) |
| A pre-auth reader can pull config/firmware/provisioning data | every dictionary name and every sniffed name returns ERROR 1/2 — nothing readable |
| The daemon serves outside its intended root | every `../`, absolute-path, and `root_dir`-escape RRQ returns ERROR 2 (chroot/canonicalization holds) |
| A pre-auth write primitive exists | WRQ for a new name returns ERROR 2 (existing-files-only or `--ro`) *and* overwrite of an existing name is refused |
| A write can reach a consumer directory | no writable path intersects any PXE/firmware/`wbem\mof`/auto-compile directory |
| Two clients can leak each other's reads (dnsmasq prefetch) | sequential GETs from distinct clients never return another file's bytes (CVE-2026-93006 negative) |
| The service is reachable beyond its management VLAN | UDP/69 is unreachable from every segment outside provisioning/management |

The claim you can rarely close from the outside: whether the daemon actually chroots. Absent a foothold you *infer* it from
the error oracle (ERROR 2 on escapes) — you do not prove it. Name that as a residual, and recommend the chroot/`root_dir`
+ canonicalization fix as a customer-side requirement rather than asserting the fence exists.

## Tool reference (prose)

nmap with the tftp-enum NSE for dictionary enumeration; netcat for raw opcode probes; the stock tftp client
(binary mode, get/put); metasploit's tftpbrute scanner and msfvenom for the payload side of the MOF chain; a
tftpd-hpa/atftpd instance on your host as the exfil listener.

## References

Primary sources consulted for this methodology (protocol, server defaults, and the verified advisories above):

- RFC 1350 — The TFTP Protocol (Revision 2), STD 33 — https://www.rfc-editor.org/rfc/rfc1350 (opcodes, 512-byte lock-step, error codes 0–7, "no directory listing / no user authentication")
- RFC 2347 / 2348 / 2349 — TFTP option extension, blksize, timeout+tsize — https://www.rfc-editor.org/rfc/rfc2349
- tftpd-hpa `in.tftpd(8)` manual (Debian) — https://dyn.manpages.debian.org/unstable/tftpd-hpa/in.tftpd.8.en.html (`--create`/`--permissive`/`--secure` defaults; existing-files-only upload policy; world-rw created-file umask; `--max-upload` tsize cap)
- CVE-2026-21620 / GHSA-hmrc-prh3-rpvp — Erlang/OTP TFTP path traversal (`root_dir`) — https://github.com/erlang/otp/security/advisories/GHSA-hmrc-prh3-rpvp and https://osv.dev/vulnerability/EEF-CVE-2026-21620
- Erlang/OTP 26.2.5.17 release announcement (fix OTP-19981) — https://erlang.org/pipermail/erlang-announce/2026-February/000338.html
- CVE-2026-93006 — dnsmasq TFTP `get_block()` use-after-free / cross-client content disclosure — https://access.redhat.com/security/cve/CVE-2026-93006
- CVE-2026-30817 — TP-Link Archer AX53 dnsmasq TFTP arbitrary GET read (reported by Talos) — https://nvd.nist.gov/vuln/detail/CVE-2026-30817
- CVE-2025-53880 — SUSE `tftpsync` add/delete path traversal — https://nvd.nist.gov/vuln/detail/CVE-2025-53880
- CVE-2025-49162 — Arris VIP1113 TFTP file overwrite — https://www.sentinelone.com/vulnerability-database/cve-2025-49162/
- CVE-2009-1730 — NetMechanica NetDecision 4.2 TFTP GET/PUT traversal (legacy context for the freeware-tftpd class) — https://www.tenable.com/cve/CVE-2009-1730
- CVE-2009-2957 / CVE-2009-2958 — dnsmasq TFTP heap overflow / NULL-deref (noise-discipline rationale) — https://www.rapid7.com/db/vulnerabilities/cve-2009-2957/
- nmap `tftp-enum` NSE documentation and `nselib/data/tftplist.txt` (built-in 255-entry list + generated `A.B.C.X-confg`)
- Metasploit `auxiliary/admin/tftp/tftp_transfer_util`, `auxiliary/scanner/tftp/tftpbrute`; Python `tftpy` client library

*Verification note:* CVE-2026-21620 / GHSA-hmrc-prh3-rpvp was cross-checked against the GitHub advisory, OSV, the MITRE CVE record, the OTP release announcement, and Debian/Ubuntu/SUSE/Red Hat trackers — all agree it is a real, published advisory, correcting the prior pass's "phantom" note. NVD's JS-rendered pages returned no server-side content to automated fetch and were corroborated via the mirrors above rather than relied on directly.
