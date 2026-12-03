---
technology: "AJP (Apache JServ Protocol)"
kind: bug-bounty-methodology
audience: ai-agent
family: web-platforms
version: "1.1"
source: "corpus-grounded methodology v1.0; enriched 2026-12-03 against Tomcat 9.0 AJP connector docs and current Tomcat/httpd security advisories"
provenance: "upstream-grounded: Tomcat AJPv13 spec, CVE-2020-1938 advisories (RedHat/Debian/JPCERT), connector docs. Corpus: 1 writeup (bare 8009 listener); no usable usage patterns. Enrichment 2026-12-03: deepened each phase, added code pairs, scope discipline, verified CVE table, coverage closeout, and References — verified against the Tomcat 9.0 AJP Connector reference (ajp.html, rev 9.0.124), the Tomcat 9 security page (CVE-2020-1938, CVE-2023-34981, CVE-2026-43514, CVE-2026-78383), httpd CVE-2022-26377 advisories, and the Fedora CVE-2020-1938 default-change patch."
last-refresh: 2026-12-03
---

# AJP bug bounty methodology

Target model: a Tomcat (or other servlet container) AJP connector, usually
:8009, either directly exposed or fronted by httpd over AJP. Companion
overview: [[ajp|AJP]].

**Audience and discipline.** Bug bounty hunters and red teamers operating under
written authorization. AJP has no auth, no TLS, and no rate limiting of its own
— the connector was built to trust its peer — so every probe here is
**single-packet, low-volume, evidence-first**. Two specific hazards make
volume dangerous on this protocol: a mis-formed or body-less FORWARD can pin a
worker thread (see the DoS CVEs in the quick table), and ajpShooter's shell
mode is a state-changing RCE primitive. Treat both as explicitly gated.

## Where the money is (triage table)

Work top-down on a fresh target: fingerprint first (Phase 0), then the row
whose gate you can satisfy. Ghostcat is the headline, but on a *patched* box
the attribute-trust and proxy-pair rows are where the remaining money sits.

| Priority | Surface | Gate | Pre-auth? | Payoff |
|---|---|---|---|---|
| 1 | Ghostcat file read/include (CVE-2020-1938) | Tomcat ≤9.0.30 / 8.5.50 / 7.0.99, AJP reachable | yes | Webapp file disclosure (`WEB-INF/`) — High; RCE where app stores uploads in webapp — Critical |
| 2 | Attribute-trust spoofing | app consumes `remote_user`/`ssl_*` AJP attributes; `tomcatAuthentication=false` or custom reads | yes | Identity/TLS spoof, header injection — Medium+ |
| 3 | Proxy AJP smuggling (httpd ⇄ container) | httpd mod_proxy_ajp/mod_jk fronting; httpd ≤2.4.53 (CVE-2022-26377) or Tomcat 9.0.74 (CVE-2023-34981) | varies | Request smuggling, response-header cross-request leak, cache poisoning — High |
| 4 | Connector enumeration / version fingerprint | any AJP listener | n/a | Version fingerprint, exposure scope — recon |
| 5 | DoS / secret-timing (authorized only) | current-year Tomcat (see CVE table) | yes | Thread-pin DoS; offline secret recovery — Low/Medium, gated |

Severity on rows 2–5 is decided by *how the application and deployment consume
the connector*, not by the protocol alone — always state the consuming code
path in the report.

## Phase 0 — Detect and fingerprint the connector

**Precondition:** a reachable TCP port you suspect is AJP (classic 8009; also
seen on 8010, 8011, or behind a non-standard port after a `server.xml` edit).

```bash
nmap -p 8009,8010,8009s -sV 198.51.100.10

# NSE AJP suite does the binary handshake and reports the Server header
nmap --script ajp-methods,ajp-headers,ajp-request -p 8009 198.51.100.10
# ajp-headers output includes:
#   Server: Apache-Coyote/1.1        <- Tomcat family confirmed
#   X-Powered-By, Allow, and 404/200 shapes per requested path
```

**Decision point — is this actually AJP?** AJP answers only well-formed binary
FORWARD packets (the request magic is `0x1234` client→server; replies carry
`0x4142`/"AB" server→client). Read the result three ways:

- **Closed** → connection REFUSED; nothing is listening. Stop.
- **Open but speaks HTTP** → you found a plain HTTP service on that port, not
  AJP. Pivot to the web methodology for whatever it is.
- **Open and the NSE `ajp-*` scripts return a parsed response** → confirmed AJP.
  This binary handshake is conclusive; a bare `nc`/banner grab is not.

Record the `Server` header verbatim. `Apache-Coyote/1.1` spans many Tomcat
versions — it is a **family** fingerprint, not a version. Pull the exact
version from an accompanying HTTP surface (80/8080 error page, `/manager`
realm) or, once Ghostcat is confirmed, from Ghostcat's own read of release
notes. **The version gates everything downstream** (Phase 1 affected-range,
Phase 3 hardening defaults, the CVE table), so resolving it is the single most
valuable Phase 0 output.

Debian-family note: their Tomcat ships AJP disabled by default (since 2008) —
an open 8009 there implies a hand-edited `server.xml` and correlates with
stale versions. The same inference runs in reverse on patched upstream Tomcat:
since the 9.0.31 fix the connector **binds to the loopback address by default**
and refuses to start without a `secret` (`secretRequired` defaults to `true`),
so an internet-reachable, secret-less 8009 on a modern build is itself a
configuration regression worth noting.

**Evidence to capture:** the nmap `ajp-*` script output (handshake proof +
`Server` header), the resolved exact version and how you obtained it, and the
exposure scope (internet-facing vs. internal-only — this moves severity on
every later finding).

## Phase 1 — Ghostcat file read (CVE-2020-1938)

**Precondition:** AJP confirmed (Phase 0) **and** version in the affected range
— 9.0.0.M1–9.0.30, 8.5.0–8.5.50, 7.0.0–7.0.99 (fixed 9.0.31 / 8.5.51 / 7.0.100,
Feb 2020). If you cannot resolve the version, the first read *is* the version
test: fixed builds reject the attempt (see the decision point below).

Mechanism: a raw AJP FORWARD request carrying
`javax.servlet.include.request_uri` / `.servlet_path` / `.path_info`
attributes makes the container dispatch to a file inside the webapp root as an
include — reading files the HTTP layer would never serve. The fix did **not**
add a filter for those specific attribute names; it added
`allowedRequestAttributesPattern` (default `null`), which makes the connector
**reject any request carrying arbitrary request attributes with a 403** unless
the whole name matches the configured regex. That is why a patched connector
answers the include attempt with a rejection rather than a body.

Tool: ajpShooter (public Python tool; `read` mode does exactly this).

```bash
# The canonical first read — the deployment descriptor itself
python3 ajpShooter.py http://198.51.100.10:8009 /WEB-INF/web.xml read
# Expected (vulnerable): AJP response 200, body = the XML deployment descriptor
```

**Decision point — vulnerable vs. fixed:**

- **200 + XML body** → Ghostcat confirmed. Proceed to parse `web.xml` and
  escalate reads.
- **403 / rejected / empty** → the connector enforces
  `allowedRequestAttributesPattern` (patched ≥ 9.0.31 era, or the attribute
  pattern was hardened). The include primitive is closed; pivot to Phase 3
  (attribute trust still matters if the app set a permissive pattern) and the
  proxy/DoS surfaces.
- **Connection dropped on the FORWARD** → secret-gated connector
  (`secretRequired`) or address-restricted binding; you are not the trusted
  peer. Note it and move on.

Parse `web.xml` for the next moves (this is the "parse the results" step that
turns a file read into a report):

- `<servlet>` / `<servlet-mapping>` — hidden endpoints and servlet classes.
- `<init-param>` — configuration values: database URLs, credentials, API
  keys, debug flags. Record verbatim; these are the disclosure payload.
- `<resource-ref>` / context params — JNDI names, internal service hosts.
- `<login-config>` — realm mechanics for later credential attacks.

```bash
# Follow-up reads, in payoff order
python3 ajpShooter.py http://198.51.100.10:8009 /WEB-INF/classes/application.properties read
python3 ajpShooter.py http://198.51.100.10:8009 /WEB-INF/classes/<ServletClassName>.class read
# .class files: decompile offline (e.g. with a Java decompiler) for hardcoded secrets
```

Boundary: reads are confined to the webapp root (`../` traversal is not part of
the primitive). The read path is **relative to a deployed context** — the
default test payload hits the ROOT app, but a named context (`/app/WEB-INF/...`)
may hold the sensitive descriptor; enumerate context names from any HTTP
surface before concluding `web.xml` is empty.

**VULNERABLE vs SECURE — the connector config that decides this phase:**

```xml
<!-- VULNERABLE — affected-era default: all interfaces, no secret, no attr filter -->
<Connector protocol="AJP/1.3" port="8009" redirectPort="8443" />
<!-- binds 0.0.0.0, accepts include-attributes, reachable by anyone who routes to it -->

<!-- SECURE — post-9.0.31 hardened connector -->
<Connector protocol="AJP/1.3" port="8009" redirectPort="8443"
           address="127.0.0.1"
           secret="a-long-random-shared-secret"
           secretRequired="true"
           allowedRequestAttributesPattern="" />
<!-- loopback-only, worker must present the secret, arbitrary attributes -> 403 -->
```

**Evidence to capture:** the exact ajpShooter invocation, the AJP response
status, and the disclosed file content (`web.xml` or the secret-bearing file)
in the report. Redact live secrets to the minimum needed to prove disclosure;
do not pull more files than the proof requires.

## Phase 2 — Ghostcat RCE escalation (conditional)

**Precondition:** Phase 1 read primitive confirmed **and** an application
feature that writes attacker-controlled files **inside the webapp tree**.

The include executes the target only when the file is processable AND reaches a
JSP-capable context. The reliable chain: find a feature that stores uploads
inside the webapp tree (profile pictures, attachments), upload a JSP/proc
through it over HTTP, then include the uploaded file via AJP attributes so it
executes even though the app never intended to serve it. This is two findings
composed (upload + Ghostcat include) — report the chain and each part.

```bash
# --- STATE-CHANGING: the upload writes a file to the target. Gate on explicit
# --- authorization; use a benign marker payload, and remove it when done.
# 1. Upload shell.jsp via the app's HTTP feature (its own upload endpoint)
# 2. Include it through AJP:
python3 ajpShooter.py http://198.51.100.10:8009 /uploads/shell.jsp read
# Command output arrives in the AJP response body when the include executes
```

**Decision point:** if the upload lands *outside* the webapp root (a common
safe default — uploads to `/var/data`, S3, or a DB), the include cannot reach
it and the chain stops at file-read severity. If a processable file lands
inside the tree, you have RCE.

**Evidence and hygiene:** prove execution with a harmless, unique marker (e.g.
`id` output or a nonce echoed in the response), not a persistent or
interactive payload. Record the upload request, the include request, and the
response. Delete the uploaded artifact and any test account afterward, and note
the cleanup in the report. Severity: composed upload+include chain = Critical.

## Phase 3 — Attribute-trust abuse (app-dependent)

**Precondition:** a connector that accepts request attributes from your raw
client — i.e. `allowedRequestAttributesPattern` is `null`/permissive on an old
build, *or* the app explicitly trusts proxy-propagated identity — plus an
application (or connector setting) that reads those attributes for an authority
decision.

Beyond the include family, a raw-AJP client can set attributes that
`mod_jk`/`mod_proxy_ajp` normally propagate from the trusted webserver:
`remote_user` / `REMOTE_USER`, `ssl_cipher`, `javax.servlet.request.*` TLS
attributes, `jk_*`, and arbitrary header forwarding. Two connector attributes
decide whether identity flows straight through:

- **`tomcatAuthentication`** (default `true`) — when true, Tomcat does its own
  authentication and *ignores* a proxy-supplied principal. Set to `false`, the
  principal sent as the `REMOTE_USER` request attribute is **propagated and
  used for authorization in Tomcat**. A connector with `tomcatAuthentication=false`
  that is reachable by a raw AJP client is an identity-spoofing primitive.
- **`tomcatAuthorization`** (default `false`) — when true, the propagated
  principal is considered already authenticated; roles are then assigned by
  Tomcat.

```java
// VULNERABLE — app (or connector) trusts a peer-supplied identity attribute
String user = request.getRemoteUser();            // populated from REMOTE_USER over AJP
if ("admin".equals(user)) { grantAdmin(); }       // attacker sets REMOTE_USER=admin

// SECURE — identity is derived from an authenticated session Tomcat controls,
// and the connector keeps tomcatAuthentication=true (the default) so a
// peer-supplied principal is ignored outright.
Principal p = request.getUserPrincipal();         // from Tomcat's own realm
if (p != null && request.isUserInRole("admin")) { grantAdmin(); }
```

Verify in a lab before claiming: send `remote_user=admin@example.com` (or set
the `REMOTE_USER` attribute) against an endpoint that reflects or authorizes on
the identity and observe behavior. Honest framing: this is a
misconfiguration/trust finding whose severity the app decides — the report must
show the app **consuming** the spoofed value (request/response transcript),
not merely that the attribute was accepted.

**Evidence to capture:** the crafted FORWARD packet (attribute name + value),
the endpoint hit, and the response proving the identity/TLS attribute changed
an authorization or reflection outcome. Name the connector setting
(`tomcatAuthentication`) or the app code path in the remediation.

## Phase 4 — Proxy-pair smuggling and response-leak checks

**Precondition:** httpd (or another front-end) fronts the container over AJP,
ideally also serving other vhosts. Fingerprint the httpd version (its `Server`
header) and the AJP module (`mod_proxy_ajp` vs legacy `mod_jk`).

When httpd fronts the container over AJP:

- **Request smuggling (CVE-2022-26377).** `mod_proxy_ajp` in Apache httpd
  ≤2.4.53 interprets some ambiguous requests inconsistently with the backend,
  letting an attacker push a smuggled request through to the AJP backend
  (fixed in **httpd 2.4.54**). Send ambiguous requests to the httpd listener
  (duplicate `Content-Length`, CL+TE) and diff responses via the AJP backend —
  desyncs surface as responses from the wrong vhost or smuggled-body execution.
- **Response-header cross-request leak (CVE-2023-34981).** A Tomcat 9.0.74
  regression suppressed the AJP `SEND_HEADERS` message, so `mod_proxy_ajp`
  reused the *previous* request's response headers for the current request —
  an information leak across requests/users (fixed **9.0.75**). If the front
  pair is on that exact Tomcat, probe for headers (session cookies, auth
  context) bleeding between back-to-back requests.
- **h2c upgrade.** Test `h2c` upgrade against the front listener; an accepted
  upgrade can bypass front-end rules entirely (adjacent technique, not
  AJP-specific — see the vault's HTTP smuggling material when written).

```bash
# Smuggling probe — ambiguous framing to the FRONT (httpd) listener, diff the
# backend's response. One crafted pair is the PoC; do not iterate at volume.
printf 'POST / HTTP/1.1\r\nHost: example.com\r\nContent-Length: 6\r\nContent-Length: 5\r\n\r\nGHOST\r\n' \
  | openssl s_client -quiet -connect example.com:443
```

These are full-authorization, careful-volume tests; **one desync PoC is the
report.** The front half is frequently the weaker half — when httpd → AJP
fronts the internet, test the pair before assuming a patched 8009 closes the
target.

**Evidence to capture:** the exact ambiguous request pair, the two responses
that prove the desync (wrong vhost, smuggled body, or leaked prior-request
headers), and the httpd/Tomcat versions that gate the CVE.

## Phase 5 — DoS and secret-timing surface (authorized engagements only)

**Precondition:** explicit authorization to run resource/timing tests; a
maintenance window is strongly preferred. These are current-year advisories
that define live techniques, but each is abuse-shaped — keep them single-shot
and demonstrative, never sustained.

- **Thread-pin DoS (CVE-2026-78383).** On Tomcat 9.0.0.M1–9.0.121, an AJP
  request that omits a request body can **pin an AJP processing thread**,
  leading to denial of service (fixed **9.0.122**, Sept 2026). A *single*
  body-less FORWARD demonstrating a held thread is the evidence — do not
  parallelize it into an actual outage.
- **Non-constant-time secret comparison (CVE-2026-43514).** On
  9.0.0.M1–9.0.117, the AJP `secret` is compared in non-constant time, so a
  local-network attacker can mount a timing attack to recover it (fixed
  **9.0.118**, May 2026). This inherently needs many timed samples — note it
  as a *finding class* with the version gate; running the full recovery is a
  volume test that belongs only in an authorized, scheduled assessment.

**Evidence to capture:** the version gate, the single demonstrative request
(DoS) or the measured timing differential description (secret), and an explicit
statement of the authorization and window under which you ran it.

## Noise and scope discipline (what NOT to do at volume)

- **Do not flood the connector.** AJP has no rate limiting, and body-less or
  malformed FORWARDs can pin worker threads (CVE-2026-78383). A handful of
  probes maps the target; a loop risks an unintended outage you will own.
- **Do not brute-force file reads.** Ghostcat reads are targeted — `web.xml`,
  then the specific configs and classes it names. Spraying thousands of
  candidate paths is noisy, slow, and rarely adds a finding over parsing the
  descriptor.
- **Do not run ajpShooter's `eval`/shell mode** without explicit RCE
  authorization and a benign marker payload. It is state-changing.
- **Do not run the secret timing attack** (CVE-2026-43514) at the sample
  volume real recovery needs outside a scheduled window — describe the class
  and gate instead.
- **Prefer single, well-formed packets** and record each one. The protocol's
  lack of logging-friendliness cuts both ways: your probes are hard for
  defenders to attribute, which is exactly why you keep them minimal and
  authorized.

## Verified CVE quick reference

Current-year advisories first (they define the live techniques); the older
entries are one-line context for the version gate.

| Component | CVE | Problem | Affected → Fixed |
|---|---|---|---|
| Tomcat AJP | CVE-2026-78383 | AJP DoS: a missing request body pins an AJP processing thread → denial of service | 9.0.0.M1–9.0.121 → **9.0.122** |
| Tomcat AJP | CVE-2026-43514 | AJP `secret` compared in non-constant time → local-network timing attack recovers the secret | 9.0.0.M1–9.0.117 → **9.0.118** |
| Tomcat AJP + mod_proxy_ajp | CVE-2023-34981 | Regression suppressed `SEND_HEADERS`; mod_proxy_ajp reused the previous request's response headers → cross-request info leak | 9.0.74 → **9.0.75** |
| httpd mod_proxy_ajp | CVE-2022-26377 | Inconsistent request interpretation in mod_proxy_ajp → request smuggling to the AJP backend | httpd ≤2.4.53 → **2.4.54** |
| Tomcat AJP | CVE-2020-1938 ("Ghostcat") | Trusted include-attributes over raw AJP → webapp file read/inclusion, RCE where uploads land in the webapp tree | 9.0.0.M1–9.0.30 / 8.5.0–8.5.50 / 7.0.0–7.0.99 → **9.0.31 / 8.5.51 / 7.0.100** (also hardened defaults: loopback bind, `secretRequired`, `allowedRequestAttributesPattern`) |

Distro caveat worth checking on the deployed stack: Fedora's 9.0.31 build
*reverted* the upstream AJP default-hardening to avoid breaking existing
deployments, and Debian-family packages ship AJP disabled entirely — so the
"patched version therefore safe" inference depends on the package, not just the
version string. Confirm the running `server.xml`, not just the banner.

## Coverage closeout — falsifiable claims

Frame coverage as claims you actively tried to *disprove*. A claim you attacked
and could not break is evidence; a ticked box is not. For each, record the
method, the payload, the result, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The listener is AJP and speaks the raw protocol | the NSE `ajp-*` handshake returns no parsed AJP response (Phase 0) |
| An unauthenticated include reads webapp files (Ghostcat) | the include attempt returns 403/drop; version ≥ fixed, or `allowedRequestAttributesPattern` enforced (Phase 1) |
| A file read escalates to code execution | no app feature writes a processable file inside the webapp tree (Phase 2) |
| A peer-supplied identity attribute is honored for authz | `tomcatAuthentication=true` (default) and no app code reads `REMOTE_USER`/`ssl_*` for authority (Phase 3) |
| The httpd⇄AJP pair desyncs or leaks across requests | httpd ≥2.4.54 and Tomcat ≠9.0.74; ambiguous framing produces no backend desync (Phase 4) |
| The connector is reachable by an untrusted peer | it binds loopback and/or requires a `secret` you do not possess (Phase 0 / Phase 1 drop) |

The claim you can rarely close from outside: whether a *patched-version* banner
reflects a *patched configuration* (distro default reversions, hand-edited
`server.xml`). Name it as a requirement to confirm against the running config,
not a property you proved remotely.

## Reporting notes

Ghostcat evidence: the `web.xml` (or secret-bearing file) content in the
report, plus the exact ajpShooter invocation; severity anchors — file
disclosure High, composed upload+include chain Critical. Attribute-trust
findings must show the app consuming the spoofed value (request/response
transcript), and should name the connector setting (`tomcatAuthentication`) or
app code path. Proxy-pair findings carry the ambiguous request pair and both
responses plus the gating versions. Note the connector's exposure scope
(internet-facing vs. internal) — it moves severity on every row. Every
state-changing or resource-abuse step (Phase 2 upload, Phase 5 DoS) must state
the authorization and window under which it ran, and confirm cleanup.

## Appendix A — Tool map

- **nmap** `--script ajp-methods,ajp-headers,ajp-request` — Phase 0 handshake
  and `Server` fingerprint.
- **ajpShooter** (public Python) — Phases 1-2; `read` mode is the file-read
  primitive; `eval`-style mode is a shell — use only under explicit RCE
  authorization with a benign marker.
- **A Java decompiler** (e.g. any CFR-class tool) — Phase 1 `.class` follow-ups.
- **curl / openssl s_client / httpd-side tooling** — Phase 4 proxy-pair tests
  (ambiguous framing to the front listener).
- Tools vault companions by name: nmap, curl, burpsuite (smuggling tests).

## Appendix B — Quick reference

```bash
nmap --script ajp-methods,ajp-headers,ajp-request -p 8009 198.51.100.10
python3 ajpShooter.py http://198.51.100.10:8009 /WEB-INF/web.xml read
python3 ajpShooter.py http://198.51.100.10:8009 /WEB-INF/classes/application.properties read
```

Version gates: Ghostcat ≤ 9.0.30 / 8.5.50 / 7.0.99 · fixed 9.0.31 / 8.5.51 /
7.0.100 · AJP DoS (CVE-2026-78383) fixed 9.0.122 · AJP secret timing
(CVE-2026-43514) fixed 9.0.118 · mod_proxy_ajp smuggling (CVE-2022-26377) fixed
httpd 2.4.54 · Debian-family default = AJP disabled (open 8009 = deliberate
config). Post-fix hardened connector = loopback bind + `secretRequired=true` +
`allowedRequestAttributesPattern` → arbitrary attributes get 403. Cross-links:
[[tomcat]] (parent platform), [[ajp|AJP overview]].

## References

- Tomcat 9.0 AJP Connector reference (attribute defaults: `address` loopback,
  `secret`/`secretRequired`, `allowedRequestAttributesPattern`,
  `tomcatAuthentication`/`tomcatAuthorization`) — https://tomcat.apache.org/tomcat-9.0-doc/config/ajp.html
- Tomcat 9 security advisories (CVE-2020-1938, CVE-2023-34981, CVE-2026-43514,
  CVE-2026-78383) — https://tomcat.apache.org/security-9.html
- AJPv13 protocol reference — https://tomcat.apache.org/connectors-doc/ajp/ajpv13a.html
- NVD, CVE-2020-1938 (Ghostcat AJP file read/inclusion) — https://nvd.nist.gov/vuln/detail/CVE-2020-1938
- Red Hat Bugzilla 1806398 (CVE-2020-1938) — https://bugzilla.redhat.com/show_bug.cgi?id=1806398
- Debian security tracker, CVE-2020-1938 — https://security-tracker.debian.org/tracker/CVE-2020-1938
- Fedora `change-defaults-for-CVE-2020-1938.patch` (downstream reversion of the AJP default hardening) — https://src.fedoraproject.org/rpms/tomcat/blob/1cdfffc9595e3fc147cb915074ad37fa0ea53d55/f/change-defaults-for-CVE-2020-1938.patch
- NVD, CVE-2022-26377 (mod_proxy_ajp request smuggling) — https://nvd.nist.gov/vuln/detail/CVE-2022-26377
- Apache oss-security announcement, CVE-2022-26377 (httpd 2.4.54) — https://www.openwall.com/lists/oss-security/2022/06/08/2
- Chaitin, Ghostcat (CVE-2020-1938) analysis — https://chaitin.cn/en/ghostcat
