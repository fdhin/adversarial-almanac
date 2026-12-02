---
technology: "POP3"
kind: bug-bounty-methodology
audience: ai-agent
family: network-services
version: 1.1
last-refresh: 2026-12-02
source: "corpus-grounded methodology (2 chains, 2026-11-12), enriched against RFC 1939/2449/2595, Dovecot core-settings docs, OX Dovecot security advisories, hMailServer CVE records, and the USENIX 2021 / NDSS 2025 STARTTLS research (2026-12-02)"
provenance: "corpus-grounded on 2 chains (command-context gate 2026-11-12): chain A — Dovecot pop3d 110/995, nmap pop3-capabilities output (RESP-CODES PIPELINING SASL STLS AUTH-RESP-CODE TOP UIDL CAPA / SASL(PLAIN) USER), openssl s_client -connect :995, LOGIN/LIST/SELECT-style mailbox walk yielding PGP/AES-encrypted attachments and an SSH key; chain B — hMailServer pop3d banner as the fingerprint anchor, path traversal to ..\..\..\Program Files (x86)\hMailServer\Bin\hMailServer.ini, Administrator hash cracked offline, then authenticated mail-platform abuse (CVE-2024-21413 Moniker Link phishing as administrator). Upstream: RFC 1939 (state machine, USER/PASS/APOP, TOP/UIDL), nmap pop3-capabilities NSE docs (CAPA per RFC 2449, IMPLEMENTATION leak), Dovecot 2.3 core settings (auth_mechanisms, auth_failure_delay 2secs), THC-hydra README (POP3 module list). Thin unit, first-class per standing rule. Companion overview: [[pop3|POP3]]. Enrichment 2026-12-02: verified auth_failure_delay/auth_mechanisms/disable_plaintext_auth defaults and the auth-penalty cap against doc.dovecot.org; added current-year CVE table (hMailServer CVE-2025-52372 admin-password-from-ini / CVE-2025-52373 Blowfish DB-password; Dovecot CVE-2026-24031 auth_username_chars bypass+enumeration, CVE-2025-59031 LDAP-filter injection, CVE-2025-59032 ManageSieve crash, CVE-2024-23184/23185 header DoS); added STLS stripping + STARTTLS command-injection phase (USENIX 2021 nostarttls, ~320k servers; NDSS 2025 client downgrades) and the APOP downgrade note (CVE-2007-1558); added config VULNERABLE/SECURE pairs, scope-discipline section, and coverage closeout."
---

# POP3 bug bounty methodology

Target model: a POP3 endpoint on TCP/110 (cleartext) or TCP/995 (TLS), usually Dovecot on Linux or hMailServer on
Windows. The protocol offers no memory-safety surface worth chasing — every phase here is fingerprint, credentials,
transport, and mailbox loot. Authorization assumed; mailbox contents are third-party data — read minimally, never DELE
on a live mailbox without sign-off. Every technique below is single-session, low-volume, and evidence-oriented: one
POP3 greeting and one CAPA dump answer most of Phase 0, and the whole file is built to be run by hand before any tool
touches the port at volume.

## Where the money is (triage priority)

POP3 is almost never the initial bug — it is the **credential destination**. Rank your effort accordingly:

1. **Reused/sprayed mailbox credential → mailbox read.** The mailbox password is so often the domain/AD password that a
   single org-standard password against harvested `first.last@` addresses outperforms any brute-force wordlist. High.
2. **Mailbox exfil after any valid credential.** Resets with still-valid tokens, pasted credentials, VPN/RDP docs,
   attachments whose keys live elsewhere. The loot is lateral fuel, not the mailbox itself. High (data).
3. **Cleartext USER/PASS on 110 with no forced TLS (or STLS strippable).** A passive or MitM position harvests every
   login; STARTTLS command injection turns the pre-TLS buffer into an authenticated-session foothold. Medium→High.
4. **hMailServer `hMailServer.ini` on any file-read primitive.** Admin password (MD5-crackable, CVE-2025-52372) *and*
   Blowfish-protected DB-connection passwords (hardcoded key, CVE-2025-52373) both sit in that one file. High.
5. **Dovecot auth misconfiguration.** Cleared `auth_username_chars` is a documented auth bypass + user enumeration
   (CVE-2026-24031); `disable_plaintext_auth` not honored on 110 is a standing cleartext finding. High if present.
6. **Banner + CAPA fingerprint.** Product/version → config and CVE history; the free, pre-auth first step. Info.

The existing surface map, by gate:

| Surface | Gate | Pre-auth? | Payoff |
|---|---|---|---|
| Banner + CAPA fingerprint | port answers POP3 greeting | yes | Product/version -> config & CVE history — Info |
| USER/PASS guessing (hydra context) | username list available | n/a | Mailbox credential — Medium/High |
| Password spray across mailboxes | one candidate, many users | n/a | Domain-wide mailbox access — High |
| STLS stripping / STARTTLS command injection | MitM position on 110 | yes | Cleartext creds / session injection — Medium/High |
| Mailbox exfil (STAT/LIST/TOP/RETR/UIDL) | valid credential | n/a | Resets, credentials, attachments — High (data) |
| Dovecot config/audit trail | shell or file read on host | n/a | passdb sources, auth logs — post-exp |
| hMailServer.ini admin + DB hashes | any file-read primitive on host | n/a | Mail-platform admin + DB creds — High |

Phases 0–1 build the target map; Phases 2–4 are where the payouts are; the transport and server-specific phases round
out coverage. Work them in order on a fresh target.

## Phase 0 — Detect and fingerprint

Goal: confirm POP3, identify the product/build, and capture the CAPA set you will reason from for the rest of the
engagement.

```bash
nmap -p 110,995 -sV -sC 198.51.100.20
# 110/tcp  open  pop3  Dovecot pop3d
# |_ pop3-capabilities: RESP-CODES PIPELINING SASL STLS AUTH-RESP-CODE TOP UIDL CAPA
# 995/tcp  open  ssl/pop3 Dovecot pop3d
# |_ pop3-capabilities: RESP-CODES PIPELINING SASL(PLAIN) USER AUTH-RESP-CODE TOP UIDL CAPA
# 110/tcp  open  pop3  hMailServer pop3d        <- Windows fork of the surface
```

Read the CAPA set as a behavior map:

- **`STLS`** means STARTTLS is available on 110 (the session can upgrade — cleartext USER/PASS before the upgrade is
  still a sniffing finding, and the upgrade itself is attackable; see the transport phase).
- **`USER`** in the CAPA list advertises that the server will accept the plaintext `USER`/`PASS` exchange on this
  connection. Dovecot advertises `USER` and the `SASL` mechanism list only when cleartext auth is actually permitted on
  the current connection — its *presence* on plaintext 110 tells you `disable_plaintext_auth` is not forcing TLS.
- **`SASL(PLAIN)`** names the auth mechanisms the server will take. Dovecot's default `auth_mechanisms` is **`plain`
  only** (`login`, `apop`, `cram-md5`, `ntlm`, `gssapi`, etc. are available but off unless configured). A longer list
  is a config fingerprint and may re-open downgrade angles (`apop` → the APOP downgrade below).
- **`IMPLEMENTATION`**, where present, is a direct version string (RFC 2449) — the fastest route to the product's CVE
  history.

The observed Dovecot output above is the canonical shape; hMailServer announces itself in the service banner
(`+OK ... hMailServer`) rather than in an IMPLEMENTATION line.

**Decision point.** Dovecot (Linux, one daemon serving 110/995/143/993) and hMailServer (Windows, port cluster
25/110/143/465/587/993) diverge completely from here — Phase 4 forks on which one answered. Fingerprint first, then pick
the branch.

**Evidence to capture:** the full `nmap -sV -sC` block (banner + CAPA set) verbatim, and the raw greeting line. These
are your baseline — every later "cleartext accepted" or "mechanism advertised" claim diffs against this capture.

## Phase 1 — Manual session (learn the box before scripting it)

Goal: confirm the verbs the server honors, probe the STLS upgrade, and establish failure-response shapes before any
automated guessing.

```bash
# plaintext:
nc 198.51.100.20 110
# TLS (995):
openssl s_client -connect 198.51.100.20:995 -quiet

+OK Dovecot POP3 ready.
CAPA                       -> advertised command + SASL list (free recon, no auth)
USER ayush
+OK
PASS jiujitsu
+OK Logged in.
STAT                       -> +OK 3 9037          (messages, bytes)
LIST                       -> per-message sizes
UIDL                       -> stable unique ids (selective re-download across sessions)
TOP 1 0                    -> headers only: triage subjects/senders before pulling bodies
RETR 1                     -> full message incl. base64 attachments
RSET                       -> un-mark any accidental DELE (deletions commit only at QUIT)
QUIT
```

To upgrade an authorized plaintext session to TLS (and to confirm STLS actually works before reporting that it is
advertised):

```bash
# STLS on 110, then hand the socket to openssl for the encrypted half
{ printf 'STLS\r\n'; sleep 1; } | nc 198.51.100.20 110   # expect +OK Begin TLS negotiation
openssl s_client -connect 198.51.100.20:110 -starttls pop3 -quiet   # full STLS handshake + POP3 session
```

`-ERR [AUTH ...]` responses fingerprint failure handling; Dovecot inserts a default **2-second `auth_failure_delay`**
before answering failed auths, and its auth-penalty mechanism *doubles* that delay for a repeatedly-failing source
(2 → 4 → 8s) up to a **15-second cap** — budget both into any guessing loop and note that a climbing delay means you are
being penalized, not that the server is slow.

**Decision point.** If `USER` is honored on plaintext 110 (you get `+OK` after `USER`/`PASS` with no TLS), cleartext
auth is reachable — a standing finding on its own and the precondition for the transport attacks. If the server only
answers auth verbs after STLS/on 995, the cleartext angle is closed; pivot to credentials and loot.

**Evidence to capture:** the CAPA response, the greeting, one successful and one failed auth exchange (for the `-ERR`
shape and the observed delay), and — if you probed STLS — the `+OK Begin TLS negotiation` line and the negotiated
cipher from `s_client`.

## Phase 2 — Credential attacks (hydra context)

Goal: get one valid credential with the least traffic possible. The observed record has no brute-forced POP3 chain; the
realistic entry is a credential you already hold (web app, phishing, config read) plus POP3 as the *replay target*.

```bash
hydra -l ayush -P /usr/share/wordlists/rockyou.txt 198.51.100.20 pop3
# TLS endpoint: point the same module at 995 with the SSL option (pop3s), or wrap with openssl s_client if tooling lacks it
```

Calibrations that decide success more than wordlists:

1. **Spray before brute.** One org-standard password against harvested `first.last@` addresses, because the mailbox
   password is so often the domain password. A spray is one attempt per account — it stays under lockout and penalty
   thresholds that a per-account brute force trips immediately.
2. **Harvest, don't guess, where you can.** Every mail-client profile on a compromised workstation stores the POP3
   password recoverably — pull those before generating a single authentication packet.
3. **Throttle to the server's own clock.** Dovecot's failure delay (2s, climbing to 15s under penalty) and any policy
   service rate-limit per source — distribute or slow the loop so you are not the top line in the auth log.

**Dovecot auth-config bypass (CVE-2026-24031, verified 2026-03-27).** When an administrator clears
`auth_username_chars` (the allow-list of characters permitted in usernames), Dovecot's SQL-based authentication can be
bypassed for *any* user and the same cleared setting enables user enumeration; a sibling issue (CVE-2025-59031) turns
the empty allow-list into an LDAP-filter injection on LDAP passdbs. This is a misconfiguration gate, not a default — but
`auth_username_chars =` with no value in a readable `dovecot.conf`/`conf.d` is a direct finding. Fixed in Dovecot CE
2.4.3 / OX Dovecot Pro 3.1.3; the mitigation is simply never to clear the setting.

**Enumeration reality check.** POP3 has no `VRFY`/`EXPN`. Some servers differentiate "user exists" from "user doesn't"
in the `-ERR` text or status on `USER`/`PASS` (a classic on legacy Netscape Messaging servers); where they do, you get a
valid-username oracle. A *timing* channel on failed auth is frequently claimed but rarely holds — Dovecot's fixed
`auth_failure_delay` deliberately flattens it. Treat response-body/status differentiation as the reliable signal and do
not report timing enumeration without a measured, repeatable delta.

**Evidence to capture:** the exact request that produced the first `+OK Logged in.`, the account it was for, and the
volume you sent to get there (spray count or brute attempts) — a bounty triager weighs "one sprayed password" very
differently from "50k-request brute force," and the low number is the defensible one.

## Phase 3 — Mail exfil after credential compromise

Goal: convert mailbox read into lateral credentials with minimal data handling. Once a mailbox opens, work it in triage
order:

1. **`TOP n 0` every message first** — subject/sender map without transferring bodies. Flag anything titled
   "credentials", "welcome", "access", "invoice", "reset", "VPN", "onboarding".
2. **`RETR` only the hits.** Password-reset mails (often still-valid links/tokens), pasted credentials, VPN/RDP
   instructions, calendar attachments. Pull base64 attachments and decode — one observed chain's Drafts held an
   encrypted secret *plus* the Python script that had encrypted it, and a mailbox elsewhere in the same box held the SSH
   key that ended the user phase.
3. **Remember POP3 exposes only the inbox** — no Sent/Drafts/Archive folders (that was IMAP/webmail territory in the
   observed chains). If the same credentials work on 143/993 or webmail, pivot there for the full folder set; POP3's
   download-and-delete model also means the juiciest mail may already sit on a workstation, not the server.
4. **Never `DELE` on a live mailbox.** Deletions commit at `QUIT` and are silent to the victim until they notice missing
   mail. `RSET` un-marks accidental DELEs *before* QUIT — treat it as your safety catch. Read-only collection is the
   defensible default.

**Evidence to capture:** `STAT`/`UIDL` output to prove access scope, and the *minimum* message content that
demonstrates impact — a redacted header plus the first lines of one reset mail proves the finding; dumping the whole
mailbox does not, and exfiltrating more than the proof needs is itself a reportable overreach. Record UIDLs so you can
show exactly which messages you touched.

## Phase 4 — Server-specific depth

### Dovecot (Linux)

One config drives imap+pop3 (`/etc/dovecot/dovecot.conf` + `conf.d/`). Post-shell or on any config read, note:

- the **passdb backend** (system users vs `passwd-file` vs SQL/LDAP — a SQL passdb often reuses a credentials DB you can
  hit elsewhere);
- the **`auth_mechanisms`** list (anything beyond `plain` is a deliberate change — `apop` re-opens the APOP downgrade,
  `login`/`cram-md5` widen the SASL surface);
- whether **`disable_plaintext_auth`** is honored on 110 (cleartext auth reachable on 110 is itself a finding; Dovecot
  3.0 renames the control to `auth_allow_cleartext`, same semantics inverted);
- **`auth_username_chars`** — an empty value is the CVE-2026-24031/CVE-2025-59031 bypass/injection gate above.

Post-shell, the auth logs record every login attempt — including yours; timeline your activity.

```
# VULNERABLE dovecot.conf — cleartext auth on 110, username filter disabled
disable_plaintext_auth = no
auth_username_chars =
ssl = yes
# PLAIN auth accepted on 110 before any TLS; cleared username filter => CVE-2026-24031 class

# SECURE dovecot.conf — TLS forced for auth, username filter intact
disable_plaintext_auth = yes          # (or auth_allow_cleartext = no on 3.0+)
auth_username_chars = abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ01234567890.-_@
ssl = required
```

### hMailServer (Windows)

The port cluster 25/110/143/465/587/993 with `hMailServer pop3d` banners points at
`C:\Program Files (x86)\hMailServer\Bin\hMailServer.ini`. That one file is a double prize, and both halves are now
CVE-backed:

- **Administrator password (CVE-2025-52372, affects 5.6.8+, no fixed release).** The `[Security] AdministratorPassword`
  value is a weak hash; read the ini via any file-disclosure bug and crack it offline with MD5 tooling. In one observed
  chain a web-app path traversal read the ini directly, the `Administrator` hash cracked to a dictionary word, and
  mail-admin access followed. (PoC tooling: `mojibake-dev/hMailEnum`.)
- **Database-connection passwords (CVE-2025-52373, affects 5.8.6 / 5.6.9-beta).** `BlowFish.cpp` uses a **hardcoded**
  Blowfish key, so the DB-connection passwords stored in the same ini decrypt to plaintext — a direct pivot to the
  backing SQL database (MySQL/MSSQL/PostgreSQL), which usually holds every account and message.

```
; VULNERABLE: any file-read primitive on the host hands over both secrets
; C:\Program Files (x86)\hMailServer\Bin\hMailServer.ini
[Security]
AdministratorPassword=8d...            ; weak hash -> offline MD5 crack (CVE-2025-52372)
[Database]
Password=<blowfish>                     ; hardcoded-key Blowfish -> decrypts (CVE-2025-52373)

; SECURE posture: ini not reachable by the web tier; file ACLs restrict to the service account;
; DB creds rotated and the backing DB not reusing mailbox/domain passwords
```

Mail-admin access then allows authenticated mail operations as administrator — in the observed chain it continued into
**CVE-2024-21413 (Outlook "Moniker Link," 2024)**: craft `file://ATTACKER_IP/...`-style links so Windows Mail clients
authenticate outbound to you (NTLM leak / RCE path); details in the [[smtp]] context. Any file-read primitive on an
hMailServer host should try that ini path first, and pull *both* secrets while you are there.

## Phase 5 — Transport attacks (STLS stripping and STARTTLS injection)

Goal: where the session upgrades opportunistically from cleartext, attack the upgrade rather than the auth. These need a
meddler-in-the-middle position on 110 — only in scope on explicitly authorized assessments with a controlled network
segment; never on arbitrary internet paths.

- **STLS stripping.** A MitM removes `STLS` from the advertised CAPA list so a stripping-tolerant client never asks to
  upgrade and sends `USER`/`PASS` in the clear. The POP3 equivalent of SMTP/IMAP STARTTLS stripping; the fix is clients
  that require TLS, not auto-detect it. The NDSS 2025 study found many clients still downgrade silently — 10 via
  auto-detect, 9 even when STARTTLS was explicitly selected.
- **STARTTLS command injection (the serious one).** A server that does not discard buffered plaintext received *before*
  the TLS handshake will execute those commands *inside* the established TLS session — an attacker's pre-TLS injection is
  attributed to the authenticated user. The USENIX 2021 "NoSTARTTLS" study found roughly **320,000 email servers (~2% of
  all email servers)** vulnerable to this class across SMTP/POP3/IMAP. For POP3, test whether commands sent before `STLS`
  completes survive into the encrypted session; if they do, that is the report.
- **APOP downgrade (CVE-2007-1558, 2007 — one line of context).** Where `apop` is advertised, a rogue/MitM server can
  craft MD5-colliding message-ids to recover leading password characters, and a client that auto-selects APOP can be
  downgraded into it. Modern servers (e.g. Stalwart) drop APOP entirely; treat its presence in CAPA as a legacy smell
  worth noting.

**Evidence to capture:** the pre- and post-strip CAPA sets (showing `STLS` present then absent) for stripping; for
injection, the injected command and the server's response proving it executed inside the TLS session. State the MitM
precondition and the authorization for it explicitly in the report.

## Phase 6 — Reporting anchors

- Cleartext USER/PASS accepted on 110 (no forced TLS) — Medium, sniffing credential exposure; upgrade to High if STLS is
  strippable or STARTTLS command injection is demonstrable.
- Mailbox credential reuse across SSH/FTP/admin panels (observed pattern: same password on the box) — High.
- hMailServer.ini readable via a file-disclosure bug — High (admin password *and* DB-connection passwords in one file).
- Dovecot `auth_username_chars` cleared — High (auth bypass + user enumeration, CVE-2026-24031).
- POP3 exposed to the internet at all on a legacy host — flag the spray surface, aged accounts, and lack of lockout.
- Tools used in this file, in prose: nmap with the pop3-capabilities NSE, netcat and openssl s_client for raw and STLS
  sessions, hydra for credential attacks, standard base64 tooling for attachments, MD5 crackers for the hMailServer hash.

Structure every finding impact-first ("Cleartext POP3 credentials for every user are recoverable by a passive observer
on segment X"), with copy-pasteable PoC, redacted evidence, and a one-paragraph remediation pointed at the config or CVE
above — it signals you understand the root cause.

## Noise and scope discipline (what NOT to do at volume)

- **No per-account brute force where a spray will do.** One attempt per account, one candidate password, stays under
  lockout/penalty thresholds and under a triager's "mass credential stuffing" line. A rockyou.txt brute against a single
  mailbox is loud, slow (Dovecot's climbing delay), and rarely necessary.
- **No `DELE` on a live mailbox, ever, without written sign-off.** It is destructive and silent until QUIT; `RSET`
  before QUIT is the safety catch.
- **No bulk `RETR`.** `TOP n 0` to triage, then `RETR` only the messages that prove impact. Mailbox contents are
  third-party data — minimize handling and clean up any copies.
- **No STLS stripping / STARTTLS injection on uncontrolled paths.** Those need a MitM position; run them only on an
  authorized segment you own for the test.
- **No internet-wide version scanning off-scope.** Fingerprint *your* target; the CVE table below is for matching a
  build you were pointed at, not for sweeping netblocks.

## CVE quick table (verified)

Weighted to current-year advisories; older entries get one line of context because the *technique* (file-read → ini,
cleartext → sniff, spray → reuse) outlives any single CVE.

| Product | CVE | Problem | Fixed |
|---|---|---|---|
| hMailServer 5.6.8+ | CVE-2025-52372 | Weak-hash (CWE-328) Administrator password in `hMailServer.ini`: read the ini (file disclosure / local) and crack offline with MD5 tooling → mail-platform admin | no fixed release |
| hMailServer 5.8.6 / 5.6.9-beta | CVE-2025-52373 | Hardcoded Blowfish key in `BlowFish.cpp` decrypts the DB-connection passwords stored in `hMailServer.ini` → pivot to the backing SQL database | none listed (CVSS 4.6) |
| Dovecot < CE 2.4.3 / Pro 3.1.3 | CVE-2026-24031 | Clearing `auth_username_chars` yields authentication bypass for any user **and** user enumeration on SQL passdbs | 2.4.3 / Pro 3.1.3 |
| Dovecot < CE 2.4.3 / Pro 3.1.3 | CVE-2025-59031 | Empty `auth_username_chars` permits LDAP-filter injection into Dovecot's LDAP authentication | 2.4.3 / Pro 3.1.3 |
| Dovecot < CE 2.4.3 | CVE-2025-59032 | ManageSieve `AUTHENTICATE` with a literal as the SASL initial response crashes the service (repeatable DoS) — adjacent service, same daemon | 2.4.3 |
| Dovecot (2024) | CVE-2024-23184 / CVE-2024-23185 | Large numbers of address headers / very large headers make message parsing CPU- and memory-intensive — resource-exhaustion DoS | per OX advisory |
| POP3/IMAP/SMTP STARTTLS | — (USENIX 2021 "NoSTARTTLS") | Plaintext command injection across the STLS/STARTTLS boundary; ~320k servers (~2%) affected — a technique class, not a single CVE | client/server fixes |
| APOP (any server advertising it) | CVE-2007-1558 (2007) | MD5-collision + downgrade recovers leading password characters — legacy smell | drop APOP |

For a Dovecot target, match the `IMPLEMENTATION`/banner build against the OX advisory stream (OXDC-ADV-YYYY-NNNN); for
hMailServer, the banner version plus any file-read primitive is the whole check. Audit the *deployed* build, not the
installer's claimed version.

## Coverage closeout — falsifiable claims

Frame coverage as claims you actively tried to *disprove*. A claim you attacked and could not break is evidence; a
ticked checkbox is not. For each, record the method, the payload, the result, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The server accepts cleartext `USER`/`PASS` on 110 without TLS | `USER` absent from plaintext CAPA and auth verbs rejected until STLS/995 |
| A sprayed org-standard password opens any mailbox | every harvested address rejects the candidate; lockout/penalty engages |
| STLS is strippable or STARTTLS injection survives into the TLS session | STLS cannot be removed by a MitM and pre-TLS buffer is discarded on handshake |
| A valid mailbox leaks reusable credentials to other systems | `TOP`/`RETR` of flagged messages yields no still-valid tokens or reused passwords |
| `hMailServer.ini` is reachable and hands over admin/DB secrets | no file-read primitive reaches the ini; ACLs restrict it to the service account |
| `auth_username_chars` is cleared (bypass/enumeration gate) | config shows a populated allow-list; auth cannot be bypassed or enumerated |
| A single client can deny service | header/parse resource limits hold under the one authorized probe (no flood) |

The one claim you can rarely close from outside: **plaintext-on-the-wire when TLS terminates at an upstream proxy**. If
the POP3 port is plaintext behind a terminator, application data crosses the internal segment in the clear — a
deployment property no banner asserts. Name it as a requirement on the operator, not a property of the server, and prove
it only on a segment you are authorized to observe.

## References

- RFC 1939 — POP3 (STD 53): state machine, USER/PASS/APOP, STAT/LIST/RETR/TOP/UIDL/DELE/RSET — https://www.rfc-editor.org/rfc/rfc1939
- RFC 2449 — POP3 Extension Mechanism (CAPA, IMPLEMENTATION) — https://www.rfc-editor.org/rfc/rfc2449
- RFC 2595 — Using TLS with IMAP, POP3 and ACAP (STLS) — https://www.rfc-editor.org/rfc/rfc2595
- Dovecot core settings (auth_mechanisms default `plain`; auth_failure_delay 2s) — https://doc.dovecot.org/settings/core
- Dovecot authentication penalty (delay doubling, 15s cap) — https://doc.dovecot.org/main/core/config/auth/penalty.html
- Dovecot basic auth config (disable_plaintext_auth / auth_allow_cleartext) — https://doc.dovecot.org/main/core/config/auth/basic.html
- OX Dovecot security advisory OXDC-ADV-2026-0001 (auth_username_chars bypass) — https://documentation.open-xchange.com/dovecot/security/advisories/md/2026/oxdc-adv-2026-0001.md
- Red Hat, CVE-2026-24031 (Dovecot auth bypass + user enumeration) — https://access.redhat.com/security/cve/CVE-2026-24031
- Debian tracker, CVE-2025-59031 (Dovecot LDAP-filter injection) — https://security-tracker.debian.org/tracker/CVE-2025-59031
- Tenable, CVE-2025-59032 (Dovecot ManageSieve crash DoS) — https://www.tenable.com/cve/CVE-2025-59032
- CVE-2024-23184 / CVE-2024-23185 (Dovecot header-parsing DoS) — https://db.gcve.eu/vuln/cve-2024-23184
- CVE.org JSON record, CVE-2025-52373 (hMailServer hardcoded Blowfish key, DB passwords) — https://cveawg.mitre.org/api/cve/CVE-2025-52373
- Snyk, SNYK-UNMANAGED-HMAILSERVERHMAILSERVER-12711237 (CVE-2025-52372, admin password from ini) — https://security.snyk.io/vuln/SNYK-UNMANAGED-HMAILSERVERHMAILSERVER-12711237
- NVD, CVE-2025-52373 — https://nvd.nist.gov/vuln/detail/CVE-2025-52373
- Poddebniak et al., "Why TLS is better without STARTTLS" (USENIX Security 2021; ~320k servers, command injection) — https://www.usenix.org/conference/usenixsecurity21/presentation/poddebniak
- NoSTARTTLS project paper (STARTTLS stripping and injection detail) — https://nostarttls.secvuln.info/paper.pdf
- NDSS 2025, email-client STARTTLS downgrade study — https://www.ndss-symposium.org/wp-content/uploads/2025-532-paper.pdf
- Mozilla bug 373973 / CVE-2007-1558 (APOP MD5-collision password recovery) — https://bugzilla.mozilla.org/show_bug.cgi?id=373973
- nmap pop3-capabilities NSE — https://nmap.org/nsedoc/scripts/pop3-capabilities.html
- THC-hydra (POP3 module) — https://github.com/vanhauser-thc/thc-hydra
