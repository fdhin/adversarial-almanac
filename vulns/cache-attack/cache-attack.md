---
class: cache-attack
kind: overview
audience: offensive-security
family: request-forgery
aliases: [web cache poisoning, web cache deception, cache poisoning, cache deception]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (Web Cache Poisoning, Exploiting cache design/implementation flaws, Web Cache Deception learning path; accessed 2026-12-02), PortSwigger research (Practical Web Cache Poisoning / Kettle 2018, Web Cache Entanglement / Kettle 2020, Gotta Cache 'em all / Doyhenard 2024; accessed 2026-12-02), RFC 9111 HTTP Caching (cache key, Vary, Age, Cache-Control directives; accessed 2026-12-02), Omer Gil 'Web Cache Deception Attack' (Black Hat USA 2017; accessed 2026-12-02), Cloudflare caching/Cache Deception Armor documentation (accessed 2026-12-02); corpus: 3 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# Cache attack

> The bug that spends a shared cache's trust: it stores one response under a key, and serves it to everyone the key matches — so the request that writes the entry and the requests that read it need not belong to the same person.

## What it is

A cache attack is a failure of a cache key to faithfully identify the
response stored under it. A shared cache saves one response and replays
it to every later request whose key matches, without consulting the
origin again. The key is a deliberately reduced projection of the
request — by default the request method and the target URI (RFC 9111),
plus whatever the `Vary` header names. Everything else about the
request is, by construction, invisible to the matching decision. The
vulnerability is not that a response was cached — caching is the entire
point of a cache. The finding is that the key the cache used does not
match the identity of the response the origin produced: either the
response depends on something the key cannot see, or the key is coarser
than the response's audience.

That single failure splits into two shapes, and which one you have
changes the whole exploitation plan. In **web cache poisoning** an
input the key omits (an *unkeyed* input — a header, a stripped query
parameter, a request-body field) changes the response the origin
generates; one attacker-chosen request writes a harmful entry, and the
cache then serves it to every other user who matches the key. In **web
cache deception** the key is broader than the response's privacy: a
per-user dynamic response (a victim's account page, their tokens, their
PII) is stored under a key the attacker can reproduce, and the attacker
reads back content that was never theirs. Poisoning writes *into* other
users' responses; deception reads *out of* them. Both reduce to the
same defect — the cache treated two requests as equivalent when the
origin would not have, or treated a private/uncacheable response as a
shared cacheable one.

What is NOT the finding: a reflected input that is never cached is a
reflection bug, scored on its own; a dynamic endpoint that merely
carries `Cache-Control: public` is a misconfiguration only once a
cross-user effect is demonstrated; a cache HIT on your own request
proves caching, not a boundary crossing. The cache attack is the
*cross-key effect* — a response you crafted reaching a stranger, or a
stranger's response reaching you. The downstream consequence (stored
XSS, account takeover, open-redirect, credential disclosure, a
denial-of-service that pins an error page) is a separate claim, each
evidenced in turn. Judge a cache finding by whose response crossed the
key boundary and to how large an audience, never by the fact that a
response was stored.

## The anatomy that matters on an engagement

Every cache attack rides the same chain, and each link is a place where
the misbehavior — and the defense — lives:

    attacker request
        -> cache key computation   (method + target URI + Vary-named headers:
                                     the lossy projection)
        -> cacheability decision   (status, headers, extension, path rule —
                                     decided by the cache, not the origin's intent)
        -> origin response          (generated from the WHOLE request,
                                     including every unkeyed input)
        -> stored entry             (bound to the key; served to all key-matchers
                                     until TTL expiry or purge)

Four structural properties drive most findings:

- **The cache and the origin are different code with different views
  of the request.** The cache decides the key and cacheability; the
  origin decides the content. They disagree about what a URL *is*
  (where the path ends and the query begins, which characters are
  delimiters, how dot-segments and percent-encoding normalize) and
  about which parts of the request matter. Every disagreement is
  either a poisoning lever (an input the origin honors but the key
  omits) or a deception lever (a path the cache keys on but the origin
  resolves differently). This is the same two-parser seam that drives
  SSRF filter bypasses, moved to the cache boundary.
- **The key is lossy by design.** It omits most of the request so that
  functionally identical requests share one entry. Any omitted
  component that still changes the response is an unkeyed input; any
  response privacy the key cannot express is a deception opening. You
  are not defeating the cache — you are using the gap the cache was
  built with.
- **One write, many reads.** The blast radius is the cache's entire
  audience for that key, not one request. A single poisoned entry is
  served to everyone until it expires, and a single deception entry
  may freeze one victim's secrets where the attacker can fetch them
  repeatedly. This is the force multiplier that makes an otherwise
  mild reflected bug critical — and the reason scope discipline here
  is not optional (poisoning a live key hits real users).
- **Cacheability is the cache's call, not the origin's.** Cache rules
  — match a static file extension, a directory prefix, or an exact
  file name — and CDN defaults routinely store responses regardless of
  the origin's `Cache-Control`. An origin that believes it said
  "private" can still have its response stored by a rule that only
  looked at the URL. This override is the entire substrate of
  deception.

## Where you'll meet it

- **Any CDN, reverse proxy, or edge cache in front of a dynamic
  application.** The cache layer is the precondition for the whole
  class; its presence (a `Cache-Control`, `Age`, `Via`, `X-Cache`, or
  vendor `*-Cache-Status` response header) is the first thing to
  establish. Shared caches in front of personalized content are the
  richest ground.
- **Responses that reflect host-ish request headers into absolute
  URLs** — a home page building an `og:image`, a `<script src>`, a
  canonical link, or a redirect `Location` from `X-Forwarded-Host`,
  `X-Forwarded-Scheme`/`X-Forwarded-Proto`, `X-Host`, or
  `X-Forwarded-Server`. These headers are frequently unkeyed and
  frequently trusted, which is exactly the poisoning primitive.
- **Authenticated account, profile, and settings pages behind a CDN
  with aggressive static rules** — the classic deception target, where
  a path that looks static to the cache resolves to a victim's private
  page at the origin.
- **Localization and personalization driven by an unkeyed `Cookie` or
  header** — language, currency, or theme selection whose variant gets
  stored under a key that does not include the selector, serving one
  user's variant to all.
- **JSONP/`callback` endpoints, CSS `@import` targets, and
  redirect/next-URL endpoints** — the gadgets that turn an unkeyed
  input or a cache-key injection into a cached script, stylesheet, or
  redirect.
- **Internal and fragment caches** (edge-side includes, framework
  fragment/partial caches, template caches) — unkeyed by construction,
  so a single poisoned fragment can surface across every page that
  embeds it.
- **Cache and CDN software as products in their own right.** URL
  normalization and delimiter-parsing bugs in edge proxies and cache
  servers arrive as named CVEs with version gates; when the target
  runs a recognizable cache product, check its advisory history before
  testing the class generically — the known-CVE path is faster and
  already report-grade.

## How real caches behave — five facts that change testing

- **The default key is method + URI; `Vary` is the only standard way
  to add request headers to it.** Any header the application trusts
  that `Vary` does not name is unkeyed by default (RFC 9111). Read the
  `Vary` list first — it tells you which inputs are already keyed and,
  by omission, which are open.
- **Shared-cache directives are distinct from private-cache ones.**
  `s-maxage`, and the storage-blocking force of `private` and
  `no-store`, govern shared caches specifically; a shared cache must
  not store a response to an `Authorization`-bearing request unless a
  directive explicitly permits it (RFC 9111). So "it's authenticated"
  makes a page safe only until a cache rule overrides that default.
- **Cache rules override caching headers.** Many CDN configurations
  cache by file extension, directory prefix, or file name regardless
  of `Cache-Control`. This is why deception works at all, and why
  Cloudflare shipped Cache Deception Armor — a check that the response
  `Content-Type` matches the URL's extension — as a dedicated
  countermeasure to extension-based caching ignoring the origin's
  intent.
- **Caches and origins normalize URLs differently.** Dot-segments,
  encoded slashes (`%2f`), and delimiter characters (`;`, `.`, `%00`,
  `%23`, `%3f`, `%0a`) are resolved at different stages by different
  stacks (Spring's matrix-variable `;`, Rails's format `.`,
  OpenLiteSpeed's `%00`, CDN handling of encoded `#`/`?`). The path the
  cache keys on is routinely not the path the origin serves — which is
  the deception discrepancy and, in the key, a poisoning one.
- **The response tells you whether and how it was cached.** `X-Cache:
  hit`/`miss`, a rising `Age`, a `Via` naming the proxy, the
  standardized `Cache-Status` header and vendor variants
  (`Cf-Cache-Status`, `X-Served-By`/`X-Cache` on Fastly), and
  Akamai's `Pragma: akamai-x-get-cache-key` echoing back the key — these
  are the oracle that turns a guess into a confirmed HIT on a request
  that did not carry your payload.

## Where to go next

The full hunting method — detecting the cache, finding unkeyed inputs
and deception discrepancies, confirming a HIT without poisoning real
users, mapping poisoning gadgets and deception payouts, the
cache-versus-origin bypass classes, and report-grade impact framing —
is in [[cache-attack-bug-bounty|cache-attack methodology]].
