---
name: "semgrep"
categories:
  - blackarch-code-audit
version: "1.164.0"
homepage: "https://pypi.org/project/semgrep/"
packaged-by: [blackarch, nixpkgs]
blackarch-builddate: "2026-10-31"
build-system: scripts
license: LGPL-2.0-only
meta-checked: "2026-11-09"
github-repo: "semgrep/semgrep"
github-stars: 17536
github-pushed: "2026-11-06"
github-archived: false
github-issues: 980
github-match: "search"
gh-checked: "2026-11-07"
worth: 8.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
last-refresh: "2026-12-03"
github-commits-year: 1030
gh-activity-checked: "2026-11-09"
---

# semgrep

> Rule-driven static analysis that matches code the way it is written — fast source scans in many languages, backed by a large public ruleset registry.

*No corpus evidence — derived from upstream documentation.*

## What it's for

Semgrep finds bugs and vulnerabilities by matching syntax-aware patterns against source code: a rule looks like the code it targets — no abstract syntax trees or regex wrestling — and rules can also express taint flows from source to sink. It runs locally, covers most languages, and ships with a registry of thousands of community rules for security, correctness and best-practice enforcement, which makes it a default reach for auditing unfamiliar source. The open-source engine covers ad-hoc scanning; `semgrep login`/`semgrep ci` optionally connect it to the Semgrep AppSec Platform for Pro rules, supply-chain and secrets products. It is a code scanner, not a dependency (SCA) or runtime (DAST) tool.

## Typical use cases

### Quick pattern search without a rule file

Hunt a bug pattern interactively.

```
semgrep -e '$X == $X' --lang=py src/
```

Outcome: every Python self-comparison (a classic typo bug) is printed with its file, line and the matched snippet. `$X` metavariables match any expression, and `--lang` pins the language, so one-liners like this cover a large share of day-to-day source audits without writing any YAML.

### Scan with a registry ruleset

Pull in curated rules by name.

```
semgrep scan --config "p/default" .
```

Outcome: fetches the named ruleset from the Semgrep registry (the first use downloads it), scans the working tree, and reports findings grouped by rule with severity plus a summary. Any registry ruleset ID or a local rule file path works in place of `p/default`.

### Emit findings for CI tooling

Produce machine-readable artifacts.

```
semgrep ci --json --json-output=semgrep.json
```

Outcome: runs the project's CI scan configuration and writes every finding to `semgrep.json` for downstream tooling; `--sarif --sarif-output=semgrep.sarif` emits SARIF instead for code-scanning integrations such as GitHub security views.

### Diff only what a branch or commit changed

Review a pull request, not the whole tree.

```
semgrep scan --config p/default --baseline-commit <base-sha> --sarif-output=diff.sarif .
```

Outcome: scans the working tree but **suppresses every finding that also exists at `<base-sha>`**, leaving only the issues the branch introduced. `--baseline-commit` aborts if you are not in a git repo, if there are unstaged changes, or if the hash does not exist — commit or stash first. This is the single most useful mode for reviewing a new release against the last one.

## Bug bounty workflow with semgrep

Semgrep is a **source-code** tool, so it only enters a bounty when you have code to point it at. On a bug-bounty program that is one of: an open-source target (the whole class of OSS/package bounties), the program's own public repositories, client-side JavaScript you pulled down and un-minified, a decompiled mobile app, or extracted firmware. Everything below assumes you are authorized to analyse that code. Two facts shape the whole workflow:

1. **Semgrep runs entirely offline against local files — but `--config` and `auto` phone home.** The scan itself never touches the target's servers. However, fetching a registry ruleset (`--config p/...`) or `--config auto` contacts `registry.semgrep.dev`, and `auto` additionally uploads your project URL plus a language/framework list (never the code) and submits usage metrics. For a private engagement, pin an explicit ruleset and pass `--metrics=off`; vendor the rule YAML locally if even the ruleset fetch is a concern.
2. **Semgrep finds *candidate* sinks, not confirmed vulnerabilities.** A pattern match proves the code shape exists; it does not prove the sink is reachable with attacker-controlled input, or that a sanitizer is absent. The volume risk is not traffic (there is none) — it is **drowning in unreachable findings** and reporting them as bugs. The whole discipline is triage toward reachability before you write anything up.

### Phase 0 — Scope the codebase before you scan

Decide what source is in scope and exclude the rest, so the first scan is signal, not vendored-dependency noise:

```bash
# skip third-party code, build output, tests, and fixtures — they are not the target's attack surface
semgrep scan --config p/default \
  --exclude 'node_modules' --exclude 'vendor' --exclude 'dist' --exclude 'third_party' \
  --exclude '*.min.js' --exclude 'test/' --exclude 'tests/' --exclude 'fixtures/' \
  --metrics=off --sarif-output=baseline.sarif .
```

`--exclude` (repeatable, glob) runs before the git/`.semgrepignore` filters; `--include` is the allowlist counterpart applied after. On a monorepo, scope to the one service you are testing rather than scanning the whole org — it cuts runtime and keeps findings attributable.

### Phase 1 — Broad pass with curated security rulesets

Start wide with maintained packs, then let severity triage do the narrowing. Combine several by repeating `--config`:

```bash
semgrep scan \
  --config p/security-audit \
  --config p/owasp-top-ten \
  --config p/secrets \
  --metrics=off --sarif-output=broad.sarif .
```

Pack notes (all are real registry IDs — browse the rest at `registry.semgrep.dev`):

- `p/security-audit` — high-recall "points worth a human look"; **noisy by design**, intended for manual audit, not for a zero-triage gate.
- `p/ci` — the lower-noise, higher-confidence counterpart meant for pipelines; good when you want fewer false positives up front.
- `p/owasp-top-ten` — mapped to the OWASP Top 10 classes, useful for structuring a report.
- `p/secrets` — hardcoded-credential rules; pair with `--historical-secrets` to sweep git history, where committed-then-deleted keys hide.
- `p/default` / `--config auto` — broad community baseline; `auto` is a *mode* that picks rules from the registry by detected language/framework (and is the one that uploads project metadata).
- Language packs (e.g. `p/python`) for stack-specific idioms.

### Phase 2 — Normalize and scope-filter the findings

The broad pass over-reports. Narrow without re-scanning:

```bash
# keep only the high-severity rules (INFO | WARNING | ERROR — repeatable)
semgrep scan --config p/security-audit --severity ERROR --severity WARNING \
  --metrics=off --sarif-output=high.sarif .

# mute a specific rule that is firing on a known-safe pattern across the repo
semgrep scan --config p/security-audit --exclude-rule 'generic.secrets.security.detected-generic-api-key' .
```

Then slice the machine-readable output to the rule classes that pay:

```bash
semgrep scan --config p/security-audit --json --json-output=all.json --metrics=off .
jq -r '.results[] | [.check_id, .path, (.start.line|tostring)] | join("  ")' all.json | sort -u
# group by rule to see where the density is
jq -r '.results[].check_id' all.json | sort | uniq -c | sort -rn
```

### Phase 3 — Triage by value and reachability (the real work)

Rank findings by whether attacker input can actually reach the sink. Semgrep's own aid for this is **taint mode** plus `--dataflow-traces`, which prints the source→sink path so you can judge reachability without reading the whole call graph:

```bash
semgrep scan --config p/security-audit --dataflow-traces --metrics=off \
  --severity ERROR -o traces.txt .
```

`--dataflow-traces` only produces a path for **taint-mode rules** (those declaring `mode: taint`), and it affects text/SARIF output only. Note the engine boundary: the OSS engine's taint analysis is intra-file; **cross-file / cross-function** taint (the interfile analysis that catches real multi-hop bugs) requires the Pro Engine via `--pro` and a logged-in account. On OSS, a finding whose source and sink sit in different files won't be traced for you — you confirm reachability by hand.

Triage order, highest payout first:

```bash
# inject a tracer thought: which of these sinks take user input on a reachable path?
#   command exec / os.system / subprocess(shell=True)   -> RCE
#   raw SQL string-concat                                -> SQLi
#   deserialization (pickle, yaml.load, ObjectInputStream, unserialize) -> RCE
#   URL fetch built from request data                    -> SSRF
#   file path built from request data                    -> path traversal / LFI
#   template render of request data                      -> SSTI / XSS
```

### Phase 4 — First contact: confirm the candidate is real

A SAST hit is a lead. Convert it to a finding by proving the input path at low volume — read the enclosing function, trace the parameter back to a request handler, and (where you have a running instance and authorization) send **one** crafted request to confirm the sink fires. This is the boundary where any live traffic begins, and it stays program-polite: a single proof request, not a scanner fan-out.

### Phase 5 — Targeted deepening with custom rules

Once you understand the target's framework, write a rule for *its* source/sink idiom — generic packs miss app-specific wrappers (e.g. a house `db.raw()` helper or a custom `render_user_html()`):

```yaml
# rules/custom-sqli.yaml  — taint from the app's request wrapper to its raw-SQL helper
rules:
  - id: app-raw-sql-from-request
    mode: taint
    languages: [python]
    severity: ERROR
    message: User input reaches db.raw() without parameterization
    pattern-sources:
      - pattern: request.$ANY
    pattern-sanitizers:
      - pattern: escape(...)
    pattern-sinks:
      - pattern: db.raw(...)
```

```bash
semgrep scan --config rules/custom-sqli.yaml --dataflow-traces --metrics=off .
#   iterate the rule with:  semgrep scan --test  (runs rule tests from *.py + expected annotations)
```

### Phase 6 — Diff releases and commits for freshly-shipped bugs

New code is the least-reviewed code, and `--baseline-commit` turns semgrep into an early-warning diff. On a target you revisit, scan the latest tag against the previous one and read only what changed:

```bash
git checkout <new-release-tag>
semgrep scan --config p/security-audit --baseline-commit <previous-release-tag> \
  --metrics=off --sarif-output=newly-introduced.sarif .
```

Every finding in `newly-introduced.sarif` is a sink the new release added — the smallest, highest-value review surface on a mature codebase, and the window where you beat the crowd to a fresh bug.

## Where the money is with semgrep

Semgrep's payout is proportional to how well you triage its candidates to reachable sinks. Priorities, with the feature that reaches each class and the realistic dupe risk (OSS targets are scanned by everyone running `p/default`, so your edge is custom rules, reachability proof, and diffing new releases):

| Priority | Finding class | semgrep feature that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Injection: command / SQL / SSTI (user input → exec/query/template) | taint-mode rules + `--dataflow-traces`; custom source/sink rule | High–Critical | Medium — common packs flag the obvious ones; custom wrappers are yours |
| 2 | Insecure deserialization (pickle, `yaml.load`, Java `ObjectInputStream`) | `p/security-audit`, language packs | High–Critical | Medium |
| 3 | SSRF / path traversal (request data → URL fetch / file path) | taint rules; `p/owasp-top-ten` | High | Medium |
| 4 | Hardcoded secrets / keys, incl. committed-then-deleted | `p/secrets` + `--historical-secrets` | High–Critical | Medium — few run the git-history sweep |
| 5 | Bugs in *newly shipped* code | `--baseline-commit` release diff | Varies | **Low — the diff is the edge** |
| 6 | App-specific sink via a house wrapper the packs don't know | hand-written taint rule | High | Low |
| 7 | XSS / template-injection in server-rendered views | `p/owasp-top-ten`, framework packs | Medium–High | High |
| 8 | Weak crypto / auth config (static misuse) | `p/security-audit` | Low–Medium | High |

The best risk/reward rows are #5 and #6: the release diff reaches bugs nobody has reviewed yet, and a custom taint rule reaches the sink the generic ruleset structurally cannot see. The crowded rows are the generic-pack ones (#7, #8) where `semgrep --config auto` over a public repo produces the same list for everyone — report those only with a reachability proof the triager can't dismiss.

## Command recipes

Each block pairs a command with what you should see and the setting that keeps it signal-rich. Flags verified against the Semgrep CLI reference for the `scan` subcommand.

```bash
# Ad-hoc pattern hunt, no rule file — fastest way to grep a bug shape
semgrep -e '$X == $X' --lang=py src/
#   -> every self-comparison with file:line and the matched snippet. $X is a
#      metavariable (any expression); -e REQUIRES --lang. Great for a quick sweep
#      before pulling in rulesets.
```

```bash
# Broad security pass, metrics off, SARIF for review tooling
semgrep scan --config p/security-audit --config p/owasp-top-ten \
  --metrics=off --sarif-output=out.sarif .
#   -> findings grouped by rule + a summary; a SARIF copy on disk. Repeat --config
#      to union rulesets. --metrics=off stops the registry usage ping.
```

```bash
# Severity filter — cut INFO noise to the rules that matter
semgrep scan --config p/security-audit --severity ERROR --severity WARNING .
#   -> only ERROR/WARNING rules fire (values: INFO, WARNING, ERROR; repeatable).
#      INFO is where most of the false-positive volume lives.
```

```bash
# Taint trace — show the source->sink path for reachability triage
semgrep scan --config p/security-audit --dataflow-traces --severity ERROR -o traces.txt .
#   -> for mode:taint rules, prints how a non-local value reaches the sink. Text/SARIF
#      only. OSS engine traces within a file; cross-file needs --pro + login.
```

```bash
# Release diff — only findings the branch/commit introduced
semgrep scan --config p/default --baseline-commit <base-sha> --metrics=off .
#   -> suppresses every finding already present at <base-sha>. Aborts on unstaged
#      changes or a bad hash. The highest-value surface on a mature repo.
```

```bash
# Secrets, including git history
semgrep scan --config p/secrets --historical-secrets --metrics=off .
#   -> secret-detection rules over the working tree; --historical-secrets also walks
#      git history, where committed-then-removed keys survive. Redact any hit.
```

```bash
# Custom rule + its tests
semgrep scan --config rules/custom.yaml --dataflow-traces .
semgrep scan --test --config rules/custom.yaml   # run rule unit tests vs annotated fixtures
#   -> point --config at a local YAML (or a directory of them). --test validates the
#      rule against expected-finding annotations so you don't ship a broken pattern.
```

```bash
# Scope and performance knobs for a big tree
semgrep scan --config p/ci --exclude 'node_modules' --exclude 'vendor' \
  --jobs 4 --timeout 10 --max-target-bytes 2MB --metrics=off .
#   -> -j/--jobs sets parallelism (default 3); --timeout is seconds-per-rule-per-file
#      (default 5); --max-target-bytes skips files above the size (default 1MB).
#      --exclude is repeatable and runs before git/.semgrepignore filters.
```

```bash
# JSON for scripting the triage
semgrep scan --config p/security-audit --json --json-output=all.json --metrics=off .
jq -r '.results[].check_id' all.json | sort | uniq -c | sort -rn
#   -> --json(-output) writes Semgrep's JSON; .results[] carries check_id, path,
#      start/end lines, and (for taint rules) dataflow_trace. --gitlab-sast and
#      --emacs/--vim are other output formats.
```

## Pitfalls, noise and scope discipline

Semgrep sends no traffic to the target, so the discipline is about *authorization to read the code*, *not leaking what the code contains*, and *not drowning in false positives*:

- **Only scan code you are authorized to analyse.** OSS targets and the program's own public repos are fair game within the program's rules; a decompiled proprietary app, leaked source, or a private repo you shouldn't have is not. "I ran a scanner" is not authorization.
- **Don't send the target's code to the registry.** Semgrep never uploads source, but `--config auto` uploads your project URL and a language/framework fingerprint and sends metrics. On a private engagement, pin an explicit ruleset and pass `--metrics=off`; vendor the rule YAML locally if the ruleset fetch itself is sensitive.
- **A match is not a bug.** The number-one way semgrep reports get closed is submitting raw findings with no reachability analysis. The pattern proves the sink's *shape*; you must prove attacker input reaches it and no sanitizer intervenes. Triage with taint mode and manual tracing before writing anything.
- **Mind the OSS vs Pro taint boundary.** OSS taint analysis is intra-file. If a source and sink live in different files/functions, the OSS engine may miss the flow (false negative) — don't assume "semgrep found nothing" means "no bug." Cross-file analysis needs `--pro` and a logged-in Pro Engine.
- **`p/security-audit` is deliberately noisy.** It is a high-recall "look here" pack for manual audit, not a clean gate. If you want fewer false positives up front, start from `p/ci`; use `security-audit` when you have time to wade through it.
- **Registry rulesets drift.** Rules are added and changed over time, so a scan is not reproducible unless you pin — vendor the YAML or record the semgrep version and date. Note both in any report.
- **Redact secrets you find.** `p/secrets`/`--historical-secrets` surface real credentials from source and git history. Do not paste them into online validators or pastebins — that is itself a disclosure. Validate only against the in-scope target, minimally, and redact in the report.
- **`--autofix` can lose data.** Upstream flags it experimental; never run it on a target's code during assessment — it rewrites files. Use `--dryrun` to preview if you must.
- **Parsing gaps are silent.** Files semgrep can't parse are skipped; `--verbose` surfaces them. A clean scan over code full of parse errors is not a clean bill of health.

## Reporting evidence

Semgrep is a lead generator, so the report is the *validated* vulnerability it pointed you to, with a trail from rule to reachable sink:

- **The exact invocation** — `--config` value(s) (ruleset IDs or the custom rule YAML, inlined), the semgrep version, and the run date — so the triager can reproduce the hit despite registry drift.
- **The finding, at `file:line`**, with the rule's `check_id` and the matched snippet, plus a few lines of surrounding context so the sink is legible.
- **The reachability proof** — the taint path (`--dataflow-traces` output, or your hand trace) from the request-handling source to the sink, naming the parameter and showing that no sanitizer intervenes. This is what separates a real finding from a pattern match.
- **For injection/deserialization/SSRF:** the one crafted request (against an authorized running instance) and the observed effect — the before/after that confirms the sink fires with attacker input. Keep it to a single proof request.
- **For secrets:** where it leaked (file/commit, and whether it was in current tree or git history via `--historical-secrets`), proof it still works against the in-scope target (one minimal authenticated call), with the secret redacted in the report body.
- **For a custom-rule finding:** ship the rule YAML and its `--test` fixtures so the triager can re-run it and see it is not a one-off.
- **Scope statement:** note that semgrep analysed only authorized source, generated no target traffic, and that any confirmation request stayed within the program's scope and rate — pre-empts the "what did you send" question.

## References

- Semgrep — official repository and README — https://github.com/semgrep/semgrep
- Semgrep CLI reference (`scan`/`ci` flags, exit codes) — https://docs.semgrep.dev/cli-reference
- Taint analysis (`mode: taint`, `pattern-sources`/`-sinks`/`-propagators`/`-sanitizers`) — https://semgrep.dev/docs/writing-rules/data-flow/taint-mode
- Cross-file dataflow and `--dataflow-traces` (Pro Engine) — https://docs.semgrep.dev/semgrep-code/semgrep-pro-engine-data-flow
- Running rules / `--config` and `--config=auto` — https://docs.semgrep.dev/running-rules
- Semgrep rule registry (browse ruleset IDs and tags) — https://registry.semgrep.dev
- Secrets ruleset background (`p/secrets`, `--historical-secrets`) — https://semgrep.dev/blog/2021/dont-leak-your-secrets
- Pattern syntax and metavariables (`-e`/`--lang`) — https://semgrep.dev/docs/writing-rules/pattern-syntax

*Research supplement added 2026-12-03, grounded in the Semgrep repository and official docs — CLI reference, taint-mode, running-rules, and the rule registry at https://semgrep.dev (model: claude-opus-4-8).*
