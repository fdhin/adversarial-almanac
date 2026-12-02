---
technology: "Fortinet FortiOS / FortiGate SSL VPN (sslvpnd attack surface)"
kind: bug-bounty-methodology
audience: ai-agent
status: upstream-only
family: network-security
version: "1.1"
last-refresh: "2026-12-02"
provenance: "upstream-only; zero corpus evidence by design — version gates, mechanisms, workarounds and IoCs transcribed from Fortinet PSIRT FG-IR-18-384 / FG-IR-23-097 / FG-IR-24-015 / FG-IR-22-398 and the Fortinet PSIRT blogs on CVE-2023-27997 and FG-IR-22-398 (fetched 2026-11-13); exploit chain detail from the Bishop Fox and Lexfo writeups those advisories connect to; the 'CVE-2019-1570x backdoor cohort' claim was verified against cve.org CNA records and REFUTED (Phase 5); source: \"six2dez/pentest-book (enumeration/ports.md, Port 541 section, no license — rewritten with attribution), accessed 2026-11-13\". Enrichment 2026-12-02 toward the FastAPI methodology standard (triage table, config VULNERABLE/SECURE pairs, current-year live-technique phases, verified CVE quick table, falsifiable-claims closeout, References): added CVE-2024-55591 / CVE-2025-24472 admin-plane WebSocket/CSF authentication bypass (FG-IR-24-535; CISA KEV 2025-01-14; CWE-288 super-admin; verified against NVD, Tenable plugin 324976, CERT-EU 2025-003) and CVE-2020-12812 SSL-VPN two-factor bypass by username case (FG-IR-19-283; renewed active-exploitation advisory 2025-12; mechanism and exact `username-case-sensitivity` remediation verified against Fortinet community technical-tip 99253 and BleepingComputer 2025-12-29); every pre-existing CVE fact left intact."
---

# Fortinet FortiOS SSL-VPN bug-bounty methodology

Companion overview: [[fortinet]].

Scope: the pre-auth HTTPS surface of FortiOS/FortiProxy SSL-VPN (`sslvpnd`), the four critical pre-auth CVEs with vendor version gates, the adjacent **admin-plane** authentication-bypass surface (the 2024/2025 WebSocket/CSF bugs and CVE-2022-40684), the SSL-VPN **two-factor bypass** class, portal fingerprinting, loot, and compromise forensics. The generic TLS wrapper checks live in [[ssl-tls-bug-bounty]]; the sibling firewall-vendor surface in [[check-point-bug-bounty]].

This is an appliance, not a source-available web app: you cannot read the handler, so **version gates are the oracle** and the wire behaviour is the proof. Every "code pair" below is therefore a FortiOS **CLI config** pair — the vulnerable-vs-fixed *configuration state*, which is what you actually get to see and what the remediation section actually changes.

## Where the money is (triage priority)

Work a fresh FortiGate SSL-VPN target top-down. The top three rows are pre-auth and need no credentials; rows 4–6 need a foothold or a precondition; row 7 is incident-response, not a bounty.

| Priority | Class | Target shape on the wire | Validation cost | Severity |
|---|---|---|---|---|
| 1 | Pre-auth RCE in `sslvpnd` (memory corruption) | crafted HTTP to `/remote/` — `enc` param (2023) or chunked transfer parser (2024); strictly version-gated | version check only; **never** fuzz to confirm | Critical |
| 2 | Admin-plane auth bypass → super-admin | crafted request to the management interface — Node.js WebSocket / CSF proxy (CVE-2024-55591 / CVE-2025-24472) or forged `Forwarded`/CSF admin request (CVE-2022-40684) | single request; look for rogue admin + log tells | Critical |
| 3 | Pre-auth credential theft (path traversal) | `/remote/` language-resource traversal → SSL-VPN session files holding plaintext creds (CVE-2018-13379) | one known-file request | Critical (treat as breach) |
| 4 | SSL-VPN two-factor bypass | case-variant username on a remote-auth + local-2FA account (CVE-2020-12812) | one login attempt, benign | High |
| 5 | Credential replay / weak portal auth | harvested creds vs `/remote/login` when 2FA is off | one login | High |
| 6 | Tunnel/web-mode loot after any foothold | routes, DNS, bookmarks, config export, stored secrets | authenticated enumeration | High (impact mapping) |
| 7 | Compromise forensics / IoC hunt | implant file set + crash logs on any reachable appliance | IR, not offence | n/a |
| 8 | TLS wrapper posture on the portal listener | run the [[ssl-tls-bug-bounty]] checklist against the listener | passive | Low–Med |

Rows 1 and 2 are where the payouts and the real-world breaches both are, but row 1 is the one you *must not* try to prove by detonation on a live target — a failed heap overflow is a `sslvpnd` crash, i.e. a denial of service against a security appliance. Gate on the advisory's affected-version table, not on a PoC.

## Operating discipline (read before touching the target)

- **Single request, low volume.** Every technique here confirms on one or a handful of requests. There is nothing to fuzz: these are known bugs with known gates. A request flood against `sslvpnd` is a DoS against a firewall, which is almost never in scope.
- **Memory-corruption bugs are detonation-gated.** Confirm them from the version string plus the pre-auth fingerprint, and only ever send a weaponized request against a target where crashing the SSL-VPN daemon is *explicitly authorized* (lab, or a program that permits it on a named device). Absence of a crash proves nothing — public exploits for these bugs detonate reliably only on specific builds.
- **Credential-theft and traversal hits are breaches, not findings.** CVE-2018-13379 has years of ransomware use behind it; if a session file comes back with plaintext creds, you have evidence of a mass-exploited exposure, report it as such and stop reading data.
- **Evidence to keep at every step:** the exact request, the exact response (status, headers, body), the version/build string from `/remote/info`, the UTC timestamp, and the source IP you tested from. For admin-plane bypasses, screenshot any rogue admin account and capture the crash/auth log lines. Redact creds; never pull more session data than the one-file proof needs.

## Phase 0 — Fingerprint the portal

Preconditions: an in-scope IP and a TLS listener that answers. Goal: confirm FortiOS SSL-VPN, pin the exact build, and collect the baseline responses you will gate every later phase on.

```bash
nmap -Pn -sV -p 443,8443,10443 198.51.100.10        # HTTPS admin + SSL-VPN listeners
curl -sk https://198.51.100.10/remote/info          # pre-auth platform info
curl -sk https://198.51.100.10/remote/login         # portal page: product fingerprint
```

Expected shape of a FortiOS SSL-VPN portal: `/remote/login` returns the Fortinet SSL-VPN portal HTML (login form, `/remote/` asset paths, often a `logindisclaimer`), and `/remote/info` answers *pre-auth* with a JSON/structured platform blob. `Server:` headers are frequently stripped or generic, so the `/remote/` path family is the stronger tell than any banner.

Decision points:

- `/remote/info` answering pre-auth confirms FortiOS SSL-VPN and leaks platform detail. Research on CVE-2023-27997 shows it also yields a salt derived from `sslvpnd` start time — the last ingredient of that bug's decryption (Phase 2). Capture this response verbatim: it is both fingerprint and exploit input.
- `/remote/logincheck` (credential POST) and `/remote/hostcheck_validate` are the two endpoints that parse the hex `enc` parameter — the 2023/2024 memory-corruption surfaces. Confirm they exist (they 4xx without a valid body) but do **not** feed them crafted `enc` on a live target.
- The administrative GUI and REST API commonly share the same HTTPS listener. The admin-side siblings are the authentication-bypass bugs in **Phase 4A** — FG-IR-22-377 / CVE-2022-40684 and the 2024/2025 FG-IR-24-535 WebSocket bypass. Fortinet's own reporting on Volt Typhoon lists one IoC pair for CVE-2022-40684 — rogue admin accounts named `fortinet-tech-support` / `fortigate-tech-support`. Check for those accounts in any authenticated enumeration.
- 541/tcp open is a Fortinet SSL-VPN service marker from the vendor's port matrix — a fallback fingerprint when the HTTPS listener is filtered.
- Do not trust the portal's look for versioning; gate every finding on advisory version tables, not page cosmetics. A portal whose login page looks current can still be on a 6.0.x-fixable build.

Evidence to capture: `/remote/info` body (version/build + salt), `/remote/login` HTML, the open-port list, and a note of whether the admin GUI answers on the same listener (this decides whether Phase 4A is in reach from the internet).

## Phase 1 — CVE-2018-13379: pre-auth path traversal (FG-IR-18-384)

Vendor facts (verified against the PSIRT page): a path traversal in the SSL VPN web portal's **language resource request** lets an unauthenticated attacker download FortiOS system files via crafted HTTP resource requests. The advisory explicitly acknowledges that exploit code circulating for it "obtain[s] the credentials of logged in SSL VPN users" — the disclosure writeup it links (DEVCORE's Orange Tsai and Meh Chang, who reported the bug) shows the traversal reading SSL-VPN session files that hold usernames and passwords in plaintext.

Affected (gated on SSL-VPN being enabled in web or tunnel mode):

- FortiOS 6.0.0–6.0.4, 5.6.3–5.6.7, 5.4.6–5.4.12 — fix in 5.4.13 / 5.6.8 / 6.0.5 / 6.2.0+
- FortiProxy 2.0.0, 1.2.0–1.2.8, 1.1.0–1.1.6, 1.0.0–1.0.7 (per the CVE record)

Operator sequence: probe the language-resource request with a traversal payload aimed at a session/system file, harvest credentials from any session file returned, then replay them against the portal login. CISA added the CVE to its exploited-vulnerabilities catalog in November 2021 after years of ransomware-crew use — treat a hit as a breach, not a finding. Two-factor authentication on the portal is the vendor's stated mitigation that blunts credential reuse; when 2FA is on, pivot to Phase 1A (the 2FA *bypass*) and to Phases 2/3/4. Non-destructive validation: request one known file and stop; this bug needs no payload fuzzing to confirm.

Decision points and evidence:

- A 200 that returns the session-file contents (look for `var0`/username/password structure in the SSL-VPN session blob) is the breach signal. Capture one record, redact the credential, note that further reads are unnecessary.
- A 403/404/empty on the known file against a build *inside* the affected range usually means a partial patch or a WAF in front — record it and gate on the version, not the single negative.
- If 2FA is enforced, stolen portal creds alone will not log in — this is exactly the junction that makes **Phase 1A** valuable.

```text
# VULNERABLE config state — SSL-VPN enabled (either mode) on an in-range build, no 2FA
config vpn ssl settings
    set source-interface "wan1"
    set source-address "all"
    set servercert "self-sign"
end
# web-mode OR tunnel-mode on an affected FortiOS build == exposed

# SECURE config state — upgrade past the fix floor AND remove the exposure where unused
config vpn ssl settings
    unset source-interface          # unbinds the listener where SSL-VPN is not needed
end
# + enforce 2FA on every SSL-VPN account (blunts credential replay; see Phase 1A for its own bypass)
```

## Phase 1A — CVE-2020-12812: SSL-VPN two-factor bypass by username case (FG-IR-19-283)

This phase exists because Phase 1's mitigation story ("2FA defeats credential replay") has a named, currently-exploited hole. Fortinet issued a **renewed active-exploitation advisory in December 2025** for this five-year-old bug after seeing it abused in the wild again — it is a live technique, not archaeology.

Vendor facts (verified against FG-IR-19-283, the Fortinet community technical-tip, and the December 2025 reporting): FortiOS matches SSL-VPN usernames case-sensitively by default, but the backing LDAP server does not. On an account configured as a **local user with two-factor (FortiToken) that authenticates against a remote LDAP server**, logging in with the exact-case username (`jsmith`) matches the local entry and prompts for the token — but logging in with **any other capitalization** (`Jsmith`, `jSmith`) *misses* the local entry entirely. FortiOS then falls through to the SSL-VPN policy's user groups, finds the LDAP server, authenticates the case-insensitive name against LDAP, matches the LDAP group — and logs the user in **with no token requested**. CWE-287 / CWE-178.

Preconditions (all must hold): a local user entry with `set two-factor fortitoken` whose `type` is `ldap`; that same user is a member of an LDAP group; that LDAP group is bound to a FortiGate user group used by an SSL-VPN policy. The attacker needs the LDAP-valid password (e.g. from Phase 1, from a breach dump, or from password spraying where permitted) but **not** the token.

Fix floors: FortiOS 6.0.10 / 6.2.4 / 6.4.1 (where the per-user CLI option was introduced).

Operator sequence: with one set of valid LDAP creds, attempt the SSL-VPN login twice — once with the exact username case, once with a capitalization variant — and compare whether the second factor is demanded. A variant login that skips the token and succeeds is the finding. This is a single benign login attempt per case; it is not a brute force.

```text
# VULNERABLE — case-sensitive match (the default) lets a case-variant login skip the token
config user local
    edit "jsmith"
        set type ldap
        set ldap-server "LDAP1"
        set two-factor fortitoken
        set fortitoken "FTKxxxxxxxxxxxxxxxxxx"
        set username-case-sensitivity enable      # default; "Jsmith" misses this entry -> no token
    next
end

# SECURE — case-insensitive match forces the token for EVERY capitalization
config user local
    edit "jsmith"
        set username-case-sensitivity disable     # renamed 'username-sensitivity' from v5.6.14/6.0.13/6.2.10/6.4.7/7.0.1
    next
end
# Equivalent hardening Fortinet names: keep token users in LDAP groups that are NOT bound on the
# FortiGate, or use FortiAuthenticator as a RADIUS server (case-insensitive, token bound to user).
# And upgrade past 6.0.10 / 6.2.4 / 6.4.1.
```

Evidence: the two login transcripts (exact-case prompts for token; variant-case does not), the account's auth type if observable, and the resulting session. Report impact as "2FA is not enforced for this account class," i.e. the control the customer paid for is bypassable with password-only.

## Phase 2 — CVE-2023-27997: pre-auth heap overflow in sslvpnd (FG-IR-23-097)

Vendor facts (verified against the PSIRT page and Fortinet's analysis blog): heap-based buffer overflow [CWE-122] in FortiOS and FortiProxy SSL-VPN **pre-authentication**; CVSSv3 9.8; unauthenticated RCE via crafted requests; discovered externally by Charles Fol and Dany Bach (LEXFO) *and* by Fortinet's own post-incident code audit of the SSL-VPN module launched after the 2022 bug; Fortinet stated it "may have been exploited in a limited number of cases"; CISA listed it as exploited in June 2023. Later Fortinet updates note instances where attackers used it to download the config and add a malicious `super_admin`. Fix floors: FortiOS 7.2.5 / 7.0.12 / 6.4.13 / 6.2.14 / 6.0.17 (7.4 not affected); FortiProxy 7.2.4 / 7.0.10 / 2.0.13.

Mechanism (from the LEXFO/Bishop Fox exploit research): the `enc` GET parameter on `/remote/hostcheck_validate` and `/remote/logincheck` is hex-decoded into a `fsv_malloc` buffer of `strlen(enc)/2 + 1`, then decrypted with a custom MD5-chained keystream seeded by a salt plus the static string `GCC is the GNU Compiler Collection.` — the salt is obtainable from `GET /remote/info`. The decrypted length field is bounds-checked against the *hex-string* length instead of the decoded buffer length, giving an out-of-bounds write. FortiOS jemalloc (contiguous chunks, LIFO freelists, no hardening) makes the subsequent heap grooming deterministic. Bishop Fox demonstrated a full RCE exploit and reported roughly 490,000 exposed SSL-VPN interfaces at advisory time with most still unpatched a month later.

Validation discipline and decision points:

- Confirm the surface, not the bug: the two endpoints answer, and `/remote/info` hands you the salt. That plus a build inside the affected table is the finding on a bounty. **Do not** send a crafted `enc` to a live, non-authorized target — a misjudged write crashes `sslvpnd`.
- The salt in `/remote/info` is daemon-start-time-derived; capture it alongside the version so a reviewer can see the decryption precondition is met.
- If `super_admin` accounts you did not create appear during an IR-flavoured engagement, pair this phase with the Phase 4 IoC hunt — this bug's documented post-exploitation is config theft plus rogue-admin creation.

Evidence to capture: the version/build, the `/remote/info` salt, and confirmation that `/remote/logincheck` + `/remote/hostcheck_validate` respond. State the detonation boundary you did not cross.

## Phase 3 — CVE-2024-21762: out-of-bounds write in sslvpnd (FG-IR-24-015)

Vendor facts (verified against the PSIRT page): out-of-bounds write [CWE-787] in FortiOS and FortiProxy; remote **unauthenticated** code/command execution via specially crafted HTTP requests; CVSSv3 9.8; flagged "potentially being exploited in the wild" on publication day (February 2024) and promptly reflected in CISA's exploited-vulnerabilities catalog. Workaround: disable SSL-VPN entirely — the advisory states in bold that disabling web mode is NOT a valid workaround, confirming the bug sits in the daemon's request handling, not the browser-portal layer. The vendor's IPS virtual patch name (`HTTP.Chunk.Length.Invalid.`) points at the bug class: crafted chunked transfer-encoding lengths. Fix floors: FortiOS 7.4.3 / 7.2.7 / 7.0.14 / 6.4.15 / 6.2.16 / 6.0.18; FortiProxy 7.4.3 / 7.2.9 / 7.0.15 / 2.0.14 (1.x all versions: migrate). Public weaponized exploits were scarce at disclosure; validate targets by version gates, not by "no public PoC".

Technique read and decision points:

- The IPS signature name is the tell: the trigger is malformed **chunked transfer-encoding length** handling in the pre-auth HTTP path. That tells you where the bug lives (request framing) and why web-mode-off does not help (the daemon parses the request before any mode logic).
- The confirmation move on a bounty is the same as Phase 2: build inside the table + SSL-VPN daemon present. Crafted chunked bodies to prove the write are detonation and are out of scope unless explicitly authorized.
- Because exploitation and patching dates clustered tightly, gate strictly on the per-branch fix floor — the range reaches from 7.4 down to a 6.0.18-fixable build, so "it looks modern" is not a pass.

Evidence: version/build, SSL-VPN state, and the explicit note that you gated on version rather than detonating. If the program runs IPS, record whether `HTTP.Chunk.Length.Invalid.` is present as a compensating control (it is a virtual patch, not a fix).

## Phase 4 — CVE-2022-42475: heap overflow exploited in the wild (FG-IR-22-398)

Vendor facts (verified against the PSIRT page and Fortinet's forensic blog): heap-based buffer overflow [CWE-122] in FortiOS SSL-VPN; remote unauthenticated code execution; CVSSv3 9.3; **exploited in the wild** — Fortinet received a compromised appliance from a government-sector victim, and its blog describes an "advanced actor" with highly targeted governmental attacks. Fix floors: FortiOS 7.2.3 / 7.0.9 / 6.4.11 / 6.2.12 / 6.0.16 (5.x and older: migrate); FortiProxy 7.2.2 / 7.0.8 / 2.0.12.

Compromise indicators (from the PSIRT page — run these on any suspect FortiGate):

```text
log:    Logdesc="Application crashed", msg containing
        "application:sslvpnd ... Signal 11 received, Backtrace:"
files:  /data/lib/libips.bak     /data/lib/libgif.so
        /data/lib/libiptcp.so    /data/lib/libipudp.so
        /data/lib/libjepg.so     /var/.sslvpnconfigbk
        /data/etc/wxd.conf       /flash
```

The implant is a generic Linux backdoor customized for FortiOS; `/data/lib/libips.bak` masquerades as the IPS engine library while the real `libips.so` is zeroed. Egress to the advisory's listed external IPs is the network-side signal. Bishop Fox's public exploit for this bug validates targets across versions but only fully detonates on specific old builds — absence of a crash proves nothing.

How to run this phase (it is IR, not offence): on an appliance you are authorized to examine, pull the crash log (`diagnose debug crashlog read` / event logs) and check for the `sslvpnd` Signal 11 backtrace pattern, then check the file set above against known-good hashes. A `libips.bak` present while `libips.so` is zero-length is high-confidence implant. Evidence: the crashlog excerpt, the file listing with sizes, and any egress to advisory IPs from flow data. This is a breach report, not a bounty submission.

## Phase 4A — Admin-plane authentication bypass (current-year live technique)

The management interface is a *second* pre-auth surface on the same appliance, and it carried the most-exploited Fortinet bug of 2025. If the admin GUI/REST listener answers from your test position (checked in Phase 0), this phase is in reach.

**CVE-2024-55591 / CVE-2025-24472 (FG-IR-24-535).** Authentication Bypass Using an Alternate Path or Channel [CWE-288]; a remote attacker gains **super-admin** privileges by sending crafted requests to the management interface's **Node.js WebSocket module** (CVE-2024-55591) or via crafted **CSF proxy requests** (CVE-2025-24472, the same advisory's second vector). CVSS 9.6–9.8 depending on source. Exploited as a zero-day since **November 2024**; CISA KEV **2025-01-14**. Affected: FortiOS 7.0.0–7.0.16; FortiProxy 7.0.0–7.0.19 and 7.2.0–7.2.12. Fixed: FortiOS 7.0.17+, FortiProxy 7.0.20+ / 7.2.13+.

The post-exploitation tell is consistent across public incident reports: the bypass is used to **create rogue admin accounts** and local users, then pivot. The watchTowr team published a non-destructive check for the bypass; prefer a published checker's methodology over re-deriving the raw request against a live box.

Validation and decision points:

- The in-scope, non-destructive confirmation is: build inside the affected table **and** the admin interface reachable from your position. That alone is a reportable exposure for a bug with active KEV status.
- The breach confirmation is an **unexpected admin or local-user account** — enumerate `config system admin` and local users; a `super_admin` you cannot attribute, or the Volt Typhoon `fortinet-tech-support` / `fortigate-tech-support` names (that pair is the CVE-2022-40684 tell, but any unattributed super-admin is the signal), is the evidence. Screenshot it and capture the admin-login audit log.
- Primary mitigation Fortinet and the trackers name: disable HTTP/HTTPS admin access on internet-facing interfaces, or restrict it with trusted hosts / a local-in-policy. That mitigation is also the fix for the pre-patch window.

**CVE-2022-40684 (FG-IR-22-377).** The earlier admin-plane authentication bypass on the same interface family — a forged request (via the CSF/`Forwarded` trust path) authenticates as admin to the REST API/GUI. Fortinet tied its exploitation to the Volt Typhoon campaign through the rogue-account names above. One line of context only: it is older, but the *admin-plane trusted-host* remediation below closes it and CVE-2024-55591 alike.

```text
# VULNERABLE — admin GUI/REST reachable from any source, no trusted-host allowlist
config system admin
    edit "admin"
        set accprofile "super_admin"
        # no trusthost set -> reachable from 0.0.0.0/0, incl. the internet
    next
end
config system global
    set admin-port 443
    # HTTPS admin bound on the internet-facing interface
end

# SECURE — admin plane pinned to management ranges; untrusted sources dropped
config system admin
    edit "admin"
        set trusthost1 198.51.100.0/24      # management network only
    next
end
# + a local-in-policy dropping the admin/HTTPS ports from untrusted sources,
#   and upgrade past the FG-IR-24-535 / FG-IR-22-377 fix floors.
```

Evidence: the reachable-admin fingerprint from Phase 0, the version/build gate, and — for any confirmed bypass or IR engagement — the rogue-account listing plus admin audit log. This is Critical: super-admin on the firewall is total device compromise.

## Phase 5 — Trap: the "CVE-2019-1570x FortiOS backdoor cohort" does not verify

A recurring third-party claim labels CVE-2019-15704, CVE-2019-15706 and CVE-2019-15707 a "FortiOS backdoor cohort" (unauthorized file download / SSH magic-hash bypass / daemon heap overflow in 5.6.x builds). Verified against the authoritative CVE records (CNA: Fortinet, Inc.), all three IDs belong to different, minor bugs:

- **CVE-2019-15704** — cleartext storage in **FortiClient for Mac** (SSL-VPN session info readable from the console log); FG-IR-19-227.
- **CVE-2019-15706** — stored XSS in the **SSL-VPN portal** of FortiOS/FortiProxy, authenticated attacker, CVSS 4.0; FG-IR-19-223.
- **CVE-2019-15707** — improper access control in the **FortiMail** admin webUI (unauthorized config-backup download); FG-IR-19-237.

None is a FortiOS backdoor. Refuse the mapping in reports, and treat any writeup pairing those IDs with backdoor mechanics as miscited. Late-2019 public research did allege backdoor-like behavior in specific FortiOS 5.6.x builds; this methodology records that the CVE attachment to those allegations fails verification, and that a sibling advisory number (FG-IR-23-130) is *also* commonly mis-cited for CVE-2023-27997 — that number is a FortiSIEM command-injection advisory; the correct one is FG-IR-23-097. Standing rule: resolve every Fortinet CVE↔IR pair against the PSIRT/CNA record before writing it down.

## Phase 6 — Loot: web mode vs tunnel mode, and post-auth

- **Web mode** (clientless): bookmarks and plugin launchers (RDP/SSH/SMB proxies) map the internal application estate; portal session state is the prize. The 2019 traversal's session-file loot (Phase 1) is the canonical example — plaintext credentials for currently-logged-in users.
- **Tunnel mode** (FortiClient): authenticated access yields routes, DNS settings and full internal reachability — after any Phase 1 credential replay or Phase 1A 2FA bypass, chart the tunnel's allowed subnets; that map is the real deliverable, not the shell.
- **Admin access**: with administrator credentials (or a Phase 4A super-admin bypass), the config export names every interface, VPN peer and stored secret; the rogue-account names from Phase 0/4A double as a quick compromise check.

Loot discipline: enumerate, do not exfiltrate. For web mode, list the bookmarks/launchers rather than pivoting through them unless the internal estate is in scope. For tunnel mode, record the allowed-subnet map (the authorization impact) before using it. For admin access, one config export redacted to interface/peer names is the proof; stored secrets stay redacted.

## Phase 7 — Reporting the fix

Upgrade to at least the per-CVE floors above (vendor upgrade-path tool exists; LivePatch-style partial patches are not a substitute for these), disable the SSL-VPN service entirely where it is unused (both modes — the 2019 and 2024 workarounds only work with the daemon off), restrict the admin GUI/REST API to management addresses (closes Phase 4A), enforce 2FA on SSL-VPN accounts (the vendor's stated counter to Phase 1 credential replay) **and** set `username-case-sensitivity disable` / `username-sensitivity disable` on remote-auth local-2FA accounts (the counter to the Phase 1A bypass), and hunt the Phase 4 artifacts on anything that was reachable during the exposure window.

Report structure that lands with a triager:

1. **Title — impact first.** "Unauthenticated super-admin on the FortiGate management interface (CVE-2024-55591, build gate confirmed)" beats "auth bypass found".
2. **Preconditions.** Reachable listener, exact build, nothing exotic.
3. **PoC.** The single request/response or login transcript, with the version gate shown. For memory-corruption bugs, the gate *is* the PoC on a bounty — state that detonation was deliberately not attempted.
4. **Evidence.** Redacted response bodies / screenshots; the UTC timestamp and source IP; never more session data than the proof needs; clean up any test account.
5. **Remediation.** Point at the exact config pair / fix floor above — it signals you understand the root cause and gives the defender a copy-paste change.

Severity rules of thumb for this surface: pre-auth RCE or admin-plane super-admin bypass — Critical; pre-auth credential theft — Critical (it is a breach); 2FA bypass — High; credential replay without 2FA — High; TLS/hardening notes — Low–Info.

## Noise and scope discipline — what NOT to do at volume

- **Do not fuzz `sslvpnd`.** The pre-auth RCEs are known bugs with known gates; there is no value in sending mutated `enc` or chunked payloads, and a bad write is a firewall-wide DoS. One crafted request is the whole technique, and only in an authorized detonation window.
- **Do not credential-stuff the portal.** Password spraying `/remote/login` at volume trips account lockouts and is a DoS/abuse pattern; the login attempts in Phases 1A/5 are single, benign, and use creds you already hold.
- **Do not port-scan the internal network after a tunnel foothold** unless the internal estate is explicitly in scope — map the *allowed subnets* from config, which is the authorization finding, without touching them.
- **Do not replay a weaponized admin-bypass request against a production device** — prefer a published non-destructive checker's methodology, and treat the version gate plus reachable listener as the reportable exposure.
- **Do not harvest session data past the proof.** One redacted record from a traversal or web-mode portal is evidence; pulling every session is exfiltration.
- **Never trust page cosmetics for version.** The affected-version tables are branch-wide; gate on the build string from `/remote/info`, re-verified against the PSIRT page.

## Verified CVE quick table

Current-year / currently-exploited rows first; the older pre-auth RCEs are the standing gates. Every row verified against the Fortinet PSIRT advisory plus a second source (NVD / CISA KEV / vendor community tip) as noted in References.

| CVE | FG-IR | Surface | Class | Fix floor (FortiOS) | Status |
|---|---|---|---|---|---|
| CVE-2024-55591 | FG-IR-24-535 | Admin mgmt Node.js WebSocket | Auth bypass → super-admin (CWE-288) | 7.0.17 (FortiProxy 7.0.20 / 7.2.13) | KEV 2025-01-14; 0-day since Nov 2024 |
| CVE-2025-24472 | FG-IR-24-535 | Admin mgmt CSF proxy | Auth bypass → super-admin (CWE-288) | 7.0.17 (FortiProxy 7.0.20 / 7.2.13) | Same advisory; 2nd vector |
| CVE-2020-12812 | FG-IR-19-283 | SSL-VPN login (remote-auth + local 2FA) | 2FA bypass by username case (CWE-287/178) | 6.0.10 / 6.2.4 / 6.4.1 | Renewed active-exploitation advisory Dec 2025 |
| CVE-2024-21762 | FG-IR-24-015 | `sslvpnd` chunked HTTP parser | OOB write, pre-auth RCE (CWE-787) | 7.4.3 / 7.2.7 / 7.0.14 / 6.4.15 / 6.2.16 / 6.0.18 | KEV; "potentially exploited" at disclosure |
| CVE-2023-27997 | FG-IR-23-097 | `sslvpnd` `enc` param | Heap overflow, pre-auth RCE (CWE-122) | 7.2.5 / 7.0.12 / 6.4.13 / 6.2.14 / 6.0.17 | KEV Jun 2023; config theft + rogue super_admin |
| CVE-2022-42475 | FG-IR-22-398 | `sslvpnd` | Heap overflow, pre-auth RCE (CWE-122) | 7.2.3 / 7.0.9 / 6.4.11 / 6.2.12 / 6.0.16 | Exploited in the wild (govt targets) |
| CVE-2022-40684 | FG-IR-22-377 | Admin REST/GUI (CSF/Forwarded) | Auth bypass → admin (CWE-288) | per advisory | Volt Typhoon; `*-tech-support` rogue accounts |
| CVE-2018-13379 | FG-IR-18-384 | SSL-VPN language resource | Pre-auth path traversal → creds | 5.4.13 / 5.6.8 / 6.0.5 / 6.2.0+ | KEV Nov 2021; mass ransomware use |

CVE-2019-15704/15706/15707 are **not** a "backdoor cohort" — see Phase 5.

## Coverage closeout — falsifiable claims

Frame coverage as claims you tried to *disprove*. For each, record the method, the payload, the result — and the boundary you did not cross, so any residual-risk statement stays honest.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The SSL-VPN daemon is on a pre-auth-RCE build | `/remote/info` build string is at/above every per-branch fix floor (Phases 2–4) |
| The admin plane is reachable and bypassable | admin GUI/REST does not answer from an untrusted source, or build is ≥ FG-IR-24-535 floor (Phase 4A) |
| A pre-auth request reads credentials | the language-resource traversal returns no session data on an in-range build (Phase 1) |
| 2FA on the portal is bypassable | a case-variant login still demands the token on every tested account (Phase 1A) |
| Harvested creds log into the portal | login fails without the second factor, and no case-variant bypass exists |
| The appliance shows implant/compromise artifacts | no `sslvpnd` Signal 11 crash pattern and the file set hashes clean (Phase 4) |
| Portal traffic is exposed on the wire | the listener is TLS on every segment you can observe (handed to [[ssl-tls-bug-bounty]]) |

The claim you can rarely close from outside: whether a build *below* a fix floor is actually exploitable without detonating it. On a bounty, the honest statement is "version-gated exposure confirmed; exploitation not attempted per rules of engagement" — the gate is the evidence, the crash is the thing you deliberately did not cause.

## Appendix — tools in prose

`nmap` for listener sweeps and service fingerprints, `curl` for the pre-auth `/remote/` endpoint probes, `openssl` for the TLS wrapper checks (see [[ssl-tls-bug-bounty]]), vendor CLI output from `config vpn ssl settings` for confirming the service state and from `config system admin` / `config user local` for the admin-plane and 2FA config pairs, and the PSIRT pages themselves as the version-gate oracle — keep them open; Fortinet's affected-version tables are the ground truth this methodology cites. For the admin-plane bypass, a published non-destructive checker (e.g. the watchTowr CVE-2024-55591 check) is preferable to re-deriving the raw request against a live appliance.

## References

- Fortinet PSIRT FG-IR-18-384 (CVE-2018-13379, SSL-VPN path traversal) — https://www.fortiguard.com/psirt/FG-IR-18-384
- Fortinet PSIRT FG-IR-19-283 (CVE-2020-12812, SSL-VPN 2FA bypass by username case) — https://www.fortiguard.com/psirt/FG-IR-19-283
- Fortinet community technical tip, CVE-2020-12812 remediation (`username-case-sensitivity` / `username-sensitivity`) — https://community.fortinet.com/fortigate-3/technical-tip-description-of-cve-2020-12812-bypassing-two-factor-authentication-for-ldap-users-and-remediation-options-99253
- BleepingComputer, Fortinet warns 5-year-old FortiOS 2FA bypass still exploited (2025-12-29) — https://www.bleepingcomputer.com/news/security/fortinet-warns-of-5-year-old-fortios-2fa-bypass-still-exploited-in-attacks/
- Fortinet PSIRT FG-IR-22-398 (CVE-2022-42475, SSL-VPN heap overflow) — https://www.fortiguard.com/psirt/FG-IR-22-398
- Fortinet PSIRT FG-IR-22-377 (CVE-2022-40684, admin auth bypass) — https://www.fortiguard.com/psirt/FG-IR-22-377
- Fortinet PSIRT FG-IR-23-097 (CVE-2023-27997, SSL-VPN heap overflow) — https://www.fortiguard.com/psirt/FG-IR-23-097
- Fortinet PSIRT FG-IR-24-015 (CVE-2024-21762, SSL-VPN out-of-bounds write) — https://www.fortiguard.com/psirt/FG-IR-24-015
- Fortinet PSIRT FG-IR-24-535 (CVE-2024-55591 / CVE-2025-24472, admin auth bypass) — https://www.fortiguard.com/psirt/FG-IR-24-535
- NVD, CVE-2024-55591 — https://nvd.nist.gov/vuln/detail/CVE-2024-55591
- Tenable plugin 324976, FortiOS/FortiProxy WebSocket auth bypass (CVE-2024-55591 / CVE-2025-24472) — https://www.tenable.com/plugins/nessus/324976
- CERT-EU Security Advisory 2025-003 (CVE-2024-55591) — https://www.cert.europa.eu/publications/security-advisories/2025-003/pdf
- NVD, CVE-2020-12812 — https://nvd.nist.gov/vuln/detail/CVE-2020-12812
- Rapid7 analysis, CVE-2024-21762 exploited — https://www.rapid7.com/blog/post/2024/02/12/etr-critical-fortinet-fortios-cve-2024-21762-exploited/
- Tenable analysis, CVE-2024-21762 — https://www.tenable.com/blog/cve-2024-21762-critical-fortinet-fortios-out-of-bound-write-ssl-vpn-vulnerability
- CISA Known Exploited Vulnerabilities catalog (CVE-2018-13379, -2022-42475, -2023-27997, -2024-21762, -2024-55591) — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- cve.org CNA records (CNA: Fortinet, Inc.) for CVE-2019-15704 / -15706 / -15707 — Phase 5 refutation basis — https://www.cve.org
