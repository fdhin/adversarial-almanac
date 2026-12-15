---
class: access-control
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
last-refresh: "2026-12-15"
source: "authored to vault conventions; facts verified against upstream sources 2026-12-02; supplement 1 2026-12-15: reference-representation bypass family (array/object wrap, HPP, sentinels, format and version shifts, location mismatch), IDOR tooling additions — rewritten from aw-junaid/bug-bounty methodology (MIT; accessed 2026-12-15; facts verified against primary advisories), additions-only"
provenance: "upstream facts: PortSwigger Web Security Academy (Access control vulnerabilities and privilege escalation — vertical/horizontal/context-dependent taxonomy, IDOR, parameter/platform misconfiguration, Referer/location controls, multi-step flaws; accessed 2026-12-02), OWASP API Security Top 10 2023 (API1 BOLA, API5 BFLA, API3 BOPLA — object/function/property levels, attack scenarios, prevention; accessed 2026-12-02), OWASP Top 10 2021 A01 Broken Access Control (CWE mappings, common weakness list; accessed 2026-12-02), OWASP Authorization Cheat Sheet (deny-by-default, enforce server-side; accessed 2026-12-02), PortSwigger/Autorize README (replay-and-compare model, enforcement detectors, status strings; accessed 2026-12-02), Symfony/Express/ASP.NET Core method-override documentation (X-HTTP-Method-Override, _method; accessed 2026-12-02); corpus: 9 writeup files (marker-gated; internal coverage ledger); supplement 1 2026-12-15: aw-junaid/bug-bounty IDOR methodology + cheatsheet, diff-first (differential, lexicons, override/Referer/case bypasses and remediation duplicate Phases 0-3; delta: representation-confusion bypass family + tooling; sources' unverifiable company/year case attributions dropped) — rewritten from aw-junaid/bug-bounty methodology (MIT; accessed 2026-12-15; facts verified against primary advisories), additions-only"
---

# Broken Access Control Methodology

Companion overview: [[access-control]]. Tools are named in prose; the
tools vault owns their reference pages. Ecosystem-specific role models
(a product's RBAC, a framework's policy layer, JWT/OAuth scope claims,
GraphQL field authorization) live in the technology vault units — this
page owns the class-generic operator path.

Scope discipline, which this class needs more than most: confirmation
is a **two-identity differential**, so you need identities you own.
Register (or have the program provision) at least two test accounts —
an owner and an attacker — plus an unauthenticated session; prove the
boundary by reaching *your own* planted canary object from the wrong
account, never by harvesting real customers' records. Enumerate
object-id space only far enough to establish the pattern (a handful of
ids, your own canaries), then stop and describe the range rather than
walking it. State-changing proofs (delete, role-grant, transfer) run
against objects you created; a single confirming request per claim,
not a loop.

## 1. The access-control model in one page

The task: determine whether the server made an authorization decision
about *this caller doing this operation on this object/function/
property*, using a fact the caller could not forge — or whether it
trusted the request's own references and acted. Represent the finding
as separate facts:

```
identity (session/token) → named reference (id/function/field, caller-written)
   → resolution → authorization decision (present? correct? forgeable input?)
   → operation → observable difference between an authorized and an
     unauthorized caller
```

The same request succeeds for the legitimate owner by design. The bug
is the *delta* between two identities issuing the same request, so every
confirmation is comparative: owner vs attacker, or attacker vs
unauthenticated. One response in isolation proves nothing.

### Where the money is (triage priority)

| Evidence pattern | What it establishes | What it does not establish |
|---|---|---|
| Attacker account reads/writes an owner-account canary object it has no relationship to | Horizontal break (IDOR/BOLA) on that operation, confirmed by the two-account differential | That every id is reachable, or that the exposed data is sensitive — evidence impact separately |
| Non-privileged (or unauthenticated) caller invokes a function reserved for a role/group | Vertical break (BFLA); strong if the function has material effect | Full admin compromise merely because one admin function answered |
| Request accepts an object property the caller should not set/read (`role`, `isAdmin`, `balance`, `verified`) | Property-level break (BOPLA): mass assignment (write) or excessive data exposure (read) | The deployed consequence until the changed property is shown to take effect downstream |
| Protected step skippable; later step accepts a direct request | Context-dependent/business-logic break | That the state machine is bypassable end-to-end without the full sequence demonstrated |
| Front-end hides a control that the back end still serves | Nothing on its own — client-side hiding is not a server decision | A finding until a server request from the wrong identity succeeds |
| Id "unguessable" (GUID) therefore safe | Nothing — anti-enumeration, not authorization | That access is controlled; find the leak channel and test the check |

### Triage intake

- **Identities:** which accounts/roles/tenants exist, and which two will
  you diff? Owner, attacker, unauthenticated — and any role tiers
  (user / staff / admin) and group/tenant scoping.
- **Reference:** what does the caller name — an object id, a function/
  route, a property, a tenant key? Where does it live (path, query,
  body, header, JWT claim, cookie, hidden field)?
- **Decision site:** where *should* the check be (handler, middleware,
  gateway, platform URL rule), and does the enforcement point see the
  same URL/method/identity the handler executes?
- **Observability:** does an unauthorized call return the victim's data
  (full), a generic success you must confirm out-of-band (blind write),
  a redirect that may still leak, or a response identical to a denial
  (silent)?
- **Proof level:** confirmed by differential at runtime, established in
  code review, or suspected from a single response.

Confidence labels: `confirmed-differential` (the same request, two
identities, produced an authorized-vs-unauthorized delta bound to a
canary you control), `confirmed-in-code` (source shows the check is
absent or keyed on caller input; deployment effect not implied),
`suspected` (one response looks wrong, no differential yet),
`not-observed` (the unauthorized call was refused under recorded
conditions — not a class-wide negative), `not-applicable` (the resource
is intended to be public, or the design derives identity server-side and
never reads the reference as authority).

## Phase 0 — Map the authorization boundary

There is no injectable sink here; the "sink" is a *missing or
input-trusting check*. You find it by mapping what the application lets
a caller name, then asking at each point whether a different identity
would be stopped.

### 0.1 Build the identity × operation matrix

Authenticate as each role you can obtain and crawl the app per role.
Record, for every request: route, method, the reference(s) it carries,
and which roles the UI exposes it to. The findings live in the cells no
role is *supposed* to reach but no server check defends.

### 0.2 Reference lexicon — where the caller writes the key

Flag every request field that names an object, function, scope, or
role. These are reading cues, not findings:

    id uid user_id account_id customer owner profile
    order invoice document file doc report ticket message
    object_id uuid guid key ref slug handle shop vin
    org tenant workspace team group company project
    role admin is_admin isAdmin privilege level scope perm
    action method step state status next approve verified blocked

A reference can hide in the path (`/orders/417`), the query (`?id=417`),
the body (`{"order_id":417}`), a header, a cookie, a hidden form field,
or a JWT/claim. Check all positions — a handler that reads the id from a
header while the gateway authorizes the path is the two-view seam.

### 0.3 The four sub-surfaces, and the request shape that probes each

| Sub-class | What you're looking for | Probe shape |
|---|---|---|
| Object (IDOR/BOLA) | An id/key loaded and returned/acted-on with no ownership query | As attacker, request the owner's canary id: `GET /api/orders/{OWNER_CANARY_ID}` |
| Function (BFLA / vertical) | A function reserved for a role, reachable by a lesser one | As user/unauth, call the admin route directly: `POST /api/users/{id}/role` |
| Property (BOPLA) | A field the caller should not set/read | Add the field: `PUT /api/profile` body `{"email":"...","role":"admin"}`; inspect responses for fields the UI never showed |
| Context/state | A protected step skippable out of order | Submit the final step without the gated one: `POST /checkout/confirm` straight after cart |

### 0.4 Unprotected-functionality discovery (vertical)

Admin and staff functions are often protected only by *not linking
them*. Enumerate the real route surface, not the rendered one:

- `robots.txt`, sitemaps, and JS bundles (admin-only links are
  frequently emitted into client script for every user — grep the
  bundles for route strings and fetch handlers).
- Content-discovery wordlists over the authenticated surface (forced
  browsing, CWE-425) — bounded, low-volume.
- Guess the privileged sibling of a known route: `/api/v2/...`,
  `/internal/...`, an admin verb under a user path. Obscurity ("hard to
  guess") is never the control; a discovered URL that answers is the bug.

### 0.5 First 15 minutes checklist

- Obtain/confirm owner, attacker, and unauthenticated identities.
- Plant canary objects as the owner (an order, a document, a profile
  value) and record their ids.
- Crawl once per role; inventory routes, methods, and reference fields.
- Fire one differential (Phase 1) at every id-bearing endpoint in a pass.
- Fingerprint the product for known access-control CVEs with version
  gates.

## Phase 1 — Confirm with a two-account differential

The confirmation that survives a reviewer asking "what else could have
produced that?" is **the same request issued under two identities,
diffed**. This is the access-control analogue of the canary: not an
out-of-band callback, but a controlled comparison.

### 1.1 The differential

1. As the **owner**, perform the operation on the canary object; capture
   the authorized response (the baseline — what success looks like).
2. Replay the *identical* request as the **attacker** (swap only the
   session cookie / `Authorization` header), keeping the owner's object
   reference.
3. Replay again **unauthenticated** (strip the session entirely).
4. Diff the three responses.

Swap only the identity material. If you also change the id, you are
testing two things at once and can prove neither. Autorize automates
exactly this swap — it replays each proxied request with a configured
low-privilege (and optional unauthenticated) session and compares — but
the logic is the same done by hand in Repeater with two cookie jars.

### 1.2 Decision table — read the diff

| Attacker/unauth response vs owner baseline | Establishes | Next |
|---|---|---|
| Same body: the owner's canary data returned | **Full** horizontal/vertical break — read confirmed | Go to Phase 2; bound, don't harvest |
| Generic success (200/204, "ok") on a write, no data echoed | **Blind write** — confirm the effect out-of-band (1.3) | Confirm before claiming |
| A redirect/403 page that still contains victim data in its body | Break despite the redirect — the control fired late | Capture the leaked body; the redirect is cosmetic |
| Byte-identical to a genuine denial (same 403/404/empty) | **Silent** — not yet confirmed; need a side-channel (1.3) | Do not claim on this alone |
| Hard refusal that differs from the owner's success (consistent 401/403, no data) | The check is enforced on this path | `not-observed`; move on |

Note the 404-vs-403 tell: an app that returns `403` for objects that
exist-but-are-forbidden and `404` for objects that don't exist leaks
existence (and often ids) through the status difference even when it
denies the read — a weaker but reportable disclosure, and a map for
enumeration.

### 1.3 Confirming the blind and silent branches

When the unauthorized response doesn't hand you the proof:

- **Write, generic success:** read the object back *as the owner* (or
  unauthenticated where it's public) and show the attacker's change
  took effect — the role flipped, the field changed, the record
  appeared/vanished. The owner-side read is the confirmation.
- **Silent / identical responses:** find a second-order observable — the
  changed object surfaces in a listing, an email/notification fires, a
  downstream view reflects the write, a timing or length difference
  separates "acted" from "denied." If nothing distinguishes authorized
  from unauthorized, downgrade to `suspected` and move to source review
  (`confirmed-in-code` at best).
- **Property reads (BOPLA/excessive data):** diff the attacker's
  response *fields* against what the UI renders and what policy intends
  — a field present in JSON but never shown is the exposure, even if the
  body otherwise looks normal.

### 1.4 Evidence discipline — the claim ledger

Record per claim: the two identities used, the exact request (with only
the identity swapped), the canary object id you own, the three
responses, and the alternative explanations ruled out. Use explicit
states — observed, inferred, not observed, not assessed.

| Observed | Supports | Does not establish |
|---|---|---|
| Attacker reads owner's canary object | Horizontal break on this operation | That arbitrary ids are reachable, or that real users' data is exposed (you tested canaries) |
| Unauth call to an admin function returns success | Vertical break on this function | That the whole admin surface is open, or that the effect is damaging |
| Extra property accepted and reflected | Mass-assignment write reached the model | That it persisted to the authoritative store or changed a security decision — show the downstream effect |
| 403 differs from 404 by object existence | An existence/id oracle | That the object's data is readable |

Two recurring traps: a control hidden only in the front end (a greyed-out
button, an absent link) is **not** a finding until a server request from
the wrong identity succeeds — client-side hiding is UX, not access
control. And a single odd-looking response without the owner baseline is
an attribution problem, not a vulnerability — always diff against what
authorized success actually returns.

## Phase 2 — Escalate (what the position buys)

Identity ceiling first: having confirmed one broken boundary, establish
what the reachable objects and functions are worth before writing
impact — and keep it bounded to canaries and the minimum needed to prove
the class.

**Horizontal reach → object-space shape.** A confirmed IDOR on one id
means the handler trusts the reference. Establish the *pattern* (are ids
sequential, scoped per tenant, GUIDs leaked in a known channel?) and the
*operations* exposed on that object (read, update, delete, transfer) —
then describe the reachable range rather than enumerating it. The report
claim is "any object of this type is reachable by any authenticated
user," proven on canaries, not a dump of real records.

**Horizontal → vertical.** The highest-value escalation: use a
horizontal break to seize a more privileged account, which converts
object access into role access. Classic chains — read or reset another
user's credential/token through an IDOR on the account object, change
another user's email then trigger password reset, or mass-assign your
own `role`/`isAdmin`. If the compromised or elevated identity is an
administrator, the horizontal bug is now a vertical one. PortSwigger's
own model names this path explicitly: `?id=` an admin's account, read
or set their password, inherit their functions.

**Vertical → object authority.** A reached admin function often
authorizes further objects (impersonation, tenant switch, bulk export).
`GET /api/admin/v1/users/all`-class endpoints turn a single function
break into bulk disclosure — note the capability, demonstrate on
canaries, do not pull the production set.

**Property → security decision.** A mass-assignable field matters when
it changes an authorization fact: `role`, `isAdmin`, `verified`,
`approved`, `tenant_id`, `price`/`balance`. Show the property both
*accepted* and *taking effect* on a later decision (the account can now
reach an admin function; the booking charged the attacker's price). An
accepted field with no downstream consequence is a lesser finding.

**Second weakness, second finding.** The broken check is the root cause;
a separately overbroad token scope, a tenant id trusted from the body,
or an existence oracle is why the blast radius is larger. Report them as
distinct findings when each is independently evidenced, with the chain
that links them.

## Phase 3 — Bypass classes (defense-evasion table)

A present check is not a correct check, and an enforcement point is only
as good as its agreement with the handler. The durable question: does
the thing that *decides* see the same identity, URL, method, and object
the thing that *executes* sees?

| Defense | The disagreement that defeats it | Probe (placeholders) |
|---|---|---|
| Front-end only hides the control | The hidden link/button is served by the back end regardless | Request the route directly with the wrong identity |
| Platform URL rule, case-sensitive | Handler matches case-insensitively | `/ADMIN/deleteUser` vs a rule on `/admin/deleteUser` |
| Platform URL rule, exact path | Framework matches suffix/extension/trailing slash | `/admin/deleteUser.json`, `/admin/deleteUser/` (Spring `useSuffixPatternMatch` default-on before 5.3) |
| Rule scoped to one HTTP method | Handler accepts other verbs | `GET`/`HEAD`/`PUT` a route whose `DENY` covers only `POST` |
| Gateway authorizes the parsed path | App honors a path-override header | `POST /` + `X-Original-URL: /admin/deleteUser` (also `X-Rewrite-URL`) |
| Control scoped to the visible verb | App honors a method-override | `POST` + `X-HTTP-Method-Override: DELETE` or a `_method=DELETE` field (Symfony, Express method-override, ASP.NET Core, Rails form convention) |
| `Referer`-based check | `Referer` is fully attacker-controlled | Send the forbidden request with `Referer: https://target/admin` |
| Location/geo-based check | Enforced on client IP/geolocation | Route through an allowed-region proxy/VPN; manipulate client-side geolocation |
| Unpredictable id "can't be enumerated" | The id leaks elsewhere | Pull the GUID from referral headers, notifications, public profiles, prior API responses, then replay |
| Session-id-vs-param check | Covers only direct self-ownership | Test delegated/shared/team objects and admin-impersonation paths the check never considers |
| JWT/cookie carries the role | Metadata is client-side | Tamper the claim/cookie (then the signature/forgery is a *separate* auth finding — report both) |
| Multi-step flow guards an early step | The final step accepts a direct request | Submit `.../confirm` without performing the gated step |

Order of attack: identity swap (the differential itself) → method and
path-override headers → URL-matching spellings → verb switching →
reference-position moves (path↔body↔header) → id-leak hunting for
"unguessable" cases. Each failed family narrows the enforcement model;
record which died — that map is the control's signature and tells you
which boundaries still hold.

**Platform quirks that silently invalidate a bypass.** A `HEAD` that
routes to the `GET` handler may skip a body-producing side effect, so a
"success" proves reach, not the write — confirm the effect. A
method-override honored by the app but *stripped* by the gateway (or
vice-versa) depends on deployment order [VERIFY per target]. A
`404`-for-forbidden policy denies the read while still leaking existence
— reportable, but not a read. And an id that looks sequential may be
tenant-scoped server-side, so a reachable number in your tenant is not
reachable cross-tenant without the tenant key also being honored.

## Phase 4 — Report

Write the impact as a chain, keeping the broken check separate from the
demonstrated consequence:

```
caller prerequisites (role, auth state) → violated boundary (object/function/property/state)
   → demonstrated consequence (on canaries) → unverified dependencies
```

Example narrative: an authenticated low-privilege user issues
`GET /api/orders/{id}` with another account's order id; the handler
loads and returns the order with no ownership check; the two-account
differential confirms the attacker account reads the owner canary's
order while a genuine denial returns `403`; impact demonstrated on
canary objects, so disclosure of real customers' orders is the
established capability, not a production dump; id pattern is sequential
within the tenant, so the reachable range is the tenant's order space.
For a vertical or property break, name the function reached or the field
set, and whether the effect changed a later authorization decision.

Severity anchors:

| Anchor | What materially changes severity |
|---|---|
| Horizontal read of another user's object | Sensitivity of the data, breadth of the reachable id space, auth state required (unauth >> authed) |
| Horizontal → vertical via account takeover | The privilege of the seized role and the reliability of the takeover step |
| Function-level break | What the function *does* — a destructive/admin function outranks a benign one; do not claim full admin from one endpoint |
| Property-level write | Whether the field changes a security decision (`role`, `price`, `tenant`) vs a cosmetic one |
| Context/state bypass | Whether skipping the step yields value (free goods, unapproved state) or merely reorders a harmless flow |
| Front-end-only / suspected | Report as unconfirmed or source-review finding with the server-side gap stated; a hidden button is not a finding |

Do not inflate: an accepted mass-assignment field is not account takeover
until the field is shown to take effect; a reachable admin route is not
"full admin" until the functions are enumerated; one IDOR is one finding,
not one per id you replayed. Do not count the same missing check as
multiple findings without evidence of independent root causes.

### Evidence to capture

The two requests (owner baseline and attacker replay) differing only in
identity material; the three responses (owner, attacker, unauthenticated)
with the diff; the canary object ids you own; for writes, the owner-side
read-back proving the effect; for property breaks, the field-level diff
against the rendered UI; the id pattern and the bounded range you
established without harvesting.

### Remediation (report-grade) — code pairs

**Design A: enforce per-object authorization at the operation, deny by
default.** Resolve the object *and* verify this caller may perform this
action on it, from server-derived identity — never from a reference the
caller supplied as proof.

```python
# VULNERABLE — the id is loaded and returned with no ownership check
@app.route("/api/orders/<int:order_id>")
@login_required
def get_order(order_id):
    order = Order.query.get_or_404(order_id)   # trusts the caller's id
    return jsonify(order.to_dict())            # also dumps every field
```

```python
# SECURE — authorization is a query, not an assumption; identity is
# server-derived; the serializer is explicit (no excessive exposure)
@app.route("/api/orders/<int:order_id>")
@login_required
def get_order(order_id):
    order = (Order.query
             .filter_by(id=order_id, owner_id=current_user.id)  # scope to caller
             .first_or_404())                                   # 404: no existence oracle
    return jsonify(order.public_view())        # allowlisted fields only
```

Comparing `current_user.id` to a body/param id is *not* this fix — it
misses shared, delegated, and admin paths; the authorization must come
from a policy that knows the object's real relationships.

**Design B: mass assignment — bind only allowlisted properties.** Never
hand client input straight to the model; name the fields the caller may
set, and derive security-relevant fields server-side.

```python
# VULNERABLE — every posted field is written, including role/verified
user.update(**request.get_json())

# SECURE — explicit allowlist; privileged fields never bind from input
ALLOWED = {"display_name", "bio", "locale"}
payload = {k: v for k, v in request.get_json().items() if k in ALLOWED}
user.update(**payload)
```

**Cross-cutting controls.** Deny by default — every route requires an
explicit grant (OWASP Authorization Cheat Sheet). Enforce in one
server-side mechanism invoked from every handler, including new methods
and alternate entry points (queues, GraphQL resolvers, batch) — not
per-controller afterthoughts. Keep metadata (role, tenant, price) off
the client as a source of truth; a JWT/cookie claim is input, not
authority. Prefer unpredictable ids as defense-in-depth against
enumeration, *after* the check, never instead of it. Make the enforcement
point and the handler agree on URL, method, and identity so no rewrite
header or verb switch changes the request behind the decision.

Fix acceptance criteria: the two-account differential now returns a
genuine denial for the attacker and unauthenticated identities on every
object, function, and property tested; forbidden and nonexistent
objects are indistinguishable (no existence oracle); privileged fields
do not bind from input and have no downstream effect when injected;
alternate methods, override headers, and path spellings reach the same
decision; legitimate owner access still works.

## Appendix — tool mapping (tools vault owns the pages)

- **Autorize** (Burp extension) — the class's workhorse: configure a
  low-privilege session (and optionally unauthenticated), browse as the
  high-privilege user, and it replays every request under the weaker
  identity and labels each `Bypassed!`, `Enforced!`, or
  `Is enforced??? (configuration required)`. Tune the enforcement
  detector (body string/regex, headers, content length, full response)
  when the automatic verdict is ambiguous; its comparison is a
  heuristic — false positives and negatives both occur, so verify each
  `Bypassed!` with a hand differential before reporting.
- **AuthMatrix / Auto-Repeater** (Burp extensions) — matrix-style
  role×request testing and request re-issuing across identity sets;
  useful for the full identity × operation grid in Phase 0.
- **Burp Repeater** — the manual two-cookie-jar differential; keep the
  owner baseline alongside the attacker replay so the diff is legible.
- **Burp Intruder** — bounded, schema-derived id variation to establish
  a pattern (not to harvest); the pitchfork mode pairs identity and id
  for matrix sweeps.
- **Content-discovery tooling** (ffuf, feroxbuster, dirsearch) — forced
  browsing for unlinked privileged routes; bounded and low-volume.
- Generic parameter and route wordlists are vocabulary aids, not proof
  that an endpoint exists or that a check is missing — the differential
  is the proof.

## Silent failure modes

| What goes quiet | Why the conclusion can be wrong | What to inspect instead |
|---|---|---|
| Identical-looking responses | The app denies silently, or the write failed quietly, not that access was enforced | A side-channel read-back, listing, notification, or length/timing delta |
| Front-end hides the control | A missing button is not a server decision | A direct server request from the wrong identity |
| Changed only the id in the test | A failure may be an invalid id, not enforcement; a success may be your own object | Swap *only* identity; keep the owner's reference fixed |
| GUID "unguessable" | Anti-enumeration mistaken for authorization | The leak channel (referrals, notifications, prior responses) then replay |
| Generic 200 on a write | Reach, not effect — the model may have ignored the field | An owner-side read proving the property/record actually changed |
| 404 for forbidden objects | Reads enforcement, but still an existence/id oracle | Status differences across existing vs nonexistent objects |
| Gateway authorized, handler executed | They may route on different URLs/verbs | Override headers, verb switches, path spellings end-to-end |
| Tenant-scoped id looked reachable | A number reachable in your tenant may be cross-tenant-guarded | Whether the tenant key is also honored from the request |
| One admin endpoint answered | Not the whole admin surface | Each privileged function separately; impact per function |

## References (v1.0 verification trail)

- PortSwigger Web Security Academy, *Access control vulnerabilities and
  privilege escalation* (vertical/horizontal/context-dependent taxonomy;
  unprotected functionality, parameter-based, platform misconfiguration;
  `X-Original-URL`/`X-Rewrite-URL`, URL-matching discrepancies, Spring
  `useSuffixPatternMatch`; IDOR; `Referer`- and location-based controls;
  multi-step flaws; prevention) — portswigger.net/web-security/access-control,
  accessed 2026-12-02.
- OWASP API Security Top 10 2023: API1:2023 Broken Object Level
  Authorization, API5:2023 Broken Function Level Authorization,
  API3:2023 Broken Object Property Level Authorization (object/function/
  property levels; attack scenarios; prevention; "session-id vs param is
  not sufficient"; mass assignment / excessive data exposure lineage) —
  owasp.org/API-Security/editions/2023/, accessed 2026-12-02.
- OWASP Top 10 2021, A01:2021 Broken Access Control (common weakness
  list; CWE-200/284/285/425/639/862/863; deny-by-default; metadata
  manipulation; CORS) — owasp.org/Top10/2021/A01_2021-Broken_Access_Control,
  accessed 2026-12-02.
- OWASP Authorization Cheat Sheet (deny by default, enforce server-side,
  single mechanism) — cheatsheetseries.owasp.org, accessed 2026-12-02.
- PortSwigger/Autorize (BApp) README — replay-and-compare model,
  enforcement detectors, status strings — github.com/PortSwigger/autorize,
  accessed 2026-12-02.
- Symfony, Express `method-override`, ASP.NET Core
  `UseHttpMethodOverride` documentation — `X-HTTP-Method-Override` /
  `_method` tunneling of HTTP verbs — accessed 2026-12-02.

## Supplement (2026-12-15) — reference-representation confusion: a bypass family the enforcement table misses

Source: aw-junaid/bug-bounty, IDOR methodology + IDOR cheatsheet (MIT;
accessed 2026-12-15), mined diff-first. Diff verdict: the sources' core
— two-account differential, parameter lexicons, the 403-vs-404 oracle,
method/path override, Referer and case/extension spellings, GUID-leak
hunting, mass assignment, remediation — is covered by Phases 0-3; the
surviving delta is one coherent family the Phase 3 table does not carry
(its rows attack the enforcement point's view of URL, method and
identity; these attack the form of the reference itself). The sources'
many "real case - Company (Year)" attributions are unverifiable and
were dropped; the techniques below are written generically and verified
against documented methodology sources. The paired Session Fixation
sources were assessed against this page and do not fit its model
(session lifecycle, not an authorization decision); they were not
written — placement flagged to the vault owner.

**The family: one object, many spellings.** The check and the loader
must agree on what the reference IS. When the authorization middleware
validates one representation and the loader resolves another, the check
passes and the object still swaps. Run each against a confirmed denial:

| Representation shift | Craft (canary placeholders) | Why it can pass |
|---|---|---|
| Array wrap | `{"user_id": "ATTACKER_CANARY_ID"}` -> `{"user_id": ["OWNER_CANARY_ID"]}` | Guard expects a scalar and skips or mismatches arrays; loader flattens |
| Object wrap | `{"id": 111}` -> `{"id": {"id": 111}}` | Type-checked guard, duck-typed loader |
| Duplicate JSON keys | `{"user_id": "ATTACKER_CANARY_ID", "user_id": "OWNER_CANARY_ID"}` | Parsers disagree on first-wins vs last-wins; check reads one, loader the other |
| Query HPP | `?user_id=ATTACKER_CANARY_ID&user_id=OWNER_CANARY_ID` | The same disagreement, query side |
| Array params | `?id[]=ATTACKER_CANARY_ID&id[]=OWNER_CANARY_ID` | PHP/Rails array parsing — guard takes the scalar, app indexes the array |
| Type/spelling mutations | `"111"` vs `111` vs `111.0` vs `007011` vs `0x1B63` vs case changes vs trailing `%00` or whitespace | Guard regex-matches one form; the ORM coerces another |
| No-filter sentinels | `owner_id=*`, `owner_id=null`, `owner_id=true`, `all`, `-1`, `0` | Ownership filter treats the sentinel as unfiltered |
| Dual-format acceptance | UUID endpoint fed the numeric id, and vice versa | Check implemented for one format only |
| Format switch | `/orders/123` -> `/orders/123.json`, `/orders/123.xml`; JSON body re-sent as XML | Extension or content-type routes to a format handler with its own (missing) check |
| Version downgrade | `/v2/...` -> `/v1/...` | The old version never received the fix |
| Location mismatch | path = ATTACKER_CANARY_ID, body = OWNER_CANARY_ID (or query vs body, header vs body) | Check reads one location, handler trusts the other — put your canary where the check looks and the owner's where the code reads |

Also in the family: **batch operations** — an authorization failure on
one operation in a batch may not fail the batch, so pair an authorized
operation with an unauthorized one; and **GraphQL alternate fetch
paths** — the same object reachable through a typed field and through
the `node(id:)` relay interface (base64 global ids) may carry the check
on only one path, with aliases and batched queries multiplying the
surface — the graphql unit in the technology vault owns the detail.

Each of these is a differential re-run, not a new finding class:
confirm with the Phase 1 swap (owner baseline, attacker replay) once a
representation lands, and record which representation fired — that is
part of the control's signature.

**Tooling additions (appendix).**

- **Repeater Strike** (PortSwigger BApp, experimental / Early Adopter
  channel, Burp AI): after one IDOR differential is confirmed in
  Repeater, it generates regexes describing the finding (parameter,
  response shape), mutates the probes, and sweeps proxy history for
  sibling occurrences — an amplifier for "same missing check, many
  endpoints", not a substitute for the differential.
- **IDOR Forge** (Python CLI/GUI): automated candidate scanning with
  payload generation, sensitive-keyword detection and proxy support —
  triage for harvested URLs; verify each hit by hand.
- **CLI triage pipeline**: filter harvested URLs for IDOR-shaped
  parameters with `gf idor` (Gf-Patterns), rewrite values with
  `qsreplace`, probe with `httpx` (`-silent`, status-match `-mc`,
  response-regex `-mr`) to shortlist endpoints where a swapped id still
  returns 200 — candidates, never findings, until the two-identity
  differential runs.

Verified against: LevelBlue/SpiderLabs "Finding More IDORs - Tips and
Tricks" (array wrap, wildcards, extension and dual-format id swaps);
Gf-Patterns idor.json; PortSwigger Repeater Strike research post and
BApp listing; errorfiathck/IDOR-Forge; tomnomnom/qsreplace and
projectdiscovery/httpx usage. Accessed 2026-12-15.
