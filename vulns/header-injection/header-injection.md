---
class: header-injection
kind: overview
audience: offensive-security
family: injection
aliases: [CRLF injection, HTTP response splitting, HTTP header injection, response-header injection, SMTP header injection]
version: 1.0
source: "authored to vault conventions; rewritten, not imported, from aw-junaid/bug-bounty CRLF Injection methodology + CRLF Injection and header-injection cheatsheets (MIT; local clone accessed 2026-12-15); framework serializer behaviors verified against PHP/Django/Node.js documentation and source at write time"
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT; accessed 2026-12-15) + MDN HTTP documentation, OWASP guidance, framework setter sources; zero corpus evidence by design; rewritten, not imported; CVE anchors verified against primary advisory records at write time (CVE-2026-40175/GHSA-fvcv-3m26-pcqx, CVE-2023-36049/GHSA-c3hf-8vgx-72rh, CVE-2012-3301, CVE-2025-66570/GHSA-xm2j-vfr9-mg9m, CVE-2026-32881/GHSA-9w88-79f8-m3vp, CVE-2024-47070/GHSA-7jxf-mmg9-9hg7); two wrong-class CVE cites from the source excluded (CVE-2020-11022 is jQuery XSS, CVE-2019-7644 is an Auth0 JWT signature leak)"
---

# Header Injection

> Two bytes end a header. Get `\r\n` into a value the application writes into a response, and you are writing the response.

## What it is

Header injection (CRLF injection) is the failure to keep carriage returns and line feeds out of values that flow into line-oriented output. HTTP/1.1's entire structure — status line, header boundaries, the blank line that starts the body — is carried by one delimiter, CRLF. When an attacker-controlled value containing that delimiter reaches the response, the value stops being data and becomes structure: one injected `\r\n` ends the current header and lets the attacker author new ones; two end the header block and let them author a second response. The same two bytes delimit SMTP mail headers and log lines, so the class is one method with three consumers — browser, mail transfer agent, and whoever reads the logs.

The class comes in a ladder of shapes, and the rung sets the severity. **Single-header injection** adds one header (`Set-Cookie`, `Location`, `Content-Type`) to the application's response. **Response splitting** terminates the first response entirely and writes a complete forged second one — the browser or cache parses the forgery as the real answer. **Cross-context injection** is the same bytes in a different line protocol: a `\r\n` in a form field that lands in a mail header is a `Cc:` line, and a `\r\n` in logged input is a forged log entry. Splitting and the mail context are the high rungs; a lone reflected header on an uncached page is usually the bottom.

Impact honesty first, because this class is where scanners cry wolf: the marker appearing inside a header value is *not* the finding. Modern runtimes reject CR/LF at the header serializer — Node's core HTTP throws `ERR_INVALID_CHAR`, Django raises `BadHeaderError`, PHP's `header()` refuses with a newline warning — so a value that merely reflects proves nothing about the wire. The finding is a structural change on the wire, and it pays through chains: a split response on a cacheable endpoint becomes stored script served to every visitor; a `Set-Cookie` injection becomes session fixation; a `Cc:` injection into a password-reset mail steals the reset link. Judge every candidate by what the injected structure makes a consumer *do*.

## The anatomy that matters on an engagement

Every header injection flows through the same chain, and each link is where misbehavior — and defense — lives:

    attacker input (parameter | header value | filename | mail field | logged field)
        -> validation / decoding  (the check sees the value after N decodes)
        -> sink                   (validated serializer | raw writer | mail builder | logger)
        -> wire                   (the line boundary where CR/LF becomes structure)
        -> consumer               (browser | cache/proxy chain | MTA | log reader)

Three structural properties drive most findings:

- **The last layer that checks the value decides, not the framework name.** Validated serializers (Node core HTTP, Django's response headers, PHP's `header()`, Python's outbound `http.client`) reject CR/LF before the socket; raw writers — Python's `http.server` `send_header`, hand-built response strings, custom proxies that reassemble headers — pass bytes verbatim. The bug survives in the gap between an application-level mistake and a runtime-level check.
- **Decode count is the bypass space.** The validator sees the value after one decode; the wire may see it after two. `%250d%250a` is inert literal text to a filter that decodes once, and becomes a real CRLF anywhere a second decode happens after the check — reject-at-the-serializer is the only defense that closes the gap, and stripping is defeated by the same move.
- **One delimiter, many protocols.** HTTP headers, SMTP headers, and log lines all use CR/LF as structure. The class-generic method never changes; only the consumer does, and the consumer decides the impact — browser (script execution), cache (poisoned entries), MTA (redirected mail), SIEM (forged audit trail).

## Where you'll meet it

- **Redirect endpoints** that echo a parameter into `Location` — the surface is shared with [[open-redirect]]; when a CRLF lands there, this class owns it and the redirect class dispatches here.
- **Download endpoints** that echo a filename into `Content-Disposition` — the technology vault's file-processing unit routes its filename probes to this class.
- **Cookie-echoing parameters** — locale, theme, currency settings written into `Set-Cookie` values.
- **Mail-sending flows** — password reset, invitations, share notifications: any address or display-name that lands in an SMTP header.
- **Logged request data** — User-Agent, tracking headers, identifiers: log forging and its downstream chains.
- **Fetch paths that forward your URL into upstream requests** — CRLF in the URL path speaking line-oriented protocols is the [[ssrf]] class's delivery branch; request-side CRLF causing front/back-end desync is [[request-smuggling]]'s territory.
- **Products with named CVEs** — IBM Lotus Domino (HTTP-server response splitting), .NET (URI-to-FTP command injection), Axios (prototype-pollution-driven header merge), cpp-httplib and ewe (request-header shadowing), authentik (X-Forwarded-For policy bypass). Version gates in the playbook.

## Reading the app's mind

Five facts predict how a header-reflecting target behaves — each expands into a full bypass family in [[header-injection-bug-bounty|the playbook]]:

1. **The serializer is the bouncer.** If the stack routes headers through a validated serializer, `%0d%0a` never reaches the wire — test the raw response bytes before trusting a reflected marker.
2. **A bare LF often splits where `%0d%0a` was blocked.** LF-only parsers and filters that block only the pair are the most common first bypass.
3. **Double-encoding defeats decode-once filters.** `%250d%250a` survives a check that decodes once; it dies only if validation happens after the final decode.
4. **Junk-prefix forms ride path-tolerant parsers.** `%23%0d%0a`, `%3f%0d%0a`, and traversal-prefixed forms reach the delimiter after the parser strips what precedes `#`, `?`, or normalized path segments.
5. **The split needs its own framing.** A forged second response must own `Content-Type` and `Content-Length` — the first response's `Content-Length: 0` is what makes the browser treat the forgery as the answer.

## Where to go next

[[header-injection-bug-bounty|Header injection playbook]] — surface lexicons (parameters, reflected headers, mail fields), canary confirmation with the wire-level decision table, the encoding bypass ladder, the escalation branches (response splitting into XSS and cache poisoning, Set-Cookie fixation, SMTP reset theft, header shadowing), verified CVE anchors, and report-grade code pairs.
