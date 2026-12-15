---
class: clickjacking
kind: bug-bounty-methodology
audience: ai-agent
family: logic
aliases: [UI redressing, UI redress attack, likejacking, frame clicking]
version: 1.0
source: "authored to vault conventions; rewritten, not imported, from aw-junaid/bug-bounty Clickjacking methodology + cheatsheet (MIT; local clone accessed 2026-12-15); framing-defense facts verified against MDN and the OWASP Clickjacking Defense Cheat Sheet; DoubleClickjacking mechanics verified against the researcher's writeup and OWASP WSTG"
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT) as the seed source; upstream-lean by design — OWASP Clickjacking Defense Cheat Sheet, OWASP WSTG (Clickjacking, DoubleClickjacking), MDN (X-Frame-Options, CSP frame-ancestors, meta-CSP limitation), DoubleClickjacking research (Paulos Yibelo, 2024); sibling CVEs verified against primary records and reclassified as browser-UI spoofing: CVE-2022-28872 (F-Secure, <19.0), CVE-2022-38472 / GHSA-rr53-g8m7-wrvf (Firefox <104, ESR <91.13/<102.2); the source's named-victim 'real-world examples' were unverifiable study-note fabrications and are excluded; zero corpus evidence by design"
---

# Clickjacking Methodology

Companion overview: [[clickjacking]]. Tools are named in prose; the
tools vault owns their reference pages. Extension-UI clickjacking
lives in the technology vault's browser-extension unit; the OAuth flow
rules around consent screens live in its oauth unit — this playbook
owns the class-generic framing method and dispatches to both.

**Audience and rules:** an agent executing an authorized engagement.
The PoC runs against **your own account** in the target — you frame
the page, you click, you watch your own settings change. Never drive
a real user through an overlay; phishing-grade social engineering is
out of scope unless the program explicitly authorizes it. Prove the
click lands, describe the harm.

**Goal invariant:** a click the victim aims at attacker content
completes a sensitive action on the target origin, inside the
victim's authenticated session.

## 1. The model in one page

Embed the target's sensitive page in a transparent frame, position a
lure over the real control, and the victim's click executes the
control for you. Work it in order: enumerate pages where one click
completes an action, audit the framing response of each, confirm in a
browser on your own account, then escalate by what the action grants.
The action's value is the finding; the missing header is only the
enabler.

### Where the money is (triage priority)

1. OAuth/SSO consent screens — a single stolen click grants an
   application long-lived access to the account.
2. Destructive or security-changing account actions — delete
   account, disable MFA, change recovery email, generate API tokens.
3. Payment and transfer confirmations.
4. Pre-auth sensitive actions — still clickable, but impact is
   bounded by what an unauthenticated session can do.

### Triage intake — four answers that set the plan

1. **What completes in one click?** Pages requiring typed input or a
   separate confirmation step resist the classic overlay (they remain
   exposed to drag-and-drop and double-click variants).
2. **What does the response send?** `X-Frame-Options`
   (`DENY`/`SAMEORIGIN`/absent/`ALLOW-FROM`), CSP `frame-ancestors`
   (and its allowed-ancestor list).
3. **Does the action need the session?** `SameSite` cookies change
   the calculus — pre-auth actions ignore them entirely.
4. **Can the page render in a frame, in a real browser?** The header
   audit predicts; the browser confirms.

## Phase 0 — Enumerate the sensitive-action surface

### 0.1 Action inventory

Walk the application (authenticated) and list every state-changing
control reachable by a click: consent/authorize screens, delete and
deactivate buttons, email/MFA/password-change confirmations, token
generation, permission toggles, transfer and purchase approvals. For
each, note the interaction shape: single click, click-then-confirm,
or typed confirmation — the first is the target.

### 0.2 Per-response framing audit

The defense is per-response; audit every variant of every action
page:

    curl -sI "https://target.example/settings/delete-account" | grep -iE "x-frame|content-security"

Check the full set: the desktop page, the mobile endpoints, popup
window variants, error responses, and legacy subdomains — the
missed variant is the finding. Two configuration traps worth probing
explicitly:

- **nginx `add_header` without `always`** applies only to a subset of
  status codes — error responses (4xx/5xx) lose the framing header.
- **ALLOW-FROM reliance**: modern browsers ignore the entire
  `X-Frame-Options` header when they meet this obsolete directive —
  treat an ALLOW-FROM-only response as unprotected.

### 0.3 SameSite posture

Read the session cookie's attributes. `SameSite=Strict`/`Lax` strips
the authenticated context from a cross-site frame — the overlay
loads, the click fires, the action fails as anonymous. That kills
classic clickjacking for that action but not the pre-auth actions,
not top-level window variants, and not flows where the session rides
a token in the URL.

## Phase 1 — Canary confirmation

Build the minimal PoC page and open it in a browser where you are
authenticated to the target on **your own account**:

```html
<!-- poc.html — proof against your own account only -->
<style>
  iframe { position:absolute; width:800px; height:600px;
           opacity:0; z-index:2; border:none; }
  .lure   { position:absolute; top:220px; left:320px; z-index:1; }
</style>
<div class="lure">Click to claim your reward</div>
<iframe src="https://target.example/settings/delete-account"></iframe>
```

Confirm in order: the frame **renders** (content visible through
devtools, not refused), a click on the lure **reaches the framed
control** (watch the network tab fire the action request), and the
action **completes** (your own account shows the changed state).
Scope discipline: never deliver this page to another user; the
report carries the HTML as an artifact, not a live lure.

## Phase 2 — Capability mapping

| Observation | Verdict | Escalation path |
|---|---|---|
| Frame renders, single-click action completes | Full clickjacking | Phase 4 branches |
| Frame renders, action needs typing/confirmation | Multi-step sequences only | Drag-and-drop, double-click variants |
| Frame refused (XFO/CSP enforced) | Framing gate holds | Check 0.2 variants, proxies, ALLOW-FROM, allowed ancestors |
| Frame renders but action 401s in-frame | SameSite stripped the session | Pre-auth actions still exposed; token-in-URL flows |
| Page unframeable but openable top-level | Classic framing dead | DoubleClickjacking exposure check (3) |

## Phase 3 — Bypass and variant classes

Run the ladder against every page whose gate held. Each row defeats a
specific defense shape:

| Technique | Defeats |
|---|---|
| `sandbox="allow-scripts allow-forms"` (no `allow-top-navigation`) | Client-side frame busting — the framed page cannot reassign `top.location` |
| `onbeforeunload` prompt on the parent page | Frame-busting navigations — the dialog stalls the unload, the frame stays |
| Redirect-hop framing (frame a URL on the target origin that 30x's to the protected page) | Per-response enforcement where the intermediate response carries no framing header (browser-dependent — verify) |
| Takeover of an allowed `frame-ancestors` ancestor | Allowlists naming a takeable or burned subdomain of the target |
| `X-Frame-Options: ALLOW-FROM` on the target | Nothing needed — modern browsers ignore the whole header |
| Proxy-in-path header stripping | Deployments whose front end drops `X-Frame-Options` (OWASP WSTG notes proxies do this) |
| DoubleClickjacking (window swap, no frame) | `X-Frame-Options`, `frame-ancestors`, and `SameSite` together — the target page is a top-level window, so framing rules never engage |

Notes on the last row — the frameless variant: the attacker page
opens an overlaid window (a fake captcha asking for a double-click)
and uses its opener handle to navigate the parent window to the
sensitive page; the first click's `mousedown` closes the overlay, and
the second click lands on the now-exposed real control. The same
opener navigation is the [[tabnabbing]] class's primitive. Exposure
check: does the sensitive page complete an action from a click that
arrives immediately after render, with no earlier interaction on that
page? OWASP's defense guidance for this variant is interaction-based
— defer enabling the control until a delay or a non-mouse gesture —
because the header pair does not cover it.

## Phase 4 — Escalation branches

### 4.1 OAuth consent grant

The consent screen is the crown target: one click binds an
attacker-chosen application to the victim's account. Enumerate the
authorization endpoint's framing posture and the granted scopes; the
flow-specific rules (redirect validation, state handling) belong to
the technology vault's oauth unit — the class-level claim is
"consent grant reachable through an overlay".

### 4.2 Multi-step sequences

Longer actions yield to staged framing: reveal one layer per victim
interaction, repositioning the frame so each click advances the real
flow. Worth it only for high-value actions (MFA disable,
recovery-email change) that require a confirmation click rather than
typed input.

### 4.3 Likejacking and widget abuse

Social engagement buttons under arbitrary lures — impact is content
distribution, usually triaged low; report when the platform's program
counts engagement forgery.

### 4.4 Extension-UI redressing

Framing an extension's privileged page (options/popup) to steal a
permission-granting click — the browser-extension unit of the
technology vault owns the surface constraints
(`web_accessible_resources`) and dispatches here for the overlay
method.

### 4.5 Sibling CVE anchors (browser-UI spoofing, not clickjacking)

Two verified CVEs circulate in study notes as clickjacking; their
primary records describe **address-bar/origin spoofing** — the same
user-trust seam through a different mechanism:

| CVE | Product | Verified shape | Affected → Fix |
|---|---|---|---|
| CVE-2022-28872 | F-Secure SAFE browser (Android) | Phishing with address-bar spoofing when navigation fails in a loop (CNA CVSS 4.3) | <19.0 → 19.0 |
| CVE-2022-38472 / GHSA-rr53-g8m7-wrvf | Mozilla Firefox | XSLT error handling associates attacker content with another origin shown in the address bar (CVSS 6.5) | <104; ESR <91.13, <102.2 |

Cite them for what they are; a report calling them clickjacking
inherits the mislabel.

## Phase 5 — Report and remediation

**Impact framing for the title:** name the action, not the missing
header. "One-click account deletion via UI redress on
`/settings/delete-account`" — not "missing X-Frame-Options". State
what the stolen click completes, on whose session, and what the
action grants or destroys.

**Evidence pair:** the PoC HTML (the exact overlay page, as a report
artifact) plus a screenshot sequence on your own account — the framed
page under the lure, and the completed action's result (the settings
page changed, the consent granted, the deletion confirmation in your
own account). Attach the action endpoint's raw response headers
showing the absent/ineffective framing defense.

**Remediation (report-grade):**

```nginx
# nginx — both layers, on every response, errors included
add_header X-Frame-Options "DENY" always;
add_header Content-Security-Policy "frame-ancestors 'none';" always;
```

```http
# HTTP response — the primary control plus the legacy belt
X-Frame-Options: DENY
Content-Security-Policy: frame-ancestors 'none'
```

Set both on every response carrying a sensitive control: CSP
`frame-ancestors` is the modern directive (a meta-tag CSP cannot
carry it), `X-Frame-Options` is the legacy belt. Session cookies
should carry `SameSite=Strict` or `Lax` to strip the authenticated
context from cross-site frames — with the caveat that this helps
only authenticated actions and does nothing against the frameless
variant. For the highest-value controls (OAuth consent, MFA change),
add an interaction requirement — type-to-confirm or a deferred
button that enables only after a non-mouse gesture — which is the
OWASP-documented defense for DoubleClickjacking, since no header
covers it. Client-side frame busting alone is not a fix: the
`sandbox` row in Phase 3 defeats it by design.

## Falsifiable closeout claims

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The action page can be framed | the browser refuses the frame on every endpoint variant (desktop, mobile, error, popup) |
| The stolen click completes the action | the action requires typed input or a separate confirmation your sequence cannot deliver |
| The session rides the frame | the in-frame request arrives unauthenticated (`SameSite` enforced) |
| The framing defense is effective as deployed | `DENY`/`SAMEORIGIN`/`frame-ancestors` present on every variant — no ALLOW-FROM reliance, no stripped-header path |
| The page is exposed to the frameless variant | the control ignores a click arriving immediately after top-level render (deferred/interaction-gated) |

## Appendix — tooling in prose

- **Burp Clickbandit** — an engagement tool inside Burp Suite: load
  the target page in your browser through the proxy, record a click
  sequence on the real controls, and it emits a ready PoC page with
  the overlay positioned from your recording. The PoC generator for
  Phase 1 when hand-positioning is tedious; it ships in-suite only —
  a standalone `clickbandit.jar` CLI circulates in study notes and
  does not exist.
- **OWASP ZAP** — the active-scan clickjacking rule flags missing
  framing headers across the spidered surface; the cheap way to run
  the 0.2 per-response audit at scale.
- **CJExploiter** — a self-contained browser page for building
  clickjacking PoCs visually: enter the target URL, drag the overlay
  elements into position, export the exploit HTML. Same job as
  Clickbandit when Burp is not in the loop.
- **curl / any header probe** — the 0.2 audit instrument: one
  request per endpoint variant, grep for `x-frame` and
  `content-security-policy`.
- **XSSTracer** (tools vault page exists) — one-shot checker for
  clickjacking/X-Frame-Options and Host-header handling on a single
  host:port; a fast first pass on small scopes.

All automation against authorized scope only; the browser-verified
PoC on your own account (Phase 1) remains the reportable evidence.
