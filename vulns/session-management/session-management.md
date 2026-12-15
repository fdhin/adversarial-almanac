---
class: session-management
kind: overview
audience: offensive-security
family: logic
aliases: [session fixation, session lifecycle, insufficient session expiration]
provenance: "upstream-only (owner-approved 2026-12-15, resolving the wave-1 session-fixation placement question): aw-junaid/bug-bounty Session Fixation methodology + cheatsheet (MIT; local clone accessed 2026-12-15) + OWASP WSTG session-management testing (SESS) + MDN Set-Cookie reference; CVE anchors verified against primary records at write time (CVE-2026-23624 via cve.org/NVD, GHSA-43g4-487m-5q6m, GHSA-rvm5-9pv9-2rrc, GHSA-gq2m-77hf-vwgh); zero corpus evidence by design; rewritten, not imported"
---

# Session Management

> The session's lifecycle is a promise the UI makes and the backend has to keep — and every transition (issue, rotate, invalidate) is a place where it quietly doesn't.

## What it is

A session is a server-side (or token-encoded) bundle of authentication state addressed by an identifier the client carries. The class covers failures of that identifier's **lifecycle**: issued without rotation on privilege change (session fixation), invalidated on the client but not the server (zombie sessions after logout), exposed through its transport (URL parameters, missing `Secure`/`HttpOnly`/`SameSite`), left alive far past any reasonable window (insufficient expiration), or minted with predictable values. The finding shape is always the same: an identifier the attacker knows, can predict, or can outlive, attached to an identity it should no longer carry.

Two confusions to drop first. Session **fixation** is not session **hijacking**: hijacking steals an established session after login; fixation *plants* a known identifier on the victim *before* login and waits for authentication to elevate it. And **logout is not invalidation**: clearing the browser's cookie removes the client's memory of the session, not the server's — an identifier replayed after logout proves which side actually dropped the state. The most useful mental model is a state machine whose transitions (issue → use → rotate on auth → invalidate on logout/expiry) each have a code path, and a bug is any transition that is missing, cosmetic, or keyed to the wrong side.

Impact honesty: a pure fixation primitive needs a delivery vector (URL parameter acceptance, XSS, header injection, subdomain cookie toss) plus a victim interaction — report the *chain*, with the delivery and the elevation both demonstrated. The lifecycle failures with no victim interaction pay better: a session that survives logout or browser closure is a persistence primitive for any stolen identifier, and an SSO deployment that lets one workstation user inherit another's session is an impersonation bug outright.

## The anatomy that matters on an engagement

The chain, with the misbehavior surface at each link:

    identifier issue     (server mints; quality = entropy, format leaks stack)
        -> transport     (cookie attributes | URL parameter | header)
        -> use           (every request presents it)
        -> rotate        (on login / privilege change — the transition that must exist)
        -> invalidate    (logout, expiry, browser closure — server-side, or not)

Three structural properties drive most findings:

- **Rotation on authentication is the whole fixation defense.** An app that accepts any presented identifier and re-authenticates *into the same session value* converts a planted cookie into the victim's authenticated session in one step. The pre-login/post-login cookie diff is the one-minute test.
- **The identifier is only as protected as its transport.** A session id in a URL leaks to logs, proxies, `Referer`; a cookie without `Secure` crosses plain HTTP; without `SameSite` discipline it rides cross-site requests. Transport failures are the exposure half of every fixation or replay chain.
- **Invalidation is server-side state; logout is client theater.** Deleting the cookie is what the browser does; removing the session from server storage is the fix. When only the first happens, every captured identifier gains a lifetime measured in the session store's default expiry — which defaults are usually measured in hours to *years*.

## Where you'll meet it

- **Login flows that issue pre-auth sessions** — any app that sets a session cookie on the login *page* before credentials are checked carries a fixation candidate.
- **SSO and federated authentication** — externally-authenticated users inherit sessions keyed to workstation artifacts; shared-machine deployments are the canonical victim (GLPI's SSO variant).
- **Remember-me and long-lived session stores** — generous default expiries turn a stolen cookie into a durable credential.
- **Stateless token deployments** — the JWT analogue (revocation, logout, rotation) is the tech vault's jwt unit's territory; the class-generic lifecycle model here dispatches to it.
- **Product-CVE homes** — verified anchors: GLPI (SSO session stealing on shared workstations), OliveTin (logout clears the cookie, server session lives on), IBM Sterling Connect:Direct (session survives browser closure), open-webui (session cookie `SameSite=Lax` without `Secure` — cross-origin exfiltration chain).

## Reading the app's mind

Five facts predict a session-managing target's behavior — each expands into a full method in [[session-management-bug-bounty|the playbook]]:

1. **Cookie names leak the stack** — `JSESSIONID`, `PHPSESSID`, `ASP.NET_SessionId`, `sessionid` (Django), `connect.sid` (Express), `_app_session` (Rails); each framework carries its own URL-parameter session forms and its own rotation API.
2. **URL session acceptance is a framework-era leftover that still ships** — `;jsessionid=` (Java), `?PHPSESSID=` (PHP), `(S(...))` (ASP.NET): the app accepts the identifier from the URL when cookie transport fails.
3. **`Set-Cookie` attributes are the transport audit** — missing `HttpOnly`, missing `Secure`, lax `SameSite`, a broad `Domain` — each absence is one exposure branch.
4. **Rotation APIs exist per framework and are one line** — `session_regenerate_id(true)` (PHP), `session.invalidate()` + new session (Java), `Session.Abandon()` (ASP.NET): their absence in the login handler is the finding.
5. **Server-side expiry defaults are generous** — session stores routinely outlive the logout button by hours or years; the replay-after-logout probe is one request.

## Where to go next

[[session-management-bug-bounty|Session Management playbook]] — surface discovery (cookie/URL markers, attribute audit), the rotation differential, fixation delivery vectors, replay-after-logout and shared-workstation probes, verified CVE anchors with version gates, and report-grade remediation code pairs.
