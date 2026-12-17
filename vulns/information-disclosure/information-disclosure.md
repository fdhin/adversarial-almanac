---
class: information-disclosure
kind: overview
family: exposure
aliases: [sensitive file exposure, forgotten file disclosure, backup file disclosure, exposed debug endpoints, forced browsing]
provenance: "owner-approved 2026-12-16; inspired by 'Fuzzing Deeper: Uncovering High-Impact Information Disclosure Vulnerabilities in Practice' (Martin Thirup Christensen, ~2026-12-16 — article-sourced for its own workflow; named-victim case studies excluded by hygiene); grounded by two dispatched deep-research reports (claude-opus-4-8, $5.54): ffuf wiki/changelog, AWS WAF rate-rule docs, SecLists READMEs (raft/DirBuster provenance), nuclei-templates tree (exposures taxonomy), gau/httpx READMEs, OWASP WSTG-CONF-04, ELMAH/Spring/PHP vendor docs, MITRE CWE-200/538/540/548/527, NVD/GHSA records (CVE-2024-47056, CVE-2025-59427, CVE-2021-41773 lineage); all accessed 2026-12-16; rewritten, not imported"
---

# Information Disclosure (Web-Served Exposure)

> The deployment bug: the file was never supposed to be reachable, the URL was never supposed to be known — and the handler never fired. Everything in this class is a direct GET to content the owner forgot was public.

## What it is

Information disclosure here means **sensitive content served over HTTP because nothing stopped it** — no authentication, no handler, no deny rule. It is the access-control failure with no parser to be wrong: the attacker does not exploit code, they find what the deployment left behind. The distinguishing property is the access primitive: no parameter selects the path (that is LFI's bug), no secret is committed to a repo (that is trufflehog's surface) — the file simply *sits at a guessable URL*, which makes the class a discovery discipline rather than an injection one. CWE-200 is the umbrella; the per-finding maps are its children — CWE-538 (sensitive information placed in an externally-accessible location), CWE-540 (secrets inside disclosed source), CWE-548 (directory listing), CWE-527 (a repository exposed to unauthorized actors).

The class pays on two axes. **What the content is**: a structural index (a directory listing, a `.DS_Store`, an OpenAPI document) is Low alone but multiplies everything after it; live credentials, private keys, and PII with legal categories are High to Critical — gated by the same read-only verification discipline the trufflehog unit mandates. **Where it hides**: scanners and hunters sweep the web root; the money is in *sub*-directories — `/test/info.php`, `/api/settings.php`, `/wp/backup.sql` — because the forgotten file inherits its directory's obscurity, and almost nobody fuzzes inside a directory they already found. That is the class's core move: fuzz deeper, not wider.

## The anatomy that matters on an engagement

    deployment mistake  (file copied, built, or left where the web server serves it)
        -> reachability  (no auth rule, no handler mapping, no deny for dotfiles)
        -> discovery     (fuzzing within known directories, metafile seeds, index pivots)
        -> the content   (source with secrets, keys, dumps, logs, indexes)

Four exposure families, each with its own discovery signature. **Forgotten files** — backups, editor droppings (`.bak`/`.old`/`.swp`/`~`), dotfile histories (`.bash_history`, `.viminfo`) that ride a home-dir or repo clone into the webroot; the extension change defeats the handler, so source arrives as text (OWASP WSTG-CONF-04's `login.asp.old` mechanism). **Debug and diagnostic endpoints** — `elmah.axd`, `phpinfo()`, Spring's `env`/`heapdump` — deliberate features whose *exposure defaults* were deliberately widened; a reachable one is a double misconfiguration, not a library bug. **Repository and index disclosure** — a served `.git/` is the full history (deleted secrets included) recoverable even with listing off; `.DS_Store` and autoindex pages re-enable enumeration the server thought it had disabled. **Bulk data** — SQL dumps, archives, exports: the pivot material that turns a finding into a compromise narrative.

## Where you'll meet it

- **Legacy and staging paths** — `/old/`, `/tmp/`, `/backup/`, `/test/`, `/dev/`: directories named for what they were supposed to stop being.
- **Framework and CMS homes** — `/wp/`, `/joomla/`, `/drupal/`, `/magento/` and their config files; the article's whole premise is that these sit one level below where scanners look.
- **Diagnostic plumbing** — error logs, trace viewers, API spec documents: infrastructure that made it to production because it worked there.
- **Product-CVE homes** — Mautic's unshielded `.env` (CVE-2024-47056, CWE-312, direct fetch), Cloudflare's vite-plugin dev server exposing root `.env` (CVE-2025-59427, CWE-200, fixed 1.6.0).

## Reading the app's mind

Five facts predict how a target behaves — each expands into a full phase in [[information-disclosure-bug-bounty|the playbook]]:

1. **The extension change defeats the handler.** `.php.bak` has no PHP handler — the server serves the source as text, secrets included.
2. **A rate-based WAF flips to 403 mid-scan**, *after* your canary baseline was captured — which is why canary filtering drowns in junk and per-host hit-count thresholds are the real filter.
3. **`.git/` is fetchable without directory listing** — the dumper requests known git paths by name.
4. **Diagnostic endpoints default off or local-only** — a remotely reachable `elmah.axd`/`trace.axd` means someone turned it on and never gated it.
5. **`robots.txt` Disallow entries are a free map of exactly the directories that hide things.**

## Where to go next

[[information-disclosure-bug-bounty|Information Disclosure playbook]] — surface mapping (site-map/gau/robots extraction, the normalize pipeline), polite two-wordlist sub-directory fuzzing with ffuf, the WAF-ramp junk filter, the seven-row exposure taxonomy with discovery signatures and CWE maps, the severity ladder with verification discipline, CVE anchors with version gates, and the cross-vault handoffs (asp-net for `.axd` diagnostics, lfi-path-traversal for parameter-driven reads, trufflehog for secret verification).
