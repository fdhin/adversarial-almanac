---
technology: "ASP.NET (.NET Framework web stack — Web Forms, MVC, Web API)"
kind: bug-bounty-methodology
audience: ai-agent
family: web-platforms
layer: "framework-layer attack method (protocol-common across hosts): ViewState state machine and machineKey forgery, built-in diagnostic handlers (trace.axd/elmah.axd), padding-oracle history, session/provider quirks"
version: 1.0
last-refresh: "2026-12-15"
source: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT; accessed 2026-12-15) — methodologies/web technologies/ASP.NET.md + resources/cheatsheets/ASP.NET.md — rewritten not imported; the source's trace.axd material was heavily corrected against Microsoft Learn (trace element schema: defaults enabled=false/localOnly=true/requestLimit=10) and the .NET reference source (TraceHandler.cs: detail links are trace.axd?id=N, not ?rid=), and its trace viewer '50 to 80 request' and 'CVSS 8.7' claims replaced by the documented and NVD-verified values; grounded against MSRC MS10-070, GHSA/NVD/CISA records (CVE-2025-54459, CVE-2026-142119, CVE-2010-3332), Microsoft .NET Blog (enableViewStateMac enforcement), Unit 42 GoldMelody report, and the vault's own badsecrets/ysoserial.net tool notes"
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT; accessed 2026-12-15) + Microsoft Learn trace/machineKey/ViewState docs, .NET reference source, MS10-070 bulletin, GHSA/NVD/CISA-ICSMA records for CVE-2025-54459 and CVE-2026-142119; CVE anchors verified against primary advisories at write time; rewritten, not imported"
---

# ASP.NET — bug bounty methodology

Companion overview: [[asp-net]]. The framework-layer method across whatever hosts it: map the built-in diagnostic handlers, learn the ViewState state machine, acquire the machineKey, forge. The **server** surfaces (IIS handler maps, request filtering, upload ladders, and the web.config-disclosure routes that leak keys) are owned by [[iis]] and dispatched to in prose below; Java gadget chains are [[java-deserialization]]'s — the .NET ViewState gadget families are this unit's.

**Audience and rules of engagement.** Bug-bounty hunters and red teamers under written authorization. Diagnostic probing (Phases 0–1) is single-request and read-only. Forging `__VIEWSTATE` is **remote code execution** — one benign-command proof, then stop. Padding-oracle work is high-volume by nature and gated. Data harvested from trace/ELMAH logs belongs to real users: capture one redacted sample, never bulk-dump. Placeholders are `example.com` / `198.51.100.x` throughout.

## Where the money is (triage priority)

| Priority | Class | Typical shape | Severity |
|---|---|---|---|
| 1 | machineKey compromise → forged ViewState RCE | leaked/default/shared `validationKey`+`decryptionKey` on a WebForms app | Critical |
| 2 | MAC validation actually disabled | `enableViewStateMac="false"` honored (Mono-ported stack, pre-2014 .NET) | Critical (keyless) |
| 3 | `trace.axd` unauthenticated | framework trace viewer reachable from the internet | High (creds/sessions/paths) |
| 4 | `elmah.axd` unauthenticated | ELMAH error log reachable | High (cookies, server variables, query strings) |
| 5 | Padding oracle (MS10-070 era) | differential error codes on machineKey ciphertext | High (unpatched 2010-era .NET only) |
| 6 | Session fixation / cookie hygiene | `ASP.NET_SessionId` never rotated on login; missing flags | Medium |
| 7 | Verbose error pages | yellow-screen stack traces leaking assembly versions and paths | Medium (recon amplifier) |
| 8 | Event-validation confusion | forged postback arguments surviving `__EVENTVALIDATION` | Adjacent — usually rides #1/#2 |

The organizing sentence: **the framework sent its state machine to the client and kept only one key — every Critical here is a different way of taking that key, and every High is a diagnostic the application author forgot was compiled in.** Phases 0–1 are cheap and pre-auth; Phase 2–3 are the payout core (Phase 3 is state-changing); Phases 4–5 close the historical surface.

## Phase 0 — Fingerprint the framework

**Precondition:** HTTP/HTTPS reach; no credentials.

```bash
curl -sI https://198.51.100.10/ | grep -iE 'x-aspnet|x-aspnetmvc|server|x-powered-by'
# X-AspNet-Version: 4.0.30319          <- managed code, .NET generation pin
# X-Powered-By: ASP.NET
# X-AspNetMvc-Version: 5.2             <- MVC specifically

curl -sI https://198.51.100.10/ | grep -i 'set-cookie'
# Set-Cookie: ASP.NET_SessionId=...; path=/; HttpOnly    <- session state + framework confirmed
```

Behavioral tells when headers are stripped (both are removable in config — absence proves nothing): a `__VIEWSTATE`/`__EVENTVALIDATION` hidden field in any form (WebForms), `.aspx`/`.ashx`/`.asmx`/`.axd` routes, a 500 that renders the yellow-screen error page, and `/aspnet_client/` at the root (the [[iis]] unit's marker for managed-code wiring).

**Decision point.** Any WebForms tell (`__VIEWSTATE` present) → Phase 2 immediately; the ViewState chain is the headline. `.axd` routes reachable → Phase 1 regardless of WebForms (trace/ELMAH are pipeline-level). MVC/WebAPI only (no ViewState anywhere) → Phase 1 and Phase 5; the deserialization surface is gone.

**Evidence to capture.** The verbatim headers, one saved form showing the hidden fields, and the `.axd` inventory. That set is the target map for every later phase.

## Phase 1 — Diagnostic surface map

The framework and its packages register handlers that render secrets on demand. None of them are application code; all of them are URL-reachable.

### 1.1 `trace.axd` — the framework trace viewer

What it is: the viewer for application-level tracing, an in-memory dataset (not a file on disk) rendered by `System.Web`'s TraceHandler. Its safe defaults are the finding's gate: **`enabled` defaults to `false` and `localOnly` defaults to `true`** (`requestLimit` default 10, capped at 10,000; `mostRecent` default false). A viewer reachable from your network means both were deliberately changed — a double misconfiguration, and the report should say so.

```bash
# candidate paths — the handler answers per-application and under rewritten routes
curl -s -o /dev/null -w '%{http_code}\n' https://198.51.100.10/trace.axd
curl -s -o /dev/null -w '%{http_code}\n' https://198.51.100.10/subapp/trace.axd
curl -s -o /dev/null -w '%{http_code}\n' 'https://198.51.100.10/any.aspx/trace.axd'

# fingerprint — the viewer's own strings (also what Metasploit's trace_axd module greps)
curl -s https://198.51.100.10/trace.axd | grep -E 'Application Trace|Request Details|View Details'
# -> matches = viewer live
```

What it leaks (per request, via the detail view — the reference source renders detail links as **`trace.axd?id=N`**): session identifier values, POST form values (login attempts in **plaintext**), Authorization headers, server variables (including `AUTH_PASSWORD` under Basic auth, `APPL_PHYSICAL_PATH`, internal addresses), query strings, physical file paths, and stack traces with assembly names. One detail request is the PoC:

```bash
curl -s 'https://198.51.100.10/trace.axd?id=0' | grep -iE 'session|password|path' | head
```

Automation: Metasploit `auxiliary/scanner/http/trace_axd` (verified in the framework source; options `PATH` and `TRACE_DETAILS`, checks the body for the `Application Trace` table) and Nessus plugins 10993 / 112352 (the latter the Web App Scanning variant) — both plugin IDs verified against Tenable's catalog.

**Evidence discipline:** the viewer logs *other users'* secrets. Capture one redacted sample (a session ID truncated, a credential masked) proving content class, never the log body. State the double misconfiguration in the report.

### 1.2 `elmah.axd` — the ELMAH error log

ELMAH (Error Logging Modules and Handlers) is the classic error-logging package: every unhandled exception stored with full detail — the exception and stack, the query string, **cookies** (including session and auth cookies), server variables (including auth material), and form values where enabled. The log surface is an `.axd` route (`/elmah.axd`, or `/elmah/` with newer packages), the detail view is per-error (`elmah.axd?id=`-style links naming the error), and the bug is always the same: the package maps the handler and nothing restricts it.

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://198.51.100.10/elmah.axd
curl -s https://198.51.100.10/elmah.axd | grep -icE 'error|exception'   # non-zero = log index live
```

There is no CVE history for the exposure — it is a configuration class, not a library bug (the tooling checks it as a generic exposure; snallygaster carries an elmah check). Severity rides on what the log carries: an error raised after login means session cookies and authorization headers of a real user, in the clear, pre-auth to you.

**Evidence discipline:** same as trace.axd — one redacted error entry proving the content class; the finding is the unauthenticated reachability.

### 1.3 `WebResource.axd` / `ScriptResource.axd` — the encrypted resource handlers

Framework handlers that serve embedded resources (scripts, images) from assemblies, keyed by a machineKey-encrypted `?d=` parameter. For the operator they are two things: the pre-auth **ciphertext input** of the padding-oracle history (Phase 4), and a live marker that the machineKey's encryption half is in active use on this application.

### 1.4 Error pages — the version oracle

`customErrors` default is `RemoteOnly`; a misconfigured or classic deployment renders the full yellow-screen page to remote callers: stack trace, assembly names and versions, physical paths, and the `machineKey`-adjacent config line numbers that make the [[iis]] web.config-hunting routes cheaper. One forced 500 (an malformed parameter on any page) is the probe. Uniformity of error responses is also the historical mitigation for Phase 4 — differential errors are the oracle.

## Phase 2 — The ViewState state machine and key acquisition

`__VIEWSTATE` is an object graph serialized by the framework's ObjectStateFormatter (base64 on the wire through the LosFormatter form) and deserialized on every postback. What stops you forging it is exactly one row of this table:

| MAC (validationKey) | Encryption (decryptionKey) | What forging needs |
|---|---|---|
| on — forced default on patched .NET Framework | off | the `validationKey` |
| on | on | both keys |
| **off** — `enableViewStateMac="false"` actually honored | either | **nothing** — serialize and send |

Two framework facts decide whether row three exists:

- **Since the September 2014 security updates, the .NET Framework ignores `enableViewStateMac="false"`** — all patched 1.1–4.5.2 runtimes force the MAC. On a patched framework, row three is dead.
- **Mono-ported and pre-2014 stacks still honor the attribute** — and that is the entire mechanism of CVE-2026-142119: a document-server suite shipped `enableViewStateMac="false"` with no machineKey on its Mono deployment, and the authentication page deserialized attacker objects pre-auth (CVSS 9.8; fixed when the vendor moved off the vulnerable configuration; CISA KEV). Treat any Mono/hosted-elsewhere .NET target as row-three-capable until proven otherwise.

On .NET 4.0+ the MAC derivation is salted with the page's and application's paths (the `__VIEWSTATEGENERATOR` field and the purpose flag in ysoserial.net) — a forged payload is page-specific, not reusable across URLs.

**Key acquisition — where keys come from, in payout order:**

1. **Leaked config** — the [[iis]] unit owns the disclosure routes (direct fetch, backup extensions, traversal/download parameters) and the machineKey-extraction priority list; run its Phase 2 first on any IIS-hosted target.
2. **`machine.config`** — a per-box static key at `%WINDIR%\Microsoft.NET\Framework[64]\v4.0.30319\Config\machine.config` shared by every app on the host; one file-read primitive yields every application's key.
3. **Public leaked-key lists** — Blacklist3r's `MachineKeys.txt` and Microsoft MSTIC's `MachineKeys.csv`: keys harvested from tutorials, templates, and public repos. Any machineKey copied from documentation is forgeable offline before you touch the target (the Unit 42 GoldMelody broker chain operated exactly this way — [[iis]] carries the report).
4. **Vendor default keys** — shipped static keys in product `web.config`s; a documented hardcoded-machineKey case (exploited in the wild) is already recorded in the vulns vault's deserialization material.

**Offline identification — badsecrets.** Feed it the captured `__VIEWSTATE` **with the page URL** (`.NET 4.5` derives key material from the page path — a hand-pasted blob without its URL can report nothing even when the key is known). It checks the blob against the known machineKey lists offline and names the matching key. This step is free, silent, and should precede any on-target forgery attempt.

```xml
<!-- VULNERABLE — the two config shapes that lose -->
<pages enableViewStateMac="false" />                      <!-- honored only on Mono/pre-2014 stacks -->
<machineKey validationKey="e34edc..." decryptionKey="..." validation="SHA1" decryption="AES" />
<!-- static, documentation-copied, or shared-across-deployments keys: forgeable offline -->

<!-- SECURE — MAC enforced, per-deployment generated keys, modern algorithms -->
<pages enableViewStateMac="true" viewStateEncryptionMode="Always" />
<machineKey validationKey="AutoGenerate,IsolateApps" decryptionKey="AutoGenerate,IsolateApps"
            validation="HMACSHA256" decryption="Auto" />
<!-- plus Page.ViewStateUserKey per session, and key rotation after any suspected disclosure -->
```

**Evidence to capture.** The config line or list entry that produced the key (redacted values in the report), the badsecrets match output, and the target page's hidden fields verbatim. Never paste a recovered key into a report — capability, not key material.

## Phase 3 — Gadgeting the forged ViewState

The sink is the framework's own deserializer: the postback path hands your base64 to the ObjectStateFormatter, which rebuilds an object graph — so the payload is a gadget chain, and **ViewState gadget families are this unit's territory** (ysoserial.net generates them; the Java ysoserial families are [[java-deserialization]]'s).

Gadget selection (ysoserial.net plugin `-p ViewState`):

| Gadget | Shape | Notes |
|---|---|---|
| `TypeConfuseDelegate` | baseline command execution | the quick proof on legacy targets |
| `ActivitySurrogateSelector` family | stronger against hardened .NET | the escalation rung when the baseline is filtered |
| `XamlAssemblyLoadFromFile` | loads a .NET assembly **in memory** inside the worker process | the documented in-the-wild choice (Unit 42 GoldMelody: nothing dropped to disk, single-shot per request, output in the HTTP response) |

The forge itself is page- and app-scoped: `--path` (the page path) and `--apppath` must produce the target's `__VIEWSTATEGENERATOR` — `--isdebug` prints the calculated value to compare; mismatch is the number-one failed-forge cause. Supply `--validationalg`/`--validationkey` (and the decryption pair where encryption is on). The **observed end-to-end workflow** — running ysoserial.exe under wine/mono on Linux, the full flag set, and the ASP.NET Event ID 1316 (ViewState verification failure) signal that tells you the parameters are wrong rather than the target secure — is written up in [[iis]] Phase 4; use that block rather than re-deriving it.

**Event validation rides along.** `__EVENTVALIDATION` constrains postback arguments and control IDs, but it is itself part of the MAC-protected state — a successful ViewState forge subsumes it, and conversely a *tampered-but-unforged* field pair surfaces as the framework's "Invalid postback or callback argument" error (a recon tell: event validation is armed and your MAC is not valid).

**Gating / evidence.** A working forge is RCE: one benign command (`whoami`), capture the request and response, stop. Do not stage tooling, do not iterate commands. Report the key source (leak, list, default, MAC-off) as the vulnerability — the forge is the impact demonstration.

## Phase 4 — Padding-oracle history: MS10-070 / CVE-2010-3332

The verified mechanism (advisory text): the affected .NET Framework versions **"provide detailed error codes during decryption attempts, which allows remote attackers to decrypt and modified encrypted ViewState, and possibly forge cookies or read application files, via a padding oracle attack."** Any ciphertext the framework decrypts with the machineKey — a `WebResource.axd?d=` parameter (the pre-auth input of the original research), a ViewState blob, a framework cookie — could be chipped apart request by request, because a padding failure answered differently (HTTP 500) from other failures (404). Decrypt ViewState, forge the cookies, and — with the known plaintext shape of a WebResource request — craft resource requests that read files including `web.config`.

Where it lives: .NET Framework 1.1 SP1, 2.0 SP1/SP2, 3.5, 3.5 SP1, 3.5.1, and 4.0 **before the September 2010 MS10-070 patch**. Every framework since is closed; the finding today exists only on genuinely unpatched 2010-era boxes. The 2010-era mitigation (a single uniform error page via `customErrors` so the differential disappears) is why error-page uniformity still matters as a hardening check.

Boundary: the **generic** padding-oracle method — CBC math, the tamper differential, oracle classification — is the vulns vault's cookie-padding class (named here in prose, not linked cross-vault); this unit owns the ASP.NET-specific history and where its ciphertexts live. Tooling: the padbuster-family tools in the tools vault (padbuster, padre, rustpad).

**Gating / evidence.** Oracle queries are inherently high-volume — thousands of requests to decrypt one block. Explicit authorization for high-volume testing, a bounded target (one ciphertext), and a stop after the differential is proven. Prefer the pre-2010 gate check (version, patch level) over demonstration entirely: on anything newer, the claim is void.

## Phase 5 — Session state and provider quirks

- **`ASP.NET_SessionId`** — a 24-character identifier cookie. The framework **does not rotate it on authentication**: a value set pre-login is the value that carries the authenticated session. A pre-auth session-fixation test (set your own ID, log in, observe the same ID carrying authenticated state) is the two-request PoC; the fix is application-side (abandon and regenerate at login), which is why the class persists in old WebForms apps. Check flags: `HttpOnly`/`Secure` presence on both the session and forms-auth cookies (the vulns vault's session-management material owns the general method).
- **Session-state modes** — InProc (memory, dies with the app pool), StateServer (the out-of-process `aspnet_state.exe` service on **TCP 42424**), SQLServer (the ASPState database). The StateService protocol is unauthenticated on the wire — it is a LAN-trust service; one bound on a reachable interface with web-tier session content is a trust-boundary finding to report, not to exploit.
- **Timeouts** — session default 20 minutes, forms-auth default 30 with sliding renewal: the numbers that decide whether a stolen token is still live during reporting.
- **Cookie names worth knowing on sight** — `ASP.NET_SessionId` (session), `.ASPXAUTH` (classic forms auth), `.AspNet.Cookies` (newer cookie auth): which one carries identity tells you which forgery Phase 4-adjacent material applies to.

## Scope and noise discipline — what NOT to do at volume

- **Forging ViewState is RCE** — one benign command, one captured response, stop. No post-exploitation staging outside explicit scope.
- **Trace/ELMAH logs are other people's data.** One redacted sample per finding; never bulk-dump the log, never exfiltrate real users' credentials even when the page shows them to you.
- **Padding-oracle work is high-volume by design** — gate it explicitly and bound it to a single ciphertext; on post-2010 frameworks it is void, so gate on version first.
- **badsecrets and the leaked-key lists are offline checks** — run them before touching the target with any forge; they cost nothing and often close the question.
- **Content discovery with `.axd` extensions** (`gobuster -x axd`, ffuf) is standard wordlist traffic — keep extensions bounded to the known handler set rather than spraying.

## Verified CVE quick table

| Surface | CVE | Problem (attacker view) | Fixed / status |
|---|---|---|---|
| Product WebForms auth page on Mono | CVE-2026-142119 | shipped `enableViewStateMac="false"` honored on the Mono runtime — unauthenticated ViewState deserialization to service-account command execution; CVSS 9.8 | ONLYOFFICE Workspace 12.9 (affected ≤12.8 on Mono); CISA KEV 2026-12-15 |
| Product ASP.NET tracing endpoint | CVE-2025-54459 | `/trace.axd` exposed without authentication — live request traces: session identifiers, authorization headers, server variables, internal file paths; CVSS 7.5 | Hospital Manager Backend Services (fixed at the September 19, 2025 build); CISA ICS Medical Advisory ICSMA-25-301-01 |
| .NET Framework crypto error handling | CVE-2010-3332 (MS10-070) | detailed decryption error codes → padding oracle over machineKey ciphertext (ViewState decrypt/forge, cookie forgery, file read) | September 2010 (MS10-070); unpatched 2010-era .NET only |
| SharePoint machineKey theft chains | CVE-2025-53770 / -53771 ("ToolShell") + GoldMelody leaked-key campaigns | product-specific pre-auth key leak / public-list keys → the same forged-ViewState RCE | owned in depth by [[iis]] |

## Coverage closeout — falsifiable claims

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| `trace.axd` is reachable unauthenticated and renders trace content | every candidate path answers 404/403/redirect, or 200 with none of the viewer's fingerprint strings (`Application Trace`, `Request Details`, `View Details`) |
| `elmah.axd` is reachable unauthenticated | 404/403 everywhere, or the handler requires an authenticated principal |
| A machineKey for the target is held (leak, public list, default) | badsecrets reports no known key for the blob+URL; no config disclosure route yields a `<machineKey>`; keys are `AutoGenerate,IsolateApps` |
| MAC validation is actually disabled | the framework generation is patched .NET (post-Sept-2014) — the attribute is ignored regardless of config |
| A forged `__VIEWSTATE` executes | every forged postback returns the validation-failure shape (500 / Event ID 1316-equivalent) with no command output — and a control genuine postback succeeds (so the page is alive) |
| The box is MS10-070-exposed | the .NET version postdates the 2010 patch set (gate on version before any oracle traffic) |
| Sessions are fixatable | the issued `ASP.NET_SessionId` changes across the login boundary |
| StateService is network-reachable | TCP 42424 is closed or bound to loopback on the web hosts |

Rarely closable from outside: whether a vendor key was rotated after a patch (rotation, not patching, invalidates a copied key — name it as the remediation requirement), and whether an internal-only trace viewer is reachable from other network positions — assert only the position you tested.

## Tool map (named in prose)

Metasploit `auxiliary/scanner/http/trace_axd` (scanner; greps the Application Trace table); Nessus plugins 10993 and 112352 (network and web-app scan variants of the trace.axd check); badsecrets (Black Lantern Security — offline known-key identification for ViewState, JWT, framework cookies; **pass the page URL** for .NET 4.5 path-derived keys); ysoserial.net (the ViewState gadget generator — TypeConfuseDelegate, ActivitySurrogateSelector family, XamlAssemblyLoadFromFile); Blacklist3r `MachineKeys.txt` and MSTIC `MachineKeys.csv` (the public leaked-key corpora); the padbuster family (padbuster, padre, rustpad) for the historical MS10-070 oracle; curl/gobuster/dirsearch/ffuf with an `.axd` extension list for the diagnostic surface; snallygaster for generic elmah/exposure checks; Burp Suite for hidden-field tampering and postback diffs.

## Reporting

1. **Title — impact first.** "Leaked machineKey → unauthenticated RCE via forged ViewState on /Login.aspx", "trace.axd exposed with session IDs and plaintext credentials" — never "ViewState issue" or "debug page found".
2. **Preconditions and the key's provenance** — which disclosure route, which list, or which default produced the key; or the MAC-off condition and why the stack honors it (Mono / pre-2014).
3. **Steps / PoC.** The capture (hidden fields), the key-identification output (redacted), the single benign forge with its response — one request per step.
4. **Evidence.** Redacted samples from any diagnostic log; the config lines with values masked; cleanup confirmation where state was touched.
5. **Remediation.** Per-deployment `AutoGenerate,IsolateApps` keys (and rotation after any suspected disclosure — rotation is what invalidates a copied key); `enableViewStateMac` never disabled and Mono-era deployments migrated; `trace enabled="false" localOnly="true"`; ELMAH's handler behind authorization; uniform error pages; session rotation at login.

## References

- Microsoft Learn — trace Element (ASP.NET Settings Schema): defaults `enabled=false`, `localOnly=true`, `requestLimit=10` (max 10,000), `mostRecent=false` — https://learn.microsoft.com/en-us/previous-versions/dotnet/netframework-4.0/6915t83k(v=vs.100)
- Microsoft Learn — ASP.NET Tracing Overview — https://learn.microsoft.com/en-us/previous-versions/bb386420(v=vs.140)
- .NET reference source — System.Web/Handlers/TraceHandler.cs (detail links render as `Trace.axd?id=`; "Application Trace"/"Request Details"/"View Details" strings) — https://github.com/microsoft/referencesource/blob/master/System.Web/Handlers/TraceHandler.cs
- GHSA-xcg5-r6rf-c8w7 / NVD — CVE-2025-54459 (unauthenticated trace.axd exposure; CVSS 7.5) — https://github.com/advisories/GHSA-xcg5-r6rf-c8w7 and https://nvd.nist.gov/vuln/detail/CVE-2025-54459
- CISA ICS Medical Advisory ICSMA-25-301-01 (Hospital Manager Backend Services) — https://www.cisa.gov/news-events/ics-medical-advisories/icsma-25-301-01
- GHSA-r38c-jr6x-492v / NVD — CVE-2026-142119 (Mono ViewState MAC bypass, CVSS 9.8; fixed ONLYOFFICE Workspace 12.9) — https://github.com/advisories/GHSA-r38c-jr6x-492v and https://nvd.nist.gov/vuln/detail/CVE-2026-142119
- CISA Known Exploited Vulnerabilities Catalog — CVE-2026-142119 (added 2026-12-15) — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- Microsoft Security Bulletin MS10-070 / NVD CVE-2010-3332 — ASP.NET Padding Oracle Vulnerability (affected .NET versions, error-code mechanism) — https://nvd.nist.gov/vuln/detail/CVE-2010-3332
- Microsoft .NET Blog — "Farewell, EnableViewStateMac!" (MAC forced across 1.1–4.5.2 after the Sept 2014 updates) — https://devblogs.microsoft.com/dotnet/farewell-enableviewstatemac/
- Microsoft Learn — machineKey element and ViewState MAC semantics — https://learn.microsoft.com/en-us/dotnet/api/system.web.configuration.machinekeysection
- Unit 42 — GoldMelody / TGR-CRI-0045: leaked machine keys → ViewState RCE, XamlAssemblyLoadFromFile in-memory loading — https://unit42.paloaltonetworks.com/initial-access-broker-exploits-leaked-machine-keys/
- SANS ISC — "Stealing Machine Keys for fun and profit" (public key lists, rotation requirement) — https://isc.sans.edu/diary/32174
- ELMAH project documentation — https://elmah.github.io/
- Metasploit module source — auxiliary/scanner/http/trace_axd — https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/scanner/http/trace_axd.rb
- Tenable — Nessus plugin 10993 (trace.axd information disclosure) — https://www.tenable.com/plugins/nessus/10993
- Tenable — Nessus WAS plugin 112352 (trace.axd information disclosure) — https://www.tenable.com/plugins/was/112352
- Barricade Cyber — CVE-2026-142119 analysis (shipped `enableViewStateMac="false"` with no machineKey on Mono) — https://barricadecyber.com/onlyoffice-community-server-viewstate-rce/
