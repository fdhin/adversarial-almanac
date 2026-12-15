---
class: http-parameter-pollution
kind: bug-bounty-methodology
audience: ai-agent
family: injection
version: 1.0
source: "authored to vault conventions; rewritten, not imported, from aw-junaid/bug-bounty HTTP Parameter Pollution methodology + cheatsheet (MIT; local clone accessed 2026-12-15); every named CVE and research claim verified against its primary record at write time"
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT; accessed 2026-12-15) as the seed source + OWASP Web Security Testing Guide (WSTG-INPV-04 / WSTG-INJT-03; accessed 2026-12-15) + Ethiack research (August 2025; accessed 2026-12-15); facts re-checked against primary records — express-param CVE-2017-20160 / GHSA-fr54-72wr-cqvq (npm, < 1.0.0 → 1.0.0, CWE-235, reviewed record); the source files' 2009-2025 named-victim case studies are rewritten as generic shapes per vault hygiene; zero corpus evidence by design"
---

# HTTP Parameter Pollution Methodology

Companion overview: [[http-parameter-pollution]]. Tools are named in prose;
the tools vault owns their reference pages. The per-surface HPP rows other
classes already own stay there — the open-redirect playbook's
first-validated/last-used redirect row, the CSRF playbook's
token-parameter pollution bypass, the access-control playbook's
representation-confusion table (duplicate JSON keys, query HPP, array
params), and the tech vault's oauth unit for `redirect_uri` duplication.
This playbook owns the class-generic method: the parser-disagreement
model, the resolution matrix, the differential, and the delivery
mechanisms that feed every other injection class.

**Audience and rules:** an agent executing an authorized engagement.
Every probe is single-request and read-only until an action-bearing
endpoint demands a test identity. Duplicate parameters on
transaction-bearing endpoints can move money — use your own test
accounts, and pre-agree volume with the program before fuzzing
anything that writes.

**Goal invariant:** make the request that passes validation differ
from the request the application acts on. Everything else — roles,
credentials, payloads — is what rides the disagreement.

## 1. The model in one page

Two consumers of one request, two resolution rules, one seam. The
attacker supplies a parameter twice; each layer picks a winner its own
way; the gap between the picks is the vulnerability. Work it in order:
find the two-consumer surface, run the differential to learn each
layer's rule, map which layer feeds which consumer, then spend the
gap — an authorization decision that reads one occurrence while an
action reads the other, or a payload split across fragments that
reassembles after the filter.

### Where the money is (triage priority)

1. Authorization decision points where guard and action are different
   code (middleware vs handler, API gateway vs microservice) — direct
   privilege escalation.
2. Login and SSO handoff parameters (`host`, `redirect_uri`-family)
   validated on one occurrence and used on another — credential and
   code redirection.
3. Comma-joining stacks behind signature-based WAFs — injection
   delivery: the split payload reassembles after the check.
4. Reflected-input pages that echo parameters into links — the
   client-side shape, delivered to victims through the app's own URLs.
5. Cache-key layers that resolve differently from the origin —
   cache pollution; the cache-attack class owns that surface.

### Triage intake — three answers that set the plan

1. **Which two layers touch the request?** WAF and app, proxy and
   app, front-end script and API, gateway and microservice — the pair
   is where the disagreement can live. Single-layer custom parsers
   resolve one way everywhere; skip unless a second consumer appears
   downstream.
2. **Which consumer is the guard, and which is the emitter?** First-
   wins guard with last-wins emitter is one exploit; the reverse is
   another. The differential (Phase 1) answers it empirically.
3. **What rides the seam?** A role, a destination, a credential, a
   payload — the severity answer. A duplicate that changes nothing is
   a curiosity.

## Phase 0 — Find the two-consumer surface

### 0.1 Parameter inventory

Every entry point per endpoint: query string, form body, JSON body,
cookies, headers the app echoes or forwards. The pollution target is
any parameter a guard reads and an action consumes — flag:

    role type level access user userid uid account owner group
    isAdmin admin privilege permission auth scope grant
    amount currency price quantity from to destination
    redirect redirect_uri url next return callback host
    consumer_key client_id state token csrf token validation fields
    action command mode method op step phase page

### 0.2 Disagreement hot-spots

Where two consumers are guaranteed by architecture:

- **Validation-then-action code paths** — any request that is checked
  by one component and executed by another: middleware chains,
  gateway-in-front-of-service designs, queued jobs that re-parse the
  stored request.
- **WAF or anti-bot in front of the app** — the filter parses the
  request, the app parses it again. Comma-joining app stacks make the
  two parses disagree by construction.
- **Front-end state fed by server parameters** — server-rendered URLs
  whose parameters the page's own JavaScript re-parses (search
  results, pagination, share links, iframe src builders).
- **Microservice re-serialization hops** — each hop that rebuilds a
  query string can pick a different winner than the service before it.
- **The already-owned rows** — if the surface is a redirect target, a
  CSRF token, an object reference, or an OAuth callback, the owning
  playbook's variant applies first; this method supplies the generic
  differential that proves which layer resolves which way.

### 0.3 Framework fingerprint — a hypothesis, not a fact

Headers, extensions, error shapes, and the tech vault's fingerprinting
pages set the prior: ASP.NET-family → comma-join, PHP → last-wins,
classic servlet containers → first-wins, Go/Node → arrays, Python
depends on the framework. Write the hypothesis down, then let Phase 1
overrule it — middleware and per-endpoint stacks make the published
behavior untrustworthy as a target fact.

## Phase 1 — The differential (canary confirmation)

Three requests per candidate parameter, then compare:

- **A — baseline:** `GET /page?param=original_value`
- **B — tampered single:** `GET /page?param=HPP_TEST`
- **C — polluted pair:** `GET /page?param=original_value&param=HPP_TEST`

Read C against A and B:

| C matches | The framework resolves | Meaning |
|---|---|---|
| A | first-wins | the guard sees `original`, the action may see the same — reverse the order to find the guard's side |
| B | last-wins | the appended value wins everywhere — swap positions to control who reads what |
| neither; both values visible joined (comma or separator) | comma-join / reassembly | the filter-vs-app delivery engine (Phase 3) |
| neither; both values independently affect output | array | scalar guards vs array-indexing consumers — the access-control representation family |
| neither; identical to A on some endpoints, B on others | per-endpoint heterogeneity | microservice seams — map per endpoint, the disagreement is between services |

The exploitable state: C differs from both A and B, or the same
parameter resolves differently on two different consumers of one
request. The strongest canary is behavioral: a guard that passes the
request while the action behaves as if it read the other value
(`role=user` checked, `role=admin` granted).

**Scope discipline:** one parameter at a time, one request per
variant, no duplicates sprayed across live-user surfaces. POST bodies
take the same triple; JSON bodies take duplicate keys (Phase 1.2).

### 1.1 Encoded-delimiter probes

Repeat C with the separator encoded: `param=original%26param=HPP_TEST`
inside one value, `%3D` for the equals, `%3B` for semicolons. Layers
that decode-then-parse split the pair differently than layers that
parse-then-decode — the disagreement doubles.

### 1.2 JSON duplicate keys

```
POST /search HTTP/1.1
Host: app.example
Content-Type: application/json

{"search_string": "kittens", "search_string": "puppies"}
```

Common JSON runtimes keep the last duplicate key when binding; a
schema validator or a second parser reading the first is the
disagreement. Run the same A/B/C interpretation on the response. The
access-control playbook's representation-confusion table owns the
object-reference variant of this probe.

## Phase 2 — Capability mapping

With the resolution known, map which layer feeds which consumer:

| Probe | What it establishes |
|---|---|
| Polluted pair, malicious-looking value FIRST, clean second | which layer scans all occurrences — a WAF that blocks read every value; one that passes scans one |
| Polluted pair, clean first, malicious-looking second | the mirror — first-wins filters that miss the appended value |
| Joined result observed in output (comma in an echoed value) | reassembly is live — the filter saw fragments, the app sees the string |
| Same request to two endpoints of one host | per-endpoint heterogeneity — service-level seams |
| Truncated to one occurrence after a proxy hop | the proxy re-serializes — it picked a winner; find which side survives |

Record per candidate: resolution rule per layer, which occurrence the
guard consumes, which the action consumes, and whether any value
reaches an output (echo, stored field, downstream request).

## Phase 3 — Payload table

Each row is a probe shape and the control it defeats. All values are
placeholders; substitute the target's real parameter names.

| Probe | Defeats |
|---|---|
| `?param=SAFE&param=PAYLOAD` (append) | last-wins emitters behind first-wins or single-value guards |
| `?param=PAYLOAD&param=SAFE` (prepend) | first-wins emitters behind last-wins or append-only guards |
| `?q=1'&q=alert(1)&q='2` | comma-joining stacks behind signature WAFs — the app reassembles `1',alert(1),'2`, and JavaScript's comma operator executes it in a string-breakout sink |
| `?q=1'%0aPAYLOAD_A&q=def=...` (line-break + concatenation fragments) | signature engines that miss payloads rebuilt from newline-separated fragments |
| `?role=EXPECTED&role=ELEVATED` on decision endpoints | guards that validate the expected value while the action reads the other occurrence |
| `{"key":"EXPECTED","key":"ELEVATED"}` | body parsers that keep the last key while validators read the first |
| `?param=value;param2=value` (semicolon form) | downstream parsers that treat `;` as a separator where the outer parser kept it inside the value |
| `%26`, `%3D`, `%3B` inside values | single-decode-then-parse layers against parse-then-decode layers |
| `?id[]=A&id[]=B` | scalar-reading guards against array-indexing consumers |
| `?_=<junk>` varied per request | cache keys built on the full URL while the origin ignores unknown parameters |

Two notes on the WAF rows: the split payload only pays when the
reassembled string lands in a sink — the xss and sql-injection
playbooks own the landing analysis, and the pollution is the delivery,
not the finding. And a bypass observed against a filter does not
transfer across products or configurations — 2025 third-party research
(Ethiack, August 2025) measured simple payloads mostly blocked and
pollution-split payloads bypassing most managed-WAF configurations
tested, with model-based engines faring better — treat it as a strong
prior, then prove it on the target's actual stack.

## Phase 4 — Escalation branches

### 4.1 Authorization bypass (the money branch)

The generic chain, in the shape it has taken on real targets: a
parameter carries both a value the guard accepts and a value the
action uses.

1. Identify the guarded parameter and the action that consumes it
   (ownership checks, role grants, quota decisions).
2. Run the differential to learn which occurrence each side reads.
3. Send the pair oriented so the guard reads the acceptable value and
   the action reads the elevated one: a resource-ownership check that
   reads the first `object_id` while the operation uses the last; a
   role field validated as `user` while the grant records `admin`;
   an invitation or transfer flow whose security token is checked on
   one occurrence and whose target account comes from the other.
4. Prove the effect with your own accounts (a test account you own as
   both source and target) — the report claims the decision bypass,
   evidenced by the action executing against the value the guard
   never approved.

### 4.2 Filter reassembly → injection delivery

For comma-joining stacks behind signature filters: split the payload
so every fragment is benign in isolation, let the framework join them
after the check, and let the joined string execute in the sink (a
JavaScript string breakout, a SQL fragment, a template expression).
The original 2009 HPP research demonstrated exactly this against a
rule engine of its era: a blocked one-piece SQL fragment passed when
split across two occurrences of a parameter and reassembled by the
application. The injection classes own what the payload does once it
lands.

### 4.3 Login and SSO handoff redirection

Handoff parameters (`host`, `consumer_key`, `redirect_uri`-family)
where the validator reads one occurrence and the transfer step uses
another send credentials or authorization codes to a destination you
chose. The class-generic move is the same differential; the
flow-specific validation rules are the tech vault's oauth unit's
territory, and the destination-trust analysis is the open-redirect
class's. Chain the three when the surface is a login page.

### 4.4 Client-side reflection (the delivered shape)

Pages that build URLs from parameters (search, share, pagination,
iframe loaders) echo the polluted pair back into `href`, `src`, or
form actions. The server answered the first occurrence; the browser
parses the whole reflected query and hands the second occurrence to
the page's script. Probe: submit `%26HPP_TEST` as a parameter value
and grep the response for the decoded forms (`&HPP_TEST`,
`&amp;HPP_TEST`) inside attribute values and actions. A reflected
injected occurrence means a link built by the app carries your
parameter into every victim's browser that clicks it — the
forced-action delivery primitive.

### 4.5 Cache-key disagreement

Cache layers that key on the full URL while the origin resolves
parameters its own way: unknown junk parameters mint new cache
variants of identical content, evicting legitimate entries and
setting up poisoning. The cache-attack class owns the surface and the
escalation — HPP's contribution is the resolution disagreement that
makes origin and cache see different requests.

### 4.6 Verified CVE anchor (version-matched targets are report-grade)

| CVE / GHSA | Product | Shape | Affected → Fix |
|---|---|---|---|
| CVE-2017-20160 / GHSA-fr54-72wr-cqvq | flitto express-param (npm) | parameter-fetching middleware mishandles extra/duplicate parameters (`lib/fetchParams.js`, CWE-235); critical severity in the reviewed advisory record | < 1.0.0 → 1.0.0 |

The advisory's own classification is the class in one line —
CWE-235, improper handling of extra parameters, in a library that
applications trusted to do their parameter handling for them: the
class as a dependency bug.

## Phase 5 — Report and remediation

**Impact framing for the title:** title the disagreement and its
consequence, not the duplicate. "Duplicate-parameter authorization
bypass in X — the ownership check reads the first `object_id`, the
transfer uses the last" (High). "WAF bypass via parameter pollution
enables stored XSS" (the injection class sets the ceiling). A
demonstrated differential with no consequence is a hardening note,
not a finding — say so and let the program triage it.

**Evidence pair:** the differential triple — baseline request,
polluted request, and the responses that show the two consumers
disagreeing — plus the consequence: the action executed on the value
the guard never read. One test identity on both sides of any
ownership flow. The A/B/C responses verbatim; the framework's
resolution rule named as observed, not as documented.

**Code pairs** — the vulnerable shapes and the fix:

```php
// VULNERABLE (first-wins guard, last-wins action): PHP resolves the
// LAST occurrence; a middleware or WAF upstream validated the FIRST.
$role = $_POST['role'];          // attacker sent role=user&role=admin
grant($role);                    // 'admin' — the guard saw 'user'
```

```csharp
// VULNERABLE (comma reassembly behind a signature filter):
string q = Request.QueryString["q"];   // "1'" + "alert(1)" + "'2"
                                        // -> "1',alert(1),'2" in a JS sink
Response.Write($"var s = '{q}';");
```

```go
// SECURE — one parsing authority, ambiguity rejected, parsed value
// forwarded; guards and actions consume the SAME resolved value.
vals := r.URL.Query()["role"]
if len(vals) != 1 {
    http.Error(w, "malformed request", 400)
    return
}
role := vals[0]                  // the only value any layer may use
if !allowedRoles[role] {
    http.Error(w, "bad role", 403)
    return
}
grant(role)
```

**Remediation notes:** define the expected parameter set per endpoint
and reject unexpected duplicates where multiplicity is not a feature;
resolve parameters once in one place and pass the resolved value
forward — guards, handlers, and downstream services must consume the
same value; on the filter side, normalize the request the way the
application parses it (score the reassembled string, not the
fragments); schema-typed API definitions that declare a parameter
scalar-and-single remove the ambiguity at the contract level. Output
encoding remains the backstop that keeps a reassembled payload inert.

## Falsifiable closeout claims

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| Two consumers resolve duplicates differently | every A/B/C triple resolves identically on every layer |
| The guard can be fed a different value than the action uses | guard and action always consume the same occurrence |
| Split payloads reassemble past the filter | polluted fragments are blocked as-is, or the joined value never reaches a sink |
| Duplicate JSON keys disagree | body parser and validator keep the same key |
| Reflected URLs carry an injected occurrence | `%26HPP_TEST` never survives decoded into a link the app builds |

## Appendix — tooling in prose

- **Param Miner** (Burp extension) — hidden-parameter discovery:
  guesses undisclosed parameter names and diffs responses with and
  without each. Its output is the Phase 0 inventory for surfaces the
  crawl missed; it does not test pollution itself.
- **Burp Intruder / Repeater** — the A/B/C differential is three
  Repeater requests; Intruder with a duplicate-parameter payload list
  covers a parameter inventory in one pass. Grep-match on the joined
  comma form catches reassembly.
- **curl** — the whole differential in a shell: repeated `-d` flags
  concatenate with `&`, so `-d 'param=a' -d 'param=b'` is the
  polluted POST body; two query-string pairs in the URL is the GET
  form.
- **OWASP ZAP** — active-scan rules include parameter pollution
  probes; a second opinion over a crawled surface, subject to the
  same false-positive caveats as any automated HPP check — the
  differential and the consequence are manual work.

All automation against authorized scope only; the A/B/C triple plus
the demonstrated consequence (Phase 5) is the reportable evidence.
