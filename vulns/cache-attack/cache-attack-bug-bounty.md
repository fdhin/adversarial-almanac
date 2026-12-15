---
class: cache-attack
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
last-refresh: "2026-12-15"
source: "authored to vault conventions; facts verified against upstream sources 2026-12-02; supplement 1 2026-12-15: public-page and tenant deception surface, SameSite delivery-vector matrix, WCDE automation — rewritten from aw-junaid/bug-bounty methodology (MIT; accessed 2026-12-15; facts verified against primary advisories), additions-only"
provenance: "upstream facts: PortSwigger Web Security Academy (Web Cache Poisoning overview, Exploiting cache design flaws, Exploiting cache implementation flaws, Web Cache Deception learning path — accessed 2026-12-02), PortSwigger research (Practical Web Cache Poisoning / Kettle 2018, Web Cache Entanglement / Kettle 2020, Gotta Cache 'em all / Doyhenard, Black Hat USA 2024 — accessed 2026-12-02), RFC 9111 HTTP Caching (primary cache key = method + target URI; Vary; Age; Cache-Control no-store/private/s-maxage; Authorization storage rule — accessed 2026-12-02), Omer Gil 'Web Cache Deception Attack' (Black Hat USA 2017 — accessed 2026-12-02), Cloudflare caching and Cache Deception Armor documentation (Content-Type/extension check — accessed 2026-12-02); corpus: 3 writeup files (marker-gated; internal coverage ledger); rewritten, not imported; supplement 1 2026-12-15: aw-junaid/bug-bounty Web Cache Deception methodology + cheatsheet, diff-first (core deception model, delimiter/normalization crafts and remediation duplicate Phases 0.3/1.3/3.1/4.3; deltas: public-page secrets, tenant blast radius, SameSite delivery matrix, WCDE; source's SameSite=None prerequisite claim corrected) — rewritten from aw-junaid/bug-bounty methodology (MIT; accessed 2026-12-15; facts verified against primary advisories), additions-only"
---

# Cache Attack Methodology

Companion overview: [[cache-attack]]. Tools are named in prose; the
tools vault owns their reference pages. Cache-product-specific
normalization CVEs and CDN-vendor configuration detail live in the
technology vault's relevant units — this methodology owns the
class-generic path: detect the cache, find the key gap, confirm a HIT
without harming users, spend the position, report it.

**Scope discipline (read before Phase 0).** This class has a hazard the
others do not: a confirmed poisoning request is served to real users
until the entry expires. Every probe uses a **cache buster** — a unique
value in the keyed part of the request (a throwaway query parameter, or
a unique value in a keyed header) so the poisoned entry lands on a key
only you will fetch. Keep volume low and single-request; never poison a
live, shared key to prove a point, and never pull another user's real
secrets through a deception entry when a test account on both sides
demonstrates the crossing. Treat cache busting as part of the
technique, not an optional nicety: a careless poisoning confirmation is
an availability incident against the customer's users.

## 1. The cache-attack model in one page

A shared cache stores one response under a key and replays it to every
request that matches, without re-consulting the origin. The key is a
lossy projection of the request — the request method and target URI by
default (RFC 9111), plus whatever `Vary` names. The finding is the
**cross-key effect**, in one of two shapes:

- **Poisoning** — an *unkeyed* input (a header, a stripped query
  parameter, a body field the key omits) changes the origin's
  response; your one request writes a harmful entry that other users
  receive.
- **Deception** — the key is broader than the response's privacy; a
  victim's per-user dynamic response is stored under a key you can
  reproduce, and you read it back.

Work the chain in order: find the cache, find the gap (unkeyed input
*or* path/normalization discrepancy), confirm a HIT without poisoning
users, spend the position, report the audience it reaches.

### Where the money is (triage priority)

| Priority | Target | Shape | Why it pays |
|---|---|---|---|
| 1 | Unkeyed host-ish header reflected into a script/`og:image`/redirect on a cached page | Poisoning | Stored XSS or redirect served to every visitor of a high-traffic page |
| 2 | Authenticated account/profile/settings page cached under a static-looking path | Deception | Direct disclosure of a victim's PII, tokens, session-bound data |
| 3 | Cache-key injection / normalized-key discrepancy turning reflected XSS into stored | Poisoning | Promotes an "unexploitable" reflection to a cached, cross-user hit |
| 4 | Unkeyed `Cookie`/header driving localization or personalization | Poisoning | One user's variant (or a defacement) served site-wide |
| 5 | Fragment/internal cache with no meaningful key | Poisoning | One write surfaces across every page embedding the fragment |
| 6 | Cacheable error/redirect pinned on a key | Poisoning (DoS) | Denial of service by freezing a broken response on a popular key |

### Triage intake — four answers that set the plan

1. **Is there a shared cache, and what does it key on?** Confirm a
   cache exists (Phase 0.1) and read the `Vary` list — it names the
   already-keyed headers and, by omission, the candidate unkeyed ones.
2. **Which shape fits the surface?** A page that reflects request
   inputs into its output → poisoning. A per-user authenticated page
   behind a CDN with static rules → deception. Many targets admit both.
3. **How much request control do you have?** Header injection unlocks
   host-ish poisoning; body control unlocks fat-GET; only path control
   unlocks deception path-confusion. Method control changes
   cacheability.
4. **What is the cache's audience and TTL?** The blast radius and the
   report severity are set by how many users share the key and how long
   the entry lives (`Age` vs `max-age`/`s-maxage`). Establish it early;
   it also bounds how carefully you must cache-bust.

## Phase 0 — Find the cache and the surface

### 0.1 Prove a cache is in the path

Nothing in this class works without a shared cache. Fingerprint it from
response headers and behavior:

    X-Cache: hit | miss            vendor-common hit/miss oracle
    Age: 174                        seconds since the entry was stored (rising = cached)
    Cache-Control: public, max-age=1800   cacheable intent + lifetime
    Via: 1.1 varnish-v4             an intermediary names itself
    Cache-Status: hit               standardized cache-status response header
    Cf-Cache-Status: HIT            Cloudflare variant
    X-Served-By / X-Cache (Fastly)  Fastly node + hit/miss

Behavioral tells when headers are stripped: a second identical request
returns measurably faster, or dynamic content (a timestamp, a nonce)
stops changing between requests. On Akamai, `Pragma:
akamai-x-get-cache-key` can echo the computed key back as `X-Cache-Key`
— a direct read of what is and is not keyed. A response marked
`dynamic` (or served with no cache hit after repeats) means that key is
origin-served and generally not cacheable.

### 0.2 Find unkeyed inputs (poisoning surface)

An unkeyed input is anything the origin honors that the key omits.
Enumerate candidates and test each for an effect that survives into a
cached response.

Header lexicon to probe (host/scheme/routing overrides are the
highest-yield, because apps reflect them into absolute URLs):

    X-Forwarded-Host   X-Forwarded-Scheme   X-Forwarded-Proto
    X-Host             X-Forwarded-Server   X-Forwarded-For
    X-Original-URL     X-Rewrite-URL        X-Original-Host
    Forwarded          True-Client-IP       X-Real-IP

Also test non-header unkeyed inputs: the whole query string (some
caches exclude it), specific stripped parameters (tracking params such
as `utm_content`), an unkeyed `Cookie`, and request-body fields on GET
(fat GET, 3.5). Automate header/parameter discovery with Param Miner's
"Guess headers"/"Guess parameters"; it brute-forces candidate unkeyed
inputs and flags those that change the response — turn on its
cache-buster option so the guessing does not poison live keys.

For each candidate, record where its value lands in the response: a
reflected string, an absolute URL (`<script src>`, `og:image`,
canonical link), a redirect `Location`, or a dynamically generated
value. The landing site is the gadget (Phase 2).

### 0.3 Find cacheable dynamic endpoints (deception surface)

Deception needs a response that is both **sensitive/dynamic** and
**reachable at a URL the cache will store**. Inventory:

- Authenticated pages returning per-user data: account, profile,
  settings, dashboard, order/billing, API responses with PII or tokens.
- The cache's static rules: which extensions (`.css`, `.js`, `.ico`,
  `.png`), directory prefixes (`/static`, `/assets`, `/images`,
  `/scripts`), and file names (`robots.txt`, `index.html`,
  `favicon.ico`) does it cache regardless of `Cache-Control`? Probe a
  known-static URL and watch for a HIT.
- Confine testing to `GET`/`HEAD`/`OPTIONS`: state-changing methods are
  generally not cached, and probing them in a browser can trip session
  redirects that hide the bug (drive deception probes from an
  intercepting proxy, not the browser).

### 0.4 First 15 minutes checklist

- Confirm a shared cache and read its `Vary` list and TTL headers.
- Run Param Miner (headers + params) with cache busting on across the
  reflecting pages.
- Map the cache's static extension/directory/file-name rules.
- Pick the shape per surface: reflecting page → poisoning; authed page
  behind static rules → deception.
- Drop a cache-busted canary (Phase 1) into the strongest candidate.

## Phase 1 — Confirm with a canary (without poisoning users)

### 1.1 Poisoning canary

Inject a benign, identifiable marker through the unkeyed input, on a
**cache-busted key**, then fetch the same key *without* the input and
see whether the marker comes back from the cache:

    # write (carries the unkeyed header + a unique buster)
    GET /?cb=7f3k9d HTTP/1.1
    Host: example.com
    X-Forwarded-Host: 7f3k9d.example.com

    # read (same key, NO injected header) — marker present => cached & served
    GET /?cb=7f3k9d HTTP/1.1
    Host: example.com

A benign marker (a unique hostname fragment, a harmless comment) proves
the crossing without shipping a payload. Cache-bust keyed headers too
when the query string is itself keyed:

    Accept-Encoding: gzip, deflate, cachebuster
    Accept: */*, text/cachebuster
    Cookie: cachebuster=7f3k9d
    Origin: https://7f3k9d.example.com

### 1.2 Poisoning decision table

| Observed on the clean read | Establishes | Does not establish |
|---|---|---|
| Marker reflected AND response was a HIT (`Age`>0 / `X-Cache: hit`) | The unkeyed input influenced a cached response — a cross-key write | That the gadget is exploitable, or the audience size |
| Marker reflected but response is a MISS every time | A reflection only — the input is not surviving into the cache (keyed, or not cacheable) | Any cache attack on this key |
| HIT, but the marker is absent | The page is cached but your input is keyed or stripped | That the input is unkeyed |
| No marker, no HIT, no effect | Dead candidate on this key | A clean bill for the surface — try other inputs/keys |

A reflection that is not cached is a reflection finding, not a cache
finding; a HIT that does not carry your input is just caching. Only the
first row is the class.

### 1.3 Deception canary — the path-confusion differential

Deception confirmation is a two-sided differential: show the **origin**
ignores an appended segment, and the **cache** keys on it anyway.

1. **Origin ignores the suffix.** Request the sensitive endpoint with an
   appended path/segment and confirm the sensitive data still returns:

        /account/settings          -> sensitive (baseline)
        /account/settings/wcd.css  -> still sensitive => origin ignores the suffix

   Use a non-cacheable method (`POST`) or a cache-busted key here so this
   step itself does not store anything.
2. **Cache stores it.** Fetch the same crafted URL on a clean key and
   check for a HIT on a *second* fetch:

        /account/settings/wcd.css  (fetch twice)  -> second is a HIT => cache stored the dynamic page

If both hold, the victim's `/account/settings` content is now sitting
under `/account/settings/wcd.css`, which you can fetch unauthenticated.
Demonstrate the crossing with two test accounts (victim loads the
crafted URL; attacker fetches it) — never a real user's secrets.

### 1.4 Deception oracle table

| Signal | Reading |
|---|---|
| `X-Cache`/`Cache-Status: hit` on the crafted URL's second fetch | The dynamic response was stored |
| `dynamic` / repeated MISS | Origin-served, not cached — not deception on this key |
| `Cache-Control: public, max-age>0` on a sensitive page | Cacheable intent, but not proof — the cache may override either way |
| Large response-time drop on the second fetch | Probable HIT when hit-headers are stripped |

### 1.5 Claim ledger — evidence discipline

Record per claim: the exact unkeyed input or path discrepancy, the key
it was written under, the HIT evidence on a request that did *not*
carry the payload, the TTL/`Age`, and the audience the key serves. Use
explicit states — observed, inferred, not observed, not assessed. An
absent HIT in the test window is never a finding and never a clean bill
of health; a cached reflection of input you control is not yet a
cross-user harm until you show the entry is served under a key other
users reach (or would reach, absent your cache buster).

## Phase 2 — Map the capability

### 2.1 Poisoning gadgets (what the unkeyed input buys)

The value of a poisoning primitive is the gadget it reaches once the
response is cached:

- **Reflected-to-stored XSS.** The unkeyed input lands unsanitized in
  the HTML/JS and the response is cacheable — a one-shot reflected XSS
  becomes a stored XSS served to every key-matcher. The classic vector
  is a host-ish header building an absolute URL
  (`og:image`, `<script src>`); break out of the attribute and inject.
- **Resource-import hijack.** The input sets the host of an externally
  loaded script or stylesheet; point it at a host you control and the
  cached page loads your JS/CSS for every visitor.
- **Redirect poisoning.** The input drives a cacheable `30x`
  `Location` (often via `X-Forwarded-Host`/`-Scheme`); the cached
  redirect sends every visitor to your destination.
- **Cache-key injection.** Where the cache uses an unescaped delimiter
  in the key (e.g. `__`), craft a request whose key matches a URL a
  victim will request, poisoning content that lands under *their* key
  rather than a header you set — this is how reflected XSS reachable
  only via a non-standard header becomes stored against a normal URL.
- **Denial of service.** Pin a broken or oversized response — a
  cached error, a redirect loop, an oversized body — on a popular key;
  the cache serves the outage. Note it; do not exercise it against live
  keys.

### 2.2 Deception payouts (what lands in the entry)

Whatever the sensitive endpoint returns is now readable at the crafted
URL: session-scoped page content, CSRF tokens embedded in the HTML, API
keys or bearer tokens in a JSON body, account PII, order and billing
data. Enumerate which sensitive endpoints admit a path-confusion
discrepancy (the discrepancy is often per-endpoint — 3.1), and which of
them embed credentials versus merely PII; that distinction sets the
severity.

### 2.3 Internal and fragment caches

Fragment/edge-side-include caches often have no meaningful key — the
concept barely applies. A single poisoned fragment then surfaces across
every page that embeds it, and signs include responses mixing content
from earlier unrelated requests. These are high-impact and
high-hazard: confine any probe to a marker you fully control and
cache-bust aggressively, because one write can affect the whole site.

## Phase 3 — Defeat the defense (cache-vs-origin disagreement)

Each defense is beaten by a specific disagreement between what the cache
sees and what the origin sees. The cache and the origin only have to
disagree once.

### 3.1 Deception discrepancy classes

Path confusion is the heart of deception: craft a URL the cache keys as
static while the origin resolves it to the dynamic page.

| Discrepancy | Craft | Why it works |
|---|---|---|
| Path mapping (REST abstraction) | `/user/123/profile/wcd.css` | Origin reads `/user/123/profile` and ignores the trailing segment; cache sees a `.css` file and stores it |
| Delimiter `;` | `/profile;wcd.css` | Spring treats `;` as a matrix-variable delimiter and truncates to `/profile`; a cache that does not sees `.css` |
| Delimiter `.` | `/profile.ico` | Rails uses `.` to pick a response format; an unknown format (`.ico`) returns the HTML profile while the cache caches by extension |
| Delimiter `%00` | `/profile%00wcd.js` | OpenLiteSpeed treats `%00` as a delimiter (`/profile`); some CDNs keep `%00` and everything after as path |
| Encoded `#` (`%23`) | `/profile%23wcd.css` | Origin decodes `%23`→`#` and truncates; a cache that does not decode stores `/profile%23wcd.css` under a `.css` rule |
| Encoded `?` (`%3f`) | `/myaccount%3fwcd.css` | Cache applies rules to the encoded path, then decodes `%3f`→`?`; origin reads `/myaccount?wcd.css` and truncates to `/myaccount` |
| Origin normalization | `/assets/..%2fprofile` | Origin decodes `%2f` and resolves the dot-segment to `/profile`; cache keeps the literal path under the `/assets` rule |
| Cache normalization | `/profile;%2f%2e%2e%2fstatic` | Cache resolves the encoded traversal to `/static`; the origin-only `;` delimiter keeps the origin on `/profile` |

Detect delimiters with the differential test: request `/path<suffix>`
(the reference), then `/path<delim><suffix>`; if the response matches
the *base* `/path` response, the server treats `<delim>` as a delimiter.
Test every ASCII byte and the encoded non-printables `%00`, `%0a`,
`%09`; turn off automatic payload encoding in the fuzzer so the bytes
reach the server as typed. Then confirm the cache does *not* treat the
same delimiter as one by appending a static extension after it and
checking for a HIT.

### 3.2 Vary added — find another unkeyed input

If the defense added the input you were using to `Vary` (so it is now
keyed), it only closed that one header. Re-run Param Miner for the next
unkeyed input; `Vary` naming one header says nothing about the dozens it
does not.

### 3.3 Normalized / encoding discrepancies in the key

Where the cache normalizes keyed components, two different-looking
requests can share a key: `param="><test>` and
`param=%22%3e%3ctest%3e` may key identically, letting an
encoded-and-therefore-"safe"-looking value collide with the key a
victim's plain request produces — this is how a reflection the app
thought it had encoded away becomes exploitable through the cache.

### 3.4 Parameter cloaking

When the cache strips specific parameters, hide your payload where the
cache and origin split the query differently:

    GET /?example=123?excluded_param=payload      cache sees two params; origin sees one param value
    GET /?keyed=abc&excluded_param=1;keyed=payload  frameworks that split on ';' (e.g. Rails) and
                                                     prefer the last duplicate read your injected key

The cache keys the harmless-looking first parameter; the origin parses
your payload out of what the cache thought was one opaque value.

### 3.5 Fat GET

Where the method is unkeyed and the origin reads the body of a GET, put
the real value in the body while the keyed query stays innocent:

    GET /?param=innocent HTTP/1.1
    ...
    param=payload                 (request body)

If a direct body is rejected, `X-HTTP-Method-Override: POST` (when
unkeyed) can let a pseudo-POST keep a cacheable GET key.

### 3.6 Cache Deception Armor and content-type checks

Cloudflare's Cache Deception Armor caches an extension-matched URL only
if the response `Content-Type` matches the extension. Defeat paths:
choose a discrepancy where the crafted extension's type *does* match
what the origin returns, or use a normalization/file-name discrepancy
(3.1) rather than a raw static-extension append, so the cache's rule
fires on a path the armor's heuristic does not flag. The armor narrows
the naive `.css`-append; it does not close normalization discrepancies.

## Phase 4 — Report

### 4.1 Impact framing

Report the audience, not the request. State what crossed which key and
to how many users: "an unauthenticated attacker poisons the home page's
cached response so every visitor loads attacker-controlled JavaScript
for up to `max-age` seconds" says more than "a header is reflected". For
deception, state whose data was exposed and what it contained
(credentials vs PII), and that it is readable without authentication at
the crafted URL.

Frame impact as a chain, not a severity row: **caller prerequisites →
the key gap (unkeyed input or path discrepancy) → the cached effect →
the audience and TTL → unverified dependencies.** The cached effect is
the finding; the downstream consequence (XSS, ATO, disclosure,
DoS) is a dependent claim evidenced separately. If the program requests
CVSS, record both score and vector, and let the *audience* and
*persistence* (shared key, long TTL) drive the score — a reflected XSS
that is merely reflected and a reflected XSS cached site-wide are not
the same finding.

Pre-empt two triage discounts. "It's just a reflected header" — answer
by showing the HIT on a request that did not carry the header, i.e. the
cross-user crossing, not the reflection. "The page is authenticated, so
it can't be cached" — answer with the cache rule that overrode
`Cache-Control` and the two-account demonstration; cacheability is the
cache's decision, not the origin's.

### 4.2 Evidence to capture

- The write request (with the unkeyed input / crafted path and the
  cache buster) and the clean read request that returned the effect
  from cache — the read is the proof.
- The cache-status evidence on the read: `X-Cache: hit` / `Age`>0 /
  vendor `*-Cache-Status`, and where available the echoed cache key.
- The TTL (`max-age`/`s-maxage` vs observed `Age`) establishing
  persistence and audience.
- For deception: a two-account trace (victim stores, attacker reads)
  and the sensitive fields exposed — redact the actual secret values in
  the report.
- Confirmation that you tested on a cache-busted key, so the finding
  was demonstrated without poisoning live users.

### 4.3 Remediation (report-grade)

**Poisoning — key every input the origin trusts, or stop trusting it.**
If the application honors a header (or parameter, or body field) to
build output, that input must be in the cache key (`Vary`) — or, better,
the application should stop deriving host/scheme from client-supplied
headers and use a server-configured value. Do not exclude an input from
the key for performance while the origin still reads it.

```
# VULNERABLE — X-Forwarded-Host is unkeyed yet reflected into an absolute URL
# (cache key = method + URI only; the header rides along and gets cached)
<meta property="og:image"
      content="https://{{ request.headers['X-Forwarded-Host'] }}/og.png">
```

```
# SECURE — derive the host from trusted configuration, not a client header
<meta property="og:image"
      content="https://{{ config.CANONICAL_HOST }}/og.png">
# and if any trusted-but-variable input must influence the response,
# add it to the cache key:  Vary: X-Forwarded-Host
```

**Deception — make the cache and origin agree, and never cache private
responses.** Set `Cache-Control: no-store, private` on every dynamic,
per-user response; configure the CDN so cache *rules* cannot override
that header (do not cache by extension/path alone when the origin says
private). Reconcile URL parsing so the cache and origin resolve
delimiters, encoding, and dot-segments identically. Enable CDN
protections that verify the response `Content-Type` matches the URL
extension before caching.

```
# VULNERABLE — dynamic page returns a cacheable header AND the CDN caches
# any *.css path by extension, so /account/settings/x.css gets stored
Cache-Control: public, max-age=600
```

```
# SECURE — private responses are never stored by a shared cache
Cache-Control: no-store, private
# + CDN rule: honor origin Cache-Control; do not cache by extension when private;
#   enable content-type/extension matching (deception armor)
```

Both shapes: prefer keying correctness over exclusion, honor the
origin's caching directives at the edge, and verify the cache and
origin share one view of the URL. RFC 9111's storage rules (no-store,
private, the `Authorization` restriction, s-maxage for shared caches)
are the control-side reference.

## Appendix — tool mapping (tools vault owns the pages)

- **Param Miner** (Burp extension) — brute-forces candidate unkeyed
  headers and parameters ("Guess headers"/"Guess parameters"), with
  static/dynamic cache-buster options so discovery does not poison live
  keys; the default instrument for Phase 0.2.
- **Burp Repeater** — crafts and resends the write/read pair; the
  manual core of every confirmation.
- **Burp Comparer** — diffs responses to spot the effect of a candidate
  unkeyed input or a delimiter differential.
- **Burp Intruder** — iterates delimiter/encoding candidates across a
  position (disable automatic payload encoding so bytes reach the
  server as typed).
- **Burp Scanner / Web Cache Deception Scanner (BApp)** — flags
  path-mapping deception during an audit; corroborate, do not rely on,
  automated classification.
- **A controlled OAST/listener host** — receives resource-import and
  redirect-poisoning callbacks when a cached page loads
  attacker-controlled script or follows a poisoned redirect.

## References

- PortSwigger Web Security Academy — Web cache poisoning (overview),
  Exploiting cache design flaws, Exploiting cache implementation flaws;
  Web cache deception learning path (path delimiters, delimiter and
  delimiter-decoding discrepancies, origin/cache normalization,
  static-extension/static-directory/file-name cache rules) — accessed
  2026-12-02.
- PortSwigger Research — Practical Web Cache Poisoning (James Kettle,
  2018); Web Cache Entanglement: Novel Pathways to Poisoning (James
  Kettle, 2020); Gotta Cache 'em all: bending the rules of web cache
  exploitation (Martin Doyhenard, Black Hat USA 2024) — accessed
  2026-12-02.
- RFC 9111, HTTP Caching (June 2022) — primary cache key (request
  method + target URI), Vary, Age, Cache-Control directives
  (no-store, private, s-maxage), shared-cache storage rules and the
  Authorization restriction — accessed 2026-12-02.
- Omer Gil, "Web Cache Deception Attack" (Black Hat USA 2017) —
  original deception technique and the extension-based caching
  substrate — accessed 2026-12-02.
- Cloudflare documentation — caching behavior and Cache Deception
  Armor (Content-Type/extension matching) — accessed 2026-12-02.

## Supplement (2026-12-15) — the deception net widens: public pages, tenants, delivery cookies

Source: aw-junaid/bug-bounty, Web Cache Deception methodology +
cheatsheet (MIT; accessed 2026-12-15), mined diff-first. Diff verdict:
the sources' core — extension-based caching, the path-ignorance
differential, delimiter and normalization crafts, hit/miss oracles, the
CSRF-token payout, two-account confirmation, remediation — is covered
by Phases 0.3, 1.3, 2.2, 3.1 and 4.3; the surviving deltas are below,
verified against primary sources. One source claim was wrong as stated
and is corrected here rather than carried: SameSite=None is NOT a
prerequisite for the attack.

**Deception targets include unauthenticated pages.** Phase 0.3
inventories authenticated pages; the surface is wider. Public,
unauthenticated pages frequently embed per-request secrets — CSRF
tokens, OAuth state parameters, CSP nonces — and a path-confusion
entry stored from such a page leaks them cross-user. This is the core
finding of Mirheidari et al., "Web Cache Deception Escalates!" (USENIX
Security 2022): large-scale scanning with their detection methodology
repeatedly found WCD this way, with CSRF tokens the most commonly
exposed secret, and demonstrated follow-ons including CSRF via a
stolen token and a chat-session hijack on a travel-reservation
platform that reused a leaked session token. Extend the Phase 0.3
inventory with public pages that render per-visitor tokens, and with
error/404 handlers that still emit session-scoped fragments in the
body.

**Tenant/SaaS blast radius.** The same paper's case studies include a
customer-support SaaS whose WCD exposed its clients' users — one
vulnerable panel multiplies across every tenant. Treat tenant-scoped
subdomains and per-tenant paths on shared SaaS infrastructure as
high-value deception surfaces, and report the blast radius in tenant
terms, not per-user.

**Delivery vector vs cookie policy (SameSite).** How the crafted URL
reaches the victim is gated by the session cookie's SameSite
attribute, and the gate is narrower than it looks:

| Delivery | Cookie policy required | Why |
|---|---|---|
| Victim clicks the link (top-level GET navigation, `document.location` assignment) | `Lax` suffices | Lax sends cookies on cross-site top-level navigations that use safe methods |
| Embedded subresource (`<img>`, `<script>`, `fetch`) | `None` required | Lax/Strict never send cookies on subresource loads |

Cookies with no SameSite attribute are treated as Lax by default.
Operator reading: SameSite=Lax is NOT a defense against link-delivered
deception — the primary WCD vector works under it; only subresource
delivery (cross-site cooking style) actually requires None. Pick the
delivery vector to match the cookie policy observed in Phase 0.

**Detection automation.** WCDE (Python, implements the USENIX '22
detection methodology) crawls authenticated with a cookie jar over a
configurable extension list and flags cacheable discrepancies at
scale — use it for breadth over a harvested URL set, then confirm by
hand with the Phase 1.3 differential. Param Miner stays the
poisoning-side instrument; the Web Cache Deception Scanner BApp stays
the Burp-embedded check.

Verified against: Mirheidari, Golinelli, et al., "Web Cache Deception
Escalates!" (USENIX Security 2022, paper and slides); MDN Set-Cookie
reference (SameSite semantics); golim/wcde README. Accessed 2026-12-15.
