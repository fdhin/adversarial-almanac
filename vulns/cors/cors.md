---
class: cors
kind: overview
audience: offensive-security
family: request-forgery
aliases: [cross-origin resource sharing, CORS misconfiguration]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: WHATWG Fetch Standard (CORS protocol §3.2–3.3, Access-Control-Allow-Credentials case-sensitivity; accessed 2026-12-02), MDN Web Docs CORS guide (simple-request conditions, preflight, Vary: Origin, credentials rules; accessed 2026-12-02), PortSwigger Web Security Academy (CORS misconfiguration classes; accessed 2026-12-02), WICG Private Network Access draft + Chrome developers PNA documentation (accessed 2026-12-02); corpus: 9 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# CORS

> The bug that hands an attacker's page the victim's authenticated responses: the server relaxed the same-origin wall for an origin it never really verified.

## What it is

The same-origin policy is the browser rule that one origin's JavaScript
cannot read another origin's responses. CORS is the sanctioned way to
relax it: a server names, in response headers, which foreign origins may
read what it returns. The relaxation is the feature — an API that is
*meant* to be read by a single-page app on another origin says so with
`Access-Control-Allow-Origin`. An outbound sharing header is not a
vulnerability any more than an outbound request is.

The CORS finding is not "the server sends CORS headers," and it is not
"`Access-Control-Allow-Origin` is present." It is a **trust-policy
failure**: the server grants cross-origin read access to an origin that
the resource's data should not be readable by. The defining split is
between the origin the server believes it authorized and the origin that
actually steered the request — an attacker's page running in a logged-in
victim's browser. When the server computes what to allow *from* the
`Origin` request header, and the attacker chose that header by choosing
where to host the page, the attacker is on both sides of the check.

Two headers carry the whole decision, and the difference between them is
the difference between a smell and a finding:

- `Access-Control-Allow-Origin` (ACAO) names the admitted origin.
  Admitting an attacker origin to a response that holds nothing the
  attacker could not already fetch unauthenticated is usually not a
  finding — the attacker's own server could `curl` the same bytes.
- `Access-Control-Allow-Credentials: true` (ACAC) is the load-bearing
  conjunction: it tells the browser to *expose a response that was
  fetched with the victim's credentials*. ACAO admits the origin; ACAC
  makes the admitted read carry the victim's identity. That pairing — an
  attacker-influenceable origin **and** credentialed exposure — is the
  classic cross-origin data-theft finding.

So separate two claims the way the evidence does. *Reach* — the server
reflected or allow-listed an attacker origin — is established by the
response headers alone. *Disclosure* — the attacker actually read
something the victim could see and the attacker could not — is a second
claim, and it only holds when the response varies by the victim's
identity (credentials that actually ride the request) or by the victim's
network position (an intranet resource the victim's browser can reach and
the attacker's server cannot). A reflected `Origin` with no credentials
on a public, unauthenticated endpoint is a configuration smell, not an
exploit.

The companion property that makes this a request-forgery-family bug:
**CORS is enforced in the browser, after the request is sent.** The
server's CORS verdict governs whether the browser *reveals the response
to script* — it never stops the request from arriving or its side
effects from firing. CORS is therefore not a server-side access control,
and a correct CORS policy is not a CSRF defense; those are separate
boundaries this class is routinely confused with.

## The anatomy that matters on an engagement

Every CORS finding flows through the same chain, and each link is a place
where the misbehavior — and the defense — lives:

    attacker page, loaded in the victim's authenticated browser
        -> cross-origin fetch/XHR   (attacker picks the credentials mode)
        -> browser attaches Origin: <attacker origin>  (+ cookies, if they ride)
        -> server's origin decision (static * | reflect | allowlist | null trust)
        -> response carries ACAO (+ ACAC: true?)
        -> browser SOP gate (does ACAO equal this page's origin; ACAC present?)
        -> response body handed to attacker JS   (or blocked, error with no detail)

Four structural properties drive most findings:

- **The attacker owns the `Origin` value by owning the page.** The
  `Origin` header is not user-editable from script, but it is whatever
  origin the attacker serves their page from — so any server decision
  computed *from* `Origin` is a decision computed from attacker input.
  Reflect-the-Origin is the extreme case: the allowlist is "whatever you
  say you are."
- **Two origin comparisons, and they disagree.** The server's allowlist
  check is ad-hoc string work — `startswith`, `endswith`, a hand-written
  regex, a substring test. The browser's SOP gate is an exact origin
  comparison (scheme, host, port). Every gap between the sloppy server
  match and the strict browser match is a bypass: a suffix test passes
  `attackerexample.com`, an unanchored regex passes
  `example.com.attacker.example`. This is the same two-parser seam the
  rest of the request-forgery family runs on.
- **The credential conjunction, and why reflection exists.** The spec
  forbids `Access-Control-Allow-Origin: *` together with credentials —
  the browser blocks a credentialed response whose ACAO is `*`, and a
  `Set-Cookie` on such a response does not set the cookie. A developer
  who wants "allow everyone, with cookies" cannot say `*`; the workaround
  is to reflect the request's `Origin` and add `ACAC: true`, which
  converts a static, often-harmless wildcard into a dynamic per-attacker
  allowlist — exactly the vulnerable shape.
- **`null` is a value, not an absence.** Browsers emit `Origin: null`
  for sandboxed iframes, `file:` documents, cross-origin redirects, and
  serialized-data (`data:`) origins. An allowlist that trusts `null` —
  usually a leftover from local development — is trivially forged from a
  sandboxed iframe the attacker controls.

## Where you'll meet it

- **JSON APIs that return the caller's own data** — profile, account,
  settings, billing, and "export my data" endpoints. The canonical
  home: the response is authenticated, per-user, and read by a front-end
  on another origin, so someone turned on credentialed CORS and widened
  the origin rule to make it work.
- **Token, key, and secret endpoints** — `/api/session`, `/me`, API-key
  issuance, and anything returning a CSRF token. Reading the CSRF token
  cross-origin collapses the site's CSRF defense into a chain; reading an
  API key or bearer token is account-takeover material.
- **SPA and microservice gateways** — a single permissive CORS
  middleware in front of many services, configured once to "allow the
  frontend" with reflect-origin logic, then inherited by every endpoint
  behind it.
- **Developer-convenience leftovers** — `Access-Control-Allow-Origin: *`,
  a trusted `null`, or a `localhost`-and-friends regex that shipped from
  a dev config into production.
- **Internal and intranet tooling** — admin panels, dashboards, and
  appliance UIs reachable from an employee's browser but not from the
  public internet. Here the victim's *network position* is the asset:
  even without credentials, `ACAO: *` on an internal host lets an
  external page use the victim's browser as a read proxy into the private
  network — the branch Private Network Access was designed to close.
- **WebSocket and EventSource endpoints** that reuse the HTTP origin
  allowlist, and framework or CDN edge CORS whose regex matcher is the
  thing that has to be wrong.
- **Products that ship a CORS default** — reverse proxies, API gateways,
  and object-storage front-ends have all shipped over-permissive or
  reflect-origin defaults; when the target is a named product, check its
  advisory history for a CORS-default CVE before testing the class
  generically — the known-CVE path is faster and already report-grade.

## How the browser actually enforces it — five facts that change testing

1. **`Access-Control-Allow-Credentials` must be the byte-literal
   `true`.** The Fetch standard defines the value as case-sensitive;
   `True` or `TRUE` is ignored and no credentialed read is granted. A
   response that *looks* like it enables credential sharing may not —
   read the exact bytes, not the intent.
2. **Wildcard and credentials are mutually exclusive.** A credentialed
   request whose response carries `ACAO: *` is blocked by the browser.
   This is *why* reflect-origin exists, and why a bare `ACAO: *` on a
   public endpoint, though untidy, cannot by itself leak authenticated
   data.
3. **Simple requests skip preflight — and still hit the server.** A
   `GET`/`HEAD`/`POST` carrying only CORS-safelisted headers (`Accept`,
   `Accept-Language`, `Content-Language`, `Content-Type`, a single
   `Range`) with a `Content-Type` of `application/x-www-form-urlencoded`,
   `multipart/form-data`, or `text/plain` sends with no `OPTIONS` first.
   The CORS verdict then gates only the *read* of the response — the
   request, and any side effect it causes, already happened.
4. **`Origin` is scheme + host + port, no path, always sent
   cross-origin — and `null` is one of its real values.** You cannot
   forge an arbitrary `Origin` from script, but you serve your page from
   whatever origin you like, and you can produce `null` on demand from a
   sandboxed iframe. The server's matcher sees exactly these shapes.
5. **Reflecting an origin without `Vary: Origin` poisons shared
   caches.** A cache in front of the server may store the ACAO computed
   for one origin and replay it to another, turning a per-request
   reflection into a cross-origin exposure for every user behind that
   cache — a finding that exists even where the application code looks
   careful.

## Where to go next

The hunting method — surface discovery, the Origin-reflection
confirmation and its honest reach-versus-disclosure decision table, the
credentialed-read and intranet-proxy escalations, the origin-matcher
bypass classes, and the report chain that keeps reach separate from
disclosure — is in [[cors-bug-bounty|cors methodology]].
