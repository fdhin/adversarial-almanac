---
technology: "Browser extensions (Chrome / Firefox add-on security surface)"
kind: bug-bounty-methodology
audience: ai-agent
status: upstream-only
family: web-platforms
version: "1.1"
last-refresh: "2026-12-02"
provenance: "upstream-only (pentest-book + primary sources); zero corpus evidence by design — owner-approved new-unit wave (PB-INGEST) 2026-11-13; manifest semantics and MV3 behaviors verified against Google's primary developer documentation (service-worker background, declarativeNetRequest replacing blocking webRequest, remote-code and arbitrary-string-execution ban). Zero CVEs by design — enrichment 2026-12-02 supersedes the 'zero CVEs' note: added a verified current-year advisory table weighted to the message-boundary class (CVE-2026-48294 Adobe Acrobat / HermeticReader, CVE-2026-15580 N-able PassPortal, CVE-2026-2345 Proctorio, Firefox CVE-2026-74960 runtime.Port hijack and CVE-2026-6755 postMessage source bypass), plus VULNERABLE/SECURE code pairs, a triage table, scope discipline, and a falsifiable-coverage closeout; MV3 behaviors re-verified against Chrome developer docs (declarativeNetRequest permission model, remotely-hosted-code ban, web_accessible_resources use_dynamic_url from Chrome 130, native-messaging allowed_origins/no-manifest-validation) and the Cyberhaven 2024 OAuth-phishing supply-chain wave"
source: "six2dez/pentest-book (others/browser-extension-security.md, no license — rewritten with attribution), accessed 2026-11-13; enrichment sources in References"
---

# Browser extension audit methodology

Companion overview: [[browser-extension]].

Scope: auditing a specific extension (Chrome or Firefox) for the capability and trust-model failures that turn it into an implant — excessive grants, broken message-boundary validation, privileged sinks reachable from web content, and native-messaging escalation. Decision inputs at every phase: is this grant justified, is this boundary validated, is this sink reachable.

## Where the money is (triage priority)

The manifest grades the ceiling; the message boundary decides whether a web page can reach it. Every high-impact 2026 extension advisory below is the same shape — a privileged listener that never checked who was talking to it (see the CVE table). Work the capability map first (Phases 0–1), then prove reach (Phases 2–3).

| Priority | Class | Typical extension shape | Typical severity |
|---|---|---|---|
| 1 | Unvalidated message bridge | content script forwards `window` messages, or background trusts any `onMessage`, without checking `event.origin` / `sender` | High–Critical |
| 2 | Privileged background reachable from the web | `externally_connectable` too broad, or a content-script relay, exposing `fetch`/`cookies`/`scripting` to page JS | High–Critical |
| 3 | XSS in extension context | `innerHTML`/`eval` fed by page data or messages, executing in `chrome-extension://EXTENSION_ID/` | High |
| 4 | Native-messaging escalation | content-reachable message path drives a weak native host → local code execution | Critical (when reachable) |
| 5 | Excessive capability grant | `<all_urls>` + `cookies` + `nativeMessaging` on a trivial extension — the implant-by-design finding | Medium–High |
| 6 | `web_accessible_resources` over-exposure | sensitive script/data loadable by any page; stable URL doubles as a fingerprint oracle | Medium–High |
| 7 | Storage as credential store | long-lived tokens/API keys in `chrome.storage.local`, readable by any extension-context XSS or local reader | Medium |
| 8 | Clickjacking the extension UI | popup/options page framed without protection, click stolen into a privileged action | Medium |
| 9 | Supply-chain / trust-model drift | bought-out, cloned, or OAuth-phished extension silently updated into a harvester | Contextual |
| 10 | Extension enumeration / fingerprinting | `web_accessible_resources` probing reveals which security tooling the victim runs | Low–Info |

Priorities 1–4 are where impact is proven and paid; 5–7 are the capability and exposure findings that compound them; 8–10 round out coverage. On a fresh target, grade the manifest, then hunt the message boundary — that order front-loads the severe findings.

## Phase 0 — Acquisition

Enumerate what exists, then get the code on disk for review.

**Precondition:** an extension ID (from the store URL `.../detail/<name>/EXTENSION_ID`, the enterprise force-install policy, or an on-disk profile). The ID is the stable identity you carry through every later phase.

```bash
# Store catalogs
# Chrome Web Store:  https://chrome.google.com/webstore/category/extensions
# Firefox Add-ons:   https://addons.mozilla.org/en-US/firefox/extensions/

# Enterprise force-install inventory (pinned by extension ID — the org's implant list)
reg query "HKLM\SOFTWARE\Policies\Google\Chrome\ExtensionInstallForcelist"
reg query "HKLM\SOFTWARE\Policies\Mozilla\Firefox\Extensions"
defaults read com.google.Chrome ExtensionInstallForcelist    # macOS

# On-disk copies of installed extensions
# Windows: %LOCALAPPDATA%\Google\Chrome\User Data\Default\Extensions\
# macOS:   ~/Library/Application Support/Google/Chrome/Default/Extensions/
# Linux:   ~/.config/google-chrome/Default/Extensions/
# Firefox: ~/.mozilla/firefox/PROFILE/extensions/

# Pull a Chrome extension by ID without installing it (CRX redirect endpoint)
curl -o extension.crx "https://clients2.google.com/service/update2/crx?response=redirect&prodversion=100.0&x=id%3DEXTENSION_ID%26installsource%3Dondemand%26uc"

unzip extension.crx -d extension_unpacked/    # CRX is a wrapped ZIP
unzip extension.xpi -d extension_unpacked/    # Firefox XPI is just a ZIP
```

Expected output: `unzip` lists `manifest.json` plus the script/HTML/asset tree. If `unzip` rejects the CRX, strip the CRX3 header (the `Cr24` magic plus a protobuf header precedes the ZIP) or re-download — the redirect endpoint occasionally serves an updated `prodversion`-gated build. On-disk store copies live under `EXTENSION_ID/<version>/`; the newest version directory is the installed build.

First read of `extension_unpacked/manifest.json`: `manifest_version` (2 or 3 decides which decade of techniques applies), `permissions` + `host_permissions`, `content_scripts[].matches`, `web_accessible_resources`, `externally_connectable`, `content_security_policy`.

**Decision point:** `manifest_version` routes the rest of the audit. MV2 keeps persistent background pages, blocking `webRequestBlocking`, and (on legacy/force-installed builds) remotely-hosted code; MV3 replaces the background with a non-persistent service worker, swaps blocking interception for `declarativeNetRequest`, and bans remotely-hosted code and arbitrary-string execution. Both are live in the wild because enterprise policy can keep MV2 alive — read the field, do not assume.

**Evidence to capture:** the exact CRX/XPI you analyzed (hash it), the full `manifest.json`, and the version string. Every later claim is pinned to this build.

## Phase 1 — Static analysis

Grade the manifest before reading code — the capability model is the finding half the time.

High-signal grants and what they mean:

| Grant | What it buys an attacker |
|---|---|
| `<all_urls>` (permissions or matches) | Every page the victim visits: DOM, forms, sessions |
| `webRequest` + `webRequestBlocking` (MV2) | Read/modify all traffic; MV3's `declarativeNetRequest` narrows this to declared rules |
| `cookies` | Session material across sites, HttpOnly included |
| `nativeMessaging` | A bridge to a local process — code execution if the host is weak |
| `management` | Disable/remove other extensions (kill security tooling) |
| `history`, `bookmarks`, `downloads` | Browsing-profile exfiltration; downloads = payload drops |
| `clipboardRead` / `clipboardWrite` | Password-manager and copy-paste theft |
| `geolocation` | Physical tracking |
| `tabs` vs `activeTab` | `tabs` is standing access to all tab metadata; `activeTab` is a per-interaction grant — the latter is what a well-behaved extension uses |
| `scripting` (MV3) | `executeScript` into pages — a dynamic-injection sink if a message path reaches it |
| `debugger` | Chrome DevTools Protocol over any tab — full page control and one of the few MV3-sanctioned remote-execution routes |

The two manifest keys that decide who can reach the privileged side — grade these as carefully as the permission list:

- **`externally_connectable`** — opt-in. Absent, only the extension's own pages/content scripts can `runtime.sendMessage`/`connect` to the background. Present, the listed origins may drive the background *directly* from a normal page. A `matches` of `*://*/*` (or any wildcard host) means any website is a first-class caller of the background worker — read the `onMessageExternal`/`onConnectExternal` handlers as attacker-reachable.
- **`web_accessible_resources`** — what web content can load from the extension. MV3 requires per-`matches` exposure; `<all_urls>` exposure of anything with logic or secrets is a finding, and the stable `chrome-extension://EXTENSION_ID/<path>` URL is a fingerprinting oracle unless `use_dynamic_url: true` is set (Chrome 130+ replaces the ID in the path with a per-session GUID).

Then grep the unpacked tree for privileged sinks and weak patterns:

```bash
grep -rn "eval(" extension_unpacked/
grep -rn "innerHTML\|document.write" extension_unpacked/
grep -rn "chrome.tabs.executeScript\|chrome.scripting.executeScript" extension_unpacked/   # MV2 / MV3 dynamic injection
grep -rn "XMLHttpRequest\|fetch(" extension_unpacked/
grep -rni "api_key\|apikey\|secret\|password\|token" extension_unpacked/                   # hardcoded secrets
grep -rn "unsafe-eval\|unsafe-inline" extension_unpacked/                                   # weak extension CSP
retire --jspath extension_unpacked/    # flag known-vulnerable bundled JS libraries
```

The highest-value grep is the message-boundary one — find every listener and confirm whether it validates its caller:

```bash
# Every message listener, in both directions
grep -rn "onMessage\.addListener\|onMessageExternal\|onConnect" extension_unpacked/
# Every window-message bridge in content scripts
grep -rn "addEventListener(['\"]message\|window.addEventListener" extension_unpacked/
# Now read each hit: is event.origin / event.source checked? is sender / sender.id checked?
grep -rn "event.origin\|e\.origin\|sender.id\|sender.origin\|sender.tab" extension_unpacked/
```

**Decision point:** for every `onMessage`/`onMessageExternal` listener, ask *who can reach it* and *is the caller validated*. A listener that dispatches on a message field (`msg.type`, `msg.op`) into `fetch`, `executeScript`, `eval`, `cookies`, or `storage` **without reading `sender`** is the priority-1 finding half-written before you load it live. Minified bundles hide this — if the code is packed, carry the grep hits into Phase 2 and confirm at runtime rather than trusting a clean static pass. An unresolved minified bundle is not evidence of absence.

**Evidence to capture:** the capability grade (a one-paragraph verdict on `permissions` + `host_permissions` + the two reachability keys), the listener inventory with its validation state, and any bundled-library CVE from `retire`.

## Phase 2 — Dynamic testing

Load it live, instrument it, watch it talk.

```text
Chrome:  chrome://extensions -> Developer mode -> Load unpacked -> extension_unpacked/
Firefox: about:debugging -> This Firefox -> Load Temporary Add-on -> manifest.json

Inspect: popup via right-click -> Inspect; background via chrome://extensions -> "Inspect views"
Traffic: browser through a proxy (e.g. Burp) with the proxy CA trusted; watch the
         extension's own requests for API keys, plaintext HTTP, third-party telemetry
```

**MV3 note:** the service worker sleeps. In `chrome://extensions` the "Inspect views" link for the worker appears only while it is awake; if it is idle, send it a message (or trigger the extension's UI) to wake it, then inspect. Listeners must be registered synchronously at worker start or early messages are dropped — a worker that re-fetches state on wake is a traffic tell worth capturing.

Message-passing probes from a normal page's DevTools console (the untrusted-origin position):

```javascript
// Direct external message — only lands if manifest declares externally_connectable
chrome.runtime.sendMessage('EXTENSION_ID', { test: 'payload' }, r => console.log(r));

// postMessage listener hunt — any content script bridging window messages
window.postMessage({ type: 'extension_message', data: 'test' }, '*');

// Prototype-pollution shaped payloads through the same paths
chrome.runtime.sendMessage('EXTENSION_ID', { '__proto__': { polluted: true } });
```

Expected output and decision point: on a page with no relationship to the extension, `chrome.runtime.sendMessage('EXTENSION_ID', ...)` resolves to a response **only** if `externally_connectable` lists the current origin (or `*://*/*`). A response here from an arbitrary origin is itself the priority-2 finding — the background is web-reachable. A dropped/undefined result means the only path in is through an injected content script, so pivot to the `window.postMessage` bridge: inject hostile DOM/messages where the content script reads them and watch (DevTools → Sources → Content Scripts) whether your message crosses into `runtime.sendMessage`.

Content-script reach: DevTools → Sources → Content Scripts shows what is injected; then feed hostile DOM where the script reads it (`document.body.innerHTML = '<img src=x onerror="alert(1)">'`, or URL-fragment payloads if it parses location).

**Evidence to capture:** a DevTools console transcript showing the payload sent and the extension's response or side effect; the proxy log line for any request the extension made as a result; the origin you sent from. One request, one observed effect — do not loop the probe.

## Phase 3 — Vulnerability classes

Each class: the pattern, the test, the impact. The VULNERABLE/SECURE pairs below are the code shapes behind the current-year advisories in the CVE table.

**XSS in extension context.** `innerHTML`/`eval` fed by page data or messages executes with the extension's own origin (`chrome-extension://EXTENSION_ID/`) — not the page's. Inject through whatever input the extension renders (page text, message payloads, its own options page) and prove script runs in the extension origin.

**Unvalidated message bridge (the core mistake).** Content script forwards `window` messages without checking `event.origin`; background trusts any `onMessage` without checking `sender`. Chain: hostile page → `postMessage` → content script → `runtime.sendMessage` → background `eval`/executeScript/fetch. The `eval(message.code)` shape is outright RCE in extension privilege; subtler shapes below. This one mistake is the root of every priority-1 advisory in the table — in the Adobe Acrobat case (CVE-2026-48294) the service worker's `sender` argument "is simply never read," and a web-accessible page relaying attacker JSON through `runtime.sendMessage` was enough to flip a stored feature flag and reach a logged-in `web.whatsapp.com` tab.

```javascript
// VULNERABLE — content script forwards any window message to the privileged side
window.addEventListener('message', (e) => {
  // no e.origin / e.source check — any script on the page can drive this
  chrome.runtime.sendMessage({ type: e.data.type, payload: e.data.payload });
});

// SECURE — pin the source and the origin, accept only a known shape
window.addEventListener('message', (e) => {
  if (e.source !== window) return;                      // same-frame only, not a child frame
  if (e.origin !== 'https://app.example.com') return;   // pin the one trusted origin
  if (e.data?.type !== 'KNOWN_OP') return;              // allowlist the operation
  chrome.runtime.sendMessage({ type: 'KNOWN_OP', payload: String(e.data.payload) });
});
```

```javascript
// VULNERABLE — background runs attacker-chosen work; sender never read
chrome.runtime.onMessage.addListener((msg, sender, sendResponse) => {
  if (msg.type === 'fetch') {
    fetch(msg.url).then(r => r.text()).then(sendResponse);   // open proxy, see below
  }
  return true;
});

// SECURE — reject foreign callers, allowlist the operation and its targets
const ALLOWED_ORIGINS = new Set(['https://app.example.com']);
chrome.runtime.onMessage.addListener((msg, sender, sendResponse) => {
  // in-page content scripts carry sender.id === chrome.runtime.id and a sender.tab;
  // a foreign extension or an unexpected sender is rejected here
  if (sender.id !== chrome.runtime.id) return;
  if (msg.type === 'fetch' && ALLOWED_ORIGINS.has(new URL(msg.url).origin)) {
    fetch(msg.url).then(r => r.text()).then(sendResponse);
  }
  return true;
});
```

Test: from the untrusted-origin position (Phase 2), send the message shape the listener dispatches on and confirm the privileged side acts. Proof is the side effect — a cross-origin response body returned to your page, a cookie read, a script injected — not merely a 200.

**Extension as CORS proxy.** Background worker exposing `fetch(request.url)` over messaging gives any page a same-origin-to-everything oracle: internal `https://internal-service.example.net/` endpoints readable through the victim's extension. Test with a URL the page itself could never fetch; the SECURE pair above (origin check + destination allowlist) is the fix. Where `externally_connectable` is wildcard, this is directly web-reachable with no content-script hop:

```json
// VULNERABLE manifest — any site is a first-class caller of the background
"externally_connectable": { "matches": ["*://*/*"] }

// SCOPED — only the vendor's own origin may open a port to the background
"externally_connectable": { "matches": ["https://app.example.com/*"] }
```

**web_accessible_resources exposure.** Sensitive scripts/data exposed to `<all_urls>` get loaded by attacker pages (`<script src="chrome-extension://EXTENSION_ID/sensitive.js">`), leaking logic and tokens. MV3 requires per-match exposure — check both the exposure and the `matches`.

```json
// VULNERABLE (MV3) — sensitive script exposed to every site; stable URL is a fingerprint oracle
"web_accessible_resources": [
  { "resources": ["inject.js", "config.json"], "matches": ["<all_urls>"] }
]

// SCOPED — only the pages that need it; dynamic URL blunts installed-extension enumeration
"web_accessible_resources": [
  { "resources": ["inject.js"], "matches": ["https://app.example.com/*"], "use_dynamic_url": true }
]
```

**Storage as a credential store.** `chrome.storage.local` holds tokens/API keys unencrypted; reachable via any XSS in extension context or by other local readers. `chrome.storage.local.get(null, ...)` dumps it during review.

```javascript
// VULNERABLE — long-lived bearer token sits in plaintext, readable by any extension-context XSS
chrome.storage.local.set({ api_token: token });

// BETTER — session-scoped: MV3 chrome.storage.session is in-memory, not persisted to disk,
// and cleared when the browser closes (still not a vault — minimise lifetime and scope)
chrome.storage.session.set({ api_token: token });
```

**Clickjacking the extension UI.** If an extension page (popup/options) renders in an iframe without framing protection, overlay UI steals the click into a privileged action. Embed `chrome-extension://EXTENSION_ID/popup.html` in an invisible iframe over a lure. Note that extension pages are only frameable from the web when listed in `web_accessible_resources` — so this chains with the exposure finding above.

**Native messaging escalation.** Find the host manifests (Windows `%LOCALAPPDATA%\Google\Chrome\User Data\NativeMessagingHosts\`, macOS `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/`, Linux `~/.config/google-chrome/NativeMessagingHosts/`): a JSON manifest naming the binary, stdio transport, `allowed_origins` pinning extension IDs. Audit the binary like any local service: command injection in its message handling is native code execution with user rights; `allowed_origins` widened or ID-collided is the gating question. Verified platform facts to lean on: Chrome launches the host as a *separate process* and speaks over stdin/stdout; the caller's origin arrives as the host's **first argument**, so a host that fails to check it trusts whatever extension spawned it; `allowed_origins` rejects wildcards like `chrome-extension://*/`; and Chrome performs **no validation of the host manifest file itself** — a manifest an installer (or anyone with the user's write access) can edit is the real trust boundary. The high-severity chain is a content-reachable message path (priority 1/2) that reaches `runtime.sendNativeMessage`/`connectNative` and forwards attacker-shaped input into a host that shells out.

**Extension enumeration (recon, not a bug).** Pages historically probed `chrome-extension://ID/icon.png`-style resources to fingerprint installed extensions (which security tooling the user runs — see [[edr]] for the endpoint-side picture). MV3's resource gating has been closing the oracle, and `use_dynamic_url` (Chrome 130+) randomises the path per session; treat as best-effort recon, expect false negatives.

**Supply-chain and trust-model drift (contextual).** The highest-impact extension incidents are not always a code bug in the build you pulled — they are a *trusted* extension silently updated into a harvester. The December 2024 Cyberhaven wave is the production shape: an OAuth consent-phishing email against a developer ("your extension violates policy, click to accept") granted a malicious OAuth app publish rights, and a cloned, credential-stealing version shipped to users through the legitimate update channel (the same wave hit several other extensions). The audit implication: a clean static pass on today's build is a point-in-time claim. When the target is an installed/force-installed extension rather than a one-off, record the version and update URL, and flag update-channel and publisher-account hygiene (2FA, OAuth-app grants) as part of the finding — the code you reviewed is only trustworthy until the next auto-update.

## Noise and scope discipline

Extension auditing is mostly local and static, which keeps you quiet — but the live-reach tests touch real origins and real native hosts. Hold to single-request, evidence-first discipline:

- **Do not** fuzz `web_accessible_resources` paths at volume against third-party sites to enumerate installs across the web — that is mass fingerprinting of users, not a test of your target. Probe your own installed instance to confirm the oracle exists; report it as a property, not a dragnet.
- **Do not** point the extension's CORS-proxy or SSRF primitive at hosts outside the authorized scope. A single request to an in-scope internal URL whose body echoes back is the PoC; internal port-scanning through the victim's extension is not authorized unless the program says so in writing.
- **Do not** exercise a native-messaging host's command path against a production workstation you do not own. Audit the binary and its input handling in a lab; demonstrate the injection there.
- **Do not** test a *published* extension by uploading a modified build to the store or by driving other users' installs. Load-unpacked locally; your evidence comes from your own browser profile.
- State-changing actions (writing to `chrome.storage`, triggering a native host, publishing anything) are gated: do them only against your own loaded copy, and say so in the report.

## Verified CVE quick table

Current-year advisories, each defining the *same live technique* — a privileged extension listener that never validated its caller. This is the message boundary from Phase 3, in production. (One line of older context only: the pre-MV3 era's `eval`-of-remote-code and blocking-`webRequest` classes are largely closed by the MV3 remote-code ban and `declarativeNetRequest`; the reachability bugs below are what remain.)

| Target | CVE | Problem (attacker view) | Fixed / status |
|---|---|---|---|
| Adobe Acrobat extension (MV3, ~300M installs) | CVE-2026-48294 | Service worker never reads `sender`; a web-accessible page relays attacker JSON via `runtime.sendMessage`, writing `chrome.storage.local`. The write flips a developer feature-flag that arms a cross-tab engine, reaching a logged-in `web.whatsapp.com` tab for rendered-DOM exfiltration | Patched 2026 (Adobe) |
| N-able PassPortal extension | CVE-2026-15580 | Content script runs requested methods without checking the sender's origin — a hostile page acts as the user. Fix adds an origin check, a trusted-frame check, and a nonce before sensitive methods (CVSS v4 9.4) | 3.49.6 |
| Proctorio Chrome extension | CVE-2026-2345 | `window` message-event handlers never check `event.origin` against an allowlist, so attacker pages inject crafted messages (CVSS 3.6) | Patched 2026 |
| Firefox WebExtensions | CVE-2026-74960 | `runtime.Port` router selects the target by port ID alone, skipping the extension-ownership check its sibling path performs → cross-extension port hijack | Firefox 150 |
| Firefox | CVE-2026-6755 | `postMessage` `event.source` validation bypass via a constructor trick — cross-origin code reaches a listener that trusted `source` | Firefox 150 |

Related aggregator-reported add-on advisories in the same missing-authorization-on-the-message-bridge class continue to appear (e.g. a "Summarize" extension before 0.15.1); treat the bridge-validation check as the durable technique, not any single CVE number. Audit the *deployed* build, not the store description — the Cyberhaven wave shows a listing can be trustworthy at review time and hostile after the next update.

## Phase 4 — Reporting

Developer first, then platform: Chrome via Google's app-security program (`chrome-webstore-support@google.com`, google.com/about/appsecurity — store extensions are in VRP scope); Firefox via `addons-security@mozilla.com` / Mozilla's bug bounty. Lead with the capability grade (manifest + reach), the concrete chain, and the affected version — reviewers act on demonstrated impact to users, not on excessive grants alone.

Structure each finding impact-first, like the advisories above: title names the chain and the privilege crossed ("Any website can read arbitrary cross-origin URLs through EXTENSION's background fetch proxy — missing `sender` check on `onMessage`"); preconditions (a victim with the extension installed, an attacker-controlled page); copy-pasteable PoC (the console message and the observed privileged effect, one request); evidence (the DevTools transcript and proxy line from Phase 2, redacted); remediation pointed at the exact code pair from Phase 3 (pin `sender`/`event.origin`, allowlist the operation and its targets). Severity rules of thumb: web-reachable privileged action or RCE in extension context — Critical; cross-origin read / cookie theft via the extension — High; `web_accessible_resources` logic/token leak — Medium–High; fingerprinting oracle — Low/Info.

## Tool mapping (in prose)

CRXcavator and Tarnish pioneered automated extension analysis (permission risk scoring, dynamic webhook detection); hosted instances come and go, so the durable path is the manual workflow above plus retire for bundled-library CVEs, an unpacked tree, and DevTools. Burp covers the traffic side; the store listing itself is the recon artifact. For the message-boundary audit specifically, the reusable move is a grep pass over `onMessage`/`onMessageExternal`/`window`-message listeners cross-referenced against `sender`/`event.origin` checks (Phase 1) — the single check that separates every secure listener from every advisory in the table.

## Coverage closeout — falsifiable claims

Know when you are done, and be able to defend it. Frame coverage as claims you actively tried to *disprove*: a claim you attacked hard and could not break is evidence; a checklist you ticked is not. Record the method, the payload, the result, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| A normal web page can drive the privileged background | every external/`onMessage` path rejects an unexpected `sender`; `externally_connectable` is scoped, not wildcard (Phase 2) |
| A hostile page's `window` message crosses into `runtime.sendMessage` | every content-script bridge checks `event.source` and `event.origin` before forwarding (Phase 3) |
| The extension will fetch an arbitrary cross-origin URL for a caller | the background allowlists destinations; no internal URL you supply comes back (Phase 3) |
| Page-controlled data reaches `eval`/`innerHTML`/`executeScript` in extension context | no message or DOM input reaches an execution sink unsanitised (Phase 1 grep + Phase 2 live) |
| Sensitive logic/tokens load from the extension into a web page | `web_accessible_resources` exposes nothing with secrets to origins beyond those that need it |
| A web page can reach the native host through the extension | no content-reachable path forwards attacker input into `connectNative`/`sendNativeMessage`; the host checks its first-argument origin |
| The granted capability set exceeds the stated function | every `permission`/`host_permission` maps to an observed feature; `<all_urls>`/`cookies`/`nativeMessaging` are justified |

The claims you can rarely close from a static build alone: trust-model drift (a clean build can be hostile after the next auto-update) and the native host's internals when you lack the binary. Name these as residual risk on the publisher and the deployment, not as properties of the code you reviewed.

## References

- Chrome Web Store, Additional Requirements for Manifest V3 (remotely-hosted-code ban; Debugger/User Scripts API exceptions) — https://developer.chrome.com/docs/webstore/program-policies/mv3-requirements
- Chrome for Developers, Improving security in Manifest V3 — https://developer.chrome.com/docs/extensions/migrating/improve-security
- Chrome for Developers, `declarativeNetRequest` API (permission model, rule/ruleset limits) — https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest
- Chrome for Developers, Native messaging (separate process, stdio, first-arg origin, `allowed_origins` no wildcards, no manifest validation) — https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging
- MDN, `web_accessible_resources` manifest key — https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/web_accessible_resources
- chromium-extensions group, "PSA: Dynamic URL support in Chrome 130" (`use_dynamic_url`, per-session GUID) — https://groups.google.com/a/chromium.org/g/chromium-extensions/c/Nr3QNKFv74c
- Guardio Labs, "HermeticReader" — Adobe Acrobat extension message-bridge chain (CVE-2026-48294) — https://guard.io/labs/hermeticreader---the-vulnerability-that-turned-adobe-300m-install-extension-into-a-full-whatsapp-takeover
- GBHackers, N-able PassPortal extension missing sender-origin check (CVE-2026-15580) — https://gbhackers.com/critical-n-able-passportal-extension-flaw/
- NVD, CVE-2026-2345 (Proctorio extension, missing `event.origin` check) — https://nvd.nist.gov/vuln/detail/CVE-2026-2345
- Mozilla bug 2049148, Firefox WebExtensions `runtime.Port` cross-extension hijack (CVE-2026-74960) — https://bugzilla.mozilla.org/show_bug.cgi?id=2049148
- Mozilla bug 1880429, Firefox `postMessage` `event.source` validation bypass (CVE-2026-6755) — https://bugzilla.mozilla.org/show_bug.cgi?id=1880429
- DomainTools, Cyberhaven breach / long-term OAuth-phishing extension campaign (Dec 2024) — https://dti.domaintools.com/cyberhaven-breach-likely-part-of-a-long-term-criminal-campaign/
- SecurityWeek, several Chrome extensions compromised in supply-chain attack — https://www.securityweek.com/several-chrome-extensions-compromised-in-supply-chain-attack/
- The Hacker News, Chrome extensions collecting ChatGPT auth tokens (Jan 2026) — https://thehackernews.com/2026/01/researchers-uncover-chrome-extensions.html
