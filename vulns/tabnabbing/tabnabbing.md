---
class: tabnabbing
kind: overview
audience: offensive-security
family: logic
aliases: [reverse tabnabbing, tabnabbing, opener hijacking]
version: 1.0
source: "authored to vault conventions; rewritten, not imported, from aw-junaid/bug-bounty Tabnabbing methodology + cheatsheet (MIT; local clone accessed 2026-12-15); opener/COOP semantics verified against MDN (Window.opener, rel=noopener, Cross-Origin-Opener-Policy) at write time"
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT; accessed 2026-12-15) + MDN Web API documentation (Window.opener, window.open, rel=noopener/noreferrer, Cross-Origin-Opener-Policy), OWASP reverse-tabnabbing guidance; thin source, kept proportionally lean; zero corpus evidence by design; CVE anchor verified against its primary advisory record (CVE-2025-63522 / GHSA-w756-rf26-7rmr, FeehiCMS 2.1.1, CWE-1021, CVSS 4.6, no fix listed); the source's 'affected countries' field and misnamed CWE were dropped/corrected"
---

# Tabnabbing

> The page you trust, replaced behind your back: a link opens a new tab, and the new tab reaches back and rewrites the old one.

## What it is

Two attacks share the name. **Reverse tabnabbing** is the opener-handle bug: a page that renders an external link with `target="_blank"` (or calls `window.open`) gives the new page a `window.opener` reference to itself. The handle is not same-origin-restricted for navigation — cross-origin, the opened page can still assign `window.opener.location`, silently replacing the trusted tab with a replica login page while the victim is looking at the new tab. **Tabnabbing proper** (Raskin, 2010) needs no handle at all: an inactive tab the user left open swaps its own content, favicon, and title for a fake login when it detects inattention — by script, or by `meta refresh` even with JavaScript disabled.

The attack works because of how people use tabs, not how browsers parse them: a tab the user already had open and authenticated to is trusted on return, and the URL bar is rarely re-checked. The lure is inverted from classic phishing — the victim never clicks a suspicious link; their own page changes underneath them after the click they did intend.

Impact honesty first: modern browsers implicitly apply `noopener` to `target="_blank"` anchors (Chrome/Edge from 88, Firefox from 79, Safari from 12.1), so the classic reverse-tabnabbing reach is now a legacy-browser question or a `window.open`-features question. The reportable defect concentrates in applications that render attacker-influenced links — comments, forum posts, profiles — without `rel="noopener"`: the navigation primitive is real, the credential-capture chain needs a phishing page you must only describe, never deploy. `Cross-Origin-Opener-Policy: same-origin` severs the handle at the browser level and is the deployed defense to check before writing a report.

## The anatomy that matters on an engagement

Every reverse tabnabbing flows through the same chain, and each link is where misbehavior — and defense — lives:

    trusted page (renders user-submitted or external links with target=_blank)
        -> new tab opens        (window.opener populated unless noopener / COOP severs it)
        -> attacker page        (holds the cross-origin opener handle)
        -> navigation           (window.opener.location = replica page)
        -> victim returns       (authenticates into the replica)

Three structural properties drive most findings:

- **The handle survives cross-origin.** A cross-origin `opener` exposes a limited property set — `location` (with `href`/`replace`), `closed`, `postMessage`, `focus`/`blur`, `frames`, `length`, `top`, `parent` — and `location` alone is the whole attack. Same-origin openers hand over the full window.
- **The defense is a link attribute, not a header.** `rel="noopener"` on the anchor (or `noopener` in `window.open`'s feature string) is the per-link fix; `Cross-Origin-Opener-Policy: same-origin` is the only response-header control. Applications that build anchors from user content must apply the attribute at every render site.
- **The scriptless variant owns the tab, not the opener.** Raskin's original shape is a page swapping *itself* on inattention — no handle, no framing, no link; purely attention-based, and immune to every opener defense.

## Where you'll meet it

- **User-content link rendering** — comment sections, forums, wiki pages, profile link fields: the class's product-CVE home (FeehiCMS 2.1.1, comments management, CVE-2025-63522).
- **Webmail and messaging clients** rendering links from messages in a new tab.
- **Portals and CMS "external link" features** — any template that decorates untrusted URLs with `target="_blank"`.
- **Popup flows with privileged parents** — OAuth/SSO popups and payment windows opened over an authenticated parent: the opener handle navigates the parent, which is also the delivery step of DoubleClickjacking ([[clickjacking]]).

## Reading the app's mind

Five facts predict how a link-rendering target behaves — each expands into a full probe in [[tabnabbing-bug-bounty|the playbook]]:

1. **Cross-origin opener is navigation-only, and that is enough.** The limited property set includes `location`; everything the attack needs.
2. **`target="_blank"` is implicitly safe in current browsers, explicitly unsafe in old ones.** The defect still matters wherever the app controls the fleet's browsers or supports legacy clients — and `window.open` without `noopener` in the feature string still passes the handle.
3. **`rel="noreferrer"` implies `noopener`** but also strips the Referer header — sites that need referrer analytics should use `noopener` alone; check which the app emits and why.
4. **`Cross-Origin-Opener-Policy: same-origin` cuts the handle server-side.** No opener reference crosses the boundary, anchor attributes notwithstanding.
5. **The swap is timed, not instant.** Real-world payloads wait for a `blur` event or a delay — the victim is on the new tab when the old one changes. Probe with the same timing, and expect the replica to copy the favicon and title.

## Where to go next

[[tabnabbing-bug-bounty|Tabnabbing playbook]] — link-render surface discovery, the opener canary on your own accounts, the variant table (`window.open` features, `rel=opener`, scriptless meta refresh), the verified FeehiCMS anchor, and report-grade code pairs.
