---
class: request-smuggling
kind: overview
audience: offensive-security
family: request-forgery
aliases: [HTTP request smuggling, HTTP desync, request desynchronization, desync attack]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (Request smuggling — finding, advanced, HTTP/2 vectors, response queue poisoning, browser-powered/client-side desync, CL.0; accessed 2026-12-02), PortSwigger Research (HTTP Desync Attacks 2019, HTTP/2: The Sequel is Always Worse 2021, Browser-Powered Desync Attacks 2022, HTTP/1.1 Must Die 2025; accessed 2026-12-02), RFC 9112 §6 (HTTP/1.1 message body length), RFC 9113 §8 (HTTP/2 malformed-message rules); corpus: 7 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# HTTP request smuggling

> The bug that lives in the gap between two parsers: one server thinks your request ended here, the next thinks it ended there, and everything in between becomes the opening bytes of somebody else's request.

## What it is

Request smuggling is a message-boundary disagreement between two HTTP
processors that share a reused connection. A front-end (a load balancer,
reverse proxy, or CDN) forwards traffic to a back-end over a connection
it keeps alive across many requests; the two servers must agree, byte for
byte, on where each request ends and the next begins. When an attacker
sends a request those two parsers delimit *differently*, the tail the
front-end considers "still your request" is read by the back-end as the
head of the next one — and the next one belongs to whoever's traffic
arrives next on that socket. The finding is the parser discrepancy on a
shared connection, not any single request in isolation.

Be precise about what is and is not the finding. A request that one
server rejects as malformed is not smuggling — rejection is the safe
outcome; smuggling needs the two parsers to *both accept* the request and
*disagree* about its length. A request that is merely unusual but
delimited identically by both parsers is not smuggling either. And an
HTTP response that looks wrong is a symptom to attribute, not a finding:
the defining event is one request's bytes being re-framed as the start of
another, demonstrated on the wire. The downstream consequences —
control-bypass, request capture, cache poisoning, session theft — are
real and serious, but each is a separate claim evidenced on top of the
proven desync, never assumed from it.

HTTP/1.1 is the ground the class grows in because its request boundaries
are weak by design: requests are concatenated on the socket with no
delimiter, and the protocol offers more than one way to state a body's
length — a `Content-Length` byte count, `Transfer-Encoding: chunked`
self-termination, and the *implicit* zero-length body of a request that
carries neither. The spec resolves the two-header conflict (if both are
present, honor `Transfer-Encoding` and ignore `Content-Length`), but that
rule only binds a server that follows it, and a proxy chain is only as
consistent as its *least* conforming hop. The taxonomy names which parser
believed which mechanism: **CL.TE** (front-end honors `Content-Length`,
back-end honors `Transfer-Encoding`), **TE.CL** (the reverse), **TE.TE**
(both support chunked but one is induced to ignore it via an obfuscated
header), and the body-less variants **CL.0** (back-end ignores a
`Content-Length` the front-end honored) and **0.CL** (front-end ignores a
`Content-Length` the back-end honored).

The operator takeaway: smuggling converts a parser's good faith into a
cross-request write primitive. You are not attacking an endpoint — you
are attacking the seam between two servers, and the payoff is the ability
to prepend bytes to a stranger's request or steal the response to it.
Judge every desync by what the re-framed bytes were evidenced to reach,
not by the cleverness of the request that produced them.

## The anatomy that matters on an engagement

Every desync flows through the same structure, and each link is a place
where the disagreement — and the defense — lives:

    client request (ambiguous length: CL vs TE vs implicit-0 vs H2 frame)
        -> front-end parse    (decides where the request ends — parser A)
        -> rewrite / downgrade (HTTP/2 flattened to HTTP/1.1; headers normalized)
        -> reused back-end connection  (the shared socket — the crime scene)
        -> back-end parse     (decides where the request ends — parser B)
        -> request boundary    (A and B disagree -> prefix leaks into next request)

Four structural properties drive most findings:

- **Two parsers, one wire, and no delimiter between requests.** The whole
  class is a parser-discrepancy class. The front-end's length decision
  and the back-end's length decision are made by different code bases with
  different tolerance for malformed input (a space before the colon, a
  duplicated header, an `\n`-only line ending, a chunk-extension). Every
  byte the two disagree about is smuggling surface. This is why a desync
  is "found" by comparing two servers' behavior, never by reading one.
- **The connection is reused, so the victim is the next request, not
  yours.** A desync is only exploitable because the poisoned socket
  carries other traffic afterward. That makes the class inherently
  multi-user: the bytes you leave behind attach to whoever the proxy
  pools onto that connection next. It is also what makes careless testing
  destructive — a probe that poisons a production back-end socket corrupts
  real users' requests.
- **HTTP/2 end-to-end is immune; downgrading reintroduces the flaw.**
  HTTP/2 frames each message with an explicit length and has exactly one
  length mechanism, so a pure HTTP/2 hop cannot desync. The danger is a
  front-end that speaks HTTP/2 to the client but *downgrades* to HTTP/1.1
  for an older back-end: the HTTP/2 binary format can carry a
  `content-length`, a `transfer-encoding`, or a CRLF inside a header value
  that the downgrade flattens into a second request. Downgrading adds a
  fourth length mechanism to the pile rather than removing any.
- **A request need not be malformed to desync.** The browser-reachable
  variants (CL.0, client-side desync) use a perfectly ordinary
  `Content-Length` and no chunked trickery at all — they exploit servers
  that ignore the body on endpoints that "can't have one" (static files,
  redirects, error pages). Because such a request is one a browser will
  willingly send, the attacker can make a *victim's own browser* poison
  its connection to a single-server site that has no proxy pair at all.

## Where you'll meet it

- **Any proxy-fronted origin** — the classic shape. A CDN, reverse proxy,
  API gateway, WAF, or load balancer in front of one or more origin
  servers is two parsers on a reused connection by definition. The more
  heterogeneous the chain (vendor appliance in front of a bespoke origin),
  the likelier their length-parsing disagrees.
- **HTTP/2 front-ends over HTTP/1.1 back-ends** — the dominant modern
  surface. Anything that terminates HTTP/2 at the edge and re-emits
  HTTP/1.1 upstream (most CDNs, many ingress controllers) is a downgrade
  point. Product-CVE homes cluster here: an HTTP/2 downgrade desync in
  Netty behind Netflix's Zuul gateway was the archetypal H2.CL case, and
  AWS Application Load Balancer's acceptance of a downgraded
  `Transfer-Encoding` was the archetypal H2.TE case.
- **Single-server sites, via the browser** — client-side desync needs no
  front-end/back-end pair. A lone origin (or an origin behind an
  HTTP/1.1-only forward proxy) that mishandles the body on a body-less
  endpoint can be desynced by a malicious third-party web page that drives
  the victim's browser, reaching even intranet and IP-restricted sites the
  attacker cannot address directly.
- **Endpoints that "can't have a body"** — static-file handlers,
  server-level redirects, reserved-filename paths, and generic error
  responses are the CL.0/0.CL homes, because their code answers and moves
  on without draining the request body off the socket.
- **Expect/100-continue paths** — reverse proxies handle
  `Expect: 100-continue` inconsistently; a valid or lightly obfuscated
  `Expect` header has been a reliable 0.CL trigger across multiple CDNs,
  making it a current, live surface rather than archaeology.

## Five facts that change how you test

- **Order your probes: CL.TE before TE.CL.** If a site is CL.TE-vulnerable
  and you fire a TE.CL timing probe at it, you can poison a shared
  back-end socket and corrupt a real user's request. Run the gentler test
  first and only escalate if it comes back clean — this is a safety rule,
  not just an efficiency one.
- **Timing confirms a desync is *possible*; a differential response
  confirms it *happened*.** A deliberate timeout proves one parser is
  waiting for bytes the other already forwarded; it does not prove you can
  steer the outcome. The report-grade proof is a follow-up request on a
  *separate* connection returning the response your smuggled prefix
  dictated (classically a `404` where a `200` belonged).
- **The RFC tie-breaker is widely disobeyed.** "Both headers present →
  ignore `Content-Length`" is the rule, but servers that don't support
  chunked requests, or that mis-handle an obfuscated `Transfer-Encoding`,
  break it constantly — which is the entire TE.TE class. Never assume a
  server honors the precedence rule; probe it.
- **A desync can be blind and still critical.** Response queue poisoning
  shifts the whole front-end's response-to-request mapping by one, so
  every subsequent user on that connection is handed someone else's
  response — session tokens included — with no in-band channel back to the
  attacker's original request. "No response came back" is not "no impact".
- **The fix is architectural, not a line of code.** You cannot regex your
  way out of this class at the application layer; the durable remediation
  is HTTP/2 upstream end-to-end (or, failing that, strict normalization at
  the front-end plus ambiguous-request rejection at the back-end). Frame
  the report around the chain, not an input filter.

## Where to go next

The full hunting method — mapping the proxy chain, timing-probe then
differential-response confirmation, the escalation branches into
control-bypass, request capture, response queue poisoning and cache
attacks, the obfuscation and downgrade bypass classes, and the
browser-driven client-side variant — is in
[[request-smuggling-bug-bounty|request-smuggling methodology]].
