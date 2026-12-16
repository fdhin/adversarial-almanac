---
technology: "ASP.NET (.NET Framework web stack — Web Forms, MVC, Web API)"
kind: overview
audience: offensive-security
family: web-platforms
layer: "web application framework on the .NET Framework runtime (the ViewState state machine, the machineKey trust model, and the pipeline's built-in diagnostic handlers); hosted by IIS — the server layer is a separate unit"
language: "C# / VB.NET; configuration in XML (web.config, machine.config)"
first-released: "2002 (ASP.NET 1.0 with .NET Framework; the ViewState/tracing model carried essentially unchanged through 4.8)"
license: "proprietary .NET Framework (ASP.NET Core, the MIT-licensed cross-platform rewrite, is a different runtime with a different surface)"
homepage: "https://learn.microsoft.com/en-us/aspnet/"
github-repo: "https://github.com/microsoft/referencesource" 
version: 1.0
source: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT; accessed 2026-12-15) — methodologies/web technologies/ASP.NET.md + resources/cheatsheets/ASP.NET.md (trace.axd material, heavily corrected) — rewritten not imported; grounded against Microsoft Learn (trace element schema, tracing overview, machineKey), the .NET reference source (System.Web TraceHandler), MSRC bulletin MS10-070, and advisory records CVE-2025-54459 / CVE-2026-142119 / CVE-2010-3332"
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT; accessed 2026-12-15) + Microsoft Learn trace/machineKey/ViewState docs, .NET reference source, MS10-070 bulletin, GHSA/NVD/CISA-ICSMA records for CVE-2025-54459 and CVE-2026-142119; CVE anchors verified against primary advisories at write time; rewritten, not imported"
---

# ASP.NET (.NET Framework web stack)

> A framework that ships its own state to the client and guards it with one server-wide key — hold that machineKey and every WebForms postback is a deserialization payload; leave its tracing on and every login POST is logged in plaintext for the asking.

## What it is

ASP.NET arrived in 2002 as Microsoft's web framework on the .NET Framework runtime: an event-driven **Web Forms** model where a page serializes its own state into a hidden `__VIEWSTATE` field (MAC'd, optionally encrypted, by the `<machineKey>`), plus the later MVC, Web API and SignalR stacks on the same pipeline. It is hosted by IIS through the integrated pipeline — which is where the split with [[iis]] sits: that unit owns the **server** layer (http.sys, handler maps, request filtering, the upload ladder, and the web.config-disclosure routes that leak keys); this unit owns the **framework** layer — the state machine, the key semantics, and the diagnostics ASP.NET compiles into every application.

The mental model: three secrets travel together, and one symmetric key guards them all. **State** rides to the client (`__VIEWSTATE`, `__EVENTVALIDATION`), **identity** rides in cookies (`ASP.NET_SessionId`, the forms-auth ticket), and their integrity reduces to a single machineKey — `validationKey` for MACs, `decryptionKey` for encryption — sitting in some `web.config` or the machine-wide `machine.config`. Steal, guess, or inherit that key (public leaked-key lists exist, and vendor default keys ship in real products) and the deserializer on the other end of the postback becomes your execution engine. Meanwhile the framework's **diagnostics** — `trace.axd`, ELMAH's error log, verbose error pages — were built to show developers exactly those secrets, are registered by handlers the application author never wrote, and therefore get deployed to production un-audited. Nearly every ASP.NET finding is one of: key compromise, state forgery, or a reachable diagnostic.

The operator takeaway: the framework is old enough that its defaults hardened late. Tracing's safe defaults (`enabled=false`, `localOnly=true`) require a developer to actively break both to expose `trace.axd` — and 2025 still produced a KEV-grade CVE from a product doing exactly that; ViewState MAC validation only became unconditionally forced in 2014, and stacks ported to Mono kept honoring the off-switch into 2026.

## The anatomy that matters on an engagement

    request → IIS dispatch (→ the [[iis]] unit owns this layer)
           → ASP.NET pipeline: machine.config → root web.config → app web.config (config drift lives here)
           → Page handler: __VIEWSTATE → MAC/decrypt via machineKey (★ forge point) → ObjectStateFormatter
             → event validation → application code
    diagnostics: trace.axd / elmah.axd / error pages log every step (★ reachable = finding)

Three structural properties drive most findings:

- **Client-carried state + a single symmetric key = deserialization on forge.** The `__VIEWSTATE` blob is an object graph (ObjectStateFormatter, base64 on the wire) whose only trust boundary is the machineKey. MAC off (pre-2014 .NET, Mono ports) → keyless forge; MAC on → the key is the whole game, and [[iis]] Phase 2/4 documents the routes that leak it.
- **Diagnostics are compiled in and nobody audits them.** `trace.axd` is registered by the framework's own httpHandlers mapping; ELMAH's `elmah.axd` arrives with a NuGet package. Neither is code the application author wrote, so neither gets a security review — unauthenticated reachability is the entire bug.
- **The config hierarchy drifts.** machine.config, the framework root web.config, the app's web.config, and per-directory files layer over each other — a hardened root with a permissive child (or the reverse) is the standard real-world finding shape.

## Where you'll meet it

- **Enterprise line-of-business Web Forms apps** — intranet portals, quote builders, legacy CRMs answering `X-AspNet-Version: 4.0.30319`. The `__VIEWSTATE` field in any form is the tell; the payout is machineKey → forged postback.
- **Vendor products with a Web Forms admin/login page** — medical and industrial control panels; the 2025 trace.axd CVE was exactly such a product, and a 2026 KEV entry was a document-server suite whose shipped `web.config` left ViewState MAC validation off.
- **SharePoint and adjacent Microsoft stacks** — machineKey-stealing product chains (the 2025 ToolShell campaign); the [[iis]] unit carries those advisories.
- **Anything answering an `.axd` route** — `trace.axd`, `elmah.axd`, `WebResource.axd`, `ScriptResource.axd`: framework handlers, reachable by URL, each with its own disclosure shape.

## Reading the framework's mind

- **`__VIEWSTATE` + `__VIEWSTATEGENERATOR` + `__EVENTVALIDATION` in a form = WebForms.** The state, its path-derivation salt, and the postback constraint — all three are framework-managed, all three forgery-relevant.
- **The machineKey is the crown jewel, and it is shared.** `validationKey`/`decryptionKey` in `web.config` or `machine.config` (`%WINDIR%\Microsoft.NET\Framework[64]\v4.0.30319\Config\`); `AutoGenerate,IsolateApps` is the safe form; static keys — especially tutorial- or vendor-copied ones — are the forgeable ones. The public leaked-key lists (Blacklist3r's, Microsoft MSTIC's) exist precisely because this keeps paying.
- **MAC validation has been forced since the September 2014 .NET security updates — on the .NET Framework.** Mono-ported stacks and unpatched-era boxes still honor `enableViewStateMac="false"`; that gap produced a 2026 pre-auth RCE CVSS 9.8.
- **`trace.axd` requires a double misconfiguration** — the element defaults are `enabled="false"` and `localOnly="true"` (requestLimit default 10, capped at 10,000). An internet-reachable trace viewer means both were deliberately flipped; it shows session IDs, POST form values (plaintext credentials), server variables, physical paths, and stack traces.
- **`ASP.NET_SessionId` is a 24-character cookie the framework never rotates on login** — fixation is the application's problem to fix, and most WebForms apps never did.
- **`trace.axd?id=N` is the detail view** (the reference source renders `"Trace.axd?id=" + i`), and the viewer's fingerprint strings are `Application Trace` / `Request Details` / `View Details` — what every scanner, including Metasploit's `trace_axd` module, actually greps for.
- **Differential error pages were once an oracle.** MS10-070 (CVE-2010-3332): the framework's own decryption error codes distinguished padding failures from other errors, turning any machineKey ciphertext into a decrypt-forge oracle — the historical anchor for why ASP.NET error-page uniformity matters.

## Verified CVE quick table

| Surface | CVE | What it gives an attacker | Fixed |
|---|---|---|---|
| Mono-hosted WebForms (product) | CVE-2026-142119 | shipped `enableViewStateMac="false"` honored on Mono — unauthenticated ViewState deserialization to service-account command execution (CVSS 9.8) | affected ≤ 12.8; CISA KEV 2026-12-15 |
| Product `trace.axd` exposure | CVE-2025-54459 | live request traces: session identifiers, authorization headers, server variables, internal file paths (CVSS 7.5) | September 19, 2025 build; CISA ICSMA-25-301-01 |
| .NET Framework crypto error handling | CVE-2010-3332 (MS10-070) | padding oracle over machineKey ciphertext — ViewState decrypt/forge, cookie forgery, file read | September 2010 (gate on version) |
| SharePoint key-theft chains | CVE-2025-53770 / -53771, GoldMelody | the same forged-ViewState RCE reached through product-specific pre-auth key leaks — owned in depth by [[iis]] | 2025 patches + machineKey rotation |

## Where to go next

[[asp-net-bug-bounty|ASP.NET bug bounty methodology]] — diagnostic-surface mapping (trace.axd/elmah.axd), the ViewState state machine and key acquisition, ysoserial.net gadgeting, the padding-oracle history, and session/provider quirks.
