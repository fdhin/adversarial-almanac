---
class: ssrf
kind: overview
audience: offensive-security
family: request-forgery
aliases: [server-side request forgery]
provenance: "upstream: PortSwigger Web Security Academy (SSRF, Blind SSRF; accessed 2026-11-28), AWS EC2 User Guide (IMDSv2; accessed 2026-11-28), YesWeHack SSRF guide (GCP/Azure metadata endpoint forms; accessed 2026-11-28); corpus: 26 writeup files (marker-gated; internal coverage ledger); rewritten, not imported; v1.1: credential-attachment lens from owner methodology import 2026-11-28; v1.2: external review 2026-11-28 — actor model, authority phrasing, unsupported prevalence claims removed; v1.2.1: definition narrowed to the destination-policy failure, terminology refined; v1.3: container-credential family noted in the takeaway after the playbook gained the full branch"
---

# SSRF

> The bug that hands you the server's network position: every request the application makes on your behalf leaves from inside the trust boundary you are trying to cross.

## What it is

SSRF is a failure to constrain what a server-side component does on a caller's behalf: the caller influences the request, and the component supplies the network position — possibly an identity — that the caller does not have. An outbound request alone is not a vulnerability; a webhook is supposed to call out. The SSRF finding is the destination-policy failure — the request reached a destination outside what the feature was meant to allow. Identity and data disclosures can follow from it, and can also occur on an intended request with no SSRF at all, so each is a separate claim to evidence. The defining property is not the request — applications make requests all the time — but the split between control and position: the attacker supplies the destination, and the server spends its own internal addressing, its network reach, and its trust relationships to fetch it. In a custom-coded application the fetch is usually some variant of "the developer accepted a URL from the user and passed it straight to an HTTP client".

The class comes in two shapes, and which one you have changes the whole exploitation plan. **Full SSRF** returns the fetched response to the attacker — you can read internal content directly. **Blind SSRF** fires the request but discards the response — you can still reach internal systems, confirm the reach out-of-band, and deliver payloads to internal listeners, but you cannot read answers in-band. Blind SSRF is routinely misjudged as low-impact for exactly the wrong reason: the position is spent even when the response is not. Between the two sits partial visibility — status codes, headers, error wording, or a derived artifact leaking response metadata without the body — and the axes are independent: observability describes what crosses back, not how the request was triggered; a renderer can be indirect and still surface fetched content, and a direct parameter can be blind.

The operator takeaway: SSRF converts your external view into the server's internal view — the loopback trust zone (admin panels and recovery consoles bound to `localhost` on purpose), the cloud metadata family — instance IMDS and, on container platforms, the per-task credential endpoint — and internal-only services that were never meant to be addressable from outside. It can be the finding when the unauthorized effect is demonstrated; a separate weakness matters when the claimed impact depends on one. Judge every SSRF by what its position was evidenced to touch, not by the request itself.

## The anatomy that matters on an engagement

Every SSRF flows through the same chain, and each link is a place where misbehavior — and defense — lives:

    attacker input (parameter, header, webhook config, data-format field)
        -> filter / validation  (parses the URL — one parser)
        -> HTTP client fetch    (parses the URL again — a different parser)
        -> redirect handling    (a second, unvalidated destination)
        -> what the client attaches (headers, cookies, credentials)
        -> response handling    (echoed | stored | parsed | discarded)

Three structural properties drive most findings:

- **The filter and the fetcher are different code.** The application's allowlist check is usually ad-hoc string matching; the actual fetch is a battle-tested HTTP client with its own URL parser. They disagree about what a URL *is* (userinfo `@`, fragments `#`, backslashes, encoded characters, IPv6 brackets) — and every disagreement is a bypass. Filter-based SSRF defenses fail at this seam far more often than they fail at the rules themselves.
- **Validation happens before the fetch; redirects happen during it.** The filter inspects the URL the attacker submitted, then the client silently follows a `30x` to a destination nobody validated. The same holds for name resolution: the filter resolves the hostname once to check the IP, the client resolves it again to connect — a time gap that DNS rebinding lives in.
- **Outgoing requests may inherit authority from their execution
  context.** Network reachability, attached credentials, and proxy
  identity are three separate mechanisms, each established
  separately; redirect following and credential retention vary by
  client and configuration. When credentials do attach
  unconditionally, destination control alone is a credential-leak
  primitive.

## Where you'll meet it

- **Full-URL request parameters** — the "check stock at another store" shape, where a `url=`, `fetch=`, `source=` parameter is passed to a back-end API by design. Easiest surface to find; observability varies with the feature.
- **Import-by-URL features** — repository, feed, image and media importers; contact/avatar import from a URL. Media pipelines are the interesting variant: processors of remote sources frequently also read local files through the same fetch path, upgrading an SSRF into local file disclosure.
- **Webhooks and callbacks** — the product's own "call me back at this URL" configuration. Nearly always blind, nearly always long-lived, and the URL is stored, re-fetched on events, and often re-fetched after staff review.
- **PDF generation, link previews, screenshots** — any feature whose job is to render a URL. Headless renderers carry the browser's fetch semantics plus local file reach.
- **Analytics and tracker plumbing** — software that logs the `Referer` header and then fetches the referring page to analyze links. Pure blind, header-delivered, and forgotten by every developer who wrote it.
- **Products whose job is fetching** — URL-fetch utilities, request-bin and proxy tools. These fetch by design, so their SSRF problems arrive as named CVEs with version gates; check the product's advisory history before you test the class generically — the known-CVE path is faster and already report-grade.
- **URL-fetching middleware** — framework-level "SSRF protection" proxies and filters that sit in front of the fetch, scanning for schemes and keywords. These are attack surface in their own right: their parser is the one that has to be wrong.

## Whose position is being spent — four questions

1. **What can the caller influence?** A destination, a resource at a
   fixed origin, the request contents — or only a reference another
   component interprets? The more of the request the caller writes,
   the more of the component's position is spent on their behalf.
2. **Who executes it, and when?** The web process, a queued worker, a
   renderer, or a delegated service? A webhook's test ping and its
   live delivery need not share an execution path or policy — do not
   assume equivalence without implementation or telemetry evidence;
   same deployment does not mean same authority.
3. **What authority does that component bring?** Network reach, an
   authenticated service identity, or neither? Authority is not one
   fact: admission, credentials, and proxy identity are separate
   mechanisms to establish, never to assume.
4. **What crosses back to the caller?** A body, response metadata, a
   derived artifact, an externally visible event, or nothing
   observed? This decides what the caller can read versus merely
   reach — and reaching credentials is not disclosing them until a
   disclosure channel is evidenced.

The field mechanics answer these questions in practice: two parsers
(the filter and the fetcher disagree about what a URL is — bypass
space), default redirect following (validation covered the first hop
only), loopback as a trust zone, scheme reach defining what "URL"
means to the fetcher, and response handling deciding read versus
reach.

## Where to go next

The full hunting method — surface discovery, canary confirmation, capability mapping, filter-bypass classes, and the escalation branches into cloud metadata and internal services — is in [[ssrf-bug-bounty]].
