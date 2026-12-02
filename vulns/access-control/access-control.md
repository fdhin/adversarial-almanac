---
class: access-control
kind: overview
audience: offensive-security
family: logic
aliases: [broken access control, BAC, authorization bypass, IDOR, BOLA, BFLA, privilege escalation]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (Access control vulnerabilities and privilege escalation; accessed 2026-12-02), OWASP API Security Top 10 2023 (API1 BOLA, API5 BFLA, API3 BOPLA; accessed 2026-12-02), OWASP Top 10 2021 A01 Broken Access Control (accessed 2026-12-02), OWASP Authorization Cheat Sheet (accessed 2026-12-02); corpus: 9 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# Broken access control

> The bug that is a decision never made: the server authenticated you, resolved the object you named, acted on it — and never once asked whether you were allowed to.

## What it is

Broken access control is the server failing to enforce a policy
constraint on *who* may perform *an action* on *a resource*. The
request is well-formed, the caller is who they claim to be, the object
exists — and the handler proceeds without deciding whether this
particular caller is permitted this particular operation on this
particular object. The failure is an authorization decision that was
omitted, applied too late, applied at the wrong layer, or decided on
input the caller controls.

Unlike injection, nothing is parsed into the wrong grammar; the request
does exactly what it says. That is why the triage question is never "did
the request succeed?" — it is supposed to succeed for the legitimate
owner. The question is **"did the server make an authorization decision,
and did that decision use a fact the caller could not forge?"** A read
that returns another user's record and a read that returns your own are
byte-for-byte the same operation; only the identity-to-object binding
differs, and that binding is exactly what the vulnerable handler never
checked.

Three things are separately evidenced and are **not** themselves the
finding. **Authentication** is upstream: a session that proves identity
is a precondition, and a broken login or forgeable token is a different
class. **The sensitivity of what was exposed** is a consequence to
evidence, not the defect — the defect is the missing check; whether it
yielded a password, a PII record, or an empty object changes severity,
not whether the control was broken. **The existence of the endpoint or
parameter** is surface, not a finding — a `GET /account?id=` is an
access-control bug only once a second identity demonstrably reaches an
object the policy reserved for the first.

The boundary the control was supposed to hold tells you which sub-class
you have, and the sub-classes report differently:

| What the caller crossed | The missing check | Common names |
|---|---|---|
| Reached an object they don't own, same object type | Per-object ownership/authorization at the record | IDOR; BOLA (object level) |
| Reached a function reserved for a higher role or another group | Per-function role/group authorization | Vertical escalation; BFLA (function level) |
| Read or wrote an object *property* reserved from them, on an object they may otherwise touch | Per-field authorization | BOPLA (property level): excessive data exposure (read) / mass assignment (write) |
| Performed a step out of its required order or state | State/context precondition | Context-dependent / business-logic access control |

These describe the boundary, not the severity: a property-level write
that flips one boolean (`"role":"admin"`, `"blocked":false`) can be a
full account takeover, while a role bypass into an administrative
function that does nothing dangerous is low. Name the boundary; evidence
the impact separately.

## The anatomy that matters on an engagement

Every access-control decision rides the same chain, and the defect is
always a specific link that is missing or lied to:

    request (identity material + an object/function reference the caller writes)
        -> authentication        (establishes WHO — once, up front)
        -> routing / dispatch     (selects the handler — may itself be the control)
        -> object resolution      (the named id/key is loaded)
        -> AUTHORIZATION DECISION  (may this identity do this to this object?)  <- the link that fails
        -> operation              (read / write / invoke)
        -> response               (full data | generic success | redirect-with-leak | identical)

Four structural properties produce most findings:

- **The check is a cross-cutting concern bolted on per handler, so it
  fails by omission.** Injection needs a parser to be actively wrong;
  access control needs a developer to have *forgotten*. The default on
  any new route is "allowed" unless someone wrote the deny. One new
  endpoint, one new HTTP method on an existing route, one new object
  property added to a serializer — each is a fresh place the check was
  never added. This is why the same application enforces beautifully on
  `/admin` and not at all on `/api/v2/admin`.

- **Identity is established once; authorization must be decided every
  time, per object.** Authentication answers "who are you" at login and
  caches it in a session; authorization answers "may you do *this*" and
  must be re-derived for every object the caller names. The gap between
  "authenticated" and "authorized for this specific resource" is where
  IDOR/BOLA lives. Comparing the session's user-id to an id parameter is
  explicitly *not sufficient* (it only covers direct self-ownership and
  misses delegated, hierarchical, and shared-object policies), so even
  handlers that "check" often check the wrong thing.

- **The caller writes the object reference, and the server treats it as
  proof.** The id, key, filename, GUID, or VIN in the request is
  attacker-controlled data; a handler that loads it and acts without a
  separate ownership query has trusted the reference as if it were an
  authorization. Unpredictable identifiers (GUIDs) raise the guessing
  cost but are not a control — they leak in messages, logs, referrals,
  and earlier responses, and a leaked GUID is as good as a sequential 1.

- **The enforcement point and the operation can see different views.**
  A front end hides an admin link the back end still serves; a platform
  rule matches a URL string and HTTP method while the handler accepts
  other spellings and verbs; a gateway authorizes the path it parsed
  while the app routes on a header it honors. Wherever the thing that
  *decides* and the thing that *acts* disagree about the request, the
  decision is made about a request that is not the one executed. This is
  the access-control analogue of the two-parser seam — same shape, policy
  instead of grammar.

## Where you'll meet it

- **Object-fetch-by-id endpoints** — `GET /api/orders/{id}`,
  `/account?id=`, `/documents/{uuid}`, `/invoices/{n}`. The canonical
  IDOR/BOLA home: an identifier in the path, query, body, or a header,
  loaded and returned (or acted on) without an ownership query. REST
  collections under a tenant are the richest seam.
- **Administrative and staff functionality** — `/admin`, moderation,
  user management, feature flags, impersonation. Vertical/BFLA home.
  Watch for admin functions that live *under non-admin paths*
  (`POST /api/users/{id}/roles` beside the ordinary user routes); a URL
  does not tell you an endpoint's privilege.
- **Multi-tenant SaaS boundaries** — the organization/workspace/tenant
  id that scopes everything. A tenant id accepted from the request body
  instead of derived from the session turns one customer into all of
  them.
- **Account and profile mutation** — `PUT /api/profile`, settings,
  "update my ..." — the property-level home. Extra fields the form never
  showed (`isAdmin`, `credit`, `verified`, `role`, `total_price`) ride
  in on a permissive binder (mass assignment); extra fields come back in
  the response that the UI never rendered (excessive data exposure).
- **Multi-step and stateful flows** — checkout, onboarding, password
  reset, approval workflows. Context-dependent control: the protected
  step is step 2, and step 3 accepts a direct request that assumes
  step 2 happened.
- **GraphQL and batch APIs** — a single resolver reached from many
  queries, a mutation (`deleteReports`, `reportUser`) with no per-object
  check, field selection that exposes properties the REST view hid.
- **Products with role models** — CMSes, ticketing, CI/CD, wikis ship
  horizontal (per-item) and vertical (per-role) controls that arrive as
  named CVEs with version gates; fingerprint the product and check its
  advisory history before testing the class generically.

## Framework-mind facts that change testing

- **"Deny by default" is a design choice almost nobody defaults to.**
  Frameworks route first and authorize second, and most authorize only
  where a decorator/filter/middleware was explicitly attached. An
  unguarded new route is reachable, not refused. Enumerate routes and
  methods exhaustively — coverage gaps are the bug.
- **Platform-layer URL rules match strings, and string matching has
  seams.** A rule scoped to `POST /admin/deleteUser` can be dodged by
  case (`/ADMIN/...`), a trailing slash, a path-parameter/suffix
  (`/admin/deleteUser.x`; Spring's `useSuffixPatternMatch` was on by
  default before 5.3), or by sending the request with a different HTTP
  method the handler still accepts. The decision was made about a string,
  not about the operation.
- **Request-rewriting headers let the handler see a different URL or
  verb than the gateway did.** Frameworks that honor `X-Original-URL` /
  `X-Rewrite-URL` route on the header's path, and method-override
  conventions (`X-HTTP-Method-Override`, a `_method` form field —
  honored by Symfony, Express's method-override, ASP.NET Core, and the
  Rails form convention) let a `POST` be dispatched as `PUT`/`DELETE`.
  Either turns a control scoped to the front-end-visible request into a
  control over the wrong request.
- **Comparing the session id to the request's id is the "fix" that
  isn't.** It is the single most common half-measure; it passes
  self-access and the obvious test and still misses every shared,
  delegated, team-scoped, or admin-impersonation path. A handler that
  "has an access check" is not a handler that has the *right* one.
- **Unpredictable ids are anti-enumeration, not authorization.** GUIDs
  and random tokens slow guessing; they do not decide access. The same
  object reached with a leaked GUID (from a referral header, a
  notification, a prior API response, a public profile) is the same
  broken check. Never downgrade an IDOR because the id "can't be
  guessed."

## Where to go next

The full hunting method — mapping the identity/object/function/property
matrix, the two-account differential that confirms a finding without
guessing, horizontal-to-vertical escalation, the defense-bypass classes,
and the report chain that keeps the broken check separate from the
demonstrated impact — is in [[access-control-bug-bounty|access-control methodology]].
