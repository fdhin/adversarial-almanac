---
class: session-management
kind: bug-bounty-methodology
audience: ai-agent
version: 1.0
source: "authored to vault conventions; rewritten, not imported, from aw-junaid/bug-bounty Session Fixation methodology + cheatsheet (MIT; local clone accessed 2026-12-15) plus OWASP WSTG session-management testing; every CVE anchor verified against primary records at write time"
provenance: "upstream-only (owner-approved 2026-12-15, resolving the wave-1 session-fixation placement question): CVE anchors re-checked — GLPI CVE-2026-23624 (cve.org/NVD; 0.71–<10.0.23, <11.0.5; fixed 10.0.23/11.0.5), open-webui CVE-2024-7053 / GHSA-43g4-487m-5q6m (≤0.3.8), IBM Sterling CVE-2024-45651 / GHSA-rvm5-9pv9-2rrc (6.1.0/6.2.0/6.3.0), OliveTin CVE-2026-30224 / GHSA-gq2m-77hf-vwgh (fixed 3000.11.1 — OliveTin's real version scheme); zero corpus evidence by design"
---

# Session Management Methodology

Companion overview: [[session-management]]. Tools are named in prose;
the tools vault owns their reference pages. Boundary dispatch: the XSS
that *delivers* a fixation payload belongs to the xss class; header
injection delivery belongs to the header-injection class; the
stateless-token analogue (JWT revocation, token rotation) is the tech
vault's jwt unit; crypto attacks on cookie *contents* (padding
oracles, bit-flipping) are the cookie-padding class. This playbook
owns the identifier's lifecycle.

**Audience and rules:** an agent executing an authorized engagement.
Every probe uses accounts you control; the "victim" in a fixation
chain is your own second account until impact is proven. No volume:
each lifecycle probe is a handful of requests.

**Goal invariant:** an identifier that is known, predictable, or
undead, carrying an identity it should not. You prove one lifecycle
transition is missing; the chain to account takeover is the report.

## 1. The model in one page

A session identifier walks five states — issue, transport, use,
rotate-on-auth, invalidate-on-logout/expiry. The class is the missing
transition. Work it in order: map the surface, diff the rotation,
test invalidation, audit transport, check quality.

### Where the money is (triage priority)

1. **Rotation failure** (fixation) — planted identifier becomes the
   victim's authenticated session. The account-takeover class.
2. **Invalidation failure** — session survives logout / browser
   closure / password change. A persistence primitive for any stolen
   identifier; also the GLPI shared-workstation shape.
3. **Transport exposure** — session id in URL, cookie without
   `Secure`/`HttpOnly`/`SameSite` discipline: turns other bugs into
   session theft.
4. **Insufficient expiration** — a session lifetime wildly beyond
   policy; compounds every other finding.
5. **Predictable identifiers** — lowest-frequency, highest-payoff
   minting flaw; Sequencer territory.

### Triage intake — three answers that set the plan

1. **Does a pre-auth session exist?** A `Set-Cookie` on the login
   page before authentication = fixation candidate. No pre-auth
   session: the fixation rows narrow to URL-acceptance and
   cross-origin planting.
2. **What is the transport?** Cookie (audit attributes), URL
   parameter (acceptance test + exposure), both (Java/PHP-era apps).
3. **What does logout actually do?** Replay the pre-logout identifier
   once — the answer sorts the invalidation branches.

## Phase 0 — Map the session surface

### 0.1 Identify the identifier

Cookie names by stack:

| Stack | Default name | URL form |
|---|---|---|
| Java/J2EE | `JSESSIONID` | `;jsessionid=<value>` path suffix |
| PHP | `PHPSESSID` | `?PHPSESSID=<value>` |
| ASP.NET | `ASP.NET_SessionId` | `/(S(<value>))/` path form |
| Django | `sessionid` | (config-dependent) |
| Express/Node | `connect.sid` | — |
| Rails | `_<app>_session` | — |

### 0.2 Transport audit (one curl, read the whole line)

```bash
curl -sI https://target.example/login | grep -i set-cookie
```

Record per attribute: `HttpOnly` (JS-read protection), `Secure`
(HTTPS-only), `SameSite` (`Strict`/`Lax`/`None` — `None` requires
`Secure`), `Domain` (a broad `.target.example` admits subdomain
tossing), `Path`, and the `__Host-`/`__Secure-` prefix (present =
pinning discipline). Grep the proxy history and page source for the
identifier appearing in URLs (`?sid=`, `;jsessionid=`,
`(S(...))`) — URL transport means log/proxy/`Referer` exposure by
default.

### 0.3 Lifecycle hooks

Note where the app transitions: login handler, logout action,
password-change flow, privilege change (role elevation), and session
expiry behavior (idle vs absolute). Each is a Phase 1/2 probe.

## Phase 1 — The rotation differential (the one-minute test)

Two accounts, one browser each (or cookie-jar snapshots):

1. Attacker context: visit the login page, capture the pre-auth
   session cookie value `S0`.
2. Plant: in a *second* context (your "victim" account's browser or
   a scripted client), set the session cookie to `S0`.
3. Authenticate the victim context with your own victim credentials.
4. Compare: did the cookie value change on login (`S0` → `S1`)? A
   rotation happened. Did it stay `S0`? The identifier the attacker
   knows is now authenticated as the victim — the fixation finding.

```bash
# scripted differential
curl -c pre.txt  https://target.example/login           # S0 lands in pre.txt
curl -b pre.txt -c post.txt -X POST \
     -d "username=victim&password=victim-pass" \
     https://target.example/login
diff pre.txt post.txt                                    # same value = finding
```

Also test URL acceptance in the same pass: request the login flow
with the identifier supplied in the URL form (`;jsessionid=S0`,
`?PHPSESSID=S0`, `/(S(S0))/`) and watch whether the server adopts it
and retains it post-login. OWASP's cookie-jar variant: snapshot the
jar before login, restore it after, and trigger an authenticated
function — success means the old identifier still authorizes.

## Phase 2 — Invalidation probes (the undead session)

With your own account's identifier, replay after each state change:

| Probe | Request | Finding if accepted |
|---|---|---|
| Logout replay | `logout`, then replay pre-logout cookie | Logout deleted the cookie, not the session (the OliveTin shape) |
| Browser-closure | replay after closing the session context | The IBM Sterling shape — server treats closure as nothing |
| Password change | rotate password, replay old identifier | Stolen session outlives the credential fix |
| Role/privilege drop | demote the account, replay | Session carries stale privileges |
| Idle/absolute expiry | replay past policy window | Insufficient expiration (CWE-613) |

One request each, all against your own account. The GLPI variant
needs no replay at all: on SSO deployments, log in, walk away
(simulate the workstation handover by keeping the context), and
authenticate as a second local user — inheriting the first user's
session artifacts is the finding.

## Phase 3 — Fixation delivery vectors (once rotation is proven absent)

The identifier must be planted on the victim; each vector's owning
class handles the injection itself — here is what the class needs:

| Vector | Plant mechanism | Owning class for the injection |
|---|---|---|
| URL parameter acceptance | link carrying `;jsessionid=` / `?PHPSESSID=` / `(S(...))` | this class (URL acceptance is a session behavior) |
| Scripted cookie write | XSS payload setting the session cookie | xss |
| `<meta http-equiv="Set-Cookie">` | HTML injection (works with scripting disabled) | header-injection / stored-HTML contexts |
| Response header injection | CRLF → forged `Set-Cookie` | header-injection |
| Subdomain cookie toss | controlled subdomain sets `cookie=value; Domain=.target.example` | this class — requires a co-hosted app or takeover |
| Cross-site cooking | `<img src="https://target.example/...?sessionid=S0">` priming URL acceptance | this class + open-redirect adjacency |

Note on the subdomain toss: the planted cookie must *outrank or
out-shape* the real one (name/path/host match, or the target reads
the first match); test which cookie the server actually honors.
Defense side is the `__Host-` prefix — a prefixed cookie cannot be
set from a subdomain or without `Secure`.

## Phase 4 — Escalation branches and verified anchors

### 4.1 Verified CVE anchors

| CVE / record | Product | Lifecycle failure | Gate |
|---|---|---|---|
| CVE-2026-23624 | GLPI | SSO-authenticated user steals a session opened by another user on the same machine | 0.71–<10.0.23, <11.0.5 → fixed 10.0.23 / 11.0.5 |
| CVE-2026-30224 / GHSA-gq2m-77hf-vwgh | OliveTin | Logout clears the browser cookie; the SID stays valid server-side until expiry (default ≈1 year) | fixed 3000.11.1 (their real version scheme) |
| CVE-2024-45651 / GHSA-rvm5-9pv9-2rrc | IBM Sterling Connect:Direct Web Services | Session not invalidated on browser closure; authenticated user can impersonate another | 6.1.0 / 6.2.0 / 6.3.0; CWE-613 |
| CVE-2024-7053 / GHSA-43g4-487m-5q6m | open-webui | Session cookie `SameSite=Lax` without `Secure` → cross-origin plain-HTTP exfiltration of the admin cookie via an embedded markdown image; admin takeover | ≤0.3.8; the exposure chain is the class-relevant half — the injection is XSS-class |

### 4.2 Chain framing for the report

Fixation: "attacker-known session identifier becomes the victim's
authenticated session" — evidence is the differential (planted value,
post-login value, authenticated request from the attacker context).
Invalidation: "session survives logout/password rotation" — evidence
is the replay pair. Transport: "session identifier exposed to
[cross-origin HTTP / URL logs / Referer]" — cite the attribute or
parameter, then the exfiltration you demonstrated. The stateless
variant (token revocation) has its own method in the tech vault's
jwt unit — dispatch there for JWT-bearer targets.

## Phase 5 — Report and remediation

**Impact ladder for the title:** rotation failure with a delivery
vector — "Session fixation to account takeover" (High); invalidation
failure — "Session persists after logout/credential rotation"
(Medium–High, scales with what the session reaches); transport
exposure alone — usually a chain component, report with its
consumer. CWE anchors: 384 (fixation), 613 (insufficient
expiration).

**Evidence package:** the cookie-jar snapshots (pre-auth, planted,
post-login), the replay request/response pair after logout, the
`Set-Cookie` line under audit — and for fixation, one authenticated
request made from the attacker's context proving the inherited
identity.

**Code pairs:**

```java
// VULNERABLE — authenticates into the presented session, no rotation
private void auth(LoginContext lc) throws LoginException {
    lc.login();                      // the old session value survives, now elevated
}
```

```java
// SECURE — invalidate, re-issue, then authenticate
private void auth(LoginContext lc, HttpSession session, HttpServletRequest req) throws LoginException {
    session.invalidate();            // kill the pre-auth value server-side
    HttpSession fresh = req.getSession(true);   // new identifier
    lc.login();
}
```

```php
// PHP, the one-line fix in the login handler
session_regenerate_id(true);        // rotate, delete the old session file
```

**Remediation notes:** rotate on every privilege change (login,
elevation, re-auth); invalidate server-side on logout and password
change; reject session identifiers from URLs (disable URL
session-id propagation in framework config); ship the cookie with
`HttpOnly`, `Secure`, appropriate `SameSite`, narrow `Domain` — or
the `__Host-` prefix, which enforces host-pinning by construction;
keep idle and absolute expiries short and independent.

## Falsifiable closeout claims

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| A planted identifier becomes the authenticated session | post-login cookie differs from planted value in every context (Phase 1) |
| The session survives logout / browser closure / password change | every replay after each transition 401s (Phase 2) |
| The identifier is exposed in transport | no URL acceptance, attributes complete (`HttpOnly`/`Secure`/`SameSite`) |
| Identifiers are predictable | Sequencer-grade entropy analysis finds no structure |
| SSO handover inherits another user's session | second-user authentication gets a fresh identifier (the GLPI probe) |

## Appendix — tooling in prose

- **Burp Suite** — Repeater for the scripted differential (swap the
  cookie, re-send, diff the `Set-Cookie`); Sequencer for identifier
  entropy (capture many tokens, read the randomness analysis before
  claiming predictability); the site-map search for session-shaped
  URL markers.
- **OWASP ZAP** — the active-scan session-management policy and the
  "Session Management" alert family; a fast second opinion, not the
  reportable evidence.
- **curl + a diff** — the whole rotation and invalidation battery is
  two cookie jars and `diff`; the reportable pair comes from your own
  two accounts, never a victim.
- **Browser dev tools** — the cookie editor for the two-context
  fixation differential (plant `S0` in the victim context by hand).
