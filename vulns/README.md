# Vulnerability Class Vault

Class-centric knowledge base: the **third axis of the adversary
almanac**. The tools vault (`../tools`) answers "what tool is this and
how do I run it". The tech vault (`../tech`) answers "what is this
technology and how do I attack it". This vault answers **"I found a
vulnerability of class X in a custom-coded application — what is the
playbook"**. When the target's stack is unknown or hand-rolled, the
tech axis is empty and this vault is the engagement's first page.

Class-keyed, not availability-keyed: no HackTricks-style "what do I
have on the box" organization. The class entry owns the stack-generic
method; environment branches dispatch into the tech vault's units.

## Structure

    vulns/
      <class>/                   one folder per vulnerability class
        <class>.md              HUMAN page (offensive lens): the class
                                as one mental model, where it lives in
                                custom-coded applications, the
                                structural properties that produce it
        <class>-bug-bounty.md   AGENT playbook: detection heuristics,
                                confirmation, exploitation phases,
                                bypass classes, code pairs, report-grade
                                remediation, tool mapping in prose

- Flat folders; `family` is frontmatter metadata (injection,
  file-handling, object-handling, request-forgery, logic) and the
  grouping used in this Contents index.
- A class folder can carry extra skill files when the surface warrants
  (e.g. `-bypasses.md`); start with two and split only when a file
  outgrows a single read.

## Boundary rules (dedup against the tech vault)

- **Ecosystem-anchored units stay in the tech vault**: java
  deserialization gadget chains, JWT, OAuth, GraphQL, code-runners and
  every named product/protocol unit live there and are never
  duplicated here. This vault documents the class-generic mechanics
  and names those units in prose.
- **Tech-specific pivots stay in the tech vault**: SSRF pivots into
  docker, redis, php-fpm and the cloud providers live in those units
  (owner ruling, 2026-11). The class entry here carries the generic
  method plus the branch table that dispatches into them.
- Class material never lands as a unit in the tech vault, and product
  material never lands as a unit here. The intersection (class X on
  ecosystem Y) is covered from both sides in prose.
- Cross-vault Obsidian wikilinks do not resolve — tools and tech
  units are named in prose only, same as the other vaults.

## Conventions (inherited from the tech vault)

- Overview pages are for OFFENSIVE SECURITY PROFESSIONALS: every
  section orients toward target-modeling, not developer onboarding.
  Playbooks are written so an AI agent can execute the method:
  concrete commands, expected outputs, decision points, tool mapping.
- Placeholders in examples: `example.com`, `198.51.100.x`,
  `ATTACKER_IP` — never real hosts, never private-lab ranges. Factual
  constants (127.0.0.1, 169.254.169.254, port numbers) are legitimate
  content.
- Zero writeup references: pages never cite writeup sources, machine
  names, or evidence statistics; machine-to-unit mapping lives only
  in the internal coverage ledger (not shipped in this repo).
- Every page carries `provenance:` frontmatter (corpus counts +
  upstream sources). CVE numbers, version gates and flag semantics
  are verified against primary sources before writing.
- Third-party reference sites are REWRITTEN, never imported; credit
  with license travels in frontmatter.
- Git-tracked; obsidian-git auto-commits (push off), same setup as
  the tech vault (theme and plugins inherited).

## Contents

Structure pass 2026-11-28 (marker-gated probe over the writeup
corpus, deduped by machine basename;
placeholders pending approval — each folder holds a `<class>.md`
placeholder with its evidence line; counts are marker estimates to be
re-gated at enrichment):

- injection: [[command-injection]] (157), [[sql-injection]] (54),
  [[xss]] (40), [[ssti]] (20), [[xxe]] (13),
  [[header-injection]] (owner-directed upstream-only, 2026-12-15),
  [[http-parameter-pollution]] (owner-directed upstream-only, 2026-12-15)
- file-handling: [[lfi-path-traversal]] (97), [[file-upload]] (68)
- object-handling: [[deserialization]] (47),
  [[prototype-pollution]] (3, thin),
  [[cookie-padding]] (owner-directed upstream-only, 2026-12-15)
- request-forgery: [[ssrf]] (26 — **pilot, written parent-direct to
  set the standard; audit this one first**), [[csrf]] (23),
  [[cors]] (9), [[request-smuggling]] (7), [[cache-attack]] (3, thin)
- logic: [[race-condition]] (10), [[access-control]] (9),
  [[open-redirect]] (owner-directed upstream-only, 2026-12-15),
  [[session-management]] (owner-directed upstream-only, 2026-12-15),
  [[clickjacking]] (owner-directed upstream-only, 2026-12-15),
  [[tabnabbing]] (owner-directed upstream-only, 2026-12-15)

Noise-checked during the pass: clickjacking collapsed (23
`X-Frame-Options` hits were recon-checklist mentions, 1 real
occurrence — no unit; canonical candidate for an owner-directed
upstream-only unit). Zero-evidence, skipped: open-redirect.
Canonical completeness (OWASP / Web Security Academy taxonomy) is a
later owner-gated expansion, not part of this corpus-driven pass.

Pilot (2026-11-28): [[ssrf]] — overview +
[[ssrf-bug-bounty|bug bounty methodology]], upstream-grounded
(PortSwigger Web Security Academy, AWS/GCP/Azure metadata docs),
internal coverage ledger. v1.1 (same day): owner-methodology import —
triage intake, scope discipline, credential forwarding, authority-gap
analysis, named internal targets, severity rubric, RCE-chain framing.
v1.2 (same day): external-review corrections — secure-example flaw
fixed (two-design remediation), claim ledger, four-question actor
model, impact statements, taxonomy and fact fixes. v1.2.1: reviewer
fact-check pass — definition narrowed to the destination-policy
failure, terminology and precision refinements.

Owner-directed expansion (2026-12-15, from the aw-junaid/bug-bounty
sweep — MIT, diffed from the local clone):
[[open-redirect]] created parent-direct as the pilot of the new-class
wave — overview + playbook, every CVE anchor (Miniflux CVE-2025-67713
/GHSA-wqv2-4wpg-8hc9, ZITADEL CVE-2026-29067 / GHSA-pfrf-9r5f-73f5,
Onlook CVE-2025-63784 / GHSA-r4cg-5xmx-26h7, Pachno CVE-2026-40039 /
GHSA-qx2h-p95p-57w8) verified against its GitHub advisory record at
write time. Also owner-approved and queued for child authoring against
the same source: header-injection (the CRLF family), clickjacking,
tabnabbing, http-parameter-pollution, cookie-padding.

aw-junaid sweep wave 1 (2026-12-15, 4 children, 15 class playbooks,
additions-only): 109 verified deltas — ssrf +7 (v1.4: Alibaba ECS
metadata branch, Azure managed-identity endpoint, IMDS aux paths,
NO_PROXY egress-proxy bypass class, SAML-fetch product homes, EspoCRM
CVE-2026-33534 two-parser instance, FFmpeg/HLS ingest), cors +5
(Glances CVE-2026-33533 + CVE-2026-46608 trap note, JSONP pre-CORS
read channel, OAuth code-theft chain), csrf +4 (HPP token bypass,
rotation-reuse, multi-step forgery, XSRFProbe), request-smuggling +6
(chunk-extension desync family: Kestrel CVE-2025-55315 / Netty
CVE-2025-58056 / Jetty CVE-2026-2332; Pingora CVE-2025-4366 CL.0
gadget; h2c smuggling), xss +10 (n8n CVE-2026-27578, reflected-CSP
policy injection), ssti +9, sql-injection +7, xxe +5, lfi +12,
file-upload +10, deserialization +9, prototype-pollution +9,
race-condition +12 (First-Sequence Sync, WebSocket races, racepwn),
cache-attack +5 (WCDE, SameSite delivery matrix), access-control +16
(reference-representation confusion family). ~50 primary-source
verifications; source errors caught at the gate: Pingora fixed 0.5.0
(not 0.8.0), Jetty 11.0.29 (not 11.0.28), WSO2 CVE-2024-8010 is
vendor-Low (not Critical), Ivanti CVE-2024-22024 no confirmed ITW,
phantom CVE-2026-57077 (real: CVE-2024-57077), ownCloud CVE-2023-49103
wrong-class, "SVG via img executes script" false as stated, CVE-2018-7600
is not CSRF. Session-fixation sources assessed: do not fit
access-control — placement question open (session-management class?).
~346 source claims verified as already covered (dupes).

Session-management class (2026-12-15, parent-direct, resolving the
wave-1 session-fixation placement question by owner approval):
[[session-management]] — overview + playbook, upstream-only. The class
owns the identifier lifecycle (issue/rotate/invalidate); boundary
dispatches in prose to xss (injection delivery), header-injection,
cookie-padding (crypto attacks on cookie contents), and the tech
vault's jwt unit (stateless revocation). CVE anchors verified against
primary records: GLPI CVE-2026-23624 (SSO shared-workstation session
stealing; fixed 10.0.23/11.0.5), OliveTin CVE-2026-30224 (logout clears
the cookie only — the wave-1 "suspicious" 3000.11.1 version string
turned out to be their real release scheme), IBM Sterling
CVE-2024-45651 (CWE-613), open-webui CVE-2024-7053 (Lax + no-Secure
cookie exposure chain, CWE-79 framing corrected from the source's
"fixation" label).

aw-junaid sweep wave 2 — new classes (2026-12-15, 2 children, 5
classes / 10 files, upstream-only, authored to the open-redirect
pilot): header-injection (injection family; 6 CVE anchors verified —
Lotus Domino CVE-2012-3301, .NET CVE-2023-36049, Axios CVE-2026-40175
[Node/Bun/Deno reject CRLF — impact corrected to non-Node adapters],
cpp-httplib CVE-2025-66570, ewe CVE-2026-32881, authentik
CVE-2024-47070 [XFF-trust gating restored]); clickjacking (logic;
near-zero corpus evidence by design — the README collapse note rides
the provenance; DoubleClickjacking verified; two browser-UI-spoofing
CVEs reclassified with corrected mechanics); tabnabbing (logic; kept
proportionally lean per thin source; FeehiCMS CVE-2025-63522, CWE
misnomer corrected); http-parameter-pollution (injection, matching
OWASP WSTG placement; flitto express-param CVE-2017-20160 anchor);
cookie-padding (object-handling; scope honestly set to the
padding-oracle/bit-flip family — Fortinet CVE-2021-43074
[interception prerequisite restored per PSIRT], Mbed TLS
CVE-2025-59438, Chrome AppBound CVE-2025-34091). Gate catches: two
wrong-class CVE cites refused (jQuery XSS, Auth0 JWT leak — trap
notes written), fabricated tool CLIs refused (Burp Clickbandit CLI,
nuclei template path), frame-ancestors path bypass refused (bogus —
frame-ancestors takes no paths), fabricated named-victim case
studies excluded, framework header-sanitizer claims corrected
against primary docs (PHP/Django/Node all reject CRLF in headers).

CORS deep-research supplement (2026-12-16, [[cors-bug-bounty]] v1.1 →
v1.2): three dispatched Claude Opus 4.8 research agents (browser
enforcement, matcher/preflight surface, verified CVE corpus + framework
taxonomy; $5.37 total), merged parent-direct as Supplement 2. Headlines:
PNA preflight superseded by Chrome 142's Local Network Access permission
prompt (the intranet branch's gate is now a victim click, not a server
header); ORB/COOP/COEP confirmed non-mitigations for cors-mode reads;
Fetch-Metadata coexistence (CORS endpoints are the exempted ones); the
credentialed-read branch is Chrome-centric post-cookie-reversal; matcher
rows for extension origins (moz-extension UUID makes any accept rule a
prefix match), redirect-taint null (one cross-origin hop suffices —
chains to open redirect), IDN/punycode (CVE-2024-12224, idna), the
scheme/port tuple with the hand-rolled WebSocket allowlist surface, and
the new resource-matcher (path) axis (flask-cors CVE-2024-6839/6866);
preflight envelope (Max-Age caps + stale-permission window, Allow-Headers
reflection, Expose-Headers leak channel; preflight-cache-poisoning and
OPTIONS-bypass myths corrected); framework guards and named evasions
(Spring allowedOriginPatterns breadth, ASP.NET SetIsOriginAllowed(_ =>
true), nginx add_header mechanics, kube-apiserver anchoring); seven
mechanism-verified precedent rows (Strapi, memos — not 41657, PILOS with
the vendor-applied impact discount, fiber, casdoor prefix-match, flask-cors
×2); S3/GCS bucket shapes (GCS JSON API ignores bucket origin config);
CorsMe/CORStest tooling. Unverified leads refused at the merge.

XSS deep-research supplement (2026-12-16, [[xss-bug-bounty]] v1.1 →
v1.2): three dispatched Claude Opus 4.8 research agents ($5.60 total;
the DOM Invader v3 announcement as the inspiration, platform facts as
the substance), merged parent-direct as Supplement 2. Headlines: DOM
clobbering added as a markup-only source family (WHATWG named-access
primitive, the HTMLCollection shapes ladder, anchor string-coercion
with the abc:<> scheme trick, DOMPurify defaults keeping it live
[SANITIZE_NAMED_PROPS false], and the currentScript-shadowing gadget
CVE family: Rollup CVE-2024-47068, webpack CVE-2024-43788, Vite
CVE-2024-45812, DOMPurify IN_PLACE CVE-2026-49459); HTML attribute
script gadgets (data-* read-flows surviving DOMPurify and CSP,
MediaWiki CVE-2025-61638 precondition anchor); the request-sink class
(fetch/XHR/WS/EventSource/sendBeacon/URL-base) with CSPT2CSRF
(Doyensec) and JSON-source hijacking as the WAF-complete bypass; the
newer sink set (setHTMLUnsafe + safe twin, sandboxless srcdoc
origin-execution, base/object/embed URL sinks, contextual fragments);
web-message channels beyond window.postMessage with per-channel trust
models (BroadcastChannel same-origin boundary, MessagePort handshake
checking, SharedWorker onconnect) and the locize CVE-2026-41886
origin-check anchor; the precise CSP/TT boundary (script-src gates
execution, never the write; TT is the only write-gate) with the
three-verdict defense model and Blocked-(seen) ground truth; Trusted
Types Baseline Feb 2026 (Firefox 148, Safari 26) with the
createPolicy escape class; the DOM Invader v3 tool surface with its
agent command API (self.domInvader.call over CDP; docs-404 caveat
carried; Burp 2026.12.1/.2); the canary-follow character oracle with
the backslash-last rule; DOMPurify version gates now precise (<3.2.4
/<3.2.7/<3.4.6, 2.x never patched — a 2.x pin is itself a finding).
The research refused the brief's "clobber digit" term (no primary
source uses it).

XSS supplement 3 (2026-12-16, [[xss-bug-bounty]] v1.2 → v1.3): the
Scalable Vector Grief wave — PortSwigger post (payloads post-sourced)
plus two dispatched Claude Opus 4.8 research agents ($4.62). Headlines:
the XSLT engine-gate (Chrome 158 stable removed document-driven XSLT
2026-11-17; Firefox alive with Aug-2027 sunset; Safari alive, no
date) making the xml-stylesheet and Link-header XSLT chains
Firefox/Safari-only; the Firefox Link-header carrier grounded in open
Bugzilla 2041923 (stylesheet loader force-sets text/xml — MIME and
nosniff bypassed, sec-low unpatched); namespace switching as an
XML-parser fact (per-node namespaceURI vs name-walking sanitizers;
distinct from 3.3's mXSS round-trip framing); the camelCase selector
hazard (WHATWG adjustment table; foreignobject never matches a
lowercased querySelectorAll; same gap in attribute space via mixed-case
xlink:href); SMIL animation as a deferred attribute write (href
steering with fill=freeze persistence) with the advisory corpus —
sanitize-html CVE-2026-84371/113657/145156, Roundcube CVE-2025-68461
(KEV), DOMPurify Mizu fix 3.2.7 + CVE-2026-116802 fix 3.4.17 (the
sanitizer floor is now 3.4.17+); Safari importing image files as SVG
via use against the SVG 2 spec's own type rule (the carrier GIF need
not render — validators see a harmless image); the serializer-side
escaping lesson from the Cloudflare /cdn-cgi/image/ chain
(validate-then-reserialize sanitizers regaining XSS on output, the
processing-instruction polyglot, sniffing + cached-CSP strip); and the
status board (six bypassed libraries with no post-October advisories —
absence ≠ patch; darylldoyle "held then hardened" with its own ~10
advisory wave; why DOMPurify held — per-node namespace checks +
svgDisallowed defaults). Unverified leads refused.

Information-disclosure class created (2026-12-16, owner-approved;
[[information-disclosure]] overview + [[information-disclosure-bug-bounty]]
playbook, 47 + 305 lines, family: exposure, v1.0): the web-served
exposure/forgotten-file class — inspired by the "Fuzzing Deeper" article
(Christensen; workflow facts article-sourced, named-victim case studies
excluded by hygiene) and grounded by two dispatched Claude Opus research
agents ($5.54). Coverage: the fuzz-deeper methodology (two-wordlist ffuf
DIR×FILE clusterbomb, -mc 200,403 rationale, .md/ecsv output with the
CSV-comma defect and v2.1.0 version gate, rate/jitter discipline with
nuclei -rl 20); the WAF-ramp junk filter (canary baselines fail because
rate-based WAFs flip to 403 after the burst — AWS WAF 30s/5-min window
documented; threshold-based per-host hit-count drop as the real filter);
Phase 0 surface mapping (Burp "Copy URLs in this branch", gau/httpx, the
sed/awk path normalizer, robots.txt Disallow seeds, the 116-directory
lexicon); the eight-row exposure taxonomy with discovery signatures,
confirm tests, and CWE maps (CWE-538 current name corrected at MITRE,
CWE-540/548/527/312/530); the severity ladder with the
disclosure-not-exploitation stop line and trufflehog's read-only
verification discipline; CVE anchors Mautic CVE-2024-47056 and
cloudflare/vite-plugin CVE-2025-59427 (direct-fetch config exposure),
Apache CVE-2021-41773/42013 and rswag CVE-2023-38337 as
mechanism-contrast rows, and the Gogs guard (.git delete-RCE ≠
web-served .git exposure). Cross-vault seams set to asp-net (.axd),
lfi-path-traversal (parameter-driven reads), trufflehog (secret
verification), spring-boot (actuator), wordpress (/wp/).
