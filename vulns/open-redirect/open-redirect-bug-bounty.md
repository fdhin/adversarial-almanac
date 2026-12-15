---
class: open-redirect
kind: bug-bounty-methodology
audience: ai-agent
version: 1.0
source: "authored to vault conventions; rewritten, not imported, from aw-junaid/bug-bounty Open Redirect methodology + cheatsheet (MIT; local clone accessed 2026-12-15); every CVE anchor verified against its GitHub advisory record at write time"
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT) as the seed source; CVE anchors re-checked against primary records — Miniflux CVE-2025-67713 / GHSA-wqv2-4wpg-8hc9 (fix 2.2.15), ZITADEL CVE-2026-29067 / GHSA-pfrf-9r5f-73f5 (fix 4.7.1), Onlook CVE-2025-63784 / GHSA-r4cg-5xmx-26h7 (0.2.32), Pachno CVE-2026-40039 / GHSA-qx2h-p95p-57w8 (1.0.6); zero corpus evidence by design"
---

# Open Redirect Methodology

Companion overview: [[open-redirect]]. Tools are named in prose; the tools
vault owns their reference pages. OAuth-ecosystem specifics (redirect_uri
validation rules, grant flows, callback registration) live in the tech
vault's oauth unit — this playbook owns the class-generic path and
dispatches to it in prose.

**Audience and rules:** an agent executing an authorized engagement.
Every probe is single-request and read-only. Canary destinations are
hosts you control or `example.com` — never a third party's live site.
Phishing simulation against real users is out of scope unless the
program explicitly authorizes it; prove the redirect, describe the
phishing.

**Goal invariant:** the server (or page) sends the victim to a
destination you chose. Everything else — tokens, codes, OAuth state —
is what the destination carries that makes it worth reporting.

## 1. The model in one page

The attacker supplies a destination; the application transfers the
user to it wearing the origin's trust. Work it in order: find the
redirect surface, confirm the canary hop, map the shape, defeat the
filter, then spend the *chain* — what rides the redirect is the
finding.

### Where the money is (triage priority)

1. Header-poisoned, server-constructed links carrying secrets —
   reset/invite/confirmation URLs built from `X-Forwarded-Host` or
   `Forwarded`. The ATO branch (ZITADEL's chain rated CVSS 8.1).
2. Redirects a token or code rides — post-auth redirects carrying
   session-echo parameters; OAuth callback capture.
3. Post-auth parameter redirects — session-context phishing framing.
4. Bare pre-auth parameter redirects — frequently triaged
   Low/informative; report them, but expect to justify impact.

### Triage intake — three answers that set the plan

1. **Which shape?** Server `3xx`, DOM assignment, meta refresh, or
   constructed link. The first three are parameter work; the fourth is
   a header-trust audit (Phase 0.4).
2. **Where in the flow?** Pre-auth, post-auth, or in an emailed link.
   Determines who the victim is and what context rides the hop.
3. **What rides it?** Nothing (bare), a session-echo parameter, a
   secret (reset code, OAuth code), or OAuth flow state. This answer
   IS the severity.

## Phase 0 — Find the redirect surface

### 0.1 Parameter lexicon

Flag these names in every parameter inventory (request params, POST
bodies, JSON fields, cookie values):

    redirect redirect_to redirect_url redirect_uri redir return
    return_to return_url returnTo return_path next goto forward
    continue checkout_url url uri link site dest destination target
    to out callback backto backurl view go file_url image_url

### 0.2 Inventory markers

Grep captured traffic and JS bundles for the value shapes, not just
the names: `=http`, `=//`, and `=aHR0c` (base64 of `http`) — encoded
destinations are a pre-validated surface. A parameter whose value is a
full URL anywhere in the app is a Phase 1 candidate regardless of
name.

### 0.3 Follow the 30x ladder

In proxy history, follow every redirect chain end to end. Multi-hop
ladders (`login → sso → authorize → callback → app`) hand you every
hop's parameter for free — the second hop of a chain is routinely
unvalidated because the developer only reasoned about the first.

### 0.4 Header-trust audit (the constructed-link branch)

No parameter here — find the code path that builds absolute URLs:

- Features that **email links**: password reset, invitations,
  confirmations, digests. Trigger the flow on your own account and
  read the link's host.
- Features that **redirect through a constructed callback**: OAuth
  callbacks, SSO handoffs, post-payment returns.
- For each, send the request with `X-Forwarded-Host: attacker.example`
  and `Forwarded: host=attacker.example` and watch what host appears
  in the generated link. A reverse proxy that forwards the header
  verbatim plus link-construction that trusts it is the whole bug.

### 0.5 DOM branch

Grep JS for the sinks: `window.location =`, `location.href =`,
`location.replace(`, `location.assign(`, `document.location` — fed by
`URLSearchParams`/query reads. A DOM redirect never crosses the
server; test it in the browser with the devtools console open.

## Phase 1 — Canary confirmation

Replace the destination with a host you control (or `example.com`)
and observe both halves:

1. The **response** — a `3xx` whose `Location` points at your host
   (server shape), or the browser navigating (DOM/meta shapes).
2. The **landing** — follow the redirect fully (curl does not execute
   JS; DOM shapes need a browser or manual reading of the sink logic).

A `Location` header that echoes your parameter verbatim is the
cleanest server-side proof. A DOM shape is proven by the navigation
itself. For constructed links, the poisoned host appearing in the
emailed link is the proof — capture the email, do not send it to
anyone else.

Scope discipline: one request per candidate, no parameter-fuzzing
against live users, no third-party destinations in canaries.

## Phase 2 — Capability mapping

| Shape | Confirmation | Where impact comes from |
|---|---|---|
| Server `3xx` + `Location` | Response header echoes your value | Chain: what the target URL carries/receives |
| DOM assignment | Browser navigates on param change | Chain: XSS-adjacent schemes; phishing credibility |
| Meta refresh | Page source shows injected tag | Usually a delivery vector for other findings |
| Constructed link | Poisoned host in generated link | Direct: secrets in the link's query (ATO class) |

Record: pre-auth or post-auth; does a token/code/echo ride the
destination; is the destination echoed back anywhere (second-order).

## Phase 3 — Filter bypass classes

Run the ladder against every validator that rejected the plain
external URL. Each row defeats a specific validation shape:

| Payload (as `?next=` value) | Defeats |
|---|---|
| `//attacker.example` | "Is it absolute?" checks (protocol-relative; the Miniflux shape) |
| `///attacker.example` | Slash-count parsers |
| `/\attacker.example`, `\/attacker.example` | Validators that miss backslash-as-separator |
| `%2f%2fattacker.example` | Single URL-decode-then-check ordering |
| `%252f%252fattacker.example` | Double-decode gaps |
| `https:%2f%2fattacker.example`, `https:attacker.example` | Scheme-separator literalism |
| `%09/attacker.example`, `%20/attacker.example` | Whitespace-trimming then prefix checks |
| `attacker.example%00.target.example` | Null-byte truncation in C-string validators |
| `//attacker。example` (U+3002 dot) | Unicode-confusable host comparisons |
| `https://target.example%40attacker.example` … reversed: `https://attacker.example%40target.example` | Userinfo `@` — parser reads one host, browser connects to another |
| `//attacker.example/%2f%2e%2e`, `//attacker.example/%2e%2e` | Path-normalization-then-suffix checks |
| `/safe#https://attacker.example` | Fragment-blind validators (server checks `/safe`, browser never sees the fragment matter — test both directions) |
| `?next=/safe&next=//attacker.example` | HPP: first-validated / last-used resolution |

Notes on two rows: **userinfo** — the reliable form is a URL where
the userinfo precedes the real host (`https://anything@attacker.example`
connects to attacker.example); place the *trusted* name inside the
userinfo to pass substring checks. **CRLF in the value**
(`%0d%0aLocation:...`) is response-splitting territory — if it lands,
the header-injection class owns the deeper method; record it and
switch playbooks. **`javascript:` and `data:` schemes** only execute
in DOM assignment contexts, and when they do the finding is XSS —
the xss class owns that escalation; here they are markers that the
sink assigns unsanitized input.

## Phase 4 — Escalation branches

### 4.1 Header poisoning → link construction (the ATO branch)

The chain, as it ran in ZITADEL (CVE-2026-29067, CVSS 3.1 8.1,
affected ≥4.0.0-rc.1 <4.7.1, fixed 4.7.1):

1. Request a password reset with
   `X-Forwarded-Host: attacker.example` attached.
2. The application builds the confirmation link from that header:
   `https://attacker.example/reset?code=SECRET`.
3. The victim receives the poisoned link in email and clicks it —
   the secret reset code crosses to your host (or the link is
   captured from the page).
4. The code resets the victim's password. MFA/passwordless accounts
   are the documented mitigation — check the target's auth posture
   before claiming full ATO.

The Onlook variant (CVE-2025-63784, 0.2.32) is the same header trust
in an OAuth callback handler: authenticated users redirected to the
poisoned host. Same audit, different feature.

### 4.2 OAuth interplay

An open redirect reachable *inside* an OAuth flow (a `redirect_uri`
gap or a post-callback hop) can carry the authorization code to your
host. The flow-specific rules (exact-match vs prefix-match
`redirect_uri` validation, state parameter handling, registered
callback enforcement) are the tech vault's oauth unit's territory —
dispatch there once the class-generic hop is proven. The class-level
claim: "redirect inside a code-delivery flow reaches an
attacker-influenced destination."

### 4.3 Token-in-URL capture

Where the app redirects with session material in the query (sso
tickets, one-time tokens, `?token=` echoes), a redirect you control
is a token exfiltration primitive — your host logs the landing.
Report what the query carried, with the log line as evidence.

### 4.4 Verified CVE anchors (version-matched targets are report-grade)

| CVE / GHSA | Product | Shape | Affected → Fix |
|---|---|---|---|
| CVE-2025-67713 / GHSA-wqv2-4wpg-8hc9 | Miniflux | Protocol-relative `redirect_url` passes `IsAbs()` | ≤2.2.14 → 2.2.15 |
| CVE-2026-29067 / GHSA-pfrf-9r5f-73f5 | ZITADEL | `X-Forwarded-Host`/`Forwarded` → reset-link construction; ATO, CVSS 8.1; MFA mitigates | ≥4.0.0-rc.1 <4.7.1 → 4.7.1 |
| CVE-2025-63784 / GHSA-r4cg-5xmx-26h7 | Onlook | OAuth callback trusts `X-Forwarded-Host` | 0.2.32 |
| CVE-2026-40039 / GHSA-qx2h-p95p-57w8 | Pachno | Unvalidated `return_to` after login | 1.0.6 |

## Phase 5 — Report and remediation

**Impact ladder for the title:** bare external redirect — "Open
redirect in X, enables credible phishing" (Low–Medium, expect
pushback); redirect carrying a secret — "Reset-code disclosure via
host-header-derived link construction" (High); OAuth/code capture —
"Authorization code delivered to attacker-controlled callback"
(High–Critical). Title the chain, not the 302.

**Evidence pair:** the request (parameter value or poisoned headers)
and the landing — the response's `Location`/the generated link, plus
the final host the browser reached. For constructed links, the
emailed/generated URL verbatim. One request, one landing, no victim.

**Code pairs** — the vulnerable shapes and the fix:

```go
// VULNERABLE (the Miniflux shape): "is it absolute?" is the wrong question
u, _ := url.Parse(returnTo)
if u.IsAbs() {          // false for "//attacker.example" — passes the check
    http.Error(w, "bad redirect", 400)
    return
}
http.Redirect(w, r, returnTo, http.StatusFound)
```

```javascript
// VULNERABLE (substring allowlist)
if (next.startsWith("/")) { location.href = next; }   // "//attacker.example" starts with "/"
if (next.includes("target.example")) { location.href = next; }  // "evil-target.example" contains it
```

```go
// SECURE — map opaque ids to fixed paths server-side; never treat the value as a URL
var allowedPaths = map[string]string{"home": "/dashboard", "docs": "/docs"}
if p, ok := allowedPaths[id]; ok {
    http.Redirect(w, r, p, http.StatusFound)
}
// or: parse, then allowlist the hostname and scheme explicitly
u, err := url.Parse(next)
if err != nil || u.Host == "" || !allowedHosts[u.Hostname()] || (u.Scheme != "https" && u.Scheme != "") {
    http.Error(w, "bad redirect", 400)
    return
}
```

**Remediation notes:** allowlist parsed hostnames (post-parse, not
substring); prefer id→path mapping over URL pass-through; validate
`X-Forwarded-Host`/`Forwarded` against the deployment's trusted
domains before link construction — or strip them at the proxy; an
interstitial warning page for unavoidable external hops. CSP
`navigate-to` circulates as a fix in secondary sources — it is not
implemented by browsers; do not accept it as remediation.

## Falsifiable closeout claims

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The destination can be made external | every Phase 3 payload keeps the hop on-origin |
| Constructed links honor request headers | poisoned `X-Forwarded-Host`/`Forwarded` never appears in generated URLs |
| A secret rides the redirect | no token/code/echo in the landing URL or generated link |
| The redirect is reachable inside an auth flow | OAuth/SSO hops all validate destination before code delivery |

## Appendix — tooling in prose

- **OpenRedireX** (devanshbatham) — payload fuzzing across a
  parameter: give it a URL with a `FUZZ` keyword and a payload list,
  it reports which payloads produce external landings. Use against
  already-authorized, already-discovered candidates; it does not
  replace Phase 0.
- **Oralyzer** — parameter-level open redirect analysis including
  DOM and CRLF adjacency checks; a fast second opinion on a single
  endpoint.
- **Burp Suite** — Intruder with the Phase 3 payload list,
  follow-redirects on, grep-match on `Location:`; the site-map
  search with the 0.2 markers finds candidates passively.
- **One-shot confirmation** — any HTTP client that follows
  redirects; compare the final URL's host against the origin
  (`requests.get(url, allow_redirects=True).url` is the whole test).

All automation against authorized scope only; the manual canary pair
(Phase 1) remains the reportable evidence.
