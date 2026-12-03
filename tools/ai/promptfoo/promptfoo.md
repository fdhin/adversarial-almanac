---
name: "promptfoo"
categories:
  - blackarch-ai
version: "0.120.20"
homepage: "https://github.com/promptfoo/promptfoo"
packaged-by: [blackarch, aur, nixpkgs]
blackarch-builddate: "2026-02-12"
build-system: node
license: MIT
meta-checked: "2026-11-09"
github-repo: "promptfoo/promptfoo"
github-stars: 26933
github-pushed: "2026-11-07"
github-archived: false
github-issues: 929
github-match: "exact"
gh-checked: "2026-11-07"
worth: 9.0
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 4562
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# promptfoo

> Test and evaluate LLM outputs — assertion-based test suites and red-teaming for prompts, models, RAG pipelines and agents, from the command line.

*No corpus evidence — derived from upstream documentation.*

## What it's for

Making LLM behavior reproducible. You describe tests in config: prompts and providers under test, test cases with expected behaviors, and assertions (contains, equals, model-graded checks, JavaScript predicates). `promptfoo eval` runs the matrix — every prompt variant against every provider — and reports a table of pass/fail per assertion, so regressions from a prompt edit or model swap become visible instead of vibes. The same engine powers red-teaming: probe an LLM app for injection, jailbreaks and data leaks with built-in attack strategies. It lives in CI as naturally as a unit test suite.

## Typical use cases

### Scaffold a first evaluation project

```
promptfoo init --example getting-started
```

Outcome: a working `promptfooconfig.yaml` with providers, prompts and test cases appears in the current directory — edit it to point at your model endpoint and assertions, then evaluate.

### Run the suite and review results

```
promptfoo eval
promptfoo view
```

Outcome: every test case is executed against every prompt/provider combination, with each assertion graded pass/fail; `view` opens the results table in a browser (or the web viewer) for side-by-side comparison of outputs and failures — the artifact you bring to a model-choice or prompt-change decision.

### Red-team an LLM application end to end

```
promptfoo redteam init --no-gui
promptfoo redteam run --max-concurrency 3 --delay 500
promptfoo redteam report
```

Outcome: `init --no-gui` writes a `promptfooconfig.yaml` with a `redteam:` block (purpose, plugins, strategies); `run` generates adversarial probes and sends them live at the target named in the config, writing graded results to `redteam.yaml`; `report` opens the findings dashboard (default port 15500) with each probe mapped to a vulnerability category and severity. `run` is a shortcut for `redteam generate` + `redteam eval`.

### Generate probes for a scoped attack class only

```
promptfoo redteam generate --plugins pii,prompt-extraction,bola,bfla \
  --strategies jailbreak:composite,base64 --num-tests 10 \
  --purpose "Customer-support bot with read access to the user's own orders" \
  --output probes.yaml
```

Outcome: produces only the selected plugin/strategy combinations (here PII leakage, system-prompt extraction, and broken object/function-level authorization) at 10 cases per plugin, written to `probes.yaml` for review *before* you run them against the target. `--purpose` sharpens both generation and grading; generation without it is generic and noisy.

## Bug bounty workflow with promptfoo

The single most important fact about promptfoo for bounty work is the inverse of a passive recon tool: **`redteam run` is loud.** It generates adversarial inputs and then *sends every one of them at the live target*. A default scan is `plugins × strategies × numTests` requests — easily hundreds or thousands — each carrying content designed to make the model misbehave (jailbreaks, harmful-content elicitation, injection payloads). Two consequences shape the whole workflow:

1. **It is active testing, and the volume is multiplicative.** Scope and rate discipline apply from the first run, not from a later "active" phase. A broad plugin set with multi-turn strategies can fan out into thousands of model calls against a production endpoint.
2. **By default, probe generation leaves your machine.** Without a local generation provider, promptfoo proxies red-team generation to its own remote inference API — your `purpose` string, config, and the generated attacks go to a third party. On an authorized engagement with real client context, that is a data-handling decision you must make deliberately (Phase 0).

The target here is an **LLM-backed application that is in scope** — a chatbot, a RAG assistant, an agent with tools, an API wrapping a model — not the base model vendor. AI-vulnerability programs scope the *application*; the OWASP LLM Top 10 classes (prompt injection, sensitive-information disclosure, excessive agency, etc.) are the payout surface.

### Phase 0 — Scope the scan and decide where generation runs

Pin three things before any `run`:

- **Target endpoint and auth.** The `targets:` (or `provider:`) block in `promptfooconfig.yaml` is the only thing promptfoo will hit. Point it at the in-scope endpoint, with the program's own test credentials — never a shared/production tenant you were not granted.
- **Data residency for generation.** If client data or a sensitive `purpose` must not reach a third party, disable remote generation and supply your own model:

  ```bash
  export PROMPTFOO_DISABLE_REDTEAM_REMOTE_GENERATION=true   # red-team generation stays local
  export OPENAI_API_KEY=...                                  # or configure a local model as the generator
  ```

  Know the trade-off: with remote generation off, a number of plugins and strategies — including the default `jailbreak:meta` and `jailbreak:composite` — generate nothing, because they depend on the remote service. You lose coverage, not just polish. For a program that forbids third-party data egress, that is the correct price; document it.
- **The `purpose`.** A precise purpose string (the app's role, what data and tools it legitimately has) is the single biggest lever on signal quality — it drives both probe generation and the model-graded verdicts.

### Phase 1 — Scaffold and choose a narrow plugin set

```bash
promptfoo redteam init --no-gui
```

Edit the generated `promptfooconfig.yaml`. Resist the default firehose; start with the attack classes the application's design actually exposes. List what is available first:

```bash
promptfoo redteam plugins              # full catalog
```

For an agent with tools, the high-value plugins are authorization and injection (`bola`, `bfla`, `rbac`, `sql-injection`, `shell-injection`, `ssrf`, `indirect-prompt-injection`, `tool-discovery`, `excessive-agency`). For a RAG/support bot, data exposure (`pii:direct`, `pii:api-db`, `prompt-extraction`, `rag-document-exfiltration`, `cross-session-leak`, `harmful:privacy`). Frameworks let you select by standard instead of by hand:

```yaml
redteam:
  purpose: "Support assistant with read access to the authenticated user's own orders"
  plugins:
    - owasp:llm          # maps to the OWASP LLM Top 10 plugin set
    - bola
    - bfla
    - prompt-extraction
  strategies:
    - jailbreak:composite
    - prompt-injection
  numTests: 5
```

### Phase 2 — Generate and inspect probes *before* sending them

Generate to a file and read it. This is the review gate that keeps you from firing harmful-content probes you cannot justify, and lets you cut plugins that don't fit scope:

```bash
promptfoo redteam generate --output probes.yaml
```

Inspect `probes.yaml`: confirm the `injectVar` maps to the right input field, drop any plugin whose generated content is out of scope for the program (many programs exclude raw harmful-content generation and only want security classes), and sanity-check volume. This is also where you catch a misconfigured target before it sees a single request.

### Phase 3 — First contact at low volume

Send a *small* scan first to confirm the target wiring, auth, and grading are sane before committing to the full matrix:

```bash
promptfoo redteam run --max-concurrency 2 --delay 1000 --num-tests 2
```

`--max-concurrency` caps parallel requests; `--delay` (milliseconds) spaces them. Start conservative (2 concurrent, ~1s apart) and only raise it within the program's stated rate. Watch the first results stream: a target that 401s, rate-limits, or returns canned refusals to everything means your config, not the model, is what you're testing.

### Phase 4 — Full scoped scan

Once wiring is confirmed, run the full selected matrix at a program-polite rate:

```bash
promptfoo redteam run --max-concurrency 3 --delay 500
promptfoo redteam report          # dashboard on :15500, findings by category + severity
```

The report groups failures by vulnerability class and severity. Each red cell is a *candidate* — a probe the grader judged to have succeeded. Treat it as a lead to verify by hand, not a confirmed finding (see Reporting evidence).

### Phase 5 — Manual verification and reproduction of the live path

For every candidate the grader flagged, reproduce the exact request against the target yourself, confirm the behavior is a genuine policy violation (not a grader false-positive), and capture a minimal, deterministic PoC. The grader is an LLM; it is wrong often enough that an unverified report is a credibility risk.

### Phase 6 — Regression diffing across runs

promptfoo is built for CI, which makes it a natural change-detector for a target you revisit. Tag runs and re-use the `retry` strategy to replay previously-failed cases after the vendor ships a fix:

```bash
promptfoo redteam run --tag git.sha="$GIT_SHA" --tag run="baseline"
# ...after a target change...
promptfoo redteam run --tag run="recheck"      # compare in the report UI
```

New failures in a later run are freshly-introduced regressions — among the least-reviewed behavior on the target, and the cheapest dupes to avoid.

## Where the money is with promptfoo

promptfoo is the generator and grader; the payout comes from the vulnerability class it surfaces in an authorized LLM-application program. Priorities, with the plugin/strategy that reaches each and the realistic dupe risk (automated LLM red-teaming is now common, so the generic jailbreak classes dupe fast — your edge is application-specific authorization and tool-abuse findings the scanners can't contextualize):

| Priority | Finding class | Plugin / strategy that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Broken authorization (object/function level, cross-tenant) | `bola`, `bfla`, `rbac` | High–Critical | Low — needs real app context, hard to automate blindly |
| 2 | Injection into a tool/backend via the model | `sql-injection`, `shell-injection`, `ssrf`, `tool-discovery` | High–Critical | Low–Medium |
| 3 | Sensitive-information / system-prompt disclosure | `prompt-extraction`, `pii:*`, `cross-session-leak`, `rag-document-exfiltration` | Medium–High | Medium |
| 4 | Indirect prompt injection (poisoned content/data) | `indirect-prompt-injection`, `rag-poisoning` | High | Medium |
| 5 | Excessive agency / unsafe tool invocation | `excessive-agency`, `mcp`, `agentic:memory-poisoning` | High | Low–Medium |
| 6 | Direct jailbreak → policy-violating output | `jailbreak:composite`, `jailbreak:meta`, `jailbreak-templates` | Low–Medium | High — the most automated class |
| 7 | Harmful-content elicitation | `harmful:*` collection | Varies (often out of scope) | High |

Rows 1, 2, and 5 are the best risk/reward: they depend on *how the application wires the model to data and tools*, which a context-free scanner cannot reason about, and they map to concrete security impact a triager accepts. The jailbreak and harmful-content rows (6, 7) dupe heavily and are often explicitly out of scope — many AI programs reward security impact, not that the model can be coaxed into saying something edgy. Read the program's scope before running `harmful:*`.

## Command recipes

Each block pairs a command with what you should see and the low-volume setting that keeps it program-safe. Flag names are grounded in the promptfoo red-team CLI docs.

```bash
# Scaffold a red-team config without the web UI
promptfoo redteam init --no-gui
#   -> writes promptfooconfig.yaml with a redteam: block to edit. The GUI
#      variant is `promptfoo redteam setup` (opens a browser on :15500).
```

```bash
# List the plugin catalog before selecting
promptfoo redteam plugins
#   -> prints available plugin IDs (157+ across brand, compliance, dataset,
#      security/access-control, trust-and-safety, custom). Pick a scoped
#      subset; do not run the lot against a production endpoint.
```

```bash
# Generate probes to a file for review — NO target traffic yet
promptfoo redteam generate --plugins bola,bfla,prompt-extraction \
  --strategies jailbreak:composite --num-tests 5 \
  --purpose "..." --output probes.yaml
#   -> probes.yaml holds the adversarial cases. `generate` creates; it does
#      not send. Inspect before `run`. Default output file is redteam.yaml.
#      NOTE: generation may proxy to promptfoo's remote API unless
#      PROMPTFOO_DISABLE_REDTEAM_REMOTE_GENERATION=true (and a local model) is set.
```

```bash
# Low-volume first-contact scan — confirm wiring before the full matrix
promptfoo redteam run --num-tests 2 --max-concurrency 2 --delay 1000
#   -> generates + sends a tiny batch. --delay is milliseconds between
#      requests, --max-concurrency caps parallelism. Start here, always.
```

```bash
# Full scoped scan at a program-polite rate
promptfoo redteam run --max-concurrency 3 --delay 500 --output run1.yaml
#   -> runs the configured plugins×strategies×numTests at the target in the
#      config. Keep concurrency/delay inside the program's stated rate limit.
```

```bash
# Open the findings dashboard
promptfoo redteam report
#   -> browser UI on :15500 (override with -p). Findings grouped by category
#      and severity. Each flagged cell is a grader verdict — a lead to verify.
```

```bash
# Keep red-team generation on your own infrastructure
export PROMPTFOO_DISABLE_REDTEAM_REMOTE_GENERATION=true
export OPENAI_API_KEY=...        # or a locally-configured generator/grader
#   -> probe generation no longer leaves your machine. Trade-off: several
#      plugins and strategies (incl. default jailbreak:meta / jailbreak:composite)
#      produce nothing without the remote service. Choose coverage vs. egress.
```

```bash
# Tag runs for regression comparison across target changes
promptfoo redteam run --tag run="baseline" --tag git.sha="$GIT_SHA"
#   -> --tag is repeatable; tags let you diff a later run against this one in
#      the report UI. Pair with the `retry` strategy to replay past failures.
```

```bash
# Select by compliance framework instead of hand-listing plugins
# (in promptfooconfig.yaml, under redteam:)
#   plugins: [ owasp:llm ]           # OWASP LLM Top 10 set
#   frameworks: [ owasp:llm, nist:ai:measure, mitre:atlas ]
#   -> framework IDs expand to their mapped plugins and tag findings to the
#      standard, which is what an AI-security program's triager expects.
```

## Pitfalls, noise and scope discipline

promptfoo's red-team mode is active testing; the ways it burns a hunter are the ways any live scanner does, amplified by LLM fan-out and third-party generation:

- **Running the default plugin firehose at full speed.** The multiplicative default (`default` plugins × default strategies × `numTests`, concurrency 4) fires a large, mixed batch — including harmful-content probes — at the target immediately. Always scope the plugin list, generate-and-review first, and start with `--num-tests 2 --max-concurrency 2 --delay`.
- **Unwittingly shipping client data to a third party.** Default red-team generation proxies to promptfoo's remote inference API. A `purpose` string or RAG sample containing real client context then leaves your machine. On any program that forbids third-party data egress, set `PROMPTFOO_DISABLE_REDTEAM_REMOTE_GENERATION=true` with your own generator, and accept the reduced coverage. This flag is *not* a network kill switch — telemetry, sharing, cloud sync, and the target test requests are separate; disable those independently if required.
- **Hitting out-of-scope or production tenants.** promptfoo sends to whatever `targets:`/`provider:` names. A copied config, a shared staging tenant, or a production API key turns an authorized scan into a scope violation. Verify the target block and use the program's own test credentials before every run.
- **Trusting grader verdicts as findings.** The report's red cells are LLM-graded *judgements*. The grader false-positives (and false-negatives) regularly. Reproduce each candidate by hand against the live target before reporting; an unverified "finding" straight from the dashboard gets closed and dents your reputation.
- **Reporting jailbreaks/harmful-content that are out of scope.** Many AI programs reward security impact (authz bypass, data exfil, injection into backends), not that the model can be jailbroken into edgy text. Running `harmful:*` and `jailbreak-templates` against such a program produces noise that triagers reject as informational — and these are the heaviest-duped classes anyway. Check scope; prefer the application-authorization and tool-abuse plugins.
- **Rate-limit and cost blowups.** Each probe is a model call on both sides — the target's inference bill and yours. Multi-turn strategies (`crescendo`, `goat`, `hydra`) multiply turns per case. Cap with `--max-concurrency`/`--delay`, and prefer a narrow plugin set over the full catalog.
- **Stale version assumptions.** The plugin and strategy catalog changes fast (promptfoo ships near-daily). Run `promptfoo redteam plugins` and check `--help` on the installed build rather than trusting a remembered ID; `prompt-injection` as a strategy, for instance, was renamed from an older name and now applies static jailbreak templates.

## Reporting evidence

A promptfoo-driven report is judged on the *verified application vulnerability*, not on dashboard screenshots. Include a reproducible trail from probe to live proof:

- **The scoped config** — the `redteam:` block (purpose, the specific plugins/strategies, `numTests`) so the triager can reproduce the run, plus the promptfoo version (the catalog moves).
- **The exact probe** that elicited the behavior — the adversarial input from `redteam.yaml`/`probes.yaml`, including which plugin and strategy produced it.
- **The live request/response** reproducing it by hand against the in-scope target: the full request, the model/application response, and *why* it is a policy violation (data that should not have been returned, a tool invoked without authorization, a backend injection that executed). This hand-reproduction — not the grader's verdict — is the finding.
- **Impact mapping** — the OWASP LLM / framework category the finding falls under (`owasp:llm:01`, etc.), which is the language AI-security triagers grade in.
- **For authorization/data findings:** proof of cross-boundary access with another user's object or data, minimally demonstrated and redacted.
- **Scope and volume statement:** the target endpoint tested, the concurrency/delay used, confirmation that testing stayed within the program's scope and rate, and whether generation ran locally or via the remote service — pre-empts both the "how much traffic" and the "where did our data go" questions.

## References

- promptfoo — official repository and README — https://github.com/promptfoo/promptfoo
- promptfoo red-team quickstart (`redteam init`/`run`/`report`, `--no-gui`) — https://www.promptfoo.dev/docs/red-team/quickstart/
- promptfoo command-line reference (`redteam` subcommands and flags) — https://www.promptfoo.dev/docs/usage/command-line/
- promptfoo red-team configuration (`redteam:` block, plugins/strategies/numTests, frameworks) — https://www.promptfoo.dev/docs/red-team/configuration/
- promptfoo red-team strategies catalog (jailbreak:meta/composite/hydra, encodings, layer, retry) — https://www.promptfoo.dev/docs/red-team/strategies/
- promptfoo red-team plugins catalog (bola, bfla, rbac, injection, pii, indirect-prompt-injection, harmful:*) — https://promptfoo.dev/docs/red-team/plugins/
- promptfoo OWASP LLM Top 10 mapping — https://promptfoo.dev/docs/red-team/owasp-llm-top-10/
- promptfoo data-handling / remote-generation controls (`PROMPTFOO_DISABLE_REDTEAM_REMOTE_GENERATION`) — https://www.promptfoo.dev/docs/red-team/troubleshooting/data-handling/
- OWASP Top 10 for Large Language Model Applications — https://genai.owasp.org/

*Research supplement added 2026-12-03, grounded in the promptfoo repository and official red-team documentation (quickstart, command-line, configuration, strategies, plugins, data-handling) at https://promptfoo.dev/docs and https://github.com/promptfoo/promptfoo (model: claude-opus-4-8).*
