---
class: ssrf
kind: bug-bounty-methodology
audience: ai-agent
version: 1.4
last-refresh: "2026-12-15"
source: "authored to vault conventions; facts verified against upstream sources 2026-11-28; v1.1 additions imported from owner-supplied methodology (Danish original, 2026-11-28; English rewrite, additions-only); v1.2: external technical review applied (2026-11-28); v1.2.1: reviewer fact-check refinements; v1.3: ECS container-credential and renderer branches (additions-only, 2026-11-28); supplement 1 2026-12-15: Alibaba/Azure/AWS metadata completions, NO_PROXY egress bypass, SAML and EspoCRM product homes, FFmpeg-HLS surface, ssrf_proxy — rewritten from aw-junaid/bug-bounty methodology (MIT; accessed 2026-12-15; facts verified against primary advisories), additions-only"
provenance: "upstream: PortSwigger Web Security Academy (SSRF, Blind SSRF; accessed 2026-11-28), AWS EC2 User Guide (IMDSv2; accessed 2026-11-28), YesWeHack SSRF guide (GCP/Azure metadata endpoint forms; accessed 2026-11-28); corpus: 26 writeup files (marker-gated; internal coverage ledger); v1.1: owner methodology import (credential forwarding, authority gap, severity rubric, triage intake, scope discipline); v1.2: external review — evidence discipline, secure-example redesign, trigger/observability taxonomy fix; v1.2.1: fact-check pass — definition narrowed to the destination-policy failure, terminology refined; v1.3: container-credential family, ECS agent introspection, renderer confused-deputy model, scheme-availability matrix, filter resolver-shape bypasses, and downgrade pre-emption added — sources: AWS SDK Reference (container credentials endpoint), AWS security bulletin AWS-2025-018 (ECS agent introspection), AWS ECS Developer Guide (task metadata endpoints v2/v4), Latacora (ECS on EC2 IMDS hardening), Black Hills InfoSec (PDF-generator SSRF hunting), pdf4.dev (HTML-to-PDF SSRF), Chrome DevTools documentation (remote debugging); all accessed 2026-11-28); supplement 1 2026-12-15: aw-junaid/bug-bounty (methodology + SSRF cheatsheet; MIT; accessed 2026-12-15), diff-first, additions-only — Alibaba ECS metadata and Azure managed-identity facts verified against vendor docs, CVE-2024-21893 against NVD/CISA KEV, CVE-2025-62718 plus its patch-bypass follow-up against GitHub advisories GHSA-3p68-rc4w-qgx5/GHSA-pmwg-cvhr-8vh7, CVE-2026-33534 against GHSA-h7gx-8gwv-7g73, ssrf_proxy against the bcoles repo"
---

# Server-Side Request Forgery (SSRF) Methodology

Companion overview: [[ssrf]]. Tools are named in prose; the tools vault
owns their reference pages. Ecosystem-specific pivots (redis protocol
attacks, docker daemon surfaces, cloud-provider post-credential
chains) live in the corresponding units of the technology vault — this
methodology owns the class-generic path to them.

## 1. The SSRF model in one page

The caller influences the request; a server-side component makes it
from a network position — and possibly with an identity — the caller
does not have. An outbound request alone is not a vulnerability. The
finding is the destination-policy failure — a destination outside
what the feature was meant to allow; identity and data consequences
are separate claims, each evidenced on its own. Work the chain in order:
find the fetch, confirm the fetch, map the capability, defeat the
filter, spend the position, report the position.

### Where the money is (triage priority)

1. Cloud metadata endpoints (credentials, instance identity).
2. Internal-only admin panels bound to loopback — auth bypass by origin.
3. Scheme reach (`file://`, `gopher://`) — local file read, request forging.
4. Internal port sweep — a second, unaddressable bug to chain.
5. Blind-only reach with response discard — still delivers payloads.

### Triage intake — four answers that set the plan

Answer these before Phase 0; they decide which phases matter:

1. **Trigger path × observability.** Trigger: direct (a parameter
   you set is fetched) or indirect (the fetch happens inside another
   feature — PDF generation, image processing, XML parsing).
   Observability: full body, partial (status, headers, error wording,
   or a derived artifact), or nothing in-band. The axes combine: a
   renderer can be indirect and still surface fetched content; a
   direct parameter can be blind.
2. **How much HTTP control?** GET-only, or method / headers / body
   control? Method and header control unlock IMDSv2 and forged
   internal POSTs (4.3).
3. **Where does the application run?** AWS / Azure / GCP /
   Kubernetes / on-premises / unknown — decides the metadata branch
   (4.2).
4. **What is already confirmed?** External fetch / localhost reach /
   internal IP reach / readable internal responses — sets the
   starting phase.

### Scope discipline (applies to every phase)

- Single-request, low-volume probing; no internal sweeps beyond what
  the customer agreed to.
- Read-only endpoints first; state-changing internal functions only
  after separate agreement.
- Demonstrate credential and token exposure with test identities —
  never pull production secrets just to prove a point.
- Use files created for the test when exercising `file://` reach.

## Phase 0 — Find the fetch

### 0.1 URL-shaped parameters

Intercept every request that carries a URL or a URL fragment. Parameter
name lexicon to flag in a param inventory:

    url uri link href source dest target path fetch load next
    image img site page callback continue return redirect feed
    web_hook webhook hook site_url endpoint domain host proxy

Control granularity matters — classify each candidate:

- **Full URL** (`https://example.com/a`): you control scheme, host,
  port, path — full SSRF potential.
- **Partial URL** (hostname or path fragment only): the application
  assembles the rest; exploitability is bounded by what it prepends.
  Hostname-only inputs are still sweepable; path-only inputs are
  usually just path traversal territory, not SSRF.

### 0.2 URLs inside data formats and features that fetch

- XML bodies and documents — an external entity is a server-side
  fetch (XXE/SSRF overlap; see the xxe unit in this vault).
- JSON request fields holding URLs — same lexicon as 0.1.
- Webhook/callback configuration UIs — stored, event-driven,
  re-fetched later; test the stored value, not just the form.
- Import-by-URL features: repository, feed, contact, avatar, media.
  Media ingestion deserves special attention — remote-source
  processors frequently reach local files through the same code path.
- PDF/report generation, link previews, screenshot services —
  renderer-grade fetch semantics plus local file reach.
- Analytics plumbing that processes the `Referer` header — put a
  canary URL in `Referer` on every target that runs tracker software.

### 0.3 Products that fetch by design

If the target is a known product with a URL-fetch feature, grep its
advisory history for SSRF before testing generically — a named CVE
with a version gate is a faster, report-grade path. Typical homes:
request-bin utilities, file previewers, document converters,
feed readers, translation/preview proxies.

### 0.4 First 15 minutes checklist

- Inventory all URL-shaped parameters across the attack surface.
- Classify control granularity per candidate (full/partial).
- Check webhook settings, import features, and PDF/preview endpoints.
- Drop a canary (Phase 1) into every candidate in one pass.
- Fingerprint the product for known SSRF CVEs.

## Phase 1 — Confirm with a canary

### 1.1 OAST canary

Generate an out-of-band canary domain (Burp Collaborator, or a
standalone OAST service such as Interactsh) and inject it into every
candidate from Phase 0, in every position the URL appears: parameter
value, `Referer`, XML entity, JSON field, webhook config.

    stockApi=https://CANARY.oast.example/

### 1.2 Decision table

Interpret the interaction log:

- **DNS + HTTP interaction** — establishes: an outbound HTTP request
  occurred and your name was resolved on the path. Not yet
  established: that the vulnerable feature (rather than a scanner,
  proxy, or integration) made it, or that the destination was
  unauthorized. The connecting IP you observe is the source of that
  connection; attributing it to the originating workload takes
  correlation.
- **DNS-only interaction** — establishes: a resolution occurred
  somewhere in the path. Alternatives, none established over the
  other: the fetch was attempted and blocked (DNS allowed, HTTP
  egress filtered), or the feature validates URLs by resolving them
  and never fetches. Either way the code path runs — internal-only
  destinations may still work.
- **No interaction** — none was observed in the test window: dead
  surface, firewalled egress, or a transformed value. An absent
  callback is not a clean bill of health for the surface.

Distinguishing server-side from client-side fetching: use a canary
domain in a context no browser JavaScript touches (webhook config,
XML entity, server-side stock API), and check that the interaction
arrives without any client action. A request fired by the victim's
browser is a client-side issue, not this class.

### 1.3 No-OAST fallback

Plain listener canary when OAST interactions are blocked but direct
HTTP works:

    # attacker box — serve and log
    nc -lvnp 80
    # or: python3 -m http.server 80

Point the candidate at `http://ATTACKER_IP/`. Use a path unique per
candidate so one log line identifies the fetch site.

### 1.4 Claim ledger — evidence discipline for every claim

The five-level ladder in 4.3 (reach, protocol, authentication,
authorization, read-write) applies to every claim, not just internal
services. Review and summarize evidence without silently promoting an
inference to a finding:

| Observed | Supports | Does not establish |
|---|---|---|
| An isolated DNS event | The name was resolved somewhere in the path | That the feature made an HTTP request, or that egress is blocked |
| A correlated HTTP event from a feature built to call out | The feature caused an outbound request | That the destination was unauthorized, or that private services are reachable |
| Response content from an approved, non-sensitive fixture | The caller obtained that content through the feature | That other data is obtainable, or that privileged actions are possible |
| A synthetic credential arriving at an unintended destination | That credential was attached and disclosed in the observed flow | That production uses the same credential policy, or that the credential is privileged |

Record per claim: artifact ID, execution context, observation window,
alternative explanations, limits. Use explicit states — observed,
inferred, not observed, not assessed. A missing artifact is never a
finding, and never a clean bill of health.

Two contrasting lessons that recur: an isolated callback with weak
attribution is an attribution problem — not yet a vulnerability; a
well-correlated callback from a feature whose job is calling out
(webhooks, trackers) may be no vulnerability at all, because the
outbound request was authorized by design.

## Phase 2 — Map the capability

### 2.1 Full vs blind

- Response body returned in the application's answer = **full SSRF**
  — you can read internal content; go straight to reading targets.
- Partial visibility is the common middle — status codes, headers,
  error wording, timing, or a derived artifact (rendered PDF, resized
  image, parsed excerpt) leak response metadata without the body.
  Enumerate the partial channels before calling a case blind.
- Response discarded = **blind** — probe with differentials instead:
  connection refused (fast, distinct error) vs filtered (timeout)
  vs open port (slow or different error) leaks a port map. Error
  message wording often leaks the fetch outcome even when the body
  does not.

### 2.2 Scheme matrix

Probe scheme support on a confirmed fetch (behavior is fetcher-
specific, never assume):

    http://127.0.0.1/          control probe — plain HTTP baseline
    file:///etc/hostname       local file read (Java, libcurl-based)
    gopher://127.0.0.1:6379/_* request forging (see 4.3)
    dict://127.0.0.1:6379/info line-oriented service reach
    ftp://example.com/          file-transfer reach (client-dependent)

- `file://` reach upgrades the SSRF to local file disclosure.
- `gopher://` reach lets you forge a complete request — method,
  headers, body — against any internal TCP service. This is the
  mechanism that turns "can reach redis" into "can command redis".
- Scheme-filtering middleware rejects known-bad scheme names; test
  case variation, and remember the two-parser seam: the filter may
  decode the URL differently than the client that fetches it.

Scheme availability is fetch-stack-specific — probe it, and know
the stack before investing in `gopher://` chains. curl-family
clients speak gopher natively; WHATWG-conforming stacks (browser
fetch, Node's undici) restrict requests to the http/https/data
family and will not issue gopher; Python requests/httpx support is
undocumented — treat as absent until probed. Where gopher is
unavailable, CRLF injection in the URL path (4.3) remains the
line-protocol delivery mechanism.

### 2.3 Loopback forms

When `localhost`/`127.0.0.1` is filtered, the loopback interface
itself is still the destination — alternate encodings of the same
address:

    localhost            127.0.0.1          127.1
    0177.0.0.1 (octal)   2130706433 (decimal)
    0x7f000001 (hex)     [::1] (IPv6 loopback)
    [::ffff:127.0.0.1]   (IPv4-mapped)
    0.0.0.0 / [::]       (any / unspecified — commonly treated as
                          loopback by connecting stacks; a category,
                          not a guarantee)

### 2.4 Internal port sweep

With a confirmed fetch, sweep high-value internal ranges by response
differential (status, timing, error wording). Targets that pay off:
admin panels and dev consoles on high ports, databases and caches on
their default ports, management interfaces of adjacent appliances.
No general-purpose port scanner operates through an SSRF channel —
script the sweep as repeated requests and diff the responses.

Adjudicate port states honestly: a timeout is not proof of an open
port — firewalling, routing, and the application's own timeout
settings all produce the same silence; treat "open" as a hypothesis
until a second signal (distinct error wording, timing pattern, echoed
banner) confirms it. Resource-heavy destinations also make any SSRF a
potential resource-exhaustion primitive — note it in the report, do
not exercise it.

### 2.5 Renderer-grade fetchers — fingerprint, then steer

PDF/report generators, link previewers, and screenshot services are
fetch-and-render pipelines: the renderer is a second fetcher with
browser semantics — a confused deputy issuing requests from the
host's network position while executing content you influenced.
Fingerprint before investing in engine quirks:

- **Engine identity.** The generated document's producer/creator
  metadata names the engine and version (headless Chromium,
  wkhtmltopdf, WeasyPrint-class template engines); the outbound
  User-Agent on a fetched URL corroborates.
- **`file://` semantics.** A renderer honoring `file://` reads local
  files, and the read bypasses egress filtering by construction: a
  `file://` load is served from the local filesystem and never emits
  a packet, so no-internet subnets and egress firewalls do not touch
  it. `file:///proc/self/environ` additionally leaks the process
  environment — on container platforms, the credential endpoint path
  lives there (4.2.1).

Engine-specific branches:

- **Chromium family** — JavaScript execution makes the renderer an
  in-page agent: after the submitted URL passes validation, attacker
  JS navigates (`window.location`) or embeds `<iframe>`/`<img>`
  elements pointing at loopback, link-local, and internal targets
  the submitted URL never named. Also probe for a DevTools endpoint
  on the renderer host (`/json/version`, `/json/list`) — headless
  Chrome at 136 and above ignores the remote-debugging switch
  against the default data directory, narrowing this surface.
- **wkhtmltopdf family** — `file://` and historical XHR-to-file
  reach; no JavaScript debugging surface.
- **Template/CSS engines** — no JavaScript; reach narrows to CSS
  `@import` and attachment fetching.

Full-read renderers enumerate by stacking: many `iframe`/`img`
elements in one document, each pointed at one internal target — the
rendered artifact labels which target responded. Blind renderers
need volume: callbacks may only fire with tens of elements, not
ones — scale the stack before declaring a channel dead.

## Phase 3 — Defeat the filter

### 3.1 Blacklist-based filters

The filter blocks strings (`127.0.0.1`, `localhost`, `admin`):

- Alternate IP encodings (2.3).
- Register a hostname you control that resolves to `127.0.0.1`.
- Obfuscate blocked strings: URL encoding, double URL encoding,
  case variation.
- Redirect through a host you control (3.3).

Resolver-shape bypasses complete the set: a validator using
IPv4-only resolution never evaluates a hostname's AAAA records (an
IPv6-only name passes every IPv4 check); IPv4-mapped IPv6 address
forms (`::ffff:169.254.169.254`) miss blocklists that parse dotted
quads only; both combine with the loopback forms in 2.3.

### 3.2 Allowlist-based filters

The filter requires an allowed value (prefix or substring match).
Exploit URL structure the ad-hoc parser does not account for:

    https://expected-host:fakepassword@evil-host/     @ userinfo
    https://evil-host/#expected-host                   # fragment
    https://expected-host.evil-host/                   DNS hierarchy
    https://evil-host\@expected-host/                  backslash confusion
    https://evil%2dhost…/                              encoding confusion

Combine techniques; the filter and the fetcher only have to disagree
once. Double-encoding works when a component recursively decodes.

### 3.3 Redirect-based bypass

If the first-hop URL must pass validation, make an allowed host
redirect to the real target:

- Open redirect on the allowed domain (the open-redirect class;
  `https://allowed-host/redir?to=http://192.168.0.x/admin`).
- A shortener or any endpoint you control that issues `30x`.
- Vary redirect codes and the target protocol — switching `http:`
  to `https:` mid-redirect has defeated anti-SSRF filters; the
  client follows the redirect to a destination nobody validated.

### 3.4 DNS rebinding (TOCTOU)

The filter resolves the hostname, checks the IP, and allows the
fetch; the client then resolves the same hostname again. A rebinding
DNS name answers the first resolution with a safe address and the
second with `127.0.0.1` or an internal IP. Filter and fetcher each
see what they expect. This defeats resolve-then-check defenses that
do not pin the validated address. When auditing the defense, also
check whether every A and AAAA record is validated (not just the
first answer) and whether redirects and retries re-enter the same
validation path — multi-record and retry-window rebinding answer
differently per lookup.

## Phase 4 — Spend the position

### 4.1 The loopback trust zone

Administrative panels and recovery consoles bind to loopback on
purpose — "only a trusted local user connects here". Fetch:

    http://127.0.0.1/admin        (and high ports from 2.4)

Full SSRF reads the panel and its actions; blind SSRF can still
drive state-changing endpoints if method/body control exists (4.3).

### 4.2 Cloud metadata branches

Same destination range, three behaviors:

- **AWS IMDSv1** (plain GET, no token):
  `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role>`
  returns temporary credentials for the instance role.
- **AWS IMDSv2** (session-oriented): `PUT` to
  `169.254.169.254/latest/api/token` with header
  `X-aws-ec2-metadata-token-ttl-seconds: 21600`, then send the
  returned token in `X-aws-ec2-metadata-token` on metadata GETs.
  Two gating facts: token PUTs carrying `X-Forwarded-For` are
  refused, and the token response's hop limit defaults to 1
  (configurable 1–64 per instance) — both matter when your SSRF
  traverses a forwarding proxy or NAT.
- **GCP**: `http://metadata.google.internal/` (or
  `169.254.169.254`) — requires header `Metadata-Flavor: Google`;
  service-account tokens under
  `/computeMetadata/v1/instance/service-accounts/default/token`.
- **Azure IMDS**: `http://169.254.169.254/metadata/instance?api-version=2021-02-01`
  — requires header `Metadata: true`.
- **Kubernetes**: three separate gates — network reachability to
  the in-cluster API (`kubernetes.default`), workload authentication (the
  service-account token, which may not be automounted at all), and
  authorization (an authenticated service account with no useful
  permissions is reach, not compromise). Token via `file://` reach or
  pod environment; the kubernetes unit of the technology vault owns
  the cluster-side chains.

Header-setting capability decides the branch: bare URL fetches can
still hit IMDSv1 and unfiltered endpoints; IMDSv2 needs method
control (PUT + headers). Once credentials land, the cloud-provider
units of the technology vault own the onward chains (aws, gcp,
azure).

### 4.2.1 Container workloads — task metadata and credential endpoints

On AWS ECS a second link-local host serves the container plane, and
its credential path carries no IMDSv2-style token gate. Branch by
what answers:

- **169.254.170.2, task metadata.** `/v2/metadata` (and the v3/v4
  families where the platform serves them, addressed through
  `ECS_CONTAINER_METADATA_URI[_V4]`) return task identity: cluster,
  task ARN, container images, availability zone. Metadata, not
  credentials — proof of internal position and recon data.
- **169.254.170.2, container credentials.** With a task IAM role
  attached, the container's `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`
  names a path which, appended to `169.254.170.2`, serves live
  task-role credentials (AccessKeyId, SecretAccessKey, Token) over
  plain GET — no PUT, no custom header, so a URL-only SSRF completes
  a chain IMDSv2 would have stopped. The path lives in the container
  environment: `file:///proc/self/environ` (2.2, 2.5) or any
  env-leaking surface yields it. Behind a load balancer the path is
  per-task — env-read and credential-GET may land on different
  tasks, so repeat the GET until the task matches or pin the
  session. The EKS siblings are
  `AWS_CONTAINER_CREDENTIALS_FULL_URI` with
  `AWS_CONTAINER_AUTHORIZATION_TOKEN[_FILE]` (bearer token).
- **169.254.169.254, host IMDS — launch-type gate.** On EC2-backed
  awsvpc tasks, host IMDS is reachable by default and hop-limit-1
  does not change that (the task ENI is one hop from the service);
  the documented opt-out is `ECS_AWSVPC_BLOCK_IMDS`. On Fargate
  there is no EC2 instance and no IMDS. A refused IMDS GET means
  Fargate or blocked — concentrate on 169.254.170.2; an answering
  GET means the 4.2 IMDS branches are live.
- **Agent introspection, port 51678.** The ECS agent on each host
  serves `/v1/metadata` and `/v1/tasks` (every task on that host,
  with container inventory). Agents before 1.97.1 could expose the
  port off-host where security groups allow it (CVE-2025-9039) —
  probe 51678 on reachable instance addresses.

Impact context for the report: AWS documents no task-to-task
credential isolation on the EC2 launch type, and 2025 research
(ECScape, Black Hat USA 2025) demonstrated fleet-wide task-role
harvesting via agent impersonation once instance-level access
exists — the task role's scope, not the endpoints' existence, sets
the ceiling. Onward chains after credentials land belong to the
technology vault's aws unit.

### 4.3 Internal-only services

RFC1918 services with no external exposure — databases, caches,
message queues, management APIs. Plain HTTP reach reads them; for
services that expect non-HTTP or specific request shapes, forge the
request through `gopher://` (scheme probe in 2.2), building method,
headers and body into the URL. The gopher payload generators (see
appendix) emit correct wire formats for the common ones.

Where the fetch stack will not speak `gopher://` (2.2's
availability matrix), CRLF injection in the URL path remains the
delivery mechanism for line-oriented services: if the client
forwards `%0d%0a` sequences into the request line, a plain HTTP GET
carries protocol lines to Redis/Memcached-class targets — the
request's own headers read as garbage commands and the injected
lines execute. Confirm the fetcher preserves raw CR/LF before
writing payloads.

Classify every internal target on five levels before claiming impact:
network reach, protocol compatibility, authentication, authorization,
read-or-write. Reaching a database port is not commanding the
database — each level is a separate question.

Named targets that pay off across environments (what to investigate,
not how — per-service exploitation detail lives in the technology
vault's units):

- redis — reachable, and does it require authentication?
- elasticsearch — REST API reachable without proper authorization?
- jenkins — administrative endpoints reachable (CI/CD compromise)?
- docker API — management interface exposed (container control)?
- kubernetes API — reachable, and authenticated how?
- consul — service discovery and configuration exposed?
- prometheus — metrics leaking internal topology and secrets?
- spring boot actuator — sensitive management endpoints exposed?

The technology vault owns the per-protocol exploitation detail —
its redis unit for command injection through the cache protocol, its
php-fpm unit for FastCGI request forging, its docker unit for
daemon-adjacent surfaces. This methodology's job ends at delivering
the forged request.

### 4.4 The authority gap (internal API exploitation)

The request the SSRF fires may inherit authority from its execution
context — never the attacker-user's own. Network reachability,
attached credentials, and proxy identity are separate mechanisms: an
internal API that trusts requests because they arrive from the
application network grants that reach-based trust to whoever steers
the destination; whether anything more travels with the request is a
separate fact to establish (4.7). Four questions turn this into a
finding:

1. **Network-based trust** — does the API accept requests only
   because of where they come from?
2. **Weaker authentication** — do internal endpoints authenticate
   less strictly than the public surface?
3. **Authorization gap** — can the internal API reach data or actions
   the original user has no rights to? That is the privilege
   escalation the SSRF buys.
4. **Method control** — GET-only, or POST/PUT/PATCH/DELETE? A
   state-changing method converts a read finding into an action
   finding.

API families where this pays off: user administration, billing, order
processing, document handling, internal integration services, system
configuration.

### 4.5 Second-order SSRF

The fetched response is stored, parsed or executed downstream: the
fetch becomes a delivery channel for a parser exploit or a malicious
file that lands in an upload path only reachable from inside. Probe
by serving attacker-controlled content from a host the SSRF fetches,
then watching where that content surfaces.

### 4.6 Blind escalation

With response discard you can still: sweep internal ranges with
OAST-bearing payloads for known-bug signatures; serve malicious
responses to the server's own HTTP client (client-side exploitation
of the fetcher); and drive state-changing internal endpoints where
method/body control exists. Blind never means harmless.

### 4.7 Credential forwarding

Independent of internal reach: does the application attach anything
sensitive to its outgoing requests? Authorization headers, API keys,
session cookies, internal tokens, proxy credentials, custom
authentication headers — if the fetch code attaches them
unconditionally, steering the destination sends them to your server.

Investigate with an HTTP server you control:

- Which headers does the fetch carry at all?
- Do cookies ride along; does an Authorization header forward?
- Do the headers survive a redirect (a `30x` hop to your server)?
- Any internal identifiers or tokens in the URL, body, or headers?

Credential retention across redirects is client-specific: Requests,
for example, follows redirects by default on GET and POST but not
HEAD, and strips Authorization when a redirect crosses to a
different host — but that stripping does not remove
application-defined secret headers, which may still travel across
redirects. Check the target's client; do not assume.

Use test credentials wherever the flow can be pointed at a staging
identity. This consequence stands even when the SSRF cannot reach a
single internal address — destination control plus automatic
credential attachment is a leak by itself.

### 4.8 RCE chains — the secondary weakness is the finding

SSRF alone is not RCE; the chain runs through a second weakness, and
the report should name that weakness concretely:

    SSRF -> internal service -> unauthenticated management API
         -> dangerous administrative function -> code execution

Combos that historically close this chain: exposed container
management interface, vulnerable CI/CD system, unprotected internal
debug interface, insecure job-execution service, cloud token with
broad IAM permissions. "SSRF can lead to RCE" is not a finding;
"SSRF reaches the unauthenticated deployment endpoint that executes
jobs" is.

## Phase 5 — Report

### 5.1 Impact framing

Report the position, not the request. State what the server's
network position reached: the metadata credential role, the admin
action driven, the internal service commanded, the file read. A
report that says "the application can make requests" undersells a
finding that says "any unauthenticated user can retrieve the
instance's cloud credentials".

State impact as a chain, not a severity row: **caller prerequisites
→ violated boundary → affected resource → demonstrated consequence →
unverified dependencies.** The response channel is not the
consequence — a public-only request can be critical if it discloses a
credential; an internal health response can establish reach while
showing no material data exposure. If the program requests CVSS, record both score and vector (FIRST's
published-data requirement), and distinguish impact on the vulnerable
system from impact on subsequent systems reached through it.

Illustrative chains (format, not a scoring table):

- unauthenticated caller → public-destination control + automatic
  credential attachment → synthetic credential disclosed → critical
  if production shares the policy (dependency, not established)
- authenticated low-privilege caller → loopback admin panel →
  state-changing endpoint driven → high to critical
- unauthenticated caller → internal reach, blind, no demonstrated
  disclosure channel → medium; escalate only with evidence

Two recurring triage discounts deserve pre-emption in the report
text. "The disclosed metadata is not sensitive" — answer by tying
the metadata to what it enables (the credential path it exposes,
the internal map it hands the next bug, the account and cluster
identifiers that make internal attacks addressable), not by
re-asserting the disclosure. "The container has no internet
egress" — egress restriction limits immediate exfiltration, not
exposure: state what the position reaches and that any second
primitive with method or egress control converts reach into theft.
Severity tracks the reachable credentials' permissions and the
chainability of what was disclosed, not the request shape.

### 5.2 Remediation (report-grade) — two designs

**Design A — known destinations.** The caller chooses a configured
integration identifier, never an arbitrary URL. Origin, allowed
operations, and destination-scoped credentials live in trusted
configuration; the caller influences none of them.

**Design B — arbitrary public destinations.** An isolated fetcher
with no ambient credentials (no session, no instance role, no proxy
identity) enforces destination policy where the final connection is
made: resolved-address validation covering IPv4 and IPv6, redirects,
retries, and proxy routing — re-validated whenever a new destination
or connection is selected (connection reuse needs no fresh lookup).
HTTPS origins still connect by hostname: a bare validated IP would
bypass hostname verification, which is a separate control. Constrain the response
side separately — size, processing time (a client read timeout is
not a total-download deadline), whether content may be rendered,
stored, or returned. A safe destination does not make its
response safe to process.

Both designs: enforce IMDSv2 (`MetadataHttpTokens required`),
constrain egress at the network layer, never echo raw upstream
responses. OWASP's SSRF prevention guidance (URL validation, DNS
resolution, redirect handling, network restrictions) is the
control-side reference.

Containerized AWS targets add their own controls: scope the task
role to least privilege (the credential endpoint is per-task and
cannot be disabled without breaking the SDK), set
`ECS_AWSVPC_BLOCK_IMDS=true` on EC2 awsvpc fleets to cut
task-to-host-IMDS reach (bridge networking uses an iptables drop
on the container chain; host network mode has no clean
equivalent), restrict inbound 51678 to the agent's own host, and
in renderer pipelines disable JavaScript, file access, and
iframe/object embedding — flag names are engine-specific, and
wkhtmltopdf's and Chromium's do not interchange.

### 5.3 Code pairs

```python
# VULNERABLE — attacker controls scheme, host, port; response echoed
import requests
from flask import Flask, request
app = Flask(__name__)

@app.route("/fetch")
def fetch():
    return requests.get(request.args.get("url")).text
```

```python
# DESIGN A — caller picks an integration, not a URL
INTEGRATIONS = {                       # trusted configuration
    "currency": "https://api.example.com/v2",
}

@app.route("/fetch")
def fetch():
    origin = INTEGRATIONS.get(request.args.get("integration", ""))
    if origin is None:
        abort(400)
    return requests.get(origin, timeout=5).text
```

Design B is a transport contract, not a snippet: the component that
opens the ultimate connection resolves the destination and enforces
the policy (loopback, link-local, RFC1918, ULA — IPv4 and IPv6) at
connect time, re-validating every redirect and retry hop, with no
ambient credentials in the fetcher. A resolve-then-check in the
application does not bind the connection: `requests.get(hostname)`
resolves again at connect time, so a hostname that rebinds between
check and connect passes the defense. Validate where the connection
is made, or fix the destination entirely (Design A).

## Appendix — tool mapping (tools vault owns the pages)

- **Burp Collaborator** — OAST canary generation and interaction
  logging; the default confirmation instrument for Phase 1.
- **Interactsh** — standalone OAST server/client when Burp is not in
  the loop.
- **Gopherus** — generates `gopher://` payloads with correct wire
  formats for services expecting non-HTTP request shapes (redis,
  FastCGI, SMTP, MySQL).
- **SSRFmap** — automates internal scanning and payload generation
  through a request that carries a URL parameter.
- **netcat / python http.server** — plain listener canaries for
  no-OAST environments.
- **Burp Repeater / Intruder** — manual iteration and scripted port
  sweeps through the confirmed fetch.

## Supplement (2026-12-15) — aw-junaid reference sweep

Source: aw-junaid/bug-bounty (methodology + SSRF cheatsheet; MIT;
accessed 2026-12-15); additions verified against primary advisories.
Diff verdict: the pair is dominated by material 0.2–4.3 already owns
(parameter lexicon, import/webhook/PDF surfaces, loopback encodings,
allowlist/redirect/rebinding bypasses, gopher delivery, the
AWS/GCP/Azure/ECS metadata branches, remediation posture). Deltas
that survived verification:

- **Alibaba ECS metadata (new 4.2 branch).** The metadata service
  answers at `http://100.100.100.200/latest/meta-data/` — an address
  Alibaba routes only inside the instance's virtual network. Default
  ("normal") mode is token-free plain GET, the IMDSv1-equivalent
  posture, with RAM role credentials under
  `ram/security-credentials/`; a 403 on the plain GET means the
  IMDSv2-equivalent hardening mode is on, which gates metadata
  behind a token minted by `PUT /latest/api/token` with
  `X-aliyun-ecs-metadata-token-ttl-seconds`, replayed as
  `X-aliyun-ecs-metadata-token`. Bare-URL SSRF completes the chain
  only in normal mode — check which mode answers before claiming
  credential reach.
- **Azure managed-identity credentials (4.2 completion).** Beyond the
  instance document, the credential-bearing IMDS path is
  `/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/`
  under the same `Metadata: true` header — a GET with one custom
  header, so header-capable SSRF lands a bearer token directly.
- **AWS IMDS reads beyond the role credentials (4.2).**
  `/latest/user-data/` (bootstrap scripts — secrets planted at
  launch), `/latest/dynamic/instance-identity/document` (the signed
  identity document feeding verification and licensing chains), and
  `/latest/meta-data/public-keys/0/openssh-key` (the deployed key)
  round out the high-value paths once a tokened or token-free reach
  is confirmed.
- **Egress-proxy NO_PROXY bypasses (new Phase 3 class).** Where the
  defense is an egress proxy with `NO_PROXY` loopback exceptions, the
  exception match is string comparison without hostname
  normalization. axios (CVE-2025-62718, fixed 1.15.0/0.31.0) proxied
  `localhost.` — the trailing-dot FQDN form — and `[::1]` straight
  past `NO_PROXY=localhost,127.0.0.1,::1`; the first fix recognized
  only 127.0.0.1, so any other 127.0.0.0/8 address kept riding the
  proxy until 1.15.1. Test trailing-dot, bracketed-IPv6, and
  non-.1 loopback literals against proxy-based egress controls: a
  mismatched host takes the proxied route instead of the exempted
  direct one.
- **Fetch-by-design product homes with named CVEs (0.3).** SAML
  endpoints that fetch URLs derived from attacker-supplied assertion
  metadata: Ivanti Connect Secure / Policy Secure 9.x and 22.x and
  Neurons for ZTA, CVE-2024-21893 — SSRF in the SAML component,
  reachable without authentication, exploited in the wild (CISA KEV
  listing, January 2024). Image-from-URL attachment upload: EspoCRM
  before 9.3.4, CVE-2026-33534 — the internal-host check validated
  with PHP `filter_var(FILTER_VALIDATE_IP)`, which does not
  recognize octal `0177.0.0.1`, fell through to a DNS lookup that
  returned nothing, and cleared the host, while the cURL fetcher
  normalized the same literal to loopback — a named instance of the
  validator/fetcher two-parser seam (2.2).
- **FFmpeg/HLS ingestion (0.2 sharpening).** Video transcoding that
  consumes user-supplied playlists fetches every segment URI
  server-side: an attacker-authored HLS manifest makes the transcoder
  itself the fetcher, and the upload of the playlist — not any URL
  parameter — is the entry point.
- **ssrf_proxy (appendix addition).** With a confirmed, repeatable
  fetch, ssrf_proxy (bcoles) re-formats client HTTP requests into the
  vulnerable parameter and strips the response back for the client,
  turning the SSRF into a general proxy that browsers, proxychains,
  and scanners can ride. High-volume by construction — the Phase 1
  scope discipline applies twice over.
