---
name: "phpstan"
categories:
  - blackarch-code-audit
version: "15555.ba954c395"
homepage: "https://github.com/phpstan/phpstan"
packaged-by: [blackarch, nixpkgs]
blackarch-builddate: "2026-10-31"
build-system: scripts
license: MIT
meta-checked: "2026-11-09"
github-repo: "phpstan/phpstan"
github-stars: 14152
github-pushed: "2026-11-07"
github-archived: false
github-issues: 1098
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.7
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 2533
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# phpstan

> Static analysis for PHP that finds bugs by reasoning about types across the whole codebase without running it, with strictness dialed in through rule levels 0-10.

*No corpus evidence — derived from upstream documentation.*

## What it's for

PHPStan catches whole classes of bugs before the code ever executes: wrong argument counts, calls to unknown classes/functions/methods, always-undefined variables, impossible return types. It moves PHP closer to compiled languages in that the correctness of each line can be checked before that line runs. It works best on modern, object-oriented, typehinted code — the more type information you give it, the more it can check — and its checks are cumulative across eleven rule levels, so adoption can start loose and ratchet up. It is a correctness analyzer, not a vulnerability scanner: it reports code that is wrong on types, and security issues surface only insofar as they are type errors, so pair it with dedicated taint and dependency scanners for security coverage. Composer installs the executable as `vendor/bin/phpstan`; distro packages put a `phpstan` binary on `PATH`.

## Typical use cases

### First analysis of a codebase

Run the entry-point analysis on the code you own.

```
vendor/bin/phpstan analyse src tests
```

Outcome: analyzes the given directories at the default rule level 0 (basic checks: unknown classes and functions, wrong argument counts, always-undefined variables) and prints each error it finds with file, line and a description. Only analyze your own code, not `vendor/` — third-party dependencies are discovered through autoloading rather than scanned.

### Raise strictness with a rule level

Turn on stricter checks once the baseline is clean.

```
vendor/bin/phpstan analyse -l 8 src tests
```

Outcome: `-l|--level` selects one of eleven cumulative levels (0 loosest, 10 strictest): level 6 reports missing typehints, level 8 reports calls on nullable types, level 10 is fully strict about `mixed`. `--level max` always tracks the highest level, so the analysis keeps getting stricter with each upgrade — the intended workflow is to start low and increase.

### Emit machine-readable results for a pipeline

Produce JSON you can parse and filter instead of a console table.

```
vendor/bin/phpstan analyse -l 6 --no-progress --error-format=json src > phpstan.json
```

Outcome: `--error-format` accepts `table` (default), `raw`, `checkstyle`, `json`, `prettyJson`, `junit`, `github`, `gitlab` and `teamcity`. The `json` form gives `{file, line, message, identifier}` per error, which you can feed to `jq` to slice by file or rule identifier. `--no-progress` keeps the progress bar out of the output stream so the redirect stays clean.

### Capture the current error surface as a baseline

Freeze every existing error so only *new* ones surface on later runs.

```
vendor/bin/phpstan analyse -l 8 -b phpstan-baseline.neon src
```

Outcome: `-b|--generate-baseline` writes every current error into `phpstan-baseline.neon` (the default path) as ignore entries; once that file is included in the config, a re-run reports zero errors and any error introduced afterward stands out alone. On a messy legacy target this is how you reach a high level immediately and then watch deltas, rather than drowning in thousands of pre-existing errors. `--allow-empty-baseline` permits writing an empty baseline (otherwise an empty one exits 1).

## Bug bounty workflow with phpstan

The single most important fact about phpstan on a bounty engagement: **it needs source, and it never touches the target.** It is a static analyzer — it reasons about PHP code without executing it. That means it only applies to *source-available* targets, and it shapes the workflow in three ways:

1. **It only runs where you have code.** phpstan is useless against a black-box web app. It earns its place when the target is an open-source program (a product whose repo is in scope), source-available/"source-provided" bounty programs, source you legitimately obtained (a distributed PHP package, a plugin/theme, an extracted appliance firmware, an exposed `.git`/backup you are authorized to analyze), or your own fork of the target. The payouts come from the bugs it *points you at* in that code, which you then confirm against a live or local instance.
2. **It is a correctness analyzer, not a vulnerability scanner.** phpstan reports code that is *wrong on types* — it has no built-in taint tracking, so it will not tell you "this is SQL injection." Security findings surface only insofar as they are also type/logic errors. Pair it with a taint engine (Psalm's `--taint-analysis`, Semgrep) for injection classes; use phpstan for the bug classes taint tools miss — type-confusion auth bypass, dead/unreachable security checks, loose-comparison (`==`) type-juggling, unhandled-null bypass.
3. **The source itself is sensitive, and so is where you send it.** Proprietary target source must stay on machines you control. Do **not** paste it into online analyzers, public CI, or **PHPStan Pro's hosted web UI** (`--pro`) if the program forbids third-party processing. The analysis is passive against the *target server*, but careless handling of the *code* is its own disclosure.

### Phase 0 — Scope the run before you launch it

Decide what code you are allowed to analyze and get autoloading working, because phpstan's depth depends entirely on how much it can resolve.

```bash
# analyse ONLY first-party code you are authorized to review — never vendor/
# vendor/ is discovered through autoloading, not scanned
phpstan analyse src app      # not vendor, not node_modules, not someone else's code
```

Give it a config so runs are reproducible and autoloading is correct. phpstan reads `phpstan.neon`/`phpstan.neon.dist` from the working directory; `-c` points at an alternate file.

```neon
# phpstan.neon
parameters:
    level: 0
    paths:
        - src
        - app
    excludePaths:
        - tests/*
        - */vendor/*
    # make target code resolvable so phpstan can actually reason about it
    bootstrapFiles:
        - vendor/autoload.php
```

Without working autoloading (`-a|--autoload-file` for a one-off, `bootstrapFiles` in config), phpstan cannot resolve the target's classes and reports a flood of "unknown class" noise that masks real findings. Getting autoload right is the single highest-leverage setup step.

### Phase 1 — Broad pass: establish the full error surface

Run level 0 across the authorized code to confirm the project parses and to size the problem:

```bash
phpstan analyse -l 0 --no-progress --error-format=json src app > L0.json
```

Then snapshot the whole error surface as a baseline so you can ratchet strictness without drowning:

```bash
phpstan analyse -l 8 -b phpstan-baseline.neon src app   # freeze existing errors
```

On a large legacy target this converts "47,000 errors" into a quiet board you can diff against. It also forces a read of *where* the errors cluster — the files with the densest type errors are frequently the least-maintained, and least-reviewed, parts of the app.

### Phase 2 — Normalize and scope-filter the findings

phpstan's raw output is mostly non-security correctness noise. Two cheap passes make it usable:

```bash
# 1. keep only errors in security-relevant files (auth, upload, deserialize, SQL, crypto, session)
jq -r '.files | to_entries[] | .key as $f | .value.messages[] | "\($f):\(.line): \(.message)"' L0.json \
  | grep -iE '/(auth|login|session|token|upload|download|deserial|unserial|sql|query|db|crypt|hash|password|admin|api|webhook|xml|redirect)[^/]*\.php'

# 2. collapse to the rule identifiers so you can triage by class, not by instance
jq -r '.files[].messages[].identifier' L0.json | sort | uniq -c | sort -rn
```

Exclude `tests/` and `vendor/` early (config `excludePaths`) — a finding in a test fixture or a third-party dependency you cannot patch is out of scope for a report against *this* program.

### Phase 3 — Triage by security value: escalate levels and enable strict rules

Raise the level in steps and layer on the rules that catch genuine security smells. Add `phpstan/phpstan-strict-rules` and (optionally) bleeding-edge rules via `includes`:

```neon
# phpstan.neon
includes:
    - vendor/phpstan/phpstan/conf/bleedingEdge.neon
    - vendor/phpstan/phpstan-strict-rules/rules.neon
```

```bash
phpstan analyse -l 8 src app     # level 8 = nullable-type handling (null-deref / null-bypass)
```

The security-relevant error classes, by the phpstan feature that reaches each:

- **Loose comparison / type juggling** — strict-rules' `disallowedLooseComparison` flags `==`/`!=` where PHP's type coercion turns `"0e1234" == "0e9999"`, `$hash == 0`, or `strcmp()`/`in_array()` loose matches into **authentication and token-comparison bypasses**. This is phpstan's highest-value security contribution.
- **Dead / unreachable code (level 4)** — an always-false `instanceof`, a dead `else`, or unreachable code after `return` in an authorization path means a security check that *never runs*. phpstan names the exact line.
- **Nullable misuse (level 8)** — a method that can return `null` whose result is treated as trusted (e.g. `getUser()->isAdmin()` where `getUser()` is nullable) is both a crash and, often, a logic bypass.
- **Type-confusion at trust boundaries (levels 5–7, 9–10)** — a parameter typed `mixed` or a wrong union feeding an auth/ACL decision is where attacker-controlled shapes slip through.

### Phase 4 — First contact: confirm the static finding maps to real behavior

A phpstan error is a *lead*, not a finding. Before reporting, read the code path by hand and confirm the error is reachable with attacker-controlled input — not dead code, not guarded upstream, not a false positive from missing stubs. Trace the data flow from entry point (route/controller) to the flagged line:

```bash
# narrow phpstan to the single suspect file for a focused, debuggable run
phpstan analyse -l 8 --debug src/Auth/TokenValidator.php
```

`--debug` prints each file before analysis and stops on the first internal error with a stack trace — use it to understand *why* phpstan flagged a line, and to rule out a stub/autoload artifact.

### Phase 5 — Targeted dynamic confirmation on a local instance

Convert the confirmed code-level bug into a working PoC against a **local** deployment of the target (never blast an unverified theory at the live program). Stand up the app locally, reproduce the flagged path with a crafted request, and capture the request/response that proves exploitability. This is the boundary where the finding becomes reportable: phpstan proved the code is *wrong*; the local PoC proves it is *exploitable*.

### Phase 6 — Diff snapshots across versions for newly-introduced bugs

phpstan over a version-control history is a regression radar. Run the same level on two tags and diff the error sets — errors present in the newer tag but not the older one are **freshly-introduced bugs**, which in a released product are latent n-days in every deployed instance:

```bash
git checkout v2.3.0 && phpstan analyse -l 8 --error-format=json src > old.json
git checkout v2.4.0 && phpstan analyse -l 8 --error-format=json src > new.json

# identifiers/locations new in v2.4.0
comm -13 \
  <(jq -r '.files | to_entries[] | .key as $f | .value.messages[] | "\($f):\(.message)"' old.json | sort -u) \
  <(jq -r '.files | to_entries[] | .key as $f | .value.messages[] | "\($f):\(.message)"' new.json | sort -u)
```

Equivalently, generate a baseline from the *old* tag and run the *new* tag against it — anything that still reports is new since the baseline. The newly-introduced security-smell errors (loose comparisons, dead auth branches, new nullable paths) are the least-reviewed code in the project and the best risk/reward in the whole workflow.

## Where the money is with phpstan

phpstan's job is to point at wrong code; the payouts come from the security-relevant subset of that wrongness, confirmed by hand and PoC. phpstan has **no taint tracking**, so the injection classes (SQLi/XSS/SSRF via data flow) are better served by Psalm/Semgrep — phpstan's edge is the type- and control-flow bugs those tools miss:

| Priority | Finding class | phpstan feature that reaches it | Typical severity | Notes |
|---|---|---|---|---|
| 1 | Auth bypass via loose comparison / type juggling (`==`, `strcmp`, `in_array`) | `phpstan-strict-rules` (`disallowedLooseComparison`) | High–Critical | phpstan's strongest security signal; confirm the operand is attacker-controlled |
| 2 | Unreachable / dead security check (auth, ACL, CSRF never runs) | Level 4 dead-code checks | High | always-false `instanceof`, dead `else`, code after `return` |
| 3 | Null-deref / null-bypass in a trust decision | Level 8 nullable-type checks | Medium–High | nullable result treated as trusted |
| 4 | Type confusion at a trust boundary (`mixed`/wrong union into ACL) | Levels 5–7, 9–10 | Medium–High | attacker-controlled shape slips an auth check |
| 5 | Logic bugs in newly-shipped code (regression) | Phase 6 version diff / baseline | Varies | least-reviewed code, latent n-days |
| 6 | Crash / DoS from unhandled type in a request path | Levels 5–8 argument/return checks | Low–Medium | reachable TypeError/null on crafted input |
| 7 | Dependency / sink inventory feeding manual review | `--error-format=json` + `jq` triage | Info (enabler) | map the attack surface by file |

The best risk/reward rows are #1 and #5: loose-comparison auth bypasses because PHP's `==` juggling is a recurring, high-impact class that type-blind reviewers miss, and version-diff regressions because they isolate the exact code that changed — the freshest, least-audited lines in the release. Everything phpstan reports is a *lead*: the money is realized only after a manual read confirms reachability and a local PoC proves exploitability.

## Command recipes

Each block pairs a command with what you should see. Flag names are verified against the PHPStan 2.x command-line reference. Distro packages expose `phpstan` on `PATH`; a Composer install uses `vendor/bin/phpstan` — both take identical arguments.

```bash
# Baseline analysis of authorized first-party code (level 0)
phpstan analyse -l 0 src app
#   -> table of {file, line, message} errors at the loosest level. Analyze your
#      own/target code only — never vendor/, which is resolved via autoloading.
```

```bash
# Escalate strictness one level at a time
phpstan analyse -l 8 src app
#   -> level 8 adds nullable-type checks (calls/property access on things that can
#      be null). Levels are cumulative 0..10; `--level max` always tracks the top.
```

```bash
# Machine-readable output for triage pipelines
phpstan analyse -l 6 --no-progress --error-format=json src > phpstan.json
#   -> JSON with per-file messages and a rule `identifier` per error. Valid formats:
#      table raw checkstyle json prettyJson junit github gitlab teamcity.
#      Slice it: jq -r '.files[].messages[].identifier' phpstan.json | sort | uniq -c
```

```bash
# Freeze the existing error surface as a baseline
phpstan analyse -l 8 -b phpstan-baseline.neon src
#   -> writes phpstan-baseline.neon (default path) ignoring all current errors.
#      Include it in config; later runs then report ONLY new errors.
#      Add --allow-empty-baseline to permit an empty one (else exit 1).
```

```bash
# Point at an alternate config / enable strict + bleeding-edge rules
phpstan analyse -c phpstan.neon src
#   -> -c|--configuration selects the .neon. Put strict-rules and bleedingEdge in
#      its `includes:` to turn on disallowedLooseComparison and new checks.
```

```bash
# Focus a single suspect file and understand WHY it was flagged
phpstan analyse -l 8 --debug src/Auth/TokenValidator.php
#   -> --debug prints each file before analysis and stops on the first internal
#      error with a full stack trace; disables result cache and parallelism.
```

```bash
# One-off autoloading when there is no bootstrap/config
phpstan analyse -l 4 -a custom-autoload.php src
#   -> -a|--autoload-file registers an autoloader so phpstan can resolve the
#      target's classes. Without it you get a flood of "unknown class" noise.
```

```bash
# Cap memory on a large codebase; clear a stale cache
phpstan analyse -l 6 --memory-limit 1G src
phpstan clear-result-cache
#   -> --memory-limit takes php.ini-style sizes (1G, 512M). clear-result-cache
#      wipes the incremental cache when results look stale after big changes.
```

```bash
# Auto-rewrite trivially fixable errors (PHPStan 2.3.5+) — review every diff
phpstan analyse -l 2 --fix src
#   -> --fix edits files in up to 10 rounds for fixable errors. Use ONLY on code
#      you own, under version control; inspect the diff before trusting it.
```

## Pitfalls, noise and scope discipline

phpstan will not get you banned from a program — it never touches the target server — but it can waste a triager's time or leak a client's code if used carelessly. The failure modes:

- **Analyzing code you are not authorized to.** phpstan needs source, which is tempting to pull from anywhere. Only analyze code the program's scope covers: the in-scope repo, source the program provides, or a package/instance you are licensed to review. An exposed `.git` or backup is in-bounds only if the program authorizes it.
- **Sending proprietary source off-box.** `--pro` launches PHPStan **Pro's hosted web UI**; online "paste your PHP" analyzers and public CI logs are equally a disclosure. Keep target source on machines you control unless the program explicitly permits third-party processing.
- **Scanning `vendor/` and reporting its bugs.** Third-party dependencies are resolved through autoloading, not analyzed; pointing phpstan at `vendor/` produces errors you cannot fix and that belong to *another* project, not the target. Exclude it (`excludePaths`) and keep `paths` to first-party code.
- **Treating a phpstan error as a vulnerability.** phpstan proves code is *wrong on types*, not that it is *exploitable*. Reporting a raw "Call to method on nullable" as a security bug gets closed as a code-quality nit. Always confirm reachability with attacker-controlled input and attach a working PoC.
- **Expecting it to find injection.** phpstan has no taint analysis. SQLi/XSS/SSRF by data flow need Psalm `--taint-analysis` or Semgrep; phpstan covers the type/control-flow classes those miss. Running phpstan alone and concluding "no vulns" is a coverage gap, not a clean bill.
- **Autoload/stub noise masking real findings.** Missing autoloading or missing stubs for dynamic frameworks (magic properties, container bindings) floods the output with false "unknown class/method" errors. Fix `bootstrapFiles`/`-a` and add the framework's phpstan extension before you trust the result — otherwise the real bug is buried in noise.
- **Trusting `--fix` blindly.** `--fix` rewrites source. On a bounty you are usually reviewing, not patching — use it only on your own copy under version control, and read every diff.

## Reporting evidence

phpstan is a lead generator, so what goes in the report is almost never "phpstan output" — it is the validated, exploitable bug phpstan *led you to*, with a reproducible trail from static signal to dynamic proof:

- **The exact phpstan invocation** — level, config/`includes` (strict-rules, bleedingEdge), and the file(s) analyzed — plus the PHPStan version, so a reviewer can reproduce the static signal. State the target source revision/commit you analyzed.
- **The specific error** phpstan reported: file, line, message and rule `identifier` (e.g. the `disallowedLooseComparison` hit), so the triager can see the static evidence independently.
- **The code path by hand** — entry point (route/controller) to the flagged line — showing the error is reachable with attacker-controlled input and not dead or guarded upstream. This is what converts a correctness nit into a security finding.
- **The dynamic PoC** — the request/response pair against a local (or in-scope) instance proving exploitability: the crafted input, the bypass/crash observed, and the expected-vs-actual behavior.
- **Scope statement:** note that phpstan is a static analyzer that generated zero traffic against the target, that only authorized source was analyzed, and that the source was not sent to any third-party service — pre-empts both the "how much traffic" and the "where did our code go" questions.

## References

- PHPStan — official repository and README — https://github.com/phpstan/phpstan
- PHPStan command line usage (all `analyse` flags: `-l`, `-c`, `-b`, `--error-format`, `--memory-limit`, `-a`, `--debug`, `--fix`, `--pro`) — https://phpstan.org/user-guide/command-line-usage
- PHPStan output format (`--error-format` values: table, raw, checkstyle, json, prettyJson, junit, github, gitlab, teamcity) — https://phpstan.org/user-guide/output-format
- PHPStan rule levels 0–10 (level 4 dead code, level 8 nullable, levels 9–10 mixed strictness; `--level max`) — https://phpstan.org/user-guide/rule-levels
- PHPStan baseline (`--generate-baseline`, `--allow-empty-baseline`) — https://phpstan.org/user-guide/baseline
- PHPStan config reference (`includes`, `bootstrapFiles`, `excludePaths`, bleedingEdge) — https://phpstan.org/config-reference
- phpstan/phpstan-strict-rules (`disallowedLooseComparison` and other strict checks) — https://github.com/phpstan/phpstan-strict-rules
- Psalm taint analysis (the injection-class coverage phpstan lacks) — https://psalm.dev/docs/security_analysis/
- Semgrep (pattern/taint scanning to pair with phpstan) — https://github.com/semgrep/semgrep

*Research supplement added 2026-12-03, grounded in the PHPStan user guide (command-line usage, output format, rule levels, baseline), config reference, and the phpstan-strict-rules README (model: claude-opus-4-8).*
