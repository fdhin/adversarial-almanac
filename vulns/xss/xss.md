---
class: xss
kind: overview
audience: offensive-security
family: injection
aliases: [cross-site scripting]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (XSS, reflected, stored, DOM-based; DOM-based vulnerabilities source/sink lists; accessed 2026-12-02), OWASP Cross Site Scripting Prevention Cheat Sheet and DOM-based XSS Prevention Cheat Sheet (accessed 2026-12-02), MDN (Element.innerHTML, Content-Security-Policy/script-src, Trusted Types API, Set-Cookie HttpOnly; accessed 2026-12-02), W3C CSP3 and Trusted Types specs (accessed 2026-12-02), React/Angular/Vue security docs, Cure53 DOMPurify (accessed 2026-12-02); corpus: 40 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# Cross-Site Scripting (XSS)

> The bug that runs your script in someone else's session: the application put your input into a page, and the victim's browser executed it with that origin's authority.

## What it is

XSS is caller-controlled data crossing into a context the browser
interprets as code — HTML markup, a JavaScript program, a URL scheme, or
a CSS context — so that script executes in the **security origin of the
vulnerable page**. The application meant the value to be content: a
search term shown back, a comment stored and displayed, a name read from
the URL and written into the DOM. Instead the browser's parser read part
of it as structure, and the resulting script runs with the page's
authority — its cookies, its DOM, its same-origin privileges — as the
user who loaded the page. The defining property is not that markup
appeared on the page; applications render user content all the time. It
is the split between what the developer encoded for and what the browser
actually parsed: the data/code boundary failed in the context where the
value landed.

The XSS finding is the **execution-in-origin** — script of the
attacker's choosing ran in the target's origin. What that execution then
buys (session theft, account takeover, request forgery as the user,
worm propagation across stored content) is a *consequence* that follows
from it, and each is a separate claim to evidence. Two near-neighbours
are not this finding: markup that renders but executes nothing is
content spoofing or HTML injection, a weaker class; and a payload only
the victim can place into their own session (classic "paste this into
your console") is **self-XSS** — not cross-user XSS until a genuine
cross-user delivery path is shown. Judge an XSS by whose browser was
evidenced to execute it and with what authority, not by the alert box.

The class comes in three shapes, and which one you have changes the
whole plan because it changes where the data flows:

- **Reflected XSS** — the payload arrives in a request and is echoed
  into the immediate response. It executes only for someone who follows
  the attacker's crafted request, so delivery is a per-victim link or
  cross-site POST.
- **Stored XSS** (persistent / second-order) — the payload is saved by
  the application and served into later responses. It executes for
  everyone who views the affected resource; delivery is "plant once,
  wait".
- **DOM-based XSS** — JavaScript already on the page reads an
  attacker-controllable source (the URL, `postMessage`, storage) and
  passes it to a sink that writes HTML or executes code. The dangerous
  flow is **entirely client-side**: the payload can live in the URL
  fragment, which never leaves the browser, so the server may never see
  it and server-side logging and WAFs never fire.

**Blind XSS** is a stored variant where the exit point is not visible to
the attacker — the payload lands where privilege or workflow keeps the
attacker from watching it render (an admin dashboard, a support-agent
console, a log viewer) and fires later, when a different principal opens
that page.

The injection point (where the value enters), the execution context
(the HTML/JS/URL/CSS slot it lands in), and the delivery model (who gets
hit) are independent axes. A reflected parameter can land in a
JavaScript string; a stored field can land in an `href`; a DOM sink can
be fed from a stored value. Classify all three before choosing a
payload.

## The anatomy that matters on an engagement

Every XSS runs the same chain, and each link is where both the
misbehavior and the defense live:

    attacker input (parameter, path, header, stored field, URL fragment,
                    postMessage, file metadata)
        -> server reflection  OR  client-side read (the source)
        -> output context      (HTML body | attribute | JS | URL | CSS)
        -> browser parser      (HTML/JS/CSS tokenizer — may re-serialize)
        -> execution           (in the vulnerable page's origin)
        -> ambient authority   (cookies, session, DOM, same-origin calls)

Four structural properties drive most findings:

- **The context decides the escaping, and the encoder usually fits a
  different context than the one the value lands in.** HTML-entity
  encoding (`<` → `&lt;`, `"` → `&quot;`) is correct for element text
  and does nothing useful inside a JavaScript string, inside an
  unquoted attribute (whitespace alone ends the value), or inside a
  `javascript:` URL where the scheme is the payload. The commonest root
  cause is a value encoded correctly for *one* context — often HTML body
  — and then placed in *another*.
- **The source and the sink can both be client-side.** DOM XSS flows
  from a source the page reads (`location`, `document.URL`,
  `document.referrer`, `window.name`, `postMessage`, `localStorage`) to
  a sink that interprets its argument as markup or code
  (`element.innerHTML`, `document.write`, and — per the browser's
  Trusted Types sink taxonomy — `eval`, `Function`, string-argument
  `setTimeout`/`setInterval`). No server round-trip is required, so the
  method for finding it is reading JavaScript, not diffing responses.
- **The HTML parser mutates markup.** Browsers re-serialize and
  re-parse markup as they build the DOM; mutation XSS (mXSS) is the
  class where a string a sanitizer inspected and approved is mutated by
  the parser into something executable, because the sanitizer's view of
  the markup and the browser's final DOM disagree. This is why "we
  sanitize the HTML" is a claim to test, not a control to trust.
- **Execution inherits the origin's authority, never the attacker's.**
  The script runs as the victim, in the victim's session, same-origin to
  the application. That is the entire point of the class and the reason
  delivery and the victim's privilege level are part of the finding, not
  footnotes to it.

## Where you'll meet it

- **Reflected echoes** — search results, error messages, "you
  searched for X", and any parameter or header rendered back into the
  immediate response. The easiest surface to find; the context it lands
  in decides the payload.
- **Stored user content** — comments, reviews, profile and display-name
  fields, support tickets, chat, filenames shown in listings. Anything
  one user writes and another user's browser renders.
- **Rich-text, markdown, and HTML-email pipelines** — WYSIWYG editors
  and markdown renderers whose job is to emit HTML, defended by a
  sanitizer whose parser has to agree with the browser's. The
  sanitizer, not the field, is the attack surface here.
- **Single-page-app DOM sinks** — client-side routers and templates that
  read the URL (including the `#` fragment), `postMessage` handlers, and
  framework escape hatches. The payload may never touch the server.
- **URL and redirect parameters rendered into `href`/`src`** — a
  `return=`, `next=`, `url=` value written into a link or a script
  source, where the `javascript:` scheme (or a `data:`/`srcdoc`
  context) turns a navigation into execution.
- **Reflected request metadata** — the `Referer`, custom headers,
  uploaded file names and document metadata that land in an admin view
  or an analytics page — classic blind-XSS territory, fired by a
  different principal later.
- **Products whose job is rendering user HTML** — forum, CMS, webmail,
  ticketing and collaboration software ship XSS as named CVEs with
  version gates; check the product's advisory history before testing the
  class generically — a known sink with a version match is faster and
  already report-grade.

## Five facts about how browsers and frameworks actually behave

- **Auto-escaping is the default in React, Angular and Vue — and each
  ships a named escape hatch that reopens the hole.** React escapes
  values in JSX and exposes `dangerouslySetInnerHTML`; Angular treats
  all template values as untrusted and sanitizes `[innerHTML]`, but
  `DomSanitizer.bypassSecurityTrust*` marks a value trusted; Vue escapes
  `{{ }}` interpolation but `v-html` renders raw HTML. On a
  framework-built target the bug usually lives at one of these
  grep-able hatches, or in a `ref`/direct-DOM write that steps outside
  the framework entirely.
- **`innerHTML` will not run an injected `<script>`, and `svg onload`
  does not fire through it either.** The working DOM-sink primitive is
  an element that loads a resource — `<img src=1 onerror=...>` or an
  `<iframe>` — whose error/load handler executes. This is why real DOM
  XSS proofs use `onerror`, not a bare script tag.
- **CSP is a mitigation with a bypass literature, not a fix.** A policy
  carrying `'unsafe-inline'` gives essentially no script protection;
  the strong modern form is a per-response `'nonce-...'` with
  `'strict-dynamic'` (which makes the host allowlist and
  `'unsafe-inline'` be ignored). Host-allowlist policies fall to JSONP
  endpoints, open redirects, and framework gadgets (AngularJS) on an
  allowlisted CDN, and to `<base>`-tag and dangling-markup tricks when
  `base-uri`/`object-src` are unset.
- **HttpOnly removes cookie *theft*, not the *authority*.** A script
  cannot read an HttpOnly session cookie through `document.cookie`, but
  the browser still attaches that cookie to the requests the script
  makes — so XSS acts as the authenticated user through forged
  same-origin requests even when exfiltration of the cookie is off the
  table.
- **Trusted Types move the control from the string to the sink.**
  `require-trusted-types-for 'script'` makes dangerous DOM sinks throw
  on a plain string unless handed a policy-minted typed value — now a
  cross-browser baseline feature, so expect it on hardened targets and
  treat a thrown `TypeError` at a sink as a signal the control is on.

## Where to go next

The full hunting method — reflection and DOM-sink discovery, canary
confirmation and the blind out-of-band path, context breakout per
output slot, the filter / sanitizer / CSP bypass classes, and
report-grade remediation with code pairs — is in
[[xss-bug-bounty|xss methodology]].
