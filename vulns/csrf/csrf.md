---
class: csrf
kind: overview
audience: offensive-security
family: request-forgery
aliases: [cross-site request forgery, XSRF, session riding, one-click attack]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (CSRF, Bypassing token validation, Bypassing SameSite restrictions, Preventing CSRF; accessed 2026-12-02), OWASP Cross-Site Request Forgery Prevention Cheat Sheet (accessed 2026-12-02), Chromium SameSite FAQ and February 2020 SameSite blog (Lax+POST window; accessed 2026-12-02), MDN (CORS-safelisted request header / simple requests, Sec-Fetch-Site; accessed 2026-12-02), W3C Fetch Metadata Request Headers; corpus: 23 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# CSRF

> The bug that spends the user's authority without the user: the browser attaches the credential automatically, and the server cannot tell a request the user meant to make from one another site made for them.

## What it is

CSRF is a failure to require proof of intent on a state-changing
request. The user's browser holds an ambient credential — a session
cookie, an HTTP Basic header, a client certificate, an integrated-auth
ticket — and attaches it to every request bound for that origin,
regardless of which page caused the request. The CSRF finding is that
the server acts on such a request while it carries **nothing that only
the authenticated user's own application could have produced**: no
unpredictable per-request token, no verified same-origin signal. The
server treats "the credential is attached" as "the user asked for
this", and those are not the same fact.

The cross-site request is not the vulnerability — the web is built on
cross-origin requests, and browsers attach cookies to them by design
where policy permits. Nor is it the vulnerability that an attacker's
page can cause the browser to emit a request: any page can do that. The
defining failure is the missing intent-proof at the point the action is
executed. Account takeover, fund transfer, privilege grants — these are
consequences that follow from a forgeable action, each a separate claim
to evidence; the forgeability is the finding.

Two boundaries keep CSRF from swallowing neighbouring classes. First,
CSRF is a **write** primitive by nature: the same-origin policy still
blocks the attacker's page from reading the cross-origin response, so a
finding that the attacker can *read* back a response is a CORS
misconfiguration or an XSS finding, not CSRF. CSRF fires the request
blind and relies on the state change, not the answer. Second, CSRF
rides **ambient** authority — credentials the browser supplies on its
own. A request authenticated by something the attacker's page cannot
make the browser attach (a bearer token held in JavaScript memory, a
custom header set only by the first-party app) is out of reach of
classic CSRF; that is why token-in-header and bearer-auth designs resist
the class, and why the interesting question is always *what
authenticates this request, and does the browser attach it for free?*

The operator takeaway: CSRF converts "the victim is logged in" into
"the victim performed the attacker's action". Judge every candidate by
the three conditions that must all hold — a worthwhile action, session
handling that leans solely on an ambient credential, and a request with
no parameter the attacker cannot predict — and by which of the two
independent gates (the browser's SameSite gate and the server's
intent-proof gate) is actually enforced.

## The anatomy that matters on an engagement

Every CSRF flows through the same chain, and the defense can sit at more
than one link — which is why a bypass only has to beat the link that is
actually carrying the weight:

    attacker-controlled page (auto-form | img/GET | fetch)
        -> browser selects the ambient credential for the target origin
        -> SameSite gate        (is the cookie even sent cross-site?)
        -> transport shape      (navigation, resource load, or simple request)
        -> server intent-proof  (token? origin/referer? fetch-metadata?)
        -> state change executed under the victim's identity

Three structural properties drive most findings:

- **The credential authenticates the connection, not the intent.**
  Cookies, HTTP Basic, TLS client certs and integrated Windows auth all
  attach by ambient rule — the browser decides to send them from the
  destination and the user's stored state, never from which document
  initiated the request. The server that authorizes on the credential
  alone has delegated its "did the user mean this?" decision to the
  browser's cookie-attachment logic, which answers "yes" for the
  attacker too.
- **There are two independent gates, and CSRF needs both to fail.** The
  browser-side gate (SameSite: will the cookie be sent on this
  cross-site request at all?) and the server-side gate (will the request
  be honored without an unpredictable token or a verified origin?) are
  separately established and separately bypassable. A correct token
  check alone stops CSRF even with no SameSite; `SameSite=Strict` alone
  stops the cross-site delivery even with no token. Most real defenses
  lean on one gate; find which, and attack that one.
- **The "simple request" boundary decides whether JavaScript is even
  needed.** Top-level navigations and HTML `<form>` submissions require
  no attacker JavaScript cooperation and no CORS preflight — and the
  content types a form can emit (`application/x-www-form-urlencoded`,
  `multipart/form-data`, `text/plain`) are exactly the ones the CORS
  rules let a cross-site request send *without* a preflight the server
  could have rejected. An endpoint that only accepts `application/json`
  gets a free preflight gate; an endpoint that accepts form encoding, or
  tolerates `text/plain` bodies, does not.

## Where you'll meet it

- **Account-security actions** — change email, change password (where
  the current password is not required), add a recovery address, bind a
  phone or TOTP. The email/password pair is the canonical account-
  takeover chain: forge the email change, then drive the reset.
- **Money and entitlement movement** — transfers, purchases, gift-code
  redemption, subscription changes; anything that moves value on the
  authenticated user's behalf.
- **Privilege and access grants** — role assignment, inviting an
  attacker-controlled user, generating or revealing an API key, linking
  an OAuth/integration account. A low-friction admin action behind only
  a cookie is worth more than a flashy public one.
- **State-changing GET endpoints** — any action reachable by `GET`
  survives even `SameSite=Lax` (which still sends cookies on top-level
  GET navigations) and needs only an `<img>` tag. Legacy "do=" and
  "action=" handlers are the classic home.
- **Login and logout CSRF** — forcing the victim into the attacker's
  session (login CSRF) so later victim activity lands in an account the
  attacker controls, or forced logout as a nuisance/stepping stone.
  These do not need the victim to be authenticated first.
- **"Simple" JSON APIs** — endpoints that parse a JSON body but do not
  verify the `Content-Type`, so a form-posted `text/plain` body shaped
  like JSON reaches the parser with no preflight to stop it.
- **WebSocket handshakes** — cross-site WebSocket hijacking (CSWSH) is
  the request-forgery variant against the handshake, which is an
  ordinary cookie-bearing HTTP request before the upgrade.

## Framework-mind facts that change testing

- **Chrome defaults cookies to `Lax`, but with a two-minute exception.**
  Since 2021 Chrome applies `Lax` to cookies that set no explicit
  `SameSite`. A documented temporary workaround ("Lax+POST") still sends
  such a *default-Lax* cookie on a top-level cross-site `POST` if the
  cookie was set within the last two minutes — it does not apply to
  cookies explicitly marked `SameSite=Lax`. Browsers other than Chrome
  historically treated a missing attribute as `None`. Never assume the
  server's intent from the absence of the attribute; read what the
  browser actually did.
- **"Site" is not "origin".** SameSite is scoped to the registrable
  domain (eTLD+1 per the Public Suffix List), so `app.example.com` and
  `staging.example.com` are the *same site*. Any XSS, subdomain
  takeover, or cookie-write on one label of a site can defeat every
  site-based defense across all of it — a cross-origin, same-site attack
  that SameSite is powerless against.
- **`Lax` still exposes GET.** `SameSite=Lax` withholds cookies from
  cross-site `POST` and background/subresource requests but sends them
  on top-level `GET` navigations — so a state-changing GET is forgeable
  under Lax, and the fix is both the token and not using GET to change
  state.
- **Naive double-submit is bypassable by a cookie-writing attacker.**
  The pattern that stores the same value in a cookie and a parameter and
  only checks they match falls to anyone who can plant a cookie on the
  domain (a sibling subdomain, DNS takeover, or cookie injection over
  plaintext HTTP where the cookie lacks the `__Host-` prefix). OWASP now
  recommends the *signed* double-submit cookie — an HMAC bound to the
  server-side session value — for new code.
- **The custom-header defense is a CORS bet.** Requiring a header like
  `X-CSRF-Token` works because browsers will not let a cross-site page
  add a custom header without a CORS preflight the server can reject —
  but only while the CORS policy is tight (a permissive
  `Access-Control-Allow-Origin`, or a subdomain-matching regex, reopens
  it), and only for XHR/fetch clients, never for `<form>` posts.

## Where to go next

The full hunting method — enumerating state-changing actions,
confirming forgeability, the token-validation and SameSite bypass
classes, the origin/referer and content-type tricks, and the report
chain with synchronizer-token and signed double-submit remediation
pairs — is in [[csrf-bug-bounty|csrf methodology]]. Ecosystem-anchored
material stays in the technology vault: framework anti-forgery
implementations (ASP.NET anti-forgery, the Go `CrossOriginProtection`
Fetch-Metadata defense, Django/Rails token middleware), OAuth
`state`-parameter CSRF, and CORS misconfiguration (the read-side
sibling of this write-side class) are named there, not duplicated here.
