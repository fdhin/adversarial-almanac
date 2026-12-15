---
class: open-redirect
kind: overview
audience: offensive-security
family: logic
aliases: [open redirection, unvalidated redirect, URL redirection to untrusted site]
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty Open Redirect methodology + cheatsheet (MIT; local clone accessed 2026-12-15); CVE anchors verified against GitHub advisory records at write time (GHSA-wqv2-4wpg-8hc9 / CVE-2025-67713, GHSA-pfrf-9r5f-73f5 / CVE-2026-29067, GHSA-r4cg-5xmx-26h7 / CVE-2025-63784, GHSA-qx2h-p95p-57w8 / CVE-2026-40039); zero corpus evidence by design; rewritten, not imported"
---

# Open Redirect

> The trust-transfer bug: the application puts its own trusted URL in front of a destination the attacker chose — and the victim's browser spends the trust.

## What it is

An open redirect is a failure to constrain the destination of a redirection the application performs on the user's behalf. The attacker supplies the destination; the application delivers the victim to it. It is the same destination-policy failure as SSRF with a different executor: SSRF spends the *server's* network position fetching the attacker's URL, open redirect spends the *victim's* confidence in the origin — the address bar shows the trusted domain right up until the hop, which is what makes the phishing and token-capture chains credible. A redirect feature is not a bug; the finding is that a destination outside the feature's intent was accepted.

Four shapes carry the class, and which one you have sets the whole plan. **Server-side redirects** answer a parameter with `3xx` + `Location`. **DOM redirects** assign a client-controlled parameter to `window.location` in the page's own JavaScript. **Meta refresh** moves the browser via an injected `<meta http-equiv="refresh">` — rare outside stored-HTML contexts. And the fourth, most damaging, is not a parameter at all: **constructed links** — the application builds absolute URLs (password-reset confirmations, invitation links, OAuth callbacks) from request headers such as `Host`, `X-Forwarded-Host`, or `Forwarded`, and mails or redirects through them. The first three shapes are parameter hunting; the fourth is header poisoning of link construction, and it is the branch that turns the class into account takeover.

Impact honesty first: many programs triage a bare pre-auth open redirect as Low or informative — the destination changed, nothing else did. The class pays through what rides the redirect or what the flow carries: a secret in the poisoned link's query (the reset-code capture chain), an OAuth authorization code delivered to an attacker-influenced callback, or the phishing credibility of a link that visibly starts at the trusted origin. Judge every candidate by what the redirect *carries*, not by the 302 itself.

## The anatomy that matters on an engagement

Every open redirect flows through the same chain, and each link is where misbehavior — and defense — lives:

    attacker input (redirect parameter | request header | DOM parameter)
        -> validation        (allowlist, IsAbs-style checks, substring tests — one parser)
        -> redirect emission (server Location | JS location assignment | meta refresh | link construction)
        -> what rides along  (query string, session context, reset codes, OAuth codes)

Three structural properties drive most findings:

- **The validator and the browser disagree about what a URL is.** The check runs in application code with one parser; the hop is executed by the browser with another. Protocol-relative `//host` is the canonical seam — Go's `url.Parse().IsAbs()` returns false for it, so the check passes, and the browser resolves it to an absolute external URL. Encodings (`%2f%2f`, double-encoded), backslashes, userinfo `@`, whitespace, null bytes, and Unicode confusables all live on the same seam.
- **The highest-impact redirects are constructed, not parameterized.** Link-construction code takes a hostname from `X-Forwarded-Host` or `Forwarded` because the deployment sits behind a reverse proxy that sets them — and a request that arrives with attacker-chosen values of those headers gets links that point at the attacker. There is no parameter to fuzz; the surface is found by reading what the app emails and what headers it trusts.
- **Impact is a chain, not a hop.** The redirect is the delivery mechanism; the finding's severity is set by the payload it delivers — a reset code in a poisoned link is an account takeover (ZITADEL's version of this chain rated CVSS 8.1 with MFA the only mitigation), an OAuth callback that honors a poisoned host hands over the authorization code.

## Where you'll meet it

- **Login, logout, and post-auth return paths** — `return_to`, `next`, `continue`, `redirect` after authentication, where the session context makes the phish credible.
- **OAuth and SSO handoffs** — the `redirect_uri` adjacency; flow-specific rules and validation behavior are the tech vault's oauth unit's territory, the class-generic gap is ours.
- **Emailed link construction** — password reset, invitations, confirmations: absolute URLs built from request headers. The ATO branch.
- **Marketing and campaign redirectors** — `/r?u=`, shorteners, click-trackers: parameterized by design, validated rarely.
- **Client-side routers and landing logic** — the DOM branch; the parameter never crosses the server.
- **Product-CVE homes** — recent verified anchors: Miniflux (protocol-relative `redirect_url`, fixed 2.2.15), ZITADEL (header-derived reset links, fixed 4.7.1), Onlook (OAuth callback header trust), Pachno (unvalidated `return_to`).

## Reading the app's mind

Five facts predict how a redirect-validating target behaves — each expands into a full bypass family in [[open-redirect-bug-bounty|the playbook]]:

1. **"Allowlist" checks are usually substring tests.** `return_to=evil-target.example` contains `target.example` — the check passes, the browser leaves.
2. **"Is absolute?" is the wrong question.** Protocol-relative URLs are not absolute to the parser and are fully external to the browser — the Miniflux shape.
3. **Backslash is not a slash to the validator, and is one to the browser.** `/\` and `\/` forms ride that disagreement.
4. **Duplicate parameters are resolved once.** The validator reads the first occurrence, the emitter the last (or the reverse) — HTTP parameter pollution as a redirect bypass.
5. **Reverse proxies forward `X-Forwarded-Host` unless configured not to** — and every piece of link-construction code downstream trusts it as the deployment's real hostname.

## Where to go next

[[open-redirect-bug-bounty|Open Redirect playbook]] — surface discovery (parameter lexicon, redirect ladders, header-trust audit), canary confirmation, the bypass payload table, the escalation branches (header-poisoned reset links, OAuth interplay, token capture), CVE anchors with version gates, and report-grade remediation code pairs.
