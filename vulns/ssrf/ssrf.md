---
class: ssrf
kind: overview
audience: offensive-security
family: request-forgery
aliases: [server-side request forgery]
provenance: "upstream: PortSwigger Web Security Academy (SSRF, Blind SSRF; accessed 2026-11-28), AWS EC2 User Guide (IMDSv2; accessed 2026-11-28), YesWeHack SSRF guide (GCP/Azure metadata endpoint forms; accessed 2026-11-28); corpus: 26 writeup files (marker-gated; internal coverage ledger); rewritten, not imported; v1.1: credential-attachment lens from owner methodology import 2026-11-28"
---

# SSRF

> The bug that hands you the server's network position: every request the application makes on your behalf leaves from inside the trust boundary you are trying to cross.

## What it is

Server-side request forgery is a web vulnerability class where the application can be induced to make a request to a location the attacker chooses. The defining property is not the request — applications make requests all the time — but the split between control and position: the attacker supplies the destination, and the server spends its own internal addressing, its network reach, and its trust relationships to fetch it. In a custom-coded application the fetch is usually some variant of "the developer accepted a URL from the user and passed it straight to an HTTP client".

The class comes in two shapes, and which one you have changes the whole exploitation plan. **Full SSRF** returns the fetched response to the attacker — you can read internal content directly. **Blind SSRF** fires the request but discards the response — you can still reach internal systems, confirm the reach out-of-band, and deliver payloads to internal listeners, but you cannot read answers in-band. Blind is the more common shape in real targets and is routinely misjudged as low-impact for exactly the wrong reason: the position is spent even when the response is not.

The operator takeaway: SSRF is a **pivot primitive, rarely the final finding**. It converts your external view into the server's internal view — the loopback trust zone (admin panels and recovery consoles bound to `localhost` on purpose), the cloud instance metadata service, and internal-only services that were never meant to be addressable from outside. Judge every SSRF by what its network position can touch, not by the request itself.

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
- **Outgoing requests carry the application's identity.** The fetch
  attaches the application's own headers, cookies, and credentials;
  point it at a host you control and the application's authority
  arrives in your log. Destination control alone is a
  credential-leak primitive.

## Where you'll meet it

- **Full-URL request parameters** — the "check stock at another store" shape, where a `url=`, `fetch=`, `source=` parameter is passed to a back-end API by design. Easiest surface to find, often full rather than blind.
- **Import-by-URL features** — repository, feed, image and media importers; contact/avatar import from a URL. Media pipelines are the interesting variant: processors of remote sources frequently also read local files through the same fetch path, upgrading an SSRF into local file disclosure.
- **Webhooks and callbacks** — the product's own "call me back at this URL" configuration. Nearly always blind, nearly always long-lived, and the URL is stored, re-fetched on events, and often re-fetched after staff review.
- **PDF generation, link previews, screenshots** — any feature whose job is to render a URL. Headless renderers carry the browser's fetch semantics plus local file reach.
- **Analytics and tracker plumbing** — software that logs the `Referer` header and then fetches the referring page to analyze links. Pure blind, header-delivered, and forgotten by every developer who wrote it.
- **Products whose job is fetching** — URL-fetch utilities, request-bin and proxy tools. These fetch by design, so their SSRF problems arrive as named CVEs with version gates; check the product's advisory history before you test the class generically — the known-CVE path is faster and already report-grade.
- **URL-fetching middleware** — framework-level "SSRF protection" proxies and filters that sit in front of the fetch, scanning for schemes and keywords. These are attack surface in their own right: their parser is the one that has to be wrong.

## Reading the application's mind

Five facts that predict how a target's SSRF will behave:

1. **Two parsers means two truths.** Expect the validation layer and the HTTP client to disagree about the same URL string. When you cannot see the source, this disagreement is the null hypothesis behind every filter bypass you will try.
2. **HTTP clients follow redirects by default.** If the filter passed the first hop, the second hop is unfiltered — redirect-based bypass is not an exotic technique, it is the default failure mode of allowlist defenses.
3. **Loopback is a trust zone.** Administrative panels, debug consoles and disaster-recovery endpoints bind to `localhost` *on purpose*, because "only a fully trusted user would connect from the machine itself". An SSRF is exactly that user.
4. **Scheme reach defines what "URL" means.** Whether the fetcher honors `file://`, `gopher://` or `dict://` decides whether you get local file reads, arbitrary request forging against internal TCP services, or plain HTTP reach only.
5. **Response echo decides read vs reach.** Full SSRF lets you read; blind SSRF only lets you reach — but reaching is enough to steal credentials from metadata services, deliver payloads to internal-only services, and sweep the internal address space for a second bug to chain.

## Where to go next

The full hunting method — surface discovery, canary confirmation, capability mapping, filter-bypass classes, and the escalation branches into cloud metadata and internal services — is in [[ssrf-bug-bounty]].
