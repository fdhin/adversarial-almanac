---
class: clickjacking
kind: overview
audience: offensive-security
family: logic
aliases: [UI redressing, UI redress attack, likejacking, frame clicking]
version: 1.0
source: "authored to vault conventions; rewritten, not imported, from aw-junaid/bug-bounty Clickjacking methodology + cheatsheet (MIT; local clone accessed 2026-12-15); framing-defense facts verified against MDN (X-Frame-Options, CSP frame-ancestors, meta-CSP limitation) and the OWASP Clickjacking Defense Cheat Sheet at write time"
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT; accessed 2026-12-15) + OWASP Clickjacking Defense Cheat Sheet, OWASP WSTG Clickjacking article, MDN HTTP documentation, DoubleClickjacking research (Paulos Yibelo, 2024); the structure pass recorded clickjacking collapsing to near-zero corpus evidence (recon-checklist noise) — this is the owner-directed upstream-only class that collapse called for; rewritten, not imported; browser-UI-spoofing sibling CVEs verified against their primary records (CVE-2022-28872, CVE-2022-38472) and reclassified — neither is clickjacking proper"
---

# Clickjacking

> The user's click is the payload: overlay their trusted UI with your page, and they authorize what they never consented to.

## What it is

Clickjacking (UI redressing) is an attack in which a page the attacker controls embeds a page of the target in a transparent, precisely positioned frame, so a click the victim aims at the decoy lands on a real control inside the trusted page. Nothing is broken from the browser's point of view — the frame is a legitimate feature, the click carries the victim's authenticated session, the control obeys it. The failure belongs to the target: it lets itself be framed, and it lets one click complete a sensitive action. The victim is the confused deputy; their session is the authority being spent.

The family is wider than the single overlay. **Likejacking** is the shape tuned for social widgets — a hidden like/share/follow button under any lure. **Drag-and-drop and multi-step sequences** stack several revealed frames to walk the victim through a longer action one unintended interaction at a time, and cursor-tracking variants reposition the frame so the pointer is always over the real control. And the modern **DoubleClickjacking** (2024) abandons framing entirely: an overlaid window closes on the first click of a double-click while the window beneath is navigated to the sensitive page, so the second click lands on a real, top-level control. Framing defenses do not touch it, because nothing is framed.

Impact honesty first: a bare missing framing header on a content page is widely triaged as informative — no action, no impact. The class pays where a single click (or a short, click-shaped sequence) completes a state-changing or consent action on an authenticated page: an OAuth authorization grant, a delete-account confirmation, a transfer confirmation, a permission toggle. Judge every candidate by what a stolen click can complete, not by the absence of a header. The defense stack splits cleanly: `X-Frame-Options` (legacy but universal), CSP `frame-ancestors` (the modern control), `SameSite` cookies (an auth-context mitigation with documented holes), and client-side frame busting (legacy, with standard bypasses).

## The anatomy that matters on an engagement

Every clickjacking chain flows through the same links, and each is where misbehavior — and defense — lives:

    attacker page (decoy lure + hidden embedded target)
        -> framing gate    (X-Frame-Options / CSP frame-ancestors on the target's response)
        -> overlay         (CSS position/opacity/z-index; cursor tracking; window swap for the frameless variant)
        -> victim's click  (their authenticated session inside the frame or window)
        -> action          (consent grant, transfer, deletion, permission change)

Three structural properties drive most findings:

- **The protection is per-response and per-page.** Framing directives must ride every response of every page that carries a sensitive control — the mobile endpoints, the SSO popups, the error pages, and the legacy subdomains are the classic gaps, and a proxy in path that strips the header reopens the page.
- **The cookie rides the click, not a navigation you drive.** The victim's browser sends the authenticated session inside the frame; `SameSite=Strict`/`Lax` removes that context for cross-site frames — but the mitigation is void for actions that need no authentication (OWASP states this limit outright) and for the top-level navigations of the frameless variants.
- **Frameless variants escape the framing defense entirely.** DoubleClickjacking's target is a top-level window reached through an opener handle; `X-Frame-Options` and `frame-ancestors` govern embedding only, and the same opener handle is the [[tabnabbing]] class's primitive.

## Where you'll meet it

- **OAuth and SSO consent screens** — a single click authorizes an application; the highest-value target in the class.
- **Account settings** — delete/deactivate account, email or MFA change confirmations, API token generation, permission toggles.
- **Payment and transfer confirmations** — one-click purchase, transfer approval.
- **Admin panels behind SSO** — dashboard actions that assume the operator, not the page, is the verifier.
- **Browser-extension option pages** — the extension's privileged UI rendered in a frame; the technology vault's browser-extension unit owns that intersection and dispatches here.
- **Browser-UI spoofing siblings** — address-bar spoofing through navigation-failure loops (CVE-2022-28872, F-Secure SAFE browser before 19.0) and XSLT-error origin confusion (CVE-2022-38472, Firefox before 104 and ESR before 91.13/102.2): the same user-trust seam, but a spoofed URL display rather than a stolen click — adjacent, not this class.

## Reading the app's mind

Five facts predict how a framing-protected target behaves — each expands into a full bypass family in [[clickjacking-bug-bounty|the playbook]]:

1. **`ALLOW-FROM` is dead — and it kills the whole header.** Modern browsers that see `X-Frame-Options: ALLOW-FROM ...` ignore the header completely, so a page relying on it alone is framable.
2. **Header-only enforcement.** `X-Frame-Options` in a `<meta>` tag does nothing, and `frame-ancestors` cannot be delivered through a meta CSP — both defenses exist only as response headers.
3. **`sandbox` neuters classic frame busting.** An iframe with `allow-scripts allow-forms` but without `allow-top-navigation` cannot reassign `top.location`, so the standard busting one-liner dies.
4. **`SameSite` protects the session, not the page.** It removes the authenticated context from a cross-site frame — and does nothing for pre-auth actions or top-level windows.
5. **The impact question is one click.** Test the action page logged in and logged out; if the control completes without typing or a second confirmation, it is clickable — and the framing header is the only thing standing between it and the overlay.

## Where to go next

[[clickjacking-bug-bounty|Clickjacking playbook]] — sensitive-action enumeration, the per-response framing audit, browser-verified PoC construction on your own account, the bypass table (sandbox, ALLOW-FROM, frame-ancestors gaps, DoubleClickjacking), the verified sibling-CVE anchors, and report-grade remediation pairs.
