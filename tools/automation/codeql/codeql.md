---
name: "codeql"
categories:
  - blackarch-automation
version: "2.22.4"
homepage: "https://github.com/codeql"
packaged-by: [blackarch, aur, nixpkgs]
blackarch-builddate: "2025-08-30"
build-system: scripts
license: custom
meta-checked: "2026-11-09"
github-repo: "github/codeql"
github-stars: 10325
github-pushed: "2026-11-06"
github-archived: false
github-issues: 1523
github-match: "search"
gh-checked: "2026-11-07"
worth: 8.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 7522
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# codeql

> CLI for GitHub CodeQL: build queryable databases from source and run variant-analysis queries against them.

## What it's for

The CodeQL CLI turns a codebase into a relational database and runs QL queries against it — the same engine GitHub's code scanning uses. The core workflow is two commands: `codeql database create` traces a build (or parses sources directly for interpreted languages) to extract every entity into a database, and `codeql database analyze` runs a query pack, suite, directory, or single query file against it, interpreting raw results into alerts/paths written as SARIF, CSV, and other formats. Security researchers use it for variant analysis — write one query for a bug class (or pull one from the standard `codeql/<lang>-queries` packs shipped with the CLI) and sweep every repository of interest. It is analysis-only: it finds and reports issues, it does not exploit them. The database path argument to `create` must not already exist (unless `--overwrite` is given), and its parent directory must.

## Typical use cases

### Create a database for a compiled language

Trace the real build so every compilation unit is extracted.

```
codeql database create db --language=java --command='mvn -B clean package'
```

Outcome: runs the build command under extraction tracing and writes the database to `db/`; subsequent `analyze` runs target that directory. If the project has no build step to trace, `--no-tracing` and the `--build-mode` options adjust extraction.

### Create a database for an interpreted language

Python, JavaScript and friends need no build command — just the source root.

```
codeql database create db --language=python --source-root=./app
```

Outcome: parses the source tree rooted at `./app` into `db/` without invoking any build system.

### Recreate a database over an old one

Iterating on extraction settings without hunting for stale directories.

```
codeql database create db --language=go --command='make' --overwrite
```

Outcome: deletes the existing database at `db/` (which must look like a database) and rebuilds it with the new options, instead of failing on the existing directory.

### Analyze with a standard query pack

Sweep a database with maintained security and quality queries.

```
codeql database analyze db --format=sarif --output=results.sarif codeql/java-queries
```

Outcome: runs the standard Java query pack against `db/` and writes interpreted alert results to `results.sarif` — the format GitHub code scanning ingests; CSV output (`--format=csv --output=results.csv`) gives the same alerts in tabular form.

### Analyze local queries with resource tuning

Run your own query files with explicit CPU/memory bounds.

```
codeql database analyze db --format=csv --output=results.csv --threads=4 --ram=8192 ./queries
```

Outcome: executes every query in the `./queries` directory against the database, capped at 4 threads and 8 GB RAM, and writes the merged results to `results.csv`.

### Create a multi-language database cluster

Build one database per language from a polyglot repository.

```
codeql database create codeql_db --db-cluster --source-root .
```

Outcome: instead of a single database, the path becomes a parent directory holding one sub-database per language detected under the source root (`codeql_db/javascript`, `codeql_db/python`, ...), each of which is passed to `database analyze` individually (`codeql database analyze codeql_db/javascript ...`). Restrict which languages are extracted with a comma-separated list, e.g. `--language "javascript,python"`.

### List installed query packs

Find the pack names `database analyze` accepts.

```
codeql resolve qlpacks
```

Outcome: prints every installed QL pack with its filesystem path — the quick inventory of the `codeql/<lang>-queries` packs available locally before one is referenced by name in an analyze run.

*Command patterns sourced from HackTricks pages (CC BY-NC reference; rewritten); flags verified against the CodeQL CLI manual.*

## Bug bounty workflow with codeql

The single most important fact about CodeQL on an authorized program: **it is a white-box, source-side tool that sends zero traffic to the target.** Everything happens on your own machine against source you are authorized to analyze — a public repository the program lists in scope, a disclosed/open-source component, or a build you are permitted to make. That reframes the whole workflow away from "rate limits and WAFs" (CodeQL can't trip them) and toward three different disciplines:

1. **CodeQL finds *candidate* sinks, not findings.** Every alert is a static data-flow hypothesis — a path from a modelled source to a modelled sink. Reachability in the running app, authentication gating, input validation the model missed, and framework sanitizers the model doesn't know about all mean a large fraction of alerts are not exploitable. Treat SARIF rows as leads to verify, never as a report.
2. **The payout lives in a live PoC against an in-scope instance.** A triager rejects "CodeQL flagged line 400" every time. The finding is the working exploit the alert *led you to*, demonstrated against the program's own in-scope deployment, with the source path as root-cause evidence. All active-testing scope and rate discipline applies to *that* step — the PoC, not the scan.
3. **Analyze only code you are authorized to analyze.** Source availability is not authorization. Cloning and scanning a program's private or leaked source, or a dependency the program hasn't put in scope, is out of bounds even though the scan is local and silent. Scope the *source set* the same way you scope hosts.

### Phase 0 — Scope the run before you build a database

Decide, before extraction, three things: which source trees you are authorized to analyze, which languages they contain, and which query depth you'll run. Over-broad extraction wastes hours; over-broad query suites bury the signal.

```bash
# which extractors (languages) does this CLI know about?
codeql resolve languages
# which query packs are installed locally?
codeql resolve qlpacks
```

Pin the program's in-scope repositories to a list, and record the exact commit/tag you analyzed — alerts are only reproducible against a specific tree:

```bash
printf '%s\n' 'example-org/example-app@v4.2.0' 'example-org/example-api@v1.7.3' > scope-src.txt
```

### Phase 1 — Broad collection: build databases and run the deep suites

Build one database per language, then sweep with the broadest maintained suites. For interpreted languages this needs no build; for compiled languages, trace the real build so every unit is extracted.

```bash
# polyglot repo -> one sub-database per detected language
codeql database create example_db --db-cluster --source-root ./example-app \
  --language "javascript,python,java"

# compiled target: trace the actual build (build-mode manual is implied by --command)
codeql database create java_db --language=java --command='mvn -B clean package' --source-root ./example-app
```

Run the **security-extended** suite (default `code-scanning` queries plus lower-precision/severity ones) — and **security-and-quality** when you want the widest net — with threat models on to add extra taint sources. Threat models (`--threat-model`, since v2.15.3) widen what counts as attacker-controlled input and routinely surface paths the default source set misses:

```bash
codeql database analyze example_db/javascript \
  --format=sarifv2.1.0 --output=js-extended.sarif --download \
  --threat-model=remote --threat-model=local \
  --sarif-add-snippets --sarif-category=js-security-extended \
  codeql/javascript-queries:codeql-suites/javascript-security-extended.qls
```

`--download` fetches any missing query packs before evaluating; `--sarif-add-snippets` embeds the code context around each location so you can triage without jumping back to the tree. Pin the format to `sarifv2.1.0` for anything scripted — `sarif-latest` floats between CLI releases and is explicitly unsuitable for automation.

### Phase 2 — Normalize, scope-filter, deduplicate

Raw SARIF from a deep suite on a large codebase is enormous. Convert to a flat form and cut the noise without touching any target:

```bash
# flat, greppable alert table (rule, severity, file, line, message)
codeql database analyze example_db/javascript \
  --format=csv --output=js-extended.csv --rerun \
  codeql/javascript-queries:codeql-suites/javascript-security-extended.qls

# drop the perennial false-positive sources: tests, vendored deps, generated code
grep -viE '/(test|tests|spec|__mocks__|node_modules|vendor|third_party|dist|build|generated)/' \
  js-extended.csv > js-scoped.csv
```

Most of the volume is tests, vendored dependencies, and generated bundles. A flagged sink inside `node_modules/` or `vendor/` is almost always an out-of-scope dependency, not the program's own code — strip those before you spend triage time. For precise row-level work, decode specific result sets straight from the database rather than re-reading SARIF:

```bash
codeql bqrs info  js-extended.sarif  2>/dev/null   # or inspect the .bqrs under the db results dir
codeql bqrs decode --format=csv --output=rows.csv  <result>.bqrs
```

### Phase 3 — Triage by value (still local, still zero-traffic)

Rank the scoped alerts by sink class — the bug classes CodeQL's data-flow engine is genuinely good at proving, roughly in payout order. All of this is reading, before any live request:

```bash
# injection family: SQL/command/code/expression-language injection
grep -iE '(sql-injection|command-line-injection|code-injection|unsafe-deserialization|xxe|ldap-injection|template-injection)' js-scoped.csv

# server-side request forgery and path traversal / zip-slip
grep -iE '(request-forgery|ssrf|path-injection|zipslip|tainted-path)' js-scoped.csv

# secrets and crypto
grep -iE '(hardcoded-credentials|cleartext-storage|insecure-randomness|weak-cryptographic)' js-scoped.csv
```

For each surviving candidate, read the **data-flow path** the alert carries (SARIF code-flow / path queries) and ask: is the source genuinely attacker-reachable in a deployed instance, or is it gated behind auth/CLI-only/admin code? This is where the false positives fall away. The alerts that survive — a clean path from an HTTP handler to an injection sink — are your real leads.

### Phase 4 — First contact: verify reachability at low volume

Now, and only now, you touch a running instance — and you touch it minimally. For each surviving candidate, construct the single request the data-flow path predicts and confirm the behaviour against an **in-scope** deployment, program-polite and one request at a time:

```bash
# one controlled probe matching the modelled source -> sink path
curl -s -i 'https://example.com/api/report?path=../../../../etc/passwd'   # path-traversal candidate
```

Keep it to the minimum proof — a single authenticated call for an access-control bug, one canary callback for an SSRF. The static path is your hypothesis; this step is the controlled experiment that confirms it. Everything about target rate and scope begins here, not at the scan.

### Phase 5 — Targeted variant analysis on the scoped surface

The real CodeQL edge over "run the default suite like everyone else" is **writing one query for the bug you just confirmed and sweeping for every sibling.** Model the program's own source/sink pattern (its auth decorator, its object-id lookup, its template renderer) in QL, then run it across every in-scope database:

```bash
codeql database analyze example_db/javascript \
  --format=sarifv2.1.0 --output=variants.sarif --threads=4 --ram=8192 \
  ./my-queries/example-idor.ql
```

To sweep many of the program's repositories at once, multi-repository variant analysis (MRVA) runs a query across up to ~1,000 repositories from the VS Code CodeQL extension (it needs a controller repository with at least one commit). That is how one custom IDOR/auth query becomes a program-wide hunt instead of a single-repo check.

### Phase 6 — Diff snapshots for freshly-introduced sinks

CodeQL has no native database-diff, but the snapshot-diff is cheap and high-value: build a database at two releases, run the same suite against each, and diff the alert sets. New rows are sinks introduced in the later version — the freshest, least-reviewed code, and the least likely to be a duplicate:

```bash
git -C ./example-app checkout v4.1.0 && codeql database create db-old --language=javascript --source-root ./example-app
git -C ./example-app checkout v4.2.0 && codeql database create db-new --language=javascript --source-root ./example-app

for d in db-old db-new; do
  codeql database analyze "$d" --format=csv --output="$d.csv" \
    codeql/javascript-queries:codeql-suites/javascript-security-extended.qls
done
comm -13 <(sort -u db-old.csv) <(sort -u db-new.csv) > newly-introduced.csv
```

Rows unique to `db-new` are candidate regressions and new-feature bugs — point Phase 3–5 at those first when you revisit a target after a release.

## Where the money is with codeql

CodeQL's job is to prove reachable data-flow in source; the payouts come from the exploit each proven path enables. Priorities, with the CodeQL feature that reaches each class and the realistic dupe risk (default-suite output is heavily mined on popular open-source targets, so your edge is custom variant queries, threat-model sources, and release-diffing the long tail):

| Priority | Finding class | CodeQL feature that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Injection (SQL / command / code / expression-language) | security-extended taint-tracking + threat models | High–Critical | Medium — default suite is widely run; custom sources dupe less |
| 2 | Insecure deserialization / unsafe reflection | `unsafe-deserialization` path queries | High–Critical | Medium |
| 3 | SSRF via tainted request targets | `request-forgery` path queries | High | Medium |
| 4 | Path traversal / zip-slip / arbitrary file write | `path-injection`, `zipslip` | High | Medium |
| 5 | Access-control / IDOR via the app's own auth pattern | **custom variant query** (your QL) + MRVA | High | Low — bespoke to the target, few others write it |
| 6 | XXE / SSTI / LDAP / NoSQL injection | security-extended + threat models | Medium–High | Medium |
| 7 | Hardcoded secrets / cleartext storage | `hardcoded-credentials`, `cleartext-storage` | Medium–High | High — grep-able, heavily mined |
| 8 | Freshly-introduced sinks in a new release | Phase 6 database diff | Varies | Low — newest code, least reviewed |
| 9 | Prototype pollution (JS/TS) | `prototype-pollution` queries | Medium–High | Medium |

The two rows with the best risk/reward are #5 and #8: a **custom variant query** for the program's own authorization or object-lookup pattern reaches IDOR/access-control bugs the generic suites never model, and **release-diffing** surfaces new sinks before the automated crowd re-runs their default suites. Both are the long tail that `codeql database analyze ... security.qls | triage` never reaches.

## Command recipes

Each block pairs a command with what you should see. Flags are verified against the CodeQL CLI manual (`database create`, `database analyze`, `pack download`, `bqrs decode`).

```bash
# Build a cluster from a polyglot repo, restricting extracted languages
codeql database create example_db --db-cluster --source-root ./example-app \
  --language "javascript,python,java"
#   -> example_db/javascript, example_db/python, example_db/java — each analyzed separately.
#      Omit --language to auto-detect; the path must NOT already exist (or add --overwrite).
```

```bash
# Compiled language: trace the real build
codeql database create java_db --language=java --command='mvn -B clean package'
#   -> runs the build under extraction tracing. --command implies --build-mode manual.
#      For C#/Java/JS-TS/Python/Ruby you can instead use --build-mode none (no build).
```

```bash
# Deep sweep with threat models and snippets, SARIF for tooling
codeql database analyze example_db/python \
  --format=sarifv2.1.0 --output=py.sarif --download --sarif-add-snippets \
  --threat-model=remote --sarif-category=py-sec \
  codeql/python-queries:codeql-suites/python-security-extended.qls
#   -> SARIF v2.1.0 (pinned — sarif-latest floats and is unfit for automation).
#      --download fetches missing packs; --threat-model adds extra taint sources
#      (default model on by default; disable with --threat-model !default).
```

```bash
# Widest net: security-and-quality (security-extended + maintainability/reliability)
codeql database analyze example_db/java \
  --format=csv --output=java-saq.csv \
  codeql/java-queries:codeql-suites/java-security-and-quality.qls
#   -> CSV alert table. More noise than security-extended; use when mining broadly.
```

```bash
# Run your own variant query with resource caps
codeql database analyze example_db/javascript \
  --format=sarifv2.1.0 --output=variants.sarif --threads=4 --ram=8192 \
  ./my-queries/example-idor.ql
#   -> evaluates a single .ql (or a directory of them). --threads 0 = one per core;
#      --ram is a soft target, minimum 2048 MB.
```

```bash
# Pre-fetch query packs offline (air-gapped or rate-limit-safe analysis)
codeql pack download codeql/java-queries codeql/javascript-queries
#   -> downloads the named packs (and, for a .qls suite argument, every pack it references)
#      into the local package cache; omit @version for latest.
```

```bash
# Decode a specific result set from a BQRS without re-running the query
codeql bqrs info results.bqrs
codeql bqrs decode --format=csv --output=rows.csv results.bqrs
#   -> bqrs info lists result sets; decode formats are text, csv, json, bqrs
#      (bqrs output requires --output). Useful for scripting around raw results.
```

```bash
# Recreate a stale database in place
codeql database create example_db --language=go --command='make' --overwrite
#   -> deletes the existing db (must look like a database) and rebuilds. Guards against
#      analyzing yesterday's extraction after a source change.
```

## Pitfalls, noise and scope discipline

CodeQL won't get a hunter banned — it never touches the target — but it has its own failure modes, most of them wasted time or invalid reports:

- **Reporting raw SARIF as findings.** The classic self-own: pasting `codeql database analyze` alerts into a report with no live PoC. Triagers reject static-only submissions; most alerts in a deep suite are not reachable/exploitable. Always walk the data-flow path, confirm reachability, and attach a working PoC against an in-scope instance (Phases 3–4).
- **Analyzing out-of-scope source.** Source availability ≠ authorization. Scanning a program's private/leaked source, or a dependency the program hasn't scoped in, is a violation even though the scan is silent and local. Scope the source set explicitly (Phase 0).
- **A stale database.** `database analyze` happily runs against an old extraction. After any source change, rebuild (`--overwrite`) — line numbers and paths in an alert are meaningless against a tree that has moved.
- **Suite depth mismatch.** The default `code-scanning` suite is tuned for low false positives in CI, not for hunting; it misses lower-precision bugs. `security-extended` and `security-and-quality` widen coverage at the cost of noise — use them for research, and expect to triage harder.
- **Trusting `sarif-latest` in scripts.** It tracks the newest SARIF version per CLI release, so downstream parsers break between upgrades. Pin `sarifv2.1.0` for anything automated.
- **Build-tracing failures on compiled languages.** If `--command` doesn't trace the real compilation (wrong build target, cached artifacts, incremental build), the database is silently incomplete and whole files are missing from analysis. Build clean, and check extraction diagnostics — an empty database produces zero alerts, which is not the same as "no bugs".
- **Treating alert count as coverage.** Zero alerts can mean a clean codebase *or* a broken extraction, an unsupported framework, or a source/sink the models don't cover. CodeQL complements manual review and dynamic testing; it does not replace them.

## Reporting evidence

CodeQL is a root-cause engine, so the report pairs the proven source path with a live exploit — the static finding explains *why*, the PoC proves *that*:

- **The exact CLI invocation**, including the suite or query file, `--threat-model` flags, and the **commit/tag** of the analyzed tree, so the triager can rebuild the database and reproduce the alert. Archive/source state changes — name the ref.
- **The data-flow path** from the SARIF: the source (attacker-controlled input), each propagation step, and the sink, as code locations (`file:line`). This is the root-cause evidence code scanning renders as a path; include the relevant snippets.
- **The live confirmation** — the request/response (or callback) proving the path is reachable and exploitable against an in-scope deployment, with status, relevant headers, and a redacted body snippet. This is what converts a static alert into a valid finding.
- **For a custom variant query:** include the `.ql` so the triager (and the program's own team) can confirm the pattern and sweep for siblings — a well-written variant query is itself high-signal evidence.
- **Scope statement:** note that CodeQL ran locally against authorized source and generated no target traffic, and that all active PoC testing stayed within the program's stated scope and rate — pre-empts the "how much traffic / what did you scan" question.

## References

- CodeQL CLI manual — `database create` (flags, `--build-mode`, `--db-cluster`, `--overwrite`) — https://docs.github.com/en/code-security/reference/code-scanning/codeql/codeql-cli-manual/database-create
- CodeQL CLI manual — `database analyze` (`--format`, `--threat-model`, `--download`, `--sarif-category`, `--sarif-add-snippets`) — https://docs.github.com/en/code-security/reference/code-scanning/codeql/codeql-cli-manual/database-analyze
- CodeQL CLI manual — `pack download` — https://docs.github.com/en/code-security/reference/code-scanning/codeql/codeql-cli-manual/pack-download
- CodeQL CLI manual — `bqrs decode` — https://docs.github.com/en/code-security/reference/code-scanning/codeql/codeql-cli-manual/bqrs-decode
- Built-in CodeQL query suites (`code-scanning`, `security-extended`, `security-and-quality`) — https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-query-suites
- Running CodeQL queries at scale with multi-repository variant analysis (MRVA) — https://docs.github.com/en/code-security/how-tos/scan-code-for-vulnerabilities/scan-from-vs-code/running-codeql-queries-at-scale-with-multi-repository-variant-analysis
- CodeQL CLI changelog (2.22.x) — https://codeql.github.com/docs/codeql-overview/codeql-changelog/codeql-cli-2.22.4/
- About CodeQL packs — https://codeql.github.com/docs/codeql-cli/about-codeql-packs

*Research supplement added 2026-12-03, grounded in the GitHub CodeQL CLI manual (`database create`, `database analyze`, `pack download`, `bqrs decode`), the built-in query-suite and MRVA documentation, and the 2.22.x changelog (model: claude-opus-4-8).*

*Query-pack pointers added 2026-12-21 (KitPloit feed triage; descriptions per the feed entries and repo listings): githubsecuritylab/codeql-community-packs — community-driven query, library and extension packs; trailofbits/codeql-queries — C++/Go/Java security and cryptographic query suites. Both extend `database analyze` beyond the built-in suites and are consumed through the same pack mechanism as `pack download`.*
