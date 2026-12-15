---
class: request-smuggling
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
last-refresh: "2026-12-15"
source: "authored to vault conventions; facts verified against upstream sources 2026-12-02; supplement 1 2026-12-15: chunk-extension desync class (Kestrel/Netty/Jetty), cache-hit body-drain CL.0 gadget (Pingora), h2c upgrade smuggling — rewritten from aw-junaid/bug-bounty methodology (MIT; accessed 2026-12-15; facts verified against primary advisories), additions-only"
provenance: "upstream facts: PortSwigger Web Security Academy (Request smuggling — finding, advanced request smuggling, HTTP/2-exclusive vectors, response queue poisoning, request tunnelling, browser-powered desync, client-side desync, CL.0; accessed 2026-12-02), PortSwigger Research (HTTP Desync Attacks 2019, HTTP/2: The Sequel is Always Worse 2021, Browser-Powered Desync Attacks 2022, HTTP/1.1 Must Die: The Desync Endgame 2025; accessed 2026-12-02), RFC 9112 §6/§7 (HTTP/1.1 body length, chunked transfer coding), RFC 9113 §8.1/§8.2 (HTTP/2 malformed requests, field validity), OWASP WSTG 4.7.16 (Testing for HTTP Request Smuggling; accessed 2026-12-02); corpus: 7 writeup files (marker-gated; internal coverage ledger); rewritten, not imported; supplement 1 2026-12-15: aw-junaid/bug-bounty (methodology + smuggling cheatsheet; MIT; accessed 2026-12-15), diff-first, additions-only — CVE-2025-55315 (Kestrel) against the MSRC October 2025 advisory, CVE-2026-2332 (Jetty) against GHSA-355h-qmc2-wpwf, CVE-2025-58056 (Netty) against NVD, CVE-2025-4366 (Pingora) against GHSA-93c7-7xqw-w357 and the Cloudflare postmortem, h2c mechanics against Bishop Fox research; the source's Pingora fix gate (0.8.0) corrected to 0.5.0 per the advisory"
---

# HTTP Request Smuggling Methodology

Companion overview: [[request-smuggling]]. Tools are named in prose; the
tools vault owns their reference pages. Ecosystem-specific pivots
(per-proxy parser quirks, CDN-specific downgrade behavior, server
reserved-filename gadgets) live in the technology vault's units for those
products — this methodology owns the class-generic path to them.

**Scope discipline — read before probing.** Request smuggling is unique
in this vault: a confirmed desync poisons a connection that *other people's
traffic shares*, so careless testing corrupts real users' requests and can
steal real users' data. Treat every probe as potentially disruptive.

- Single-connection, low-volume probing. Confirm with the minimum number
  of requests; never loop a smuggling payload against production.
- **Always run the CL.TE test before the TE.CL test** (Phase 1) — a TE.CL
  timing probe against a CL.TE-vulnerable site poisons a shared socket.
- Prove the *mechanism* and stop. Do not run request-capture, response
  queue poisoning, or cache-poisoning attacks that harvest other users'
  requests or responses without explicit, separate written agreement —
  these cross into third-party data by construction.
- Use your own second connection as the "victim" wherever the proof
  allows it. Capturing a real user's request is a last resort, gated on
  authorization, and stops at the first byte that proves the capture.
- Smuggling toward internal/un-fronted services is a reachability claim;
  do not sweep internal ranges through a desync beyond what was agreed.

## 1. The request-smuggling model in one page

Two HTTP parsers share a reused connection and disagree about where your
request ends. The bytes one parser leaves unconsumed become the prefix of
the next request on that socket — a request that belongs to another user.
The finding is the proven parser discrepancy on a shared connection;
every consequence (control-bypass, capture, cache poisoning, token theft)
is a separate claim built on top of it. Work the chain in order: map the
proxy chain, prove a length disagreement exists (timing), prove you can
steer it (differential response), map what the re-framed bytes reach,
defeat the normalization, report the chain.

The length mechanisms the discrepancy rides on:

    Content-Length: N        explicit byte count
    Transfer-Encoding: chunked   self-terminating (hex-size chunks, 0 terminator)
    (neither present)        implicit zero-length body
    HTTP/2 frame length      explicit per-frame, summed — immune end-to-end

### Where the money is (triage priority)

| Rank | Position reached | Why it pays |
|---|---|---|
| 1 | Response queue poisoning — capture other users' responses | Session/credential theft, account takeover; works blind |
| 2 | Front-end control bypass (smuggled `GET /admin` behind an allowed path) | Reaches endpoints the edge was built to gate |
| 3 | Capture other users' requests (stored to a readable sink) | Harvests victims' cookies, tokens, request bodies |
| 4 | Web cache poisoning / deception via smuggled redirect | Persists an attacker response to many later users |
| 5 | Client-side desync (single-server site, browser-delivered) | Reaches sites with no proxy pair, including intranet |
| 6 | Reflected XSS / open-redirect upgrade with no victim interaction | Delivers a payload into the next user's response |

### Triage intake — answers that set the plan

Answer these before Phase 0; they decide which phases matter:

1. **Is there a proxy chain, and is it heterogeneous?** CDN / reverse
   proxy / load balancer / WAF in front of an origin = two parsers. A
   vendor appliance in front of a bespoke origin is the richest soil. A
   single origin with no front-end still has the browser-driven CL.0 path.
2. **HTTP/2 to the client, HTTP/1.1 upstream?** If the edge advertises
   HTTP/2 (ALPN in the TLS handshake) but the origin is HTTP/1.1, the
   downgrade vectors (Phase 3) are in play and are often the only ones
   that survive a modern WAF. End-to-end HTTP/2 is immune — confirm the
   upstream protocol before investing.
3. **How much request control do you have?** Full raw request (Burp
   Repeater, `Transfer-Encoding` reachable) enables classic CL.TE/TE.CL/
   TE.TE. Browser-only control (URL, body, `Referer`, tail of
   `Content-Type`) restricts you to CL.0 / client-side desync.
4. **What is already confirmed?** A timing anomaly (desync possible) vs a
   differential response (desync steerable) vs a captured response (full
   exploit) — sets the starting phase and the report grade.

## Phase 0 — Map the surface

Smuggling has no parameter lexicon; the surface is the *connection
topology* and the *endpoints that mishandle bodies*. Inventory those.

### 0.1 Fingerprint the proxy chain

- Read response headers for intermediaries: `Via`, `Server`, `X-Cache`,
  `X-Served-By`, `CF-Ray`, `X-Amz-Cf-Id`, `X-Varnish`, and any vendor
  signature. Each distinct hop is a candidate parser-discrepancy seam.
- Confirm connection reuse: send two requests on one keep-alive connection
  and verify both are answered. No reuse upstream removes most classic
  vectors (request tunnelling may still apply) — but the front-end usually
  reuses the back-end socket even when the client connection does not.
- Determine the client-facing protocol: if the server negotiates HTTP/2
  via ALPN, you must downgrade to test HTTP/1 classic vectors (switch the
  protocol in your intercepting proxy) and you gain the HTTP/2 vectors
  against an HTTP/1.1 upstream.

### 0.2 Find body-handling endpoints

For the CL.0 / client-side-desync branch, enumerate endpoints that answer
without draining the request body:

- Static-file paths (`/style.css`, `/favicon.ico`, images under a CDN).
- Server-level redirects (a path that 301/302s regardless of method).
- Endpoints that reject the method but still respond (`GET`-only routes
  hit with `POST`), and generic error pages.
- Reserved-filename paths on the server OS where relevant (a reserved
  device name on IIS has served as an early-response gadget).

### 0.3 First-15-minutes checklist

- Map every hop from headers; note HTTP/2-vs-HTTP/1.1 at client and (where
  inferable) upstream.
- Confirm back-end connection reuse.
- List body-less endpoints for the CL.0 branch.
- Run one CL.TE timing probe (Phase 1) at a safe endpoint.
- Decide raw-request vs browser-only control — it forks the whole method.

## Phase 1 — Confirm (timing, then differential response)

A confirmation must survive a reviewer asking "what else produced that
observation?" Smuggling confirmation has two tiers: a **timing** signal
that a desync is possible, then a **differential-response** proof that you
can steer it. Report-grade findings reach the second tier.

### 1.1 Timing probe — is a length disagreement present?

The probe makes one parser forward bytes the other then waits for,
producing a deliberate hang. Example shapes (raw HTTP/1.1; lay out exact
CRLFs in your proxy, and disable automatic `Content-Length` recalculation):

**CL.TE probe** — front-end counts `Content-Length: 4` and forwards only
`1\r\nA\r\n`, omitting the trailing `X`; the back-end reads chunk `1`
(data `A`), then blocks waiting for the next chunk's size line:

    POST / HTTP/1.1
    Host: example.com
    Transfer-Encoding: chunked
    Content-Length: 4

    1
    A
    X

**TE.CL probe** — front-end honors chunked, sees the `0` terminator, and
forwards a short request; the back-end counts `Content-Length: 6` and
blocks waiting for bytes that never arrive:

    POST / HTTP/1.1
    Host: example.com
    Transfer-Encoding: chunked
    Content-Length: 6

    0

    X

A timeout on the probe where the baseline request returns promptly = a
desync is possible. **Run the CL.TE probe first; only move to TE.CL if it
is clean** — the TE.CL timing test can poison a shared socket on a
CL.TE-vulnerable site and disrupt other users.

### 1.2 Decision table — read the timing signal

| Observed | Supports | Does not establish |
|---|---|---|
| CL.TE probe hangs, baseline is fast | Front-end CL / back-end TE length disagreement exists | That you can steer the smuggled prefix, or what it reaches |
| TE.CL probe hangs (after CL.TE clean) | Front-end TE / back-end CL disagreement exists | Same — possibility, not a steerable primitive |
| Neither hangs, chain is heterogeneous | Classic CL/TE parsing may be consistent | That TE.TE obfuscation, CL.0, or H2 vectors are absent |
| Browser-compatible request with oversized `Content-Length` hangs | The server waits for the promised body (a potential CSD vector) | Exploitability — some servers respond then parse; some close the socket |

A timing anomaly is a hypothesis, not a finding. Timeouts also come from
rate limiting, slow upstreams, and network loss — baseline every probe and
repeat before trusting the delta.

### 1.3 Differential-response confirmation — can you steer it?

Send an **attack request** that re-frames the next request, then send a
benign **normal request** on a *separate connection*; a smuggling-induced
change to the normal request's response is the proof. Classic CL.TE: the
front-end counts `Content-Length: 49` and forwards the whole body; the
back-end stops the first request at the `0` chunk terminator and reads
`GET /404 ...` as the next request, so the following normal request is
corrupted into a `404`:

    POST /search HTTP/1.1
    Host: example.com
    Content-Type: application/x-www-form-urlencoded
    Content-Length: 49
    Transfer-Encoding: chunked

    e
    q=smuggling&x=
    0

    GET /404 HTTP/1.1
    Foo: x

Normal request now returns **404** instead of **200** = confirmed,
steerable desync. Confirmation discipline:

- **Separate connections.** Attack and normal request must ride different
  connections — proving it on one connection proves nothing.
- **Same URL and parameter names** as a real request where possible; a
  front-end may route by path to a different back-end.
- **Immediately, and expect to retry.** The normal request races other
  traffic and a load balancer may route the pair to different back-ends;
  several attempts may be needed.
- **Watch for collateral.** If the interference hits a request that is not
  yours, you corrupted another user — stop and reassess authorization.

### 1.4 CL.0 / client-side-desync confirmation (browser-reachable)

Where control is browser-only, use a normal, *accurate* `Content-Length`
whose body carries a partial request, grouped with a follow-up on the same
connection. In an intercepting proxy, put both in a sequence group sent on
a single connection with `Connection: keep-alive`:

    POST /static/favicon.ico HTTP/1.1
    Host: example.com
    Content-Length: 34

    GET /hopefully404 HTTP/1.1
    Foo: bar

Follow-up `GET /` returning the smuggled prefix's response (a `404`)
instead of its own `200` confirms CL.0. For the browser-delivered client-
side desync, the equivalent is a cross-domain `fetch()` whose body carries
the prefix followed by a navigation that consumes the poisoned connection;
a `404` on the second Network-tab entry confirms it. Note the server must
not speak HTTP/2 to the client for the browser path (browsers prefer
HTTP/2, which cannot desync) — the exception is a victim behind an
HTTP/1.1-only forward proxy.

### 1.5 Claim ledger — evidence discipline

Record per claim: the exact attack and normal requests, the two
connections used, the before/after responses, the retry count, and the
alternative explanations ruled out. Use explicit states — observed,
inferred, not observed, not assessed. A hang alone is *desync possible*; a
steered response is *desync confirmed*; a captured third-party response is
*full exploit* (and gated on authorization). Never promote a timing
anomaly to a reported vulnerability without the differential step.

## Phase 2 — Map the capability (what the desync buys)

Classify what the re-framed bytes reach before writing impact. The same
desync primitive powers very different consequences.

### 2.1 Bypass front-end security controls

If the front-end enforces access control (blocks `/admin`, strips client
headers) but forwards whatever it considers one request, smuggle the
gated request as the prefix behind an allowed one:

    (smuggled) GET /admin HTTP/1.1

The back-end serves it because the control lived only at the edge. The
same path re-injects front-end-stripped trust headers (a
client-certificate or internal-auth header the edge would otherwise
overwrite) into the smuggled request.

### 2.2 Capture other users' requests  *(authorization-gated)*

Smuggle a request to a storage-and-echo function (a comment, profile
field, search-history entry) with the capturing parameter placed last and
an oversized `Content-Length`; the next user's request is appended to your
parameter and stored where you can read it. Capture stops at the first `&`
(it terminates the parameter). This harvests the victim's cookies and
headers — do not run it against real traffic without explicit agreement;
demonstrate with your own second connection as the victim.

### 2.3 Response queue poisoning  *(authorization-gated, highest impact)*

Smuggle a *complete, standalone* request so the back-end returns two
responses to one front-end request. The extra response sits in the queue
and the front-end's response-to-request mapping shifts by one: every
later user on that connection receives the response meant for the previous
request. Preconditions: back-end connection reuse, the smuggled request
gets its own distinct response, and neither server closes the connection.
Impact is account takeover via captured session tokens and broad
collateral breakage. It is **blind** — there is no in-band channel back to
your original request — which does not reduce its severity. This is the
single most damaging outcome; treat it as strictly gated.

### 2.4 Web cache poisoning and deception

- **Poisoning:** smuggle a request whose response is an attacker-chosen
  redirect, timed so the cache stores it against the URL of the following
  request (e.g. a shared `/static/include.js`); later users fetch the
  poisoned entry.
- **Deception:** smuggle a request for a victim's private page
  (`/account/messages`) so its response is cached under a static-looking
  URL (`/static/x.png`); then fetch that URL to read the victim's data.

### 2.5 Request tunnelling (works without back-end connection reuse)

Where the back-end does not reuse connections, a single request can still
elicit two responses — hiding a request from the front-end or leaking the
front-end's rewritten/internal headers into a reflected body. Over HTTP/2
the stream boundary gives a clear signal a second request was tunnelled; a
`HEAD`-based variant over-reads the back-end response non-blindly.

### 2.6 On-site redirect → open redirect → XSS

A `Host`-header-driven on-site redirect, smuggled, becomes an open
redirect (attacker-controlled `Location`); a smuggled header carrying a
reflected-XSS payload (e.g. in `User-Agent`) fires against the next user
with no interaction.

## Phase 3 — Bypass classes (parser-discrepancy evasion)

Each row is a defense and the parser disagreement that defeats it. The
durable question is whether two hops can be made to disagree about length
after every normalization.

### 3.1 Transfer-Encoding obfuscation (the TE.TE class)

Both hops support chunked; make one ignore the `Transfer-Encoding` header
while the other honors it. The header is spec-exact for one parser and
malformed-but-tolerated for the other:

| Obfuscation | Shape |
|---|---|
| Bad value, header kept | `Transfer-Encoding: xchunked` / `Transfer-Encoding: x` |
| Space before colon | `Transfer-Encoding : chunked` |
| Tab after colon | `Transfer-Encoding:[tab]chunked` |
| Leading space on the line | `[space]Transfer-Encoding: chunked` |
| Duplicate header | two `Transfer-Encoding` lines, one plain one obfuscated |
| Embedded newline (bare LF) | `X: X[\n]Transfer-Encoding: chunked` |
| Vertical-tab / unusual whitespace in the value | `Transfer-Encoding:[\x0b]chunked` |

There are effectively endless variants; the only requirement is that the
two hops split on it. The attack then proceeds as CL.TE or TE.CL depending
on which hop ignored the header.

### 3.2 HTTP/2 downgrade vectors (H2.CL, H2.TE, splitting)

Against an HTTP/2 front-end that downgrades to HTTP/1.1 upstream, the
HTTP/2 binary framing lets you smuggle headers a browser-level HTTP/1
parser would reject:

- **H2.CL** — inject a `content-length` smaller than the real HTTP/2
  message; the front-end frames by HTTP/2 length, the back-end trusts the
  injected `Content-Length`, and the remainder is read as a new request.
- **H2.TE** — inject `transfer-encoding: chunked`; the spec says the
  front-end should strip it or block the request, but a non-conforming
  front-end downgrades it to a chunked-capable back-end and desyncs.
- **CRLF / request splitting** — HTTP/2 header values carry explicit
  lengths, so a `\r\n` inside a value is data to the front-end but a real
  delimiter after downgrade. A value like
  `foo: bar\r\n\r\nGET /admin HTTP/1.1\r\nHost: example.com` splits one
  HTTP/2 request into two HTTP/1 requests (and works with `GET`, unlike
  body-based splits). Pseudo-header abuse (duplicate `:path`, a full
  request line in `:method`, an attacker prefix in `:scheme`) is the same
  idea on the request line.

### 3.3 Body-less desync and WAF evasion (CL.0 / 0.CL)

- **CL.0** — the back-end ignores `Content-Length` (treats the body as
  empty) on a body-less endpoint while the front-end honors it; the "body"
  becomes the next request. CL.0 is preferred over TE.CL for evasion
  because it uses a perfectly normal `Content-Length` and is much less
  likely to be blocked by a WAF scanning for chunked tricks. Switching the
  method (e.g. to `OPTIONS`) can slip past a front-end that rejects a body
  on `GET`.
- **0.CL** — the front-end ignores `Content-Length`, the back-end honors
  it. Long regarded as unexploitable because it deadlocks (the back-end
  waits for a body the front-end withheld). It is broken open with an
  **early-response gadget** — an endpoint that answers before the body
  arrives and leaves the connection open (a server-level redirect, or a
  reserved-filename path on some servers) — and then weaponized by a
  **double desync** that converts the 0.CL into a CL.0 carrying a
  controllable prefix. This is live 2025 technique, not archaeology.
- **Expect-based trigger** — a valid or lightly obfuscated
  `Expect: 100-continue` header (e.g. `Expect: y 100-continue`) induces
  0.CL on many reverse proxies that mishandle the continue handshake; a
  current, broadly applicable surface.

### 3.4 Parser-discrepancy hunting (the general method)

The modern approach generalizes all the above: send header permutations
and classify each as **V-H** (visible to the front-end, hidden from the
back-end) or **H-V** (the reverse), comparing responses — the status codes
need not match any pattern, only *differ*. Candidate discrepancies include
`\n`-only line terminators (which a recipient may accept per RFC 9112),
leading-space header names, and duplicated `Host` with an invalid value.
Each confirmed discrepancy is a length-mechanism you can try to desync on.

## Phase 4 — Report

### 4.1 Impact framing

Report the position, not the payload. State what the re-framed bytes
reached: the gated endpoint served, the user request captured, the session
token stolen via response queue poisoning, the cache entry poisoned. State
impact as a chain, not a severity row: **caller prerequisites → violated
boundary (the proven parser discrepancy) → affected resource → demonstrated
consequence → unverified dependencies.** A report that says "two servers
parse length differently" undersells a finding that says "an
unauthenticated attacker captures any concurrent user's session cookie".
Note the response channel is not the consequence — response queue poisoning
is blind and still critical.

Illustrative chains (format, not a scoring table):

- unauthenticated attacker → confirmed CL.TE desync → smuggled
  `GET /admin` served by back-end → front-end access control bypassed →
  critical if the admin surface is sensitive (verify what it exposes)
- unauthenticated attacker → response queue poisoning on a reused
  back-end connection → concurrent users' responses captured → session
  tokens disclosed → account takeover (demonstrate with a test identity)
- attacker-controlled web page → client-side desync on a single-server
  site → victim browser poisons its own connection → request smuggled to
  an IP-restricted internal path → high, scoped to what that path reaches

Pre-empt two triage discounts in the report text. "It's just a timeout" —
answer by attaching the differential-response proof that the prefix is
*steerable*, not merely that a parser waited. "No response came back, so
no impact" — answer that response queue poisoning and blind capture are
impactful precisely because they act on *other users'* connections, not
the attacker's.

### 4.2 Evidence to capture

- The exact attack request and normal request, byte-for-byte, with CRLFs
  explicit (chunked payloads are whitespace-sensitive).
- The two connections used, and the before/after responses proving the
  differential (status-code change, captured content, or redirected
  `Location`).
- The proxy-chain fingerprint and the client/upstream protocol, so the
  triager can reproduce the topology.
- Retry count and timing, acknowledging the race.
- For gated outcomes (capture, RQP, cache), evidence produced against a
  *test identity / your own second connection*, never harvested production
  data.

### 4.3 Remediation (report-grade)

The durable fix is architectural — you cannot filter your way out at the
application layer.

**Design A — HTTP/2 upstream, end-to-end.** Speak HTTP/2 from the
front-end to the back-end (not just to the client). HTTP/2's binary
framing has a single, unambiguous length per message, so no parser
discrepancy is possible. Disabling client-facing HTTP/1 is *not* required;
the fix is the upstream hop. Downgrading HTTP/2 to HTTP/1.1 upstream
provides minimal benefit and adds a length mechanism — avoid it.

**Design B — if HTTP/1.1 upstream is unavoidable.** Normalize ambiguous
requests at the front-end and reject any that remain ambiguous at the
back-end, closing the TCP connection on a parse exception rather than
reusing a poisoned socket. Specifically: never forward a request carrying
both `Content-Length` and `Transfer-Encoding`; reject obfuscated
`Transfer-Encoding`; reject a request body on `GET`, `HEAD`, and
`OPTIONS`; and **never assume a request has no body** — the implicit-zero
assumption is the root cause of CL.0 and client-side desync. If downgrading
from HTTP/2, re-validate the rewritten HTTP/1.1 request (reject newlines in
header values, colons in header names, spaces in the method). Disabling
upstream connection reuse mitigates some attacks (not request tunnelling)
at a performance cost. Do not rely on a WAF as equivalent to any of this.

### 4.4 Configuration pair (illustrative)

Request smuggling is a transport contract, not an application snippet, so
the "code" pair is a deployment posture. Schematically:

    # VULNERABLE — HTTP/2 edge, HTTP/1.1 downgrade upstream, reused sockets,
    # permissive header parsing, no ambiguous-request rejection.
    client --HTTP/2--> [edge/CDN] --HTTP/1.1 (downgrade, keep-alive pool)--> [origin]
       edge trusts a request the origin re-frames differently -> desync

    # SECURE (Design A) — HTTP/2 preserved to the origin; single length
    # mechanism end-to-end; no downgrade.
    client --HTTP/2--> [edge/CDN] --HTTP/2--> [origin]

    # SECURE (Design B) — HTTP/1.1 upstream, but ambiguity is terminal:
    #   reject (Content-Length AND Transfer-Encoding) together
    #   reject obfuscated Transfer-Encoding
    #   reject body on GET/HEAD/OPTIONS; never assume implicit-zero body
    #   on any parse exception: close the connection, do not reuse the socket

Acceptance criteria: both hops agree on every request's length; a request
with conflicting or obfuscated length headers is rejected, not forwarded;
a parse exception closes rather than reuses the connection; the upstream
protocol and connection-reuse posture are documented; and the patched
chain passes a re-scan with the detection tooling below.

## Appendix — tool mapping (tools vault owns the pages)

- **Burp Repeater (single-connection groups)** — the manual confirmation
  instrument: send an attack and normal request as a sequence group on one
  connection (or separate connections), with automatic `Content-Length`
  recalculation disabled so chunked payloads stay byte-exact.
- **HTTP Request Smuggler (Burp extension)** — automates parser-discrepancy
  scanning (V-H / H-V classification), timing probes, and the classic
  CL.TE/TE.CL/CL.0 detection; the default discovery instrument.
- **Turbo Intruder** — scripts the high-rate, connection-controlled request
  sequences desync confirmation and offset-finding need.
- **Smuggler (standalone script)** — mutation-based CL/TE probe generator
  for environments outside Burp.
- **Burp Inspector / protocol switch** — forces HTTP/1 vs HTTP/2 to test
  the downgrade vectors against an HTTP/2-advertising edge.
- **Browser DevTools (Connection ID column, Preserve log)** — required to
  build and confirm client-side-desync proofs, which live in the browser's
  own connection pool.

## References

- PortSwigger Web Security Academy — HTTP request smuggling: overview,
  Finding, Advanced request smuggling, HTTP/2-exclusive vectors, Response
  queue poisoning, Request tunnelling, Browser-powered desync, Client-side
  desync, CL.0 (accessed 2026-12-02).
- PortSwigger Research — "HTTP Desync Attacks: Request Smuggling Reborn"
  (2019), "HTTP/2: The Sequel is Always Worse" (2021), "Browser-Powered
  Desync Attacks" (2022), "HTTP/1.1 Must Die: The Desync Endgame" (2025)
  (accessed 2026-12-02).
- RFC 9112 §6 (message body length), §7 (chunked transfer coding); RFC
  9113 §8.1–§8.2 (HTTP/2 message exchanges, malformed requests) (accessed
  2026-12-02).
- OWASP Web Security Testing Guide 4.7.16 — Testing for HTTP Request
  Smuggling (accessed 2026-12-02).

## Supplement (2026-12-15) — aw-junaid reference sweep

Source: aw-junaid/bug-bounty (methodology + smuggling cheatsheet;
MIT; accessed 2026-12-15); additions verified against primary
advisories. Diff verdict: the pair's core — CL.TE/TE.CL timing and
GPOST-style differentials, the TE.TE obfuscation set, CL.0 body-less
desync, H2 downgrade vectors, response-queue poisoning, cache
poisoning, and the Burp workflow — is Phase 1–3 territory this file
already owns. What survived verification is one new desync surface,
one new early-answer gadget, and one new seam:

- **Chunk-extension desyncs (new 3.4 surface).** Chunk extensions
  are part of the length mechanism: RFC 9112 grammar makes chunk-ext
  a token or quoted-string, and parsers diverge on control
  characters inside them — the `\n`-only terminator candidate in 3.4
  gains its highest-yield home. Extend the discrepancy battery with
  chunk-ext permutations: a lone `\n` after the chunk size
  (`2;\nxx…`), and a quoted-string extension containing `\r\n`.
  Verified instances, each a different divergence:
  - **ASP.NET Core Kestrel** — CVE-2025-55315: the chunk-extension
    parser searched only for `\r`, so a lone `\n` stayed inside the
    extension while front-end proxies treated it as the chunk-size
    line terminator — the EXT/TERM disagreement; fixed in the
    October 2025 .NET security updates.
  - **Netty** — CVE-2025-58056 (4.1.124.Final and
    4.2.0.Alpha3–4.2.4.Final; fixed 4.1.125.Final / 4.2.5.Final):
    the mirror image — Netty accepted a lone LF as the chunk-size
    line terminator, desyncing only behind a proxy that treats the
    same LF as extension content.
  - **Jetty** — CVE-2026-2332 (9.4.0–12.1.6 across the release
    lines; fixed 12.1.7 / 12.0.33 / 11.0.29 / 10.0.28 / 9.4.60):
    chunk-header parsing terminated at `\r\n` inside a quoted-string
    extension value instead of rejecting it, so an unclosed quote
    swallows arbitrary framing bytes.
- **Cache-hit body-drain skips (new CL.0-family gadget, 3.3).** Any
  component that answers without consuming the request body is an
  early-answer gadget — cache layers included, which the
  body-less-endpoint list in 0.2 does not surface. Pingora with
  caching enabled (CVE-2025-4366, fixed 0.5.0): on a cache hit the
  response went downstream while the unread body stayed in the
  HTTP/1.1 connection, so a spec-compliant GET-with-body poisoned
  the next request's headers and URL on the reused connection. The
  audit question generalizes to every cache and early-answer
  component: does this path drain the body before the connection is
  reused?
- **h2c upgrade smuggling (new seam for 0.1 and Phase 3).** A third
  desync boundary beyond header-length ambiguity: an edge that
  forwards the client's `Upgrade: h2c` / `Connection: Upgrade`
  headers to an h2c-capable origin instead of terminating HTTP/2
  itself becomes, after the origin's `101 Switching Protocols`, an
  unmanaged TCP tunnel — subsequent HTTP/2 frames multiplex straight
  to the origin, past every proxy rule (the inverse of Design A:
  protocol termination abandoned mid-chain). Fingerprint the seam
  with an Upgrade-bearing request that draws a 101 through the edge;
  h2csmuggler (Bishop Fox) drives the post-upgrade requests at
  internal paths and brute-forces origins the edge would deny.

All three anchor into the 4.3 designs: chunk-ext anomalies are
parse exceptions (close, do not reuse), body-drain skips violate
the never-assume-empty-body rule, and h2c survival means the edge is
forwarding hop-by-hop headers it must strip.
