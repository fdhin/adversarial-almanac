---
technology: "Oracle DB / TNS"
kind: bug-bounty-methodology
audience: ai-agent
family: databases
version: "1.1"
last-refresh: "2026-12-02"
source: "corpus trace = 1 writeup (nmap oracle-tns probe name only; no attack chain) — upstream-verified (Oracle Security Alert CVE-2012-1675, Oracle 19c docs: system-privilege accounts table + password guidelines, ODAT wiki + README (quentinhardy/odat), nmap NSE docs for oracle-sid-brute, Kali tnscmd10g page, metasploit module library sid_brute/oracle_login) + supplement (2026-11-13) rewritten from HackTricks (src/network-services-pentesting/1521-1522-1529-pentesting-oracle-listener.md), CC BY-NC 4.0, accessed 2026-11-13 (oracle-tns-version NSE verified on nmap nsedoc, ODAT Kali packaging verified on kali.org, UTL_FILE/PREPROCESSOR gating verified against Oracle 21c docs) + Supplement 2 (2026-11-13): six2dez/pentest-book (enumeration/ports.md, no license — rewritten with attribution), accessed 2026-11-13 (oscanner usage verified on kali.org; Oracle9i 9.2 default-accounts chapter verified on docs.oracle.com) + enrichment (2026-12-02): FastAPI-standard expansion — Oracle CPU/CSPU advisories 2026 (cpujul2026 CVE-2026-47040 Oracle Net Services missing-auth CVSS 9.1; cspusep2026 CVE-2026-83333 Listener DoS / CVE-2026-83350 Connection Manager DoS, both 7.5 unauth; cpunov2026 CVE-2026-114819 Oracle Text 9.9 low-priv; cpujul2026 CVE-2026-61211 DBMS_CLOUD 9.9 Execute-gated) read via NVD / OpenCVE / Vulners / SentinelOne / CSO Online mirrors because oracle.com/security-alerts returns HTTP 403 to automated fetch; Oracle 11.2/19c docs (DBA_USERS_WITH_DEFPWD, definer's/invoker's rights, DEFAULT-profile FAILED_LOGIN_ATTEMPTS); ODAT README + Kali package; nmap nsedoc oracle-tns-version / oracle-sid-brute"
provenance: "hybrid: corpus-grounded (2 ledger rows, internal coverage ledger) + HackTricks enrichment 2026-11-13 + advisory/doc enrichment 2026-12-02 (added triage table, per-phase preconditions/expected-output/decision/evidence, PL/SQL VULNERABLE-SECURE code pairs, noise/scope discipline, verified current-year CVE table, coverage closeout, References); credit in source line"
---

# Oracle DB / TNS bug-bounty methodology

Companion overview: [[oracle-db]].

Scope note: this unit has no real observed chain — one engagement's nmap output names the `oracle-tns` probe and nothing more. Everything below is upstream-derived (Oracle advisories/docs, tool docs) and labeled as such: it is a method for a surface the observed record never actually attacks, which makes the verified-tool basics the core value.

**Audience and discipline.** Bug-bounty hunters and red teamers under written authorization. Oracle is the heaviest, most brittle database you will meet on an internal scope, and three of its signature moves are destructive if run carelessly — **password guessing locks accounts** (the DEFAULT profile ships `FAILED_LOGIN_ATTEMPTS = 10`, so the eleventh wrong guess locks the account, and locking `SYS`/`SYSTEM` is a self-inflicted outage), **TNS Poison registration hijacks live client sessions** (a production MITM, not a lab trick), and **PL/SQL execution modules run as the `oracle` OS account** on the real server. Every technique below is single-request or low-volume, each ends with the evidence to capture, and every state-changing or account-touching step is gated explicitly. Do not automate password lists against Oracle without knowing the lockout policy and having permission to risk it.

### Where the money is (triage priority)

Work top-down on a fresh listener. The first three rows are where Oracle payouts actually live; the rest build the position that gets you there or round out coverage.

| Priority | Class | Typical Oracle shape | Typical severity |
|---|---|---|---|
| 1 | Unauthenticated listener compromise | TNS Poison remote instance registration (CVE-2012-1675); unpatched pre-auth Oracle Net flaws (CVE-2026-47040, missing-auth over Oracle Net) | Critical |
| 2 | OS file/command execution via PL/SQL | `UTL_FILE` write → consumer, `DBMS_SCHEDULER` job, Java stored proc → `Runtime.exec`, external-table `PREPROCESSOR` — all as the `oracle` OS user | High–Critical |
| 3 | Default / weak database credentials | `scott/tiger`-era pairs, `DBA_USERS_WITH_DEFPWD` hits, app accounts (`APEX_PUBLIC_USER`, DAD creds) | High–Critical |
| 4 | DB-side privilege escalation to DBA | PL/SQL injection in definer-rights SYS packages; `EXECUTE` granted to `PUBLIC` on a dangerous package; over-broad system privileges | High–Critical |
| 5 | SID / service-name disclosure → login position | listener `STATUS` leaks the SID outright; SID brute when it does not | Medium (enabler) |
| 6 | Unauthenticated listener / Net DoS | CVE-2026-83333 (Listener), CVE-2026-83350 (Connection Manager) — crash/hang with one crafted packet | Medium–High |
| 7 | Side-door surfaces | XDB HTTP :8080 / FTP :2100, APEX / mod_plsql gateway, OEM Express :5500, extproc | varies |
| 8 | Version / status disclosure | listener `VERSION`/`STATUS`, decoded `VSNNUM` — patch-level recon | Low–Info |

Phases 0–2 build the target map; Phases 3–4 are where most payouts come from; Phases 5–6 round out coverage and the write-up.

## Phase 0 — Recon: the listener

**Precondition:** network reach to the listener port (default 1521, often a 1521–1560 range). No credentials, no SID — everything here is pre-auth, which is exactly why it is step one.

```
1521/tcp open  oracle-tns
nmap -sV -p 1521-1560,1526 198.51.100.x
nmap --script=oracle-sid-brute -p 1521-1560 198.51.100.x
nmap --script=oracle-tns-version -p 1521 198.51.100.x   # decodes VSNNUM — version with no client lib
```

`oracle-tns-version` reads the version out of the listener's refuse packet and prints both the raw `VSNNUM` and a decoded dotted version — a patch-level read under plain `-sV`, before you touch tnscmd10g or ODAT. Expected on an answering listener:

```
PORT     STATE SERVICE    VERSION
1521/tcp open  oracle-tns Oracle TNS Listener 11.2.0.4.0 (unauthorized)
```

Speak raw TNS without any client login (tnscmd10g, packaged in Kali, from red-database-security):

```bash
tnscmd10g status  -h 198.51.100.x -p 1521    # listener status: version, SIDs/services already registered
tnscmd10g version -h 198.51.100.x            # TNS version banner
tnscmd10g --rawcmd '(CONNECT_DATA=(COMMAND=services))' -h 198.51.100.x   # arbitrary CONNECT_DATA via --rawcmd
```

Expected `status` output on an unrestricted listener is a TNS payload echoing `VERSION`, `INSTANCE`/`SERVICE_NAME` entries, uptime, trace/log file paths, and the `oracle` install owner — often the SID in clear:

```
(DESCRIPTION=(TMP=)(VSNNUM=186647040)(ERR=0)(ALIAS=LISTENER)
 (SERVICES=(INSTANCE(INSTANCE_NAME=ORCL)(NUMREL=...))...))
```

A listener that answers `VERSION`/`STATUS` to an anonymous peer but refuses `services`/`SET` commands with `TNS-01189: The listener could not authenticate the user` has a **listener password** set — note it, and remember it is independent of any database login (Supplement 1).

**Decision points.** `status` usually carries the listener version (→ the CVE quick table below) and often the SID outright — when it does, skip Phase 1 and go straight to credentials. If `status` is refused but `version` answers, you still have the patch level for the CVE table. Also sweep the satellites: the 1521–1560 listener range, 1526 (legacy alt), 2100 (XDB FTP), 8080 (XDB HTTP), 5500 (OEM Express), 1158 (older OEM DB Console).

**Evidence to capture.** The raw `status`/`version` payloads verbatim (they contain the version, SID, and install paths your report needs), the nmap `oracle-tns-version` line, and a note of whether a listener password gated the admin verbs. Version disclosure alone is Low/Info — bank it as the recon that aims every later phase, not as the finding.

## Phase 1 — SID discovery

**Precondition:** a reachable listener (Phase 0) whose `status` did **not** already hand you the SID. Login requires a SID or service name — you cannot even attempt credentials without one, so this gate comes before Phase 2.

Three verified tools, one wordlist space (`orcl`, `prod`, `XE`, `PLSExtProc`, `SIM` — Kornbrust's list ships with nmap as `oracle-sids`):

```bash
nmap --script=oracle-sid-brute --script-args=oraclesids=/path/sidfile -p 1521 198.51.100.x
./odat.py sidguesser -s 198.51.100.x -p 1521
./odat.py servicenameguesser -s 198.51.100.x -p 1521     # ODAT ≥5.0: service names, not just SIDs
```

Expected: a valid SID answers with a different TNS error than a wrong one — the tools report the hit as `'ORCL' is a valid SID` (or a `found` line). Metasploit's `auxiliary/scanner/oracle/sid_brute` is the framework-side equivalent.

**Decision points.** SID brute is a built-in wordlist run, not an open-ended fuzz — the realistic space is small (`ORCL`, `XE`, `PROD`, `PDB1`, the default `PLSExtProc`, plus `<company>`/`<app>` names you already know from scope). Modern multitenant (12c+) uses **service names** for pluggable databases, so when `sidguesser` comes up empty try `servicenameguesser` before concluding the listener is closed — a CDB often registers only services, no classic SID. If `status` listed services in Phase 0, those are your SIDs for free; this phase only exists when the listener withholds them.

**Scope discipline.** The SID wordlist is finite — run it once. Do **not** convert this into a multi-thousand-entry brute against the listener; a valid-SID probe is cheap, but hammering the listener can trip registration/connection limits and is noisy for no extra yield.

**Evidence to capture.** The confirmed SID/service name and the exact tool line that validated it. A SID by itself is a Medium enabler, not a standalone finding — it is the key that makes Phase 2 possible; report it as the position it buys, chained to whatever the credentials unlock.

## Phase 2 — Credentials: defaults, then brute

**Precondition:** a valid SID/service name (Phase 1). **Before any guessing, read the lockout risk:** Oracle's DEFAULT profile sets `FAILED_LOGIN_ATTEMPTS = 10`, so the eleventh consecutive failure *locks that account* (`ORA-28000: the account is locked`). Guessing a short default list (one or two tries per account) is safe; running a password wordlist against `SYS`/`SYSTEM` will lock the database's own administrative accounts and hand the owner a self-inflicted outage. Treat multi-attempt brute as a state-changing action: gated, authorized, and never unattended.

Default-cred context (era-aware, from Oracle's own docs):

- **Legacy era (9i/10g, some 11g upgrades)**: the classic pairs — `scott/tiger` (demo schema, the textbook), `system/manager`, `sys/change_on_install`, `dbsnmp/dbsnmp`, `outln/outln`, plus schema accounts (`mdsys`, `ctxsys`, …) with name=password forms. Try these first; on unhardened legacy they land.
- **Modern (11g+)**: installs ship accounts **locked with expired passwords** (DBCA creates `SYS`, `SYSTEM`, `DBSNMP`); the residual risk Oracle itself documents is *upgraded* accounts still on defaults — on any session, `SELECT * FROM DBA_USERS_WITH_DEFPWD;` enumerates them.
- **Applications**: E-Business Suite/APEX deployments add app-level accounts (`apex_public_user`, DAD credentials) often as strong as the worst config file.

Brute-force with the SID from Phase 1:

```bash
./odat.py passwordguesser -s 198.51.100.x -p 1521 -d ORCL --accounts-file accounts.txt
msfconsole → auxiliary/scanner/oracle/oracle_login       # Oracle RDBMS Login Utility
```

Expected: `passwordguesser` prints `Valid credentials found: SYSTEM/manager` (or similar) per hit and nothing for misses; a wrong-SID run errors out before it reaches credentials. Login check without guessing: `./odat.py all -s 198.51.100.x -p 1521 -d ORCL` runs the whole module battery (ODAT's docs say run `all` first on any Oracle you meet).

**Confirm from the inside.** The moment you hold any session, enumerate the residual default-password accounts Oracle itself tracks — this is the authoritative, non-guessing version of Phase 2 and needs SYSDBA or `SELECT` on the view:

```sql
SELECT username FROM sys.dba_users_with_defpwd;                 -- accounts still on a default password
SELECT d.username, u.account_status FROM sys.dba_users_with_defpwd d
  JOIN dba_users u ON u.username = d.username
 WHERE u.account_status = 'OPEN';                               -- the ones that are OPEN and usable
```

Expected output is a list of built-in names (`DIP`, `MDSYS`, `CTXSYS`, `OUTLN`, `SCOTT`, …); an `OPEN` status beside any of them is a live default-credential finding, not a theoretical one. (Schema-only accounts do not appear in this view, and a modern install locks/expires its defaults — so a populated, `OPEN` result is itself the evidence that hardening slipped.)

**Scope discipline.** Try the short default-pairs list first (one pass, name=password forms); only escalate to a wordlist with explicit permission and the lockout policy understood. Never run the same list against every account in parallel — serialize, cap attempts below the profile's `FAILED_LOGIN_ATTEMPTS`, and stop the instant you have one working login.

**Evidence to capture.** The working `username/password` and the SID it authenticated against; the `dba_users_with_defpwd` rows with `account_status` for any confirmed default account; the exact ODAT/metasploit line that validated the login. A default credential into a privileged account is High–Critical on its own; pair it with what the session then reaches (Phase 3) for impact.

## Phase 3 — Inside: PL/SQL gates to OS execution

**Precondition:** one valid session (Phase 2), any privilege level. The question this phase answers is *what does this session actually reach* — a low-privilege `CREATE SESSION` account is enough to probe, and a surprising amount of the execution catalog depends on grants that were handed to `PUBLIC` rather than on being DBA. With any valid session, ODAT's module list is the execution catalog (each has `--test-module` to check privileges first; `--sysdba` upgrades where the account has DBA rights):

```bash
./odat.py utlfile -s 198.51.100.x -p 1521 -d ORCL -U scott -P tiger \
        --putFile /tmp shell.sh shell.sh          # UTL_FILE write
./odat.py dbmsscheduler -s ... --exec "..."       # DBMS_SCHEDULER job execution
./odat.py java -s ... --javaCodeFile exec.java   # Java stored procedures → Runtime.exec
./odat.py externaltable -s ...                   # external tables → file read
./odat.py privesc -s ...                         # known DB-side privilege-escalation paths
```

Common error `ORA-01031: insufficient privileges` (ODAT docs) = the account lacks the rights for that module; pivot to `privesc` or another package. SQL*Plus remains the interactive fallback: `sqlplus scott/tiger@198.51.100.x:1521/ORCL`.

**Map the session's reach before you swing.** From SQL*Plus, read what the account can already do — these three queries decide which modules are even worth testing:

```sql
SELECT * FROM session_privs;                                        -- system privileges this session holds
SELECT table_name, privilege FROM user_tab_privs
  WHERE grantee = USER AND table_name LIKE 'DBMS%';                 -- EXECUTE on dangerous packages
SELECT directory_name, directory_path FROM all_directories;        -- DIRECTORY objects UTL_FILE/ext-tables can use
```

Decision point: `DBA` or `IMP_FULL_DATABASE`/`EXECUTE ANY PROCEDURE` in `session_privs` → full catalog is open. Only `CREATE SESSION` → you are hunting the *misgrant* — a package or DIRECTORY object granted to `PUBLIC` (so every account inherits it), or a definer-rights procedure you can injection-pivot through (see code pairs). This is the difference between "the account is useless" and "the account is useless *except* for the one `GRANT ... TO PUBLIC` the DBA forgot".

### Code-level failure modes (VULNERABLE / SECURE)

The modules above only land because of how the database was *configured in PL/SQL*. Three recurring source-level mistakes:

**1. A DIRECTORY object or UTL_FILE granted to PUBLIC** turns every low-privilege session into a file read/write primitive:

```sql
-- VULNERABLE — any session can now read/write the backing path as the oracle OS user
CREATE OR REPLACE DIRECTORY ext_data AS '/u01/app/oracle/shared';
GRANT READ, WRITE ON DIRECTORY ext_data TO PUBLIC;          -- PUBLIC = everyone
GRANT EXECUTE ON UTL_FILE TO PUBLIC;                        -- UTL_FILE reachable by all

-- SECURE — narrow the directory, grant only the role that needs it, keep UTL_FILE off PUBLIC
CREATE OR REPLACE DIRECTORY ext_data AS '/u01/app/oracle/import_only';
GRANT READ ON DIRECTORY ext_data TO etl_role;              -- named role, read-only, no WRITE
REVOKE EXECUTE ON UTL_FILE FROM PUBLIC;                     -- default on modern installs
```

Test by listing `all_directories` and trying `odat utlfile --test-module`; a WRITE grant to PUBLIC plus a path the DB process owns is the finding — reported as "file write as the `oracle` OS user", which is *not yet* command execution until a consuming path exists (Supplement 1).

**2. A definer-rights procedure with concatenated SQL** is an in-database privilege-escalation gadget — a low-privilege caller runs code with the *owner's* rights:

```sql
-- VULNERABLE — definer's rights (the default) + dynamic SQL built from an argument
CREATE OR REPLACE PROCEDURE sys.get_report(p_name VARCHAR2) AUTHID DEFINER AS
BEGIN
  EXECUTE IMMEDIATE 'SELECT * FROM reports WHERE name = ''' || p_name || '''';
END;                                   -- caller injects: x'; GRANT DBA TO scott;--  → runs as SYS

-- SECURE — invoker's rights where possible, and always bind, never concatenate
CREATE OR REPLACE PROCEDURE app.get_report(p_name VARCHAR2) AUTHID CURRENT_USER AS
BEGIN
  EXECUTE IMMEDIATE 'SELECT * FROM reports WHERE name = :1' USING p_name;   -- bind variable
END;
```

Since 12.1 Oracle disables the SYSDBA administrative privilege during definer's-rights execution, which narrows but does not close this class — a SYS-owned definer procedure that builds SQL from input is still a DBA-grant path. When you find one in accessible source, ask which call paths reach it without re-validation. Report it as a privilege-escalation *primitive*; demonstrate with the least-impact action the program allows (e.g. reading a row you should not, not granting yourself DBA).

**3. `EXECUTE` on an OS-reaching package granted to PUBLIC** (`DBMS_SCHEDULER`, `DBMS_JAVA`, the Java permission tables) collapses the gap to command execution — the secure default is that these are held tightly and no account but the intended job owner can call them.

**Evidence to capture.** `session_privs` / `user_tab_privs` / `all_directories` output showing the exact over-broad grant; the `--test-module` result proving the primitive works; and — for a real OS-execution claim — the single artifact that proves it (a file you wrote to a path you name, a one-line command whose output you captured), never a destructive payload. State the boundary explicitly: "file write as `oracle`" and "OS command execution as `oracle`" are different findings with different severities, and SYSDBA access alone is neither until you show the OS-level outcome.

## Phase 4 — CVE-2012-1675: TNS Listener Poison (verified upstream)

Oracle Security Alert CVE-2012-1675 (April 2012, disclosed by Joxean Koret): remotely exploitable **without authentication**, CVSS 7.5. The attacker remotely registers a database instance with the listener; the listener then routes future client connections for that instance to the attacker's host — harvesting credentials from every connecting client. Affected (per Oracle): 10.2.0.3–10.2.0.5, 11.1.0.7, 11.2.0.2–11.2.0.4 (11.2.0.4 added in rev 3).

**Precondition:** a reachable listener and a known SID/service name (Phase 1) — registration targets a named instance.

```bash
./odat.py tnspoison -s 198.51.100.x -p 1521 -d ORCL --test-module    # check listener vulnerability
```

Expected from `--test-module`: a verdict that the listener either accepts a foreign registration for the instance (vulnerable) or rejects it (secure register / valid-node-checking in place). **Stop at `--test-module`.** The exploit proper — actually registering your instance — reroutes *live production client connections* to your host; running it outside an explicitly authorized window is a genuine MITM against real users and a service disruption, not a demonstration. The test module establishes the finding without hijacking a single session; that is the evidence.

**Scope discipline.** Do not infer patch state from the version banner alone — Oracle shipped the fix as configuration (secure registration / `COST`/valid-node-checking), so a "patched" version string on a misconfigured listener is still vulnerable, and a reportedly-vulnerable version with valid-node-checking on is not. The `--test-module` probe is the authoritative check; the banner is not. One probe, one answer — no repeated registration attempts.

Mitigation upstream is secure-register/IPC config (and, on 11.2.0.4+, `SQLNET.ALLOWED_LOGON_VERSION` / class-of-secure-transport); an unpatched listener with remote registration open is reportable on its own.

**Evidence to capture.** The `--test-module` verdict verbatim, the listener version from Phase 0, and the SID it was tested against. Frame impact as "unauthenticated remote attacker can register a rogue instance and MITM every client of this listener (CVE-2012-1675)" — Critical — and explicitly note you did *not* run the live exploit.

## Phase 5 — Side doors and adjacent surfaces

- **XDB (XML DB HTTP) on :8080** — `ANONYMOUS` account unlocks HTTP access; the `xdb` schema's folders and old XDB bugs are a separate web-tier surface.
- **PL/SQL gateway / APEX** — mod_plsql / ORDS DADs mapping URLs to procedures; `APEX_PUBLIC_USER` is the canonical gate account; URL-to-procedure mapping mistakes (executable procedure reachable by name) are the classic web finding.
- **OEM Express :5500** — DBA console; creds = game over, same as SQL*Plus sysdba.
- **extproc / external procedures** — listener-configured external procedure agents have their own execution history; check `listener.ora` configs on any file-read primitive.

Probe order for the HTTP/FTP doors is the same credential move as Phase 2, one port over:

```bash
curl -i http://198.51.100.x:8080/                           # XDB HTTP — 401 WWW-Authenticate: Basic realm="XDB"
curl -s -u ANONYMOUS: http://198.51.100.x:8080/             # ANONYMOUS unlock attempt
ftp 198.51.100.x 2100                                        # XDB FTP front end — same DB accounts gate it
curl -ik https://198.51.100.x:5500/em/                       # OEM Express console
```

Expected: an `XDB`-realm `401` confirms XML DB HTTP is live; an answering login on :2100 or :8080 with a *default* account means an account was hand-unlocked or an upgraded DB never rotated — both reportable (Supplement 2). **Evidence:** the realm/banner proving the surface exists, and the specific account that authenticated — never dump more of the filesystem or console than the proof needs.

## Phase 6 — Reporting

Rank: unauth listener poisoning > OS command execution via PL/SQL packages > default-cred login > SID/credential harvest position > version disclosure. Recommend: listener patch level + secure registration (CVE-2012-1675 guidance), locked/expired default accounts verified against `DBA_USERS_WITH_DEFPWD`, least-privilege grants on UTL_FILE/DBMS_SCHEDULER/Java, gateway DADs audited.

Report structure, every finding the same way: **impact-first title** ("Unauthenticated attacker can MITM all clients of the ORCL listener via TNS Poison" beats "CVE-2012-1675 present") → **preconditions** (what reach/creds were needed) → **PoC** (copy-pasteable, one request/query per step, expected vs. actual) → **evidence** (the raw payload or query result, redacted, minimal) → **remediation** (point at the exact config or code pattern — secure registration, `REVOKE ... FROM PUBLIC`, bind variables, account lock). Clean up: unlock any account you locked, drop any file/DIRECTORY/job you created, delete test schemas.

## Noise and scope discipline — what not to do at volume

Oracle punishes carelessness harder than most targets, and three of its moves are destructive by default:

- **Password guessing locks accounts.** The DEFAULT profile's `FAILED_LOGIN_ATTEMPTS = 10` means an automated wordlist locks every account it misses eleven times — including `SYS`/`SYSTEM`, which is a database-wide outage you caused. Default-pairs only (one or two tries each), serialized, authorized, and stopped on first success. A full brute is a state-changing action, not recon.
- **TNS Poison exploitation hijacks live sessions.** Stop at `tnspoison --test-module`. Registering the rogue instance reroutes real client connections through your host — a production MITM and service disruption. The test module proves the finding without touching a single session.
- **The PL/SQL execution modules run as the `oracle` OS user on the real server.** `utlfile --putFile`, `dbmsscheduler --exec`, `java`, and `externaltable` write files, run commands, and read the host filesystem. Prove the primitive with the smallest possible artifact (a benign file you name, one command's output); never drop a payload, never destroy data, and never pivot further into the OS than the write-up requires.
- **Don't fuzz the listener.** SID discovery is a finite wordlist run once; do not turn it into a thousand-entry hammer. The unauthenticated Net DoS CVEs below are *crashes* — report the version match, do not reproduce the crash on a live listener.
- **Version string ≠ patch state.** The listener banner tells you what to look up in the CVE table; it does not prove exploitability (TNS Poison and the Net CVEs hinge on configuration). Gate the claim on the behavioral probe, not the banner.

## Known CVE quick table (verified, current-year weighted)

Oracle patches on a quarterly CPU/CSPU cycle; the listener and Oracle Net are the recurring *unauthenticated, remotely reachable* surfaces, which is why they dominate this table. Figures below are from NVD / OpenCVE / Vulners / vendor trackers (oracle.com/security-alerts returns HTTP 403 to automated fetch — confirm exact patched builds against Oracle's advisory in a browser before you report a version gate).

| CVE | Component | Problem (attacker view) | Unauth over Oracle Net? | CVSS | Affected (per tracker) |
|---|---|---|---|---|---|
| CVE-2012-1675 | TNS Listener | **TNS Poison** — remote instance registration → MITM/credential harvest of every client. The landmark listener bug; configuration-gated, so still live on misconfigured listeners | **Yes** | 7.5 | 10.2–11.2.0.4 (per Oracle alert) |
| CVE-2026-47040 | Oracle Net Services / Connection Manager | Missing authentication (CWE-306) on a critical Net function — unauthenticated data access and/or DoS over Oracle Net | **Yes** | 9.1 | 19.3–19.31, 21.3–21.22, 23.4.0–23.26.2 |
| CVE-2026-83333 | Listener | Crafted packet crashes/hangs the listener — repeatable unauthenticated DoS | **Yes** | 7.5 | 23.4.0–23.26.3 |
| CVE-2026-83350 | Connection Manager (Oracle Net) | Unauthenticated remote hang/crash of CMAN | **Yes** | 7.5 | 21.3–21.23, 23.4.0–23.26.3 |
| CVE-2026-114819 | Oracle Text (RDBMS) | Low-privilege `CREATE SESSION` account over Oracle Net compromises Oracle Text (scope-change, full CIA) — a *post-login* escalation, pairs with any Phase 2 credential | No (needs a session) | 9.9 | 19.3–19.32, 21.3–21.24, 23.4.0–23.26.3 |
| CVE-2026-61211 | DBMS_CLOUD (RDBMS) | High-impact RCE-class flaw but gated on the `EXECUTE DBMS_CLOUD` privilege — authenticated, not a pre-auth listener bug | No (Execute-gated) | 9.9 | per Oracle cpujul2026 |

Reading the table: rows marked **Yes** are reachable from Phase 0's position with no credentials — they are your pre-auth checklist the moment you have the version from the banner. The `No` rows are Phase 3 material — what a low-privilege session escalates into once Phase 2 lands. CVEs older than ~a year (the 2012 Poison bug aside, which is still a live *technique*) are out of scope for this table by design: the method is the product, not the archaeology.

## Coverage closeout — falsifiable claims

Know when you are done, and be able to defend it. Frame coverage as claims you actively tried to *disprove* — a claim you attacked and could not break is evidence; a ticked checkbox is not. Record the method, the probe, the result, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The listener leaks version/SID/instance detail to an anonymous peer | `STATUS`/`services` are refused (listener password / valid-node-checking) and only a version banner answers |
| A valid SID/service name is discoverable without credentials | neither `sidguesser` nor `servicenameguesser` validates any name in the realistic wordlist |
| A default or weak credential logs in | the short default-pairs list fails against every discovered account and `dba_users_with_defpwd` (once you have a session) shows no `OPEN` default accounts |
| The listener accepts a rogue instance registration (TNS Poison) | `tnspoison --test-module` reports the registration rejected (secure register / valid-node-checking) |
| A low-privilege session reaches an OS file/command primitive | `utlfile`/`externaltable`/`dbmsscheduler`/`java` all fail `--test-module` and no DIRECTORY object or dangerous package is granted to `PUBLIC` |
| A definer-rights procedure escalates privilege | no accessible SYS/APP definer procedure builds SQL from unbound input |
| A side-door surface (XDB :8080/:2100, APEX, OEM :5500) answers a default login | each either is absent or rejects every default/anonymous credential |
| The deployed version carries an unauth Net/Listener CVE | the banner version is outside every affected range in the table *and* the behavioral probe (for Poison) is negative |

The claims you can rarely close from outside without source: whether a definer-rights procedure concatenates input (needs the PL/SQL body), and the exact patched build behind a version string (Oracle's advisory, read in a browser). Name those as residual risk tied to the customer's patch/config state, not as properties you proved.

## Tool map (prose)

odat (Oracle Database Attacking Tool — the all-in-one: sidguesser, servicenameguesser, passwordguesser, utlfile, dbmsscheduler, java, externaltable, tnspoison, privesc; tested against 10g–19c) as the primary weapon; tnscmd10g for raw listener commands; nmap NSE oracle-sid-brute (+ the `oracle-sids` wordlist); metasploit's `auxiliary/scanner/oracle/sid_brute` and `auxiliary/scanner/oracle/oracle_login`; SQL*Plus (or Oracle's free instant client) for interactive sessions. The tools vault holds per-tool reference notes.

## Supplement (2026-11-13): listener/TNS refinements from the HackTricks cross-check

Rewritten from HackTricks (src/network-services-pentesting/1521-1522-1529-pentesting-oracle-listener.md), CC BY-NC 4.0, accessed 2026-11-13 (the referenced `pentesting-oracle-database.md` page does not exist in the local HackTricks tree — only the listener page was available). Tool and gating claims re-verified against nmap nsedoc, kali.org, and the Oracle 21c documentation before writing.

- **A second nmap listener probe**: beyond `oracle-sid-brute`, the `oracle-tns-version` NSE decodes the **VSNNUM** version number out of the TNS listener — a version read that does not need any client library (runs under plain `-sV`). Use it for the Phase 0 patch-level picture before tnscmd10g/ODAT interaction.
- **ODAT installation reality**: on Kali it is packaged — `sudo apt install odat` — and the project's GitHub Releases page ships bundled builds that carry the Oracle client dependencies, which is otherwise the painful part of standing ODAT up.
- **Report the gate, not the module name (UTL_FILE / external tables)**: Oracle's own 21c documentation frames UTL_FILE access as the *intersection* of two privilege layers — READ/WRITE grants on the DIRECTORY object **and** the database process's OS permissions on the backing directory (files it creates are owned by the shadow-process owner, i.e. the oracle OS account). The external-table `PREPROCESSOR` clause is the same story with execution: it runs your named program for every data file, gated by access to its directory object, executing as the database's OS user. When a chain stalls at `utlfile`/`externaltable`, check both layers before concluding the account is useless — and when it succeeds, the finding is "OS file write/read as the oracle user", which is still not OS command execution until a consuming path exists. Symmetrically, never write up "SYSDBA = server compromise": listener access, a login, or SYSDBA administrative privilege alone does not establish an OS-level outcome.
- **Listener-administrative credentials are not database credentials**: on legacy listeners, the administrative operations (the lsnrctl CONTROL block — stop/status/config saves) are protected separately, by a listener password, from database logins. A leaked database account does not unlock listener administration and vice versa; when a target exposes both surfaces, test the credentials against the right one before declaring them dead.

(HackTricks' remaining listener content — the 1521 default, the version → services/SIDs → credentials workflow, ODAT `all`, and the authorization caution on brute force — was already covered in Phases 0-2 above.)

## Supplement 2 (2026-11-13): ports cheat-sheet cross-check

From six2dez/pentest-book enumeration/ports.md (no license — rewritten with attribution); oscanner verified against its Kali package page (usage syntax included), the Oracle 9i default-accounts document against docs.oracle.com itself. The tnscmd10g listener verbs, the nmap oracle scripts, the ODAT module battery (sidguesser / passwordguesser / all / utlfile / externaltable) and the metasploit sid_brute / oracle_login pair were already covered in Phases 0–3 and Supplement 1 — skipped.

- **oscanner** — the Oracle assessment scanner that predates ODAT's all-in-one era: `oscanner -s 198.51.100.x -P 1521` enumerates SIDs off the listener and attempts default-credential validation per SID in one run (Kali packages it). ODAT remains the primary; oscanner is the lightweight second opinion on stubborn listeners, and its SID service file doubles as another wordlist source for Phase 1.
- **Oracle XML DB's FTP listener on 2100/tcp** — XDB can expose the database filesystem through an FTP front end on 2100, the file-transfer sibling of its HTTP front end on 8080 (Phase 5). The accounts that gate it are the database's own, and Oracle's 9.2-era documentation carries the full default-accounts table — with the explicit note that DBCA locks and expires every default account on a successful install. So an *answering* default login on 2100 means one of two failures: an account unlocked by hand, or an upgraded database that never rotated — both reportable. Same credential move as Phase 2, one port over.

## References

Primary sources consulted for the 2026-12-02 enrichment (version gates, flag semantics, protocol behavior, and current-year advisories). Oracle's own advisory pages return HTTP 403 to automated fetch, so CVE figures were read from NVD / OpenCVE / Vulners / vendor trackers and should be reconfirmed against Oracle's advisory in a browser before a version gate is reported.

- Oracle Security Alert CVE-2012-1675 (TNS Listener Poison) — https://www.oracle.com/security-alerts/alert-cve-2012-1675.html
- Oracle Critical Patch Update — July 2026 (CVE-2026-47040 Oracle Net Services, CVE-2026-61211 DBMS_CLOUD) — https://www.oracle.com/security-alerts/cpujul2026.html
- Oracle Critical Security Patch Update — September 2026 (CVE-2026-83333 Listener, CVE-2026-83350 Connection Manager) — https://www.oracle.com/security-alerts/cspusep2026.html
- Oracle Critical Security Patch Update — November 2026 (CVE-2026-114819 Oracle Text) — https://www.oracle.com/security-alerts/cspunov2026.html
- CVE-2026-47040 (Oracle Net Services missing authentication, CWE-306, CVSS 9.1) — https://www.sentinelone.com/vulnerability-database/cve-2026-47040/ ; https://vulners.com/rapid7/RAPID7:CVE-2026-47040
- CVE-2026-83333 (Listener DoS) — https://app.opencve.io/cve/CVE-2026-83333 ; CVE-2026-83350 (Connection Manager DoS) — https://www.sentinelone.com/vulnerability-database/cve-2026-83350/
- CVE-2026-114819 (Oracle Text, low-priv, CVSS 9.9) — https://www.cve.org/CVERecord?id=CVE-2026-114819
- Oracle Database Security Guide 11.2 — Securing User Accounts / `DBA_USERS_WITH_DEFPWD` — https://docs.oracle.com/cd/B28359_01/server.111/b28337/tdpsg_user_accounts.htm
- Oracle Database Security Guide 19c — Using a Password Management Policy (profiles, `FAILED_LOGIN_ATTEMPTS`) — https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/using-password-management-policy.html
- Oracle Database Security Guide 26 — Definer's Rights and Invoker's Rights (definer-rights PL/SQL escalation; SYSDBA disabled during definer execution since 12.1) — https://docs.oracle.com/en/database/oracle/oracle-database/26/dbseg/definers-rights-and-invokers-rights.html
- nmap NSE — `oracle-tns-version` (VSNNUM decode) and `oracle-sid-brute` — https://nmap.org/nsedoc/scripts/oracle-tns-version.html ; https://nmap.org/nsedoc/scripts/oracle-sid-brute.html
- ODAT (quentinhardy/odat) README + module reference — https://github.com/quentinhardy/odat ; Kali package — https://www.kali.org/tools/odat/
- tnscmd10g (Kali / red-database-security) — https://www.kali.org/tools/tnscmd10g/
