---
class: csrf
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
last-refresh: "2026-12-15"
source: "authored to vault conventions; facts verified against upstream sources 2026-12-02; supplement 1 2026-12-15: token parameter-pollution and rotation-reuse bypasses, sequenced multi-step forgery, XSRFProbe — rewritten from aw-junaid/bug-bounty methodology (MIT; accessed 2026-12-15; facts verified against primary advisories), additions-only"
provenance: "upstream facts: PortSwigger Web Security Academy (CSRF overview, Bypassing CSRF token validation, Bypassing SameSite restrictions, How to prevent CSRF; accessed 2026-12-02), OWASP Cross-Site Request Forgery Prevention Cheat Sheet (synchronizer token, signed vs naive double-submit, custom headers, Fetch Metadata, origin verification; accessed 2026-12-02), Chromium SameSite FAQ + February 2020 SameSite blog (Lax-by-default, Lax+POST two-minute window; accessed 2026-12-02), MDN CORS-safelisted request header / simple requests and Sec-Fetch-Site reference, W3C Fetch Metadata Request Headers (accessed 2026-12-02); corpus: 23 writeup files (marker-gated; internal coverage ledger); rewritten, not imported; supplement 1 2026-12-15: aw-junaid/bug-bounty (methodology + CSRF cheatsheet; MIT; accessed 2026-12-15), diff-first, additions-only — XSRFProbe verified against the 0xInfection repo and PyPI; the source's CVE-2018-7600 CSRF claim checked against Drupal SA-CORE-2018-002 analyses and refused as a miscitation (render-array RCE, not CSRF)"
---

# Cross-Site Request Forgery (CSRF) Methodology

Companion overview: [[csrf]]. Tools are named in prose; the tools vault
owns their reference pages. Ecosystem-specific material (framework
anti-forgery middleware, OAuth `state`-parameter CSRF, the read-side
CORS-misconfiguration sibling) lives in the technology vault — this
methodology owns the class-generic path.

Scope discipline applies to every phase. Work single-request and
low-volume; a CSRF proof is one forged request, not a flood. Prove
forgeability against **your own test account** or a second account you
control — never fire a state-changing forgery at another user's data.
Stop at the first request that demonstrates the missing intent-proof;
do not chain into the account-takeover endgame on a live user. Honor
the program's rules on automated requests and on social-engineering
delivery (the delivery step is usually out of scope — you demonstrate
the server-side flaw, not a phishing campaign).

## 1. The CSRF model in one page

A state-changing request is forgeable when all three conditions hold:
a worthwhile action exists; the session is authenticated solely by an
ambient credential the browser attaches on its own (cookie, HTTP Basic,
client cert, integrated auth); and the request carries no parameter the
attacker cannot predict or read. The finding is the missing intent-proof
at execution, not the cross-site request. Work the chain in order: find
the action, confirm it is forgeable, map what the action buys, defeat
whichever gate is carrying the defense, then report the forged action.

CSRF is a write primitive. The same-origin policy still stops the
attacker page from reading the response, so "can the attacker read it
back?" is a different class (CORS misconfig / XSS). Do not widen a CSRF
report into a read claim without separate evidence.

### Where the money is (triage priority)

| Target action | Why it pays | Note |
|---|---|---|
| Email / recovery address change | First half of account takeover — then drive the reset | Check whether current password is required |
| Password change without current-password | Direct takeover | Current-password field is an unpredictable parameter — it is the defense |
| Add attacker as admin / grant role | Privilege escalation under victim's authority | Low-friction admin actions behind only a cookie |
| Generate / reveal API key, link OAuth account | Durable access that survives the session | OAuth linking is often token-less by design |
| State-changing GET endpoint | Forgeable under `SameSite=Lax`; needs only `<img>` | `do=`, `action=` legacy handlers |
| Login CSRF | Plants the attacker's session so victim activity lands in the attacker's account | No victim auth required |
| Money / entitlement movement | Direct loss | Often the best-defended; check anyway |

### Triage intake — four answers that set the plan

1. **What authenticates the request?** A cookie (ambient — classic CSRF
   in play), or a bearer/custom header the first-party JS sets (the
   browser will not attach it for the attacker — out of classic CSRF's
   reach). Confirm by replaying the request with the suspected credential
   removed and nothing else changed.
2. **Is there an unpredictable parameter?** A CSRF token, a
   current-password field, a server-issued nonce — anything the
   attacker's page cannot know or read. If every parameter is
   guessable/fixed, the request is a CSRF candidate.
3. **Which gate is enforced, browser or server?** Read the cookie's
   `SameSite` attribute (browser gate) *and* test whether the server
   requires a token / checks Origin (server gate). CSRF needs both to
   fail; identify the weaker one.
4. **What is the transport?** GET (img/navigation), form POST
   (urlencoded/multipart), or a request that needs JavaScript + a
   permissive CORS policy (JSON with a verified content-type). This
   decides whether a no-JavaScript PoC is possible.

## Phase 0 — Find the state-changing action

### 0.1 Enumerate actions, not parameters

CSRF surface is state-changing requests, not field names. Inventory
every request that mutates server state under the session: profile and
security settings, role/permission grants, resource create/delete,
money movement, integration linking, feature toggles. For each, record
the method, the exact parameters, and what authenticates it.

Feature homes that recur: account-security pages (email, password,
recovery, MFA enrolment), admin/user-management consoles, billing and
transfer flows, API-key and token management, OAuth/SSO "connect
account" buttons, and any legacy endpoint that changes state over `GET`.

### 0.2 Classify the authentication of each action

For every candidate, answer intake question 1 concretely:

- Capture the request in a proxy. Delete the session **cookie** and
  replay. If the action still succeeds, it is not cookie-authenticated
  (or auth is broken — a different finding). If it fails, the cookie is
  the ambient credential — CSRF is live if no token gates it.
- Delete any `Authorization`/bearer header and replay. If the action
  needs a header the first-party JavaScript adds, the attacker's page
  cannot reproduce it cross-site — note it and move on, unless CORS is
  permissive enough to let the attacker's origin send it (Phase 3).

### 0.3 Classify the intent-proof

For each cookie-authenticated action, look for the unpredictable
parameter:

- A hidden form field or header holding a high-entropy token (`csrf`,
  `csrf-token`, `_token`, `authenticity_token`, `__RequestVerificationToken`).
- A current-password / re-authentication field.
- No such parameter at all — the strongest CSRF candidate.

Record the token's **transport** (hidden field vs header vs — a red
flag — a cookie) and whether the same value appears in a cookie; that
decides which Phase 3 bypass applies.

### 0.4 First 15 minutes checklist

- Inventory state-changing requests across the authenticated surface.
- For each, strip-and-replay the cookie to confirm ambient auth.
- Read the `SameSite` attribute on the session cookie (browser gate).
- Flag any action with no unpredictable parameter (server gate open).
- Flag any state-changing `GET` and any endpoint accepting form
  encoding or `text/plain`.

## Phase 1 — Confirm forgeability (the decision table)

The confirmation question is not "did a request go out" but "did the
action execute on a request the first-party app did not author". Build
the minimal cross-site trigger and observe the state change.

### 1.1 The minimal trigger by transport

- **GET action** — one tag, no attacker page logic needed:

      <img src="https://example.com/account/email/change?email=attacker@attacker.example">

- **POST, form-encoded** — an auto-submitting form (no token field):

      <form action="https://example.com/account/email/change" method="POST">
        <input type="hidden" name="email" value="attacker@attacker.example">
      </form>
      <script>document.forms[0].submit()</script>

- **POST, JSON body, content-type not enforced** — a form posting
  `text/plain` shaped like JSON reaches the parser with no preflight:

      <form action="https://example.com/api/account" method="POST"
            enctype="text/plain">
        <input name='{"email":"attacker@attacker.example","ignore":"' value='"}'>
      </form>

  (The split input reconstructs `{"email":"...","ignore":"="}` so a lax
  JSON parser accepts it. If the server strictly requires
  `application/json`, this transport is closed — note the preflight gate.)

### 1.2 Decision table — graded, because CSRF success can be blind

The same-origin policy blocks reading the response, so grade the
*observed state change*, not the response body:

| Observed | Establishes | Does not establish |
|---|---|---|
| Action executes cross-site, state change visible in a second session/account you control | The request was forged and honored without intent-proof | That production users are exploitable identically (SameSite/version differences) |
| Request accepted (200 / redirect to success) but state not independently confirmed | The server did not reject the forgery at the gate | That the state actually changed — confirm via a second read |
| Request rejected only when token present/valid | A server gate exists; move to Phase 3 token bypasses | That the gate is complete across methods/content-types |
| Cookie not sent cross-site (no action) | A browser gate (`SameSite`) is enforced; move to Phase 3 SameSite bypasses | That the server gate is also present |
| Nothing happens, cause unclear | Nothing — isolate whether cookie was sent (devtools) vs server rejected | A clean bill of health for the surface |

Always confirm the state change out-of-band: read the account state in
a separate authenticated view, or use two accounts (one drives, one
observes). A `200` is not a state change.

### 1.3 Isolating the gate that stopped you

When the trigger does nothing, separate the two gates before concluding
anything:

- Inspect the network request in devtools: **was the session cookie
  attached?** If not, the browser's SameSite gate stopped it — go to
  Phase 3.2. If it was attached and the server still rejected, the
  server gate (token/origin) stopped it — go to Phase 3.1.
- Re-test with the real first-party request in the same browser to
  confirm the action itself still works and your account state is sane.

## Phase 2 — Map the capability (what the forgeable action buys)

A single forgeable action is the finding; the chain is the impact.
Common escalations, each gated by its own prerequisites:

- **Account takeover via email → reset.** Forge the email-address
  change, then the attacker owns the password-reset destination. Report
  the forgeable change; describe the reset as the consequence (do not
  execute it against a real user).
- **Password change without current password.** If the change endpoint
  omits a current-password field, the forgery is takeover directly. The
  current-password field, when present, *is* the unpredictable-parameter
  defense — its absence is the bug.
- **Privilege grant / attacker-invite.** Forge a role assignment or an
  invitation of an attacker-controlled identity; durable access beyond
  the session.
- **API-key / integration creation.** Forge key generation or OAuth
  account-linking; survives logout and password change.
- **Login CSRF.** Forge a login with the *attacker's* credentials so the
  victim operates inside the attacker's account — later victim-entered
  data (payment card, documents) lands where the attacker can read it.
  Confirm by observing the session identity flip to the attacker's
  account.
- **Chaining with a read side.** If the program also has a CORS
  misconfiguration or XSS, the write-only limit lifts — but that is the
  other class's finding; cite it separately, do not fold it into the
  CSRF severity.

Identity note: the forged action runs as the **victim**, with the
victim's privileges — that ceiling is what to describe, not the
attacker's.

## Phase 3 — Bypass classes

A defense sits on one or both gates. Identify which gate carries the
weight (Phase 1.3), then apply the matching table. The two gates only
both have to fail once.

### 3.1 Server gate — token-validation bypasses

| Defense observed | Disagreement to exploit | Test |
|---|---|---|
| Token checked on POST only | Validation keyed to method | Resend as `GET` with params in the query string; if honored, the GET path skips the check |
| Token checked only when present | Validation keyed to presence | Remove the **entire** token parameter (not just its value) — a missing token must be rejected like an invalid one, and often is not |
| Token not tied to the session | Token pool is global | Log in with your own account, take a valid token, submit it with the victim's cookie — it validates |
| Token tied to a non-session cookie | Session and CSRF handling come from unintegrated components | Supply your own token **and** the matching `csrfKey`/non-session cookie; needs a cookie-setting primitive in the victim's browser (3.3) |
| Token duplicated in a cookie (naive double-submit) | Server only checks cookie value == parameter value, keeps no server-side record | Invent a value, set it as the cookie (3.3) and send the same value as the parameter — no valid token of your own needed |
| Token reflected/predictable | Weak generation | Check entropy, static secrets, user-id-derived values; a guessable token is no token |

The last three all depend on being able to **set a cookie in the
victim's browser** — see 3.3; a cookie-injection primitive anywhere on
the registrable domain is what converts a double-submit design into a
bypass.

### 3.2 Browser gate — SameSite bypasses

| SameSite state | Bypass | Mechanism |
|---|---|---|
| None / absent (non-Chrome) | Direct cross-site request | Cookie sent on all cross-site requests |
| Default-Lax (Chrome, no explicit attribute) | Lax+POST two-minute window | A default-Lax cookie set within the last ~2 minutes is still sent on a top-level cross-site `POST`; force a fresh cookie (trigger a login/refresh) then fire the POST. Does not apply to explicit `SameSite=Lax` |
| Lax (explicit or default) | State-changing `GET` | Lax sends cookies on top-level GET navigations; an `<img>`/navigation to a GET action carries the cookie |
| Lax | Method override | A GET request carrying a framework method-override parameter (e.g. `_method=POST`) is routed as POST server-side while the browser treats it as a cookie-bearing top-level GET |
| Strict | On-site / client-side redirect gadget | A **client-side** (DOM-based) open redirect on the target site issues the final request as same-site, carrying Strict cookies. Server-side redirects do **not** — the browser still applies cross-site rules to the follow-up |
| Strict / Lax | Sibling-domain foothold | `site` = registrable domain; XSS, subdomain takeover, or any secondary-request primitive on *any* subdomain of the same site makes the request same-site. SameSite is powerless against cross-origin same-site attacks |

Read the attribute off the wire, not the documentation — default vs
explicit changes which bypass applies, and non-Chrome browsers differ.

### 3.3 Cookie-setting primitives (the double-submit enabler)

The token-tied-to-cookie and naive-double-submit bypasses (3.1) need a
way to plant a cookie the victim's browser will send to the target.
Sources, in rough order of reach:

- A cookie-setting endpoint anywhere on the same registrable domain —
  it need not be the same application; a cookie scoped broadly from
  `staging.example.com` is sent to `secure.example.com`.
- Response-header or CRLF injection that sets `Set-Cookie`.
- Cookie injection over plaintext HTTP against a cookie lacking the
  `__Host-` prefix (the prefix is exactly what prevents this).
- A subdomain takeover supplying a `Set-Cookie` for the parent scope.

### 3.4 Origin / Referer check bypasses

When the server validates `Origin`/`Referer` instead of (or beside) a
token:

- **Missing header is allowed.** If the check skips when `Origin`/
  `Referer` is absent, strip it: a `Referrer-Policy: no-referrer` meta
  on the attacker page, or an HTTPS→HTTP downgrade, removes `Referer`.
- **Prefix/substring match.** `https://example.com.attacker.example` or
  `https://attacker.example/example.com` passes a naive "contains
  example.com" check. Match must be the full origin, not a prefix.
- **`null` origin allowlisted.** A sandboxed iframe or `data:`/redirect
  flow yields `Origin: null`; if `null` is trusted, the forgery passes.

### 3.5 Content-type / simple-request tricks

- An endpoint that parses JSON but does not enforce `Content-Type`
  accepts a form-posted `text/plain` body (1.1) with no preflight.
- `application/x-www-form-urlencoded`, `multipart/form-data`, and
  `text/plain` are the CORS-safelisted content types a cross-site form
  can send without a preflight the server could reject — strict
  `application/json` enforcement is itself the gate, so confirm it is
  actually enforced, not merely expected.

## Phase 4 — Report

### 4.1 Impact framing

State impact as a chain, not a severity word: **caller prerequisites →
which gate was missing → the action forged → demonstrated consequence →
unverified dependencies.** The forged action runs with the victim's
privileges; describe that ceiling. Keep the write/read boundary honest
— if you did not read a response, do not claim disclosure.

Illustrative chains (format, not a scoring table):

- authenticated victim visits attacker page → no CSRF token on the
  email-change endpoint, session cookie `SameSite` absent → email
  address changed to attacker's → account takeover via password reset
  (reset not executed against a live user — stated as dependency)
- authenticated victim → naive double-submit + a cookie-set primitive on
  a sibling subdomain → role-grant forged → attacker gains admin under
  victim authority
- unauthenticated victim → login CSRF, no token on the login form →
  victim driven into attacker's session → later victim data lands in
  attacker account (medium–high depending on what the session captures)

Pre-empt the recurring triage discounts. "SameSite protects us" —
answer with the specific bypass that applied (GET under Lax, the
two-minute window, the client-side redirect gadget, the sibling-domain
primitive), or note the browsers/configs where the default does not
hold. "It needs user interaction" — a single page visit is the
interaction, standard for the class; the delivery (phishing) is not the
finding, the server-side missing intent-proof is.

### 4.2 Evidence to capture

- The **self-contained PoC**: the exact HTML (auto-form or `<img>`) that
  fires the request, plus the captured request/response showing the
  session cookie attached and no valid token present.
- The **out-of-band state change**: a before/after read from a second
  session or second account proving the action executed — not just a
  `200`.
- Which **gate** was missing and why (attribute off the wire for
  SameSite; token absent/accepted for the server gate), so the triager
  reproduces the same path.
- For a cookie-dependent bypass, the **cookie-setting primitive** used.

### 4.3 Remediation (report-grade)

The primary fix is a correctly validated CSRF token; SameSite is
defense-in-depth, not a replacement. Recommend, in order: use the
framework's built-in anti-forgery if present; add a synchronizer token
to every state-changing request and validate it **regardless of method
or content type**, rejecting a missing token exactly as an invalid one;
set an explicit `SameSite` (`Strict`, lowered to `Lax` only with
reason) on every cookie; and for stateless designs use the *signed*
(HMAC, session-bound) double-submit cookie, never the naive value-match
form. Note separately that XSS defeats every CSRF defense — a token
check is not a substitute for output encoding.

#### Synchronizer token (stateful)

```python
# VULNERABLE — state change on ambient cookie alone, no intent-proof
@app.route("/account/email", methods=["POST"])
def change_email():
    # session cookie authenticates; nothing proves the user authored this
    current_user.email = request.form["email"]
    db.commit()
    return "ok"
```

```python
# SECURE — per-session token, validated regardless of method/content-type,
# missing token rejected like an invalid one
@app.route("/account/email", methods=["POST"])
def change_email():
    sent = request.form.get("csrf") or request.headers.get("X-CSRF-Token")
    expected = session.get("csrf")
    if not sent or not expected or not hmac.compare_digest(sent, expected):
        abort(403)                      # missing == invalid
    current_user.email = request.form["email"]
    db.commit()
    return "ok"
# token minted per session with a CSPRNG, placed in a hidden field/header,
# never transmitted in a cookie; cookie also set SameSite=Strict; Secure
```

#### Signed double-submit (stateless)

```python
# VULNERABLE (naive double-submit) — only checks the two values match,
# so any cookie-set primitive on the domain forges a valid pair
def check(req):
    return req.cookies.get("csrf") == req.form.get("csrf")
```

```python
# SECURE (signed double-submit) — token is an HMAC bound to the
# server-side session value; a planted cookie cannot forge it
def make_token(session_id, secret):
    rand = secrets.token_bytes(16)
    msg  = len(session_id).to_bytes(4) + session_id.encode() + rand
    mac  = hmac.new(secret, msg, hashlib.sha256).digest()
    return base64.b64encode(rand + mac).decode()

def check(req, session_id, secret):
    raw = base64.b64decode(req.headers.get("X-CSRF-Token", ""))  # header, not cookie alone
    rand, mac = raw[:16], raw[16:]
    msg = len(session_id).to_bytes(4) + session_id.encode() + rand
    return hmac.compare_digest(mac, hmac.new(secret, msg, hashlib.sha256).digest())
```

For modern-browser-only software, a Fetch Metadata check
(`Sec-Fetch-Site` rejecting `cross-site` on state-changing requests,
with a mandatory fallback to origin-header verification for legacy
browsers) is an additional server-side gate — name the framework's
implementation rather than re-rolling it.

## Appendix — tool mapping (tools vault owns the pages)

- **Burp Suite — CSRF PoC generator** (in Engagement tools / Repeater):
  turns a captured request into a self-contained auto-submitting HTML
  PoC; the default instrument for Phase 1 triggers.
- **Burp Repeater** — strip-and-replay for Phase 0.2/0.3 (remove the
  cookie, remove the token, switch the method) to isolate which gate is
  enforced.
- **Browser devtools (Application / Network)** — read the `SameSite`
  attribute off the wire and confirm whether the cookie was attached on
  the cross-site request (Phase 1.3).
- **A second browser profile / second test account** — the out-of-band
  oracle for state-change confirmation (Phase 1.2).
- **An attacker-controlled web host** — serves the PoC page for delivery
  testing where the program's scope permits it.

## References

- PortSwigger Web Security Academy — Cross-site request forgery (CSRF):
  https://portswigger.net/web-security/csrf (accessed 2026-12-02)
- PortSwigger Web Security Academy — Bypassing CSRF token validation:
  https://portswigger.net/web-security/csrf/bypassing-token-validation
  (accessed 2026-12-02)
- PortSwigger Web Security Academy — Bypassing SameSite cookie
  restrictions:
  https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions
  (accessed 2026-12-02)
- PortSwigger Web Security Academy — How to prevent CSRF vulnerabilities:
  https://portswigger.net/web-security/csrf/preventing (accessed 2026-12-02)
- OWASP Cross-Site Request Forgery Prevention Cheat Sheet:
  https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
  (accessed 2026-12-02)
- Chromium — SameSite FAQ (Lax+POST two-minute window):
  https://www.chromium.org/updates/same-site/faq (accessed 2026-12-02)
- Chromium Blog — SameSite cookie changes, February 2020:
  https://blog.chromium.org/2020/02/samesite-cookie-changes-in-february.html
  (accessed 2026-12-02)
- MDN — CORS-safelisted request header / simple requests (content-type
  rule): https://developer.mozilla.org/en-US/docs/Glossary/CORS-safelisted_request_header
  (accessed 2026-12-02)
- MDN — Sec-Fetch-Site:
  https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-Fetch-Site
  (accessed 2026-12-02)
- W3C — Fetch Metadata Request Headers:
  https://www.w3.org/TR/fetch-metadata/ (accessed 2026-12-02)

## Supplement (2026-12-15) — aw-junaid reference sweep

Source: aw-junaid/bug-bounty (methodology + CSRF cheatsheet; MIT;
accessed 2026-12-15); additions verified against primary sources.
Diff verdict: the pair is a subset of this file — token
removal/blank/invalid, method conversion, `_method` override,
cross-session tokens, double-submit, Referer stripping, null origin,
the `text/plain` JSON transport, GET triggers, login CSRF, the
SameSite bypass table, and the framework-middleware dispatch. Deltas
that survived:

- **Parameter pollution on the token parameter (3.1 addition).**
  Submit the token field twice in one body — one occurrence carrying
  the legitimate token, one carrying an attacker value. Frameworks
  and servers differ on which duplicate wins parsing (last, first,
  or comma-joined), and validation can read a different occurrence
  than the application logic does. Map the parser's
  duplicate-parameter policy first, then place the attacker value in
  the occurrence validation ignores.
- **Token reuse across rotation (3.1 addition).** Where tokens are
  regenerated per form render, replay a previously-valid token after
  forcing regeneration: a validator that accepts any token issued to
  the session — rather than exactly the current one — keeps the
  forgery alive. Fetch the form twice, submit the older token.
- **Sequenced multi-step forgery (Phase 1 note).** Two-step actions
  (initiate, then confirm) are forgeable as a chain from one page by
  scripting the requests in sequence — but only while every step's
  parameters stay attacker-known. A confirm step gated by a
  server-issued secret the attacker cannot read (a reset token
  mailed to the victim) breaks the chain; that step is not a CSRF
  surface. State the which-parameters-known boundary in the report.
- **XSRFProbe (appendix addition).** Automated CSRF audit toolkit
  (PyPI; 0xInfection) that crawls forms and runs the systematic
  bypass battery — method switch, token omission, cross-session
  replay, non-session cookie binding, naive double-submit,
  Origin/Referer null and subdomain tricks, method override,
  content-type variants — with per-finding PoC generation. It
  submits real forms on real sessions: scope it like any
  state-changing tool, never against accounts you do not own.
