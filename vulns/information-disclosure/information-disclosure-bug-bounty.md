---
class: information-disclosure
kind: bug-bounty-methodology
audience: ai-agent
version: 1.0
source: "authored to vault conventions; rewritten, not imported, from the 'Fuzzing Deeper' article (Christensen, ~2026-12-16; article-sourced for its own workflow facts, named victims excluded by hygiene) plus two dispatched deep-research reports (claude-opus-4-8, $5.54) with every beyond-article claim verified against a primary source at write time"
provenance: "owner-approved 2026-12-16; primaries: ffuf wiki + CHANGELOG (clusterbomb default, eCSV comma rationale, v2.1.0 csv/md fixes), AWS WAF rate-based-rule docs (403-after-ramp, 30s/5-min evaluation), SecLists Discovery/Web-Content README (raft = Google's RAFT; DirBuster-2007 headers), nuclei-templates tree (http/exposures/{apis,backups,configs,files,logs,tokens}; directory-listing.yaml two-stage matcher), nuclei docs (-rl default 150, precedence), gau + httpx READMEs, OWASP WSTG-CONF-04 (backup-file mechanism, forced browsing, robots.txt clue) + WSTG INFO metafiles, ELMAH securing-error-log-pages (allowRemoteAccess), Spring Boot actuator reference (health-only default), PHP manual phpinfo (flag-gated sections), Vim help viminfo, GitTools + git-dumper READMEs, ZAP .DS_Store parser blog, Invicti swagger severity page, MITRE CWE-200/538/540/548/527 (current names checked), NVD/GHSA: CVE-2024-47056 Mautic (CWE-312, CVSS 5.1), CVE-2025-59427 cloudflare/vite-plugin (CWE-200, fixed 1.6.0), CVE-2023-38337 rswag (mechanism-contrast), CVE-2021-41773/42013 Apache (traversal-disclosure lineage), Gogs CVE-2024-56731/39931 (trap guard: delete-RCE, not exposure); all accessed 2026-12-16"
---

# Information Disclosure Methodology

Companion overview: [[information-disclosure]]. Tools are named in
prose; the tools vault owns their reference pages. The asp-net unit
owns `.axd` diagnostic operations, the lfi-path-traversal unit owns
parameter-driven file reads, and the trufflehog unit owns secret
classification and verification — this playbook owns finding the
exposure over HTTP and hands off at those seams.

**Audience and rules:** an agent executing an authorized engagement.
Every probe is a single GET. **Disclosure, not exploitation**: you
demonstrate that sensitive content is reachable — one redacted sample
per content class — never a bulk dump of a listing, never an
exfiltration to prove reach, and never exercising a found credential.
Found secrets are verified only with the read-only, identity-only
check the trufflehog unit defines, and only when the program owns the
affected system. Rate discipline is mandatory: this class sprays more
requests than any other, against hosts that did not ask for it.

**Goal invariant:** a URL you did not have to be told about returns
content the owner did not intend to publish. Everything else —
credentials, keys, PII, history — is severity, and the stop line is
the proof of reachability.

## 1. The model in one page

The file is already public; your whole job is to guess its URL. Work
it in order: map what the deployment actually serves, fuzz *within*
the directories that exist, filter the WAF noise, classify what came
back, then build the impact chain from what the content unlocks.

### Where the money is (triage priority)

1. **Live credential material at a direct URL** — a config/source
   disclosure containing DB or API credentials, a private key
   (`.pem`, `id_rsa`, SAML signing key), a SQL dump with password
   hashes. The Critical branch, gated by verification discipline.
2. **Repository exposure** — a served `.git/`: full source, full
   history, deleted secrets included.
3. **Diagnostic endpoints that log other users' traffic** —
   `elmah.axd`-class error logs carrying session cookies and auth
   headers: a monitoring primitive over every user.
4. **Index and map disclosures** — directory listing, `.DS_Store`,
   OpenAPI documents: Low alone, but they enumerate the rest of the
   attack surface for free.
5. **Structural/version oracles** — manifests, lockfiles, phpinfo
   pages: recon amplifiers that map directly to known-CVE version
   gates.

### Triage intake — three answers that set the plan

1. **What family?** Forgotten file, debug endpoint, repository/index,
   or bulk data — each has its own confirm test (Phase 3 rows).
2. **What's in the body?** Source with secrets (CWE-540), placement
   violation (CWE-538), an index (CWE-548), or an actual secret —
   this answer IS the severity rung.
3. **Is it a finding alone or a chain link?** An exposed `.env` with
   a verified live key stands alone; an exposed lockfile is a rung
   under a version-gated CVE. Report the chain, not the echo.

## Phase 0 — Map the surface

### 0.1 Collect observed paths

Pull every URL the target's history and your proxy have ever seen:

- Burp: right-click a host in Target > Site map, **"Copy URLs in
  this branch"** — every URL under the node.
- Passive: `gau` (Wayback, Common Crawl, OTX, URLScan; `--subs` for
  subdomains) — historical paths including deleted and unlinked ones.
- Feed the union through httpx (`-sc -cl -title`, `-mc 200,403`) to
  strip dead paths before they cost template time.

### 0.2 Normalize to a directory wordlist

Strip scheme/host and query, drop file segments, keep directory
prefixes (cap depth ~10), dedupe:

```bash
cat urls.txt \
  | sed -E 's|https?://||' \
  | sed -E 's|[?#].*||' \
  | sed -E 's|/[^/]*\.[a-zA-Z0-9]+$||' \
  | awk -F/ '{path=$1; for(i=2;i<=NF&&i<=11;i++){path=path"/"$i; print path"/"}}' \
  | sort -u > paths.txt
```

### 0.3 Seed from metafiles

`robots.txt` `Disallow:` entries and `sitemap.xml` URLs name the
directories the owner *wanted hidden* — the highest-value DIR seeds
you will get for free (OWASP WSTG names robots.txt as the canonical
clue source for unreferenced directories).

### 0.4 The directory lexicon

When a target has no extractable history, the subdirectory canon
(applies under every enumerated host; all also fuzz-worthy directly):

    wp-content lib libs backend auth authentication configuration
    config setup installation staging private doc documents public
    system core includes library static source src examples samples
    sample scripts admin_area restricted secure security wordpress
    wp-admin wp-includes joomla drupal magento blog news new media
    content data backup db test upload old tmp api debug uploads
    temp backups bin dev cgi-bin cgi cms files install php jsp aspx
    asp cfm assets admin sql wp

## Phase 1 — Fuzz deeper, politely

### 1.1 Two-wordlist invocation

The core move: the DIR keyword is your **discovered directory map**
(Phase 0), the FILE keyword is a files/words list — fuzz *inside*
known directories instead of re-sweeping the root:

```bash
ffuf -w paths.txt:DIR -w raft-small-files.txt:FILE \
     -u https://example.com/DIR/FILE -mc 200,403 \
     -rate 20 -p 0.1-1.0 -of md -o hits.md
```

Mechanics that matter (ffuf wiki): multi-wordlist runs are
**clusterbomb by default** (every DIR×FILE combination — request
count grows multiplicatively per list; `-mode pitchfork` is the
lockstep alternative). The **`-mc 200,403` pair is deliberate**: a
WAF-gated host answers existing-but-forbidden paths 403 and open ones
200, so both carry signal — filtering 403 blindly discards WAF-gated
exposures. Once a WAF normalizes statuses, match on response
differential (`-ms`/`-fs`/`-fw`), never status alone — the same
discipline the lfi-path-traversal appendix states.

### 1.2 Output format at scale

Comma-bearing discovered paths shift columns in plain `csv` — ffuf's
own changelog added eCSV in v0.9 specifically to base64 the input
field against "CSV breakage with payloads containing a comma", and
v2.1.0 fixed defects in both the csv and md writers. Use **`.md`** or
**`ecsv`**, on ffuf ≥ 2.1.0.

### 1.3 Rate discipline

`-t` default is 40 threads and `-rate` default is **0 (unlimited)** —
threads without a rate cap still burst. Cap `-rate`, add `-p` jitter
(a fixed delay or a `0.1-2.0` range), and bound the run with
`-maxtime`. A jittered low rate also delays the WAF ramp of Phase 2.
For Nuclei: `-rl` default is 150 req/s and **takes precedence over
concurrency** — `-rl 20` is the polite posture, mandatory when
re-scanning the same host through several paths.

## Phase 2 — Filter the junk (the WAF ramp)

A canary baseline fails structurally on rate-based WAFs: the baseline
is captured early, while the host still answers normally, but the WAF
blocks only **after** the request rate crosses its threshold inside
the evaluation window (AWS WAF exemplifies the mechanism: 403 block
that holds "until the rate falls", re-evaluated roughly every 30s
over a trailing 5-minute window). The 403 onset *lags* the burst —
early requests pass, then every subsequent path 403s, none matching
the stale canary. The flip is **temporal, not content-based**, so no
response-signature filter can model it.

The working filter is post-processing: **count directory hits per
host and drop hosts whose count exceeds a threshold** (a bounded
realistic value for your list size; the source article drops hosts
answering on more than ~30 of 116 probes). A real host has a bounded
number of genuine directories; a host "containing" a third of the
wordlist is a catch-all (or soft-404 wildcard), not content. Keep
ffuf's `-ach` per-host autocalibration for the honest hosts — never
rely on it alone.

## Phase 3 — The exposure taxonomy (sweep rows)

For each hit, classify by family; the confirm test is the body, not
the status. One redacted sample per content class — that is the
entire proof.

| Row | Discovery signature | Confirm | CWE |
|---|---|---|---|
| Forgotten files (`.bak .old .orig .swp ~ .tmp .1 .copy .txt`-suffixed) | fuzz hits on an extension-variant | server-side source (`<?php`, includes) in body — the extension change defeated the handler | 530/538 |
| Config/secret files (`.env`, `wp-config.php`, `settings.php`, `web.config`, `*.pem`, `*.key`) | direct guess in a known dir | live-looking credential material in body (do not dump; verify per Phase 4) | 538/312/540 |
| Repository exposure (`/.git/`, `/.svn/`, `/.hg/`) | `/.git/HEAD`, `/.git/config` return content | GitTools Dumper rebuilds the tree (works without listing — known-path requests) | 527/540 |
| Directory listing / `.DS_Store` | `<title>Index of` in body; a fetchable `.DS_Store` | filename index returned; `.DS_Store` B-tree parses to names (recurses into subdirs) | 548 |
| Debug/diagnostic endpoints (`elmah.axd`, `phpinfo()`, actuator `env`/`heapdump`, `trace.axd`) | known paths return their UI | the endpoint's own content gates (ELMAH: `allowRemoteAccess` was flipped; Spring: exposure widened past health-only) | 200/215 |
| API surface maps (`openapi.json`, `swagger.json`, `/v2/api-docs`, `swagger-ui.html`) | known spec paths | route/parameter schema returned — informational alone; the finding is an unauthenticated endpoint it reveals | 200 |
| Dotfile histories (`.bash_history`, `.viminfo`) | fuzz hits in a home-dir-shaped tree | command lines with inline credentials, register/marks data | 538 |
| Bulk data (`*.sql`, `dump.sql.gz`, `*.zip`/`*.tar` exports) | extension fuzzing in `/tmp/`, `/backup/`, `/data/` | PII or hashes inside (one redacted row) | 538/359 |

Row-specific notes:

- **`.axd` diagnostics are the asp-net unit's territory** — its
  playbook owns trace.axd's `enabled=false`/`localOnly=true` gate
  double-misconfiguration framing and elmah.axd's cookie/server-variable
  logging. This row only points there. ELMAH's own control is
  `allowRemoteAccess` (off by default, `1/yes/true/on` to enable) plus
  a `<location>` role deny — a *remotely reachable* log means it was
  flipped and left ungated.
- **`phpinfo()`** is a structured one-request recon dump: engine
  version, php.ini path, `disable_functions`/`open_basedir` posture,
  extension inventory, docroot, env and request headers — section
  structure is flag-gated in the PHP manual. (Distinct from LFI's
  phpinfo-temp-file race, which uses it as an escalation oracle.)
- **Spring actuator**: HTTP exposure defaults to `health` only;
  widening is `management.endpoints.web.exposure.include`. The payout
  rungs are `env`/`configprops` (property values) and `heapdump`
  (a binary memory image — in-memory secrets). The spring-boot unit
  owns the ecosystem side.
- **OpenAPI documents** are the map, not the loot: scanners rate the
  bare spec informational because the spec itself has no direct
  impact; the reportable finding is the endpoint it surfaces that
  lacks auth. Mechanism caution: a traversal bug on the *spec route*
  (rswag CVE-2023-38337) is a different class — the real-CVE-wrong-
  mechanism trap for "swagger exposure."
- **`.DS_Store`** defeats disabled autoindex: the B-tree is an
  explicit filename index; parse it and recurse into each name's
  directory for the next `.DS_Store`. Treat results as a snapshot
  (stale names possible).
- **Lockfiles/manifests** (`package-lock.json`, `composer.lock`)
  pin the exact resolved version of every transitive dependency —
  direct mapping to known-CVE version gates without fingerprinting.
  Recon amplifier unless the manifest also leaks internal registry
  URLs or private package names.
- **Source-as-text** has two mechanisms: the extension change
  (handler unmapped — this class) and path-normalization traversal
  (Apache CVE-2021-41773/42013 lineage — the lfi-path-traversal
  unit's). Same loot, different primitive; name the mechanism in the
  report.

## Phase 4 — The severity ladder and verification

| Rung | Content | Severity | Discipline |
|---|---|---|---|
| 1 | Structural index (listing, `.DS_Store`, spec) | Low | one entry, redacted |
| 2 | Non-sensitive content (version oracle, lockfile) | Low–Medium | map to version gates |
| 3 | PII with legal categories (auth data, health, financial) | High | one redacted row, count not copied |
| 4 | Private key / credential material | High–Critical | verification below |
| 5 | Verified live credential + demonstrated pivot | Critical | the chain, not the key |

**Found credentials are never exercised.** Liveness is the
trufflehog unit's read-only identity check — a GetCallerIdentity-class
call, no data access, only when the program owns the system the key
unlocks. A key found for a third party is *reported as exposure*, not
verified. The chain framing that pays: reachable URL → file class →
concrete secret → what it unlocks (DB access, SAML signing, internal
API) → the unverified-dependency line.

## Phase 5 — Report

Lead with the chain, not the file: "Direct GET to
`/test/settings.php` returns the file as text because the `.bak`
extension has no handler; it contains the live MySQL credentials for
the production database; a read-only connectivity check was not
performed because the database is not program-owned." Map the CWE to
the specific child (CWE-538/540/548/527), never the CWE-200 umbrella
— MITRE's own entry warns against over-mapping it. One redacted
sample per content class; state what was *not* done (no bulk dump, no
credential use).

## CVE anchors and precedent

| CVE / advisory | Product · gate | Mechanism (per record) |
|---|---|---|
| CVE-2024-47056 / GHSA-h2wg-v8wg-jhxh | Mautic (fixed by update + `.env` web-block) | `.env` served to the browser — no deny rule; CWE-312, CVSS 5.1. The direct-fetch config-exposure anchor |
| CVE-2025-59427 / GHSA-4pfg-2mw5-f8jx | `@cloudflare/vite-plugin` < 1.6.0 | Default-config dev server exposed root-directory files including `.env`; CWE-200. The static-root over-exposure anchor |
| CVE-2021-41773 / CVE-2021-42013 | Apache httpd 2.4.49 → 2.4.51 | Path-normalization flaw maps URLs outside `Alias` dirs → file disclosure (RCE when CGI enabled); 42013 = incomplete first fix. KEV-listed. The traversal-disclosure lineage — mechanism-contrast for this class |
| rswag CVE-2023-38337 | rswag < 2.10.1 | Directory traversal *on the swagger route* → arbitrary JSON/YAML read. The mechanism-contrast anchor: not spec exposure |
| (guard) Gogs CVE-2024-56731 / CVE-2024-39931 | Gogs | `.git`-related but file-delete → RCE inside the server's own repo — **not** web-served `.git` disclosure; do not anchor the exposure row on these |

## Cross-vault wiring

- `trace.axd` / `elmah.axd` operational handling and the machineKey
  chain → the **asp-net** unit (tech vault).
- Parameter-selected file reads, `php://filter`, path normalization →
  **lfi-path-traversal** (this class's bugs involve no path selection).
- Secret classification, repo-side scanning, read-only verification →
  **trufflehog** (tools vault) — the handoff seam for Phase 4.
- Actuator endpoint enumeration and Spring-specific gates →
  **spring-boot** unit.
- WordPress config and `/wp/` tree specifics → **wordpress** unit.

## References

- OWASP WSTG-CONF-04, Review Old Backup and Unreferenced Files — https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/04-Review_Old_Backup_and_Unreferenced_Files_for_Sensitive_Information
- ffuf wiki (wordlists, modes, matchers, autocalibration, performance) — https://github.com/ffuf/ffuf/wiki · CHANGELOG (eCSV v0.9; v2.1.0 csv/md fixes) — https://github.com/ffuf/ffuf/blob/master/CHANGELOG.md
- AWS WAF rate-based rules (block-until-rate-drops, 30s/5-min window) — https://repost.aws/articles/AR9S6e7OMnSQGumTGTVJr-_w/ddos-resilience-with-aws-waf
- SecLists Discovery/Web-Content (raft = Google's RAFT; DirBuster-2007 headers) — https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content
- nuclei-templates: http/exposures/{apis,backups,configs,files,logs,tokens} + http/miscellaneous/directory-listing.yaml — https://github.com/projectdiscovery/nuclei-templates · Nuclei docs, rate-limit (default 150, precedence) — https://docs.projectdiscovery.io/tools/nuclei/running
- gau — https://github.com/lc/gau · httpx — https://github.com/projectdiscovery/httpx
- ELMAH, Securing error log pages (allowRemoteAccess) — https://elmah.github.io/a/securing-error-log-pages
- Spring Boot reference, Actuator endpoints (health-only default) — https://docs.spring.io/spring-boot/reference/actuator/endpoints.html
- PHP manual, phpinfo (flag-gated sections) — https://www.php.net/manual/en/function.phpinfo.php · Vim help, viminfo — https://vimhelp.org/starting.txt.html
- GitTools (Dumper/Extractor) — https://github.com/internetwache/GitTools · ZAP, .DS_Store parsing — https://www.zaproxy.org/blog/2023-09-08-ds-store-parsing
- MITRE CWE-200 / CWE-538 (current name: Insertion of Sensitive Information into Externally-Accessible File or Directory) / CWE-540 / CWE-548 / CWE-527 — cwe.mitre.org
- NVD/GHSA: CVE-2024-47056, CVE-2025-59427, CVE-2023-38337, CVE-2021-41773/42013 — nvd.nist.gov / github.com/advisories

*Authored 2026-12-16 (owner-approved new class): exposure/forgotten-file hunting over HTTP — discovery-first with a hard disclosure-not-exploitation stop line. Sources: the Fuzzing Deeper article (workflow facts article-sourced; named-victim case studies excluded by hygiene) + two dispatched deep-research reports (claude-opus-4-8, $5.54; ffuf/AWS-WAF/SecLists/nuclei/OWASP/vendor/CWE/NVD primaries). Adjacent-coverage seams verified against the asp-net, lfi-path-traversal, and trufflehog units before writing; family: exposure; placeholder hygiene enforced; no statistics; no named victims.*
