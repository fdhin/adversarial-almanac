---
name: "nuclei-templates"
categories:
  - blackarch-scanner
version: "v10.5.1.r86.gf579019"
homepage: "https://github.com/projectdiscovery/nuclei-templates"
packaged-by: [blackarch, aur, nixpkgs]
blackarch-builddate: "2026-10-31"
build-system: scripts
license: MIT
meta-checked: "2026-11-09"
github-repo: "projectdiscovery/nuclei-templates"
github-stars: 13300
github-pushed: "2026-11-07"
github-archived: false
github-issues: 133
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 16111
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# nuclei-templates

> The community-maintained YAML template library that powers the nuclei scanner — CVEs, exposed panels, misconfigurations, exposures and workflows.

## What it's for

This repository is the data half of the [[nuclei]] engine: thousands of community-reviewed detection templates organized by directory (`http/cves/`, `exposed-panels/`, `misconfiguration/`, `vulnerabilities/`, `network/`, `workflows/`, `dns/`, `token-spray/`, and more). The templates are plain YAML — each defines requests to send, matchers to detect a condition, metadata (tags, severity, references) — so you can read any check to see exactly what it matches on, tune it, or copy it as the starting point for your own. Distro packages install the tree under `/usr/share/nuclei-templates`, and the engine keeps it current with `nuclei -ut`. Upstream also publishes `TEMPLATES-STATS.md`/`TEMPLATES-STATS.json` with per-tag/author/directory/severity counts for integration.

## Typical use cases

### Inventory the installed template set

See what a scan would actually run without scanning.

```
nuclei -tl -tags cve
```

Outcome: lists every installed template matching the current filters (ID, name, severity, tags) — a quick pre-flight check that the library you expect is present and current.

### Run a subtree of the library

Point the engine at a specific template directory.

```
nuclei -u https://example.com -t /usr/share/nuclei-templates/http/cves/
```

Outcome: only the templates in that directory load, which keeps scans fast and focused when you only care about one class of checks (see [[nuclei]] for the engine's full flag set).

### Search the library for a product or CVE

Find every check that mentions a target technology.

```
grep -ril drupal /usr/share/nuclei-templates/http/cves/
ls /usr/share/nuclei-templates/exposed-panels/ | grep -i gitlab
```

Outcome: file paths of every template referencing the product, so you can run exactly those checks, review their matchers, or cite the detection in a report.

### Adapt and validate a template

Copy a bundled check, tweak it, and check your edit.

```
cp /usr/share/nuclei-templates/http/cves/2023/CVE-2023-XXXXX.yaml ./my-check.yaml
nuclei -t my-check.yaml -validate
```

Outcome: `-validate` parses the YAML and reports syntax, matcher or extractor errors without touching a target — the standard loop for authoring custom checks.

### Keep the library current

```
nuclei -ut
nuclei -ud /opt/nuclei-templates
```

Outcome: `-ut` pulls the latest template release into the configured directory; `-ud` sets a custom install/update directory for the library (useful for pinned, air-gapped, or per-project copies).

*No corpus evidence — derived from upstream documentation (README of projectdiscovery/nuclei-templates; install path from the BlackArch PKGBUILD, which packages the tree to `/usr/share/nuclei-templates`).*

## Bug bounty workflow with nuclei-templates

One framing governs everything below: **nuclei-templates is the data, [[nuclei]] is the engine.** The templates themselves send nothing — they are inert YAML until the engine loads and executes them. So the whole bounty discipline splits cleanly in two: *which templates you select* (this note) decides what gets tested and how safe/relevant it is, and *how the engine runs them* (rate, concurrency, scope — see [[nuclei]]) decides your traffic footprint. A bad scan is almost always a selection failure first: the entire repo pointed at a target at full speed, instead of a curated subset matched to its stack. Your edge over the "`-t cves/` and walk away" crowd is curation.

As of the current release the tree holds **~11,997 files across ~873 directories**, with the bulk under `http/` (~9,281) and meaningful counts in `cloud/` (~659), `file/` (~436), `network/` (~259), `code/` (~251), `dast/` (~240, the fuzzing templates), `workflows/` (~205), `javascript/` (~92), `ssl/` (~38) and `dns/` (~23). Running all of it against one web app is almost never the right call.

### Phase 0 — Scope the run before launching

Pin and inventory before you point anything at the target:

```bash
# pull the current release into a known directory and pin the version
nuclei -ut -ud /opt/nuclei-templates
cat /opt/nuclei-templates/.version 2>/dev/null   # record this in your notes

# see the whole library's shape without scanning — counts by tag/severity/dir
#   TEMPLATES-STATS.md / TEMPLATES-STATS.json ship in the repo root
less /opt/nuclei-templates/TEMPLATES-STATS.md
```

Know the engine's default self-protection before you rely on it. nuclei ships a `.nuclei-ignore` (in the templates config dir) that **excludes dangerous/noisy tags by default** — DoS-class and some fuzzing/intrusive checks do not run unless you force them. The flag `-itags` ("tags to be executed even if they are excluded either by default or configuration") is what overrides that default exclusion, so treat any `-itags dos` / `-itags fuzz` as a deliberate, authorization-gated decision, never a reflex. Code-protocol templates (`code/`, ~251 of them) are likewise **off unless you pass `-code`**, because they execute code locally.

### Phase 1 — Build the candidate set (inventory, don't scan yet)

`-tl` (template-list) resolves your filters and prints what *would* run, touching no target. Use it as a dry run for every selection before you ever attach a target:

```bash
# how many CVE templates are even present, and which?
nuclei -tl -tags cve | wc -l
nuclei -tl -tags cve

# preview a DSL-condition selection (see Phase 3) with no target
nuclei -tl -tc 'severity == "critical"'

# list the community template profiles (curated bundles shipped in profiles/)
nuclei -tpl
```

Reading the actual YAML is a first-class move here, not a detour: every template is human-readable, so you can open a check, see exactly which request it sends and what its matcher keys on, and decide whether it is safe and in-scope *before* it runs.

```bash
# show a template's full content inline
nuclei -td -id CVE-2024-XXXXX

# or just read the file — matchers, requests, references are all right there
less /opt/nuclei-templates/http/cves/2024/CVE-2024-XXXXX.yaml
```

### Phase 2 — Normalize and scope-filter the selection

This is where curation happens, and the repo's directory + tag + severity axes are the scalpels. Cut to the target's stack and the program's rules. Filters combine with **AND**, so stack them:

```bash
# protocol scope: a web-only program has no business running dns/network/ssl/code
nuclei -tl -pt http -ept code,network,dns

# severity floor: drop info-level noise for a first pass (keep it for recon only)
nuclei -tl -s critical,high,medium

# exclude a whole subtree or specific ids that are irrelevant or out-of-bounds
nuclei -tl -tags cve -et /opt/nuclei-templates/http/cves/2016/ -eid some-noisy-id
```

Tag-map to the target's actual technology rather than carpet-bombing. If recon ([[nuclei]] `-as` automatic scan, or wappalyzer/[[whatweb]]) says WordPress + nginx, run `-tags wordpress,nginx` and the `wp-plugin` family — not the full `cve` tag (~3,587 templates) blindly. The top tags give you the vocabulary: `cve`, `panel`, `xss`, `wordpress`, `wp-plugin`, `exposure`, `misconfig`, `tech`, `kev`/`vkev`.

### Phase 3 — Triage by value with profiles and DSL conditions

Two features turn selection from guesswork into a shortlist:

**Community profiles** (`profiles/*.yml`, ~21 bundles) are pre-curated selections maintained upstream — the highest-signal starting points. Confirmed profiles include `kev.yml`, `misconfigurations.yml`, `default-login.yml`, `cves.yml`, `subdomain-takeovers.yml`, `recommended.yml`, `pentest.yml`, the cloud-config set (`aws-cloud-config.yml`, `azure-cloud-config.yml`, `gcp-cloud-config.yml`), `wordpress.yml`, `osint.yml` and `compliance.yml`.

```bash
# run a curated bundle instead of hand-rolling tag filters (-tp = -profile)
nuclei -tp kev.yml -l live-hosts.txt        # Known Exploited Vulns only
nuclei -tp subdomain-takeovers.yml -l subs.txt
```

**Template-condition (`-tc`)** filters on template metadata via a DSL expression (fields `id`, `name`, `description`, `tags`; `severity` works in practice; string functions `contains()`, `startsWith()`, `endsWith()`). Always preview with `-tl` first:

```bash
nuclei -tl -tc 'contains(tags,"xss") && severity == "high"'
nuclei -tl -tc 'author == "pdteam" && severity == "critical"'
```

The KEV subset is the single best value filter on a time-boxed program — templates mapped to CISA and VulnCheck Known-Exploited catalogs, ~1,496 unique, reachable as a tag selection or via the profile:

```bash
nuclei -tags kev,vkev -l live-hosts.txt     # exploited-in-the-wild first
```

### Phase 4 — First contact at low volume

Run the smallest high-signal selection first, rate-capped, so a misfire is cheap and the program sees a trickle, not a flood. Exposures/panels and KEV are the usual opener (traffic control flags live on the [[nuclei]] engine):

```bash
nuclei -l live-hosts.txt -tp kev.yml -rate-limit 20 -c 10 -o kev-hits.txt
nuclei -l live-hosts.txt -tags exposure,panel -s high,critical -rl 15
```

### Phase 5 — Targeted active testing on the scoped subset

Once the quick wins are in, go deeper on the curated, in-scope set — and only here reach for the aggressive template classes, with explicit authorization:

```bash
# DAST / fuzzing templates (dast/, ~240) mutate parameters — INTRUSIVE.
#   -dast enables them; feed a real, in-scope endpoint/param corpus.
nuclei -l params.txt -dast -rl 10 -c 5        # (-fuzz is the deprecated alias)

# code-protocol templates run code locally — opt in only when you understand them
nuclei -u https://example.com -code -tags tech
```

When a bundled check almost fits your target but misses one quirk, **fork it** rather than skipping it. Copy, edit the request/matcher, and validate without touching a target — the repo is as much a template-authoring corpus as a scan set:

```bash
cp /opt/nuclei-templates/http/cves/2024/CVE-2024-XXXXX.yaml ./custom-check.yaml
# edit path, payload, matcher...
nuclei -t custom-check.yaml -validate            # parse/matcher/extractor check, no traffic
nuclei -t custom-check.yaml -u https://example.com -rl 5
```

A validated, genuinely novel template is also a contribution: upstream accepts new checks by pull request, so a template you authored for a 0-day/1-day can become a community detection.

### Phase 6 — Diff releases for newly-shipped checks

The library ships new templates continuously (thousands of commits/year). On a target you revisit, run only what's *new since last time* — fresh checks catch what the previous pass couldn't test:

```bash
nuclei -ut                                       # pull latest release
nuclei -l live-hosts.txt -nt -rl 15              # -nt = only templates new in latest release
nuclei -l live-hosts.txt -ntv 10.5.0 -rl 15      # -ntv = new since a specific version
```

`-nt`/`-ntv` are a cheap early-warning feed: when a CVE for the target's stack lands upstream, a scoped `-nt` run surfaces it before the automated crowd re-scans everything.

## Where the money is with nuclei-templates

Payouts come from the *selection* you run, not from owning the repo. Priorities, with the template family that reaches each class and the realistic dupe risk (templated scanning is the most automated recon there is — common checks dupe within hours of a new target going live; your edge is curation, custom templates, and the long tail):

| Priority | Finding class | Template family / selector | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Known-exploited CVEs on the live stack | `-tags kev,vkev` / `-tp kev.yml` (~1,496) | High–Critical | High — but triagers still pay; speed wins |
| 2 | Exposed secrets / config / backup exposures | `http/exposures/`, `-tags exposure` | High–Critical | Medium |
| 3 | Default / weak credentials | `-tp default-login.yml` | High–Critical | Medium |
| 4 | Misconfigurations (open S3, debug, actuator) | `-tp misconfigurations.yml`, `-tags misconfig` | Medium–High | Medium |
| 5 | Subdomain takeover | `-tp subdomain-takeovers.yml` | High | Medium — fast-moving, re-check often |
| 6 | Exposed admin/login panels (chain target) | `exposed-panels/`, `-tags panel` (~1,365) | Info–Medium (enabler) | High |
| 7 | Injection via DAST/fuzzing on scoped params | `dast/` (~240) + `-dast` | Medium–High | Low — few run it well |
| 8 | Cloud posture (AWS/Azure/GCP config) | `cloud/` (~659), cloud-config profiles | Varies | Low |
| 9 | Custom template for a target-specific 1-day | hand-authored, `-validate` | Varies | Low — your own, by definition |

The best risk/reward lives at the ends: **#1 KEV** because an exploited-in-the-wild hit on a live host is an easy-to-justify, hard-to-reject report if you move fast, and **#7/#9** — DAST and custom templates — because they are the long tail the `-t cves/` crowd never curates for, so dupes are rare. The middle rows (panels, generic CVEs) dupe hard; treat them as a map to chain, not as standalone findings.

## Command recipes

Each block pairs a selection with what it does and the safe default. Flag names verified against the current nuclei engine help output; profile filenames verified against the repo's `profiles/` directory.

```bash
# Inventory without scanning — resolve filters, print matching templates
nuclei -tl -tags cve -s critical,high
#   -> template IDs/paths only, no target touched. The dry-run for every selection.
```

```bash
# Update / pin the library to a known directory
nuclei -ut -ud /opt/nuclei-templates
#   -> -ut pulls the latest release; -ud sets the install/update dir (pin per project).
#      -duc disables the automatic update check for reproducible, offline runs.
```

```bash
# Protocol + severity scoping for a web-only program
nuclei -tl -pt http -ept code,network,dns,ssl -s critical,high,medium
#   -> -pt keeps only http protocol templates; -ept excludes whole protocol types.
#      Valid types: dns, file, http, headless, tcp, workflow, ssl, websocket,
#      whois, code, javascript. Filters AND together.
```

```bash
# Run a curated community profile (highest-signal starting point)
nuclei -tp kev.yml -l live-hosts.txt -rl 20
#   -> -tp (=-profile) runs a bundle from profiles/. -tpl lists all ~21 profiles.
#      kev.yml / misconfigurations.yml / default-login.yml / subdomain-takeovers.yml ...
```

```bash
# Tech-mapped selection instead of carpet-bombing
nuclei -l live-hosts.txt -tags wordpress,wp-plugin -s high,critical -rl 15
#   -> only WordPress-family checks. Match tags to recon output; -as can auto-map.
```

```bash
# DSL-condition selection (preview first!)
nuclei -tl -tc 'contains(tags,"ssrf") && severity == "high"'
#   -> expression over template metadata (id/name/description/tags, severity;
#      contains()/startsWith()/endsWith()). Verify with -tl before attaching a target.
```

```bash
# Known-Exploited-Vulnerabilities subset (CISA + VulnCheck)
nuclei -l live-hosts.txt -tags kev,vkev -rl 20 -o kev.txt
#   -> ~1,496 unique KEV-mapped templates. The best time-boxed first pass.
```

```bash
# Exclude a subtree or specific ids from an otherwise-broad run
nuclei -l live-hosts.txt -tags cve -et /opt/nuclei-templates/http/cves/2015/ \
       -eid noisy-template-id -itags '' -rl 15
#   -> -et excludes a path/dir; -eid excludes template ids. Use -it/-itags to force
#      back in a default-excluded template/tag (e.g. a known-safe fuzz check).
```

```bash
# Fuzzing / DAST templates — INTRUSIVE, authorization-gated
nuclei -l endpoints.txt -dast -rl 10 -c 5
#   -> -dast enables dast/ fuzzing templates (mutate params). -fuzz is the deprecated
#      alias. Feed a real in-scope endpoint+param corpus; keep rate/concurrency low.
```

```bash
# Author + validate a custom/forked template (no traffic)
cp /opt/nuclei-templates/http/cves/2024/CVE-2024-XXXXX.yaml ./custom.yaml
nuclei -t custom.yaml -validate
#   -> -validate parses YAML, matchers, extractors and reports errors offline.
#      -td -id <id> displays a bundled template's content for reference.
```

```bash
# Only what's new since the last pull (revisit feed)
nuclei -l live-hosts.txt -nt -rl 15
#   -> -nt runs only templates added in the latest release; -ntv <version> runs
#      those added since a specific version. Cheap early-warning on a repeat target.
```

## Pitfalls, noise and scope discipline

The templates are inert, but selecting badly turns [[nuclei]] into a liability. The failure modes:

- **Running the whole tree at full speed.** `nuclei -t /opt/nuclei-templates/ -u target` with no tag/severity/protocol filter loads ~12k templates — thousands irrelevant to the stack, many `info`-level — and hammers the target. Always scope first (Phase 2) and cap engine rate/concurrency. The template library's size is a reason to curate, not an invitation to fire everything.
- **Forcing default-excluded tags without thinking.** `-itags dos`, `-itags fuzz`, or `-dast`/`-code` override the engine's built-in `.nuclei-ignore` protections. Those tags are excluded by default *because they are intrusive or dangerous*. Enabling them against a program is an explicit, authorization-gated decision — never a reflex to "find more."
- **Protocol scope creep.** The repo spans `dns/`, `network/`, `ssl/`, `code/`, `cloud/`, `file/` — a web-app-only program's scope often does not cover network/DNS probing or anything that executes locally (`code/`, gated behind `-code`). Filter with `-pt`/`-ept` so you only run what the program actually authorizes.
- **Reporting a raw template hit as a finding.** A matched template is a *detection*, not a validated vulnerability. Many are version-based or banner-based and false-positive on patched/back-ported builds. Confirm the condition manually — read the template's matcher, reproduce the request — before reporting. Attach the real request/response, not just "nuclei said so."
- **Stale library, missed and phantom checks.** Templates change constantly (thousands of commits/year): an un-updated tree misses new CVEs and may carry checks later fixed for false positives. `nuclei -ut` before a serious run; pin the version (`.version`) in your notes so a finding is reproducible against a known template set.
- **Trusting severity/tags blindly.** Severity is author-assigned and tags are inconsistent across ~11k files; a `critical` tag is a prioritization hint, not a guarantee, and a missing tag doesn't mean no coverage. Grep the tree (`grep -ril <product> http/`) to confirm what actually exists for your target rather than assuming a tag covers it.
- **Custom templates that overreach scope.** When you fork a check, keep its blast radius inside the program — don't add out-of-scope hosts, destructive payloads, or DoS behavior to a template just because you can author it. `-validate` checks syntax, not scope; that judgment is yours.

## Reporting evidence

The deliverable is the validated vulnerability, not the template output — but the template is your reproducibility backbone:

- **The exact selection and library version.** The full command (`-t`/`-tags`/`-tp`/`-tc`, `-s`, `-pt`), plus the pinned template-release version (`.version`) and run date, so a triager reproduces the *discovery path* precisely. Template contents change — version-stamp it.
- **The template itself.** Cite the template ID and path (e.g. `http/cves/2024/CVE-2024-XXXXX.yaml`), and quote the matcher that fired. Because the YAML is public and readable, the triager can see exactly what was asserted — a major credibility boost over an opaque scanner.
- **Manual confirmation.** The raw request/response the template sent, reproduced by hand (curl/[[nuclei]] `-debug`), proving the condition is real on the live target *today* and not a version-banner false positive. This is what converts a detection into a finding.
- **For custom/forked templates:** include the template you authored (it's the PoC), note it passed `-validate`, and show it keyed on the target's specific behavior — distinguishes a real issue from a tuned-to-pass check.
- **For KEV/CVE hits:** map to the CVE and the exploited-in-the-wild status (the template's `metadata` carries KEV references), and confirm the installed version is genuinely in the vulnerable range — not a back-ported patch.
- **Scope statement:** note which protocol types and tags you ran (and which intrusive classes you deliberately excluded), so the traffic profile is auditable and clearly within authorization.

## References

- nuclei-templates — official repository and README (directory counts, tag/severity/author stats, KEV coverage) — https://github.com/projectdiscovery/nuclei-templates
- nuclei-templates README (raw) — https://raw.githubusercontent.com/projectdiscovery/nuclei-templates/main/README.md
- nuclei-templates `profiles/` directory — community curated profile bundles — https://github.com/projectdiscovery/nuclei-templates/tree/main/profiles
- nuclei-templates TEMPLATES-STATS.md / .json — per-tag/author/directory/severity counts — https://github.com/projectdiscovery/nuclei-templates/blob/main/TEMPLATES-STATS.md
- nuclei engine — command-line flags (TEMPLATES / FILTERING / UPDATE / FUZZING / CONFIGURATIONS sections) — https://raw.githubusercontent.com/projectdiscovery/nuclei/main/README.md
- nuclei docs — filtering templates (`-tc` expression fields, operators, string functions) — https://docs.projectdiscovery.io/tools/nuclei/running
- nuclei docs — template profiles — https://docs.projectdiscovery.io/templates/introduction
- CISA Known Exploited Vulnerabilities catalog (KEV mapping source) — https://www.cisa.gov/known-exploited-vulnerabilities-catalog

*Research supplement added 2026-12-03, grounded in the projectdiscovery/nuclei-templates repository (README, `profiles/` listing, TEMPLATES-STATS) and the nuclei engine's verified `-h` flag output at https://github.com/projectdiscovery/nuclei (model: claude-opus-4-8).*
