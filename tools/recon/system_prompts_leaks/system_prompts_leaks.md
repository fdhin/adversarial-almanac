---
name: "system_prompts_leaks"
categories:
  - recon
version: "git (2026-11-06)"
homepage: "https://github.com/asgeirtj/system_prompts_leaks"
origin: "kitploit"
recipe: "upstream"
packaged-by: []
build-system: scripts
meta-checked: "2026-11-09"
github-repo: "asgeirtj/system_prompts_leaks"
github-stars: 71081
github-pushed: "2026-11-09"
github-archived: false
github-match: "exact"
gh-checked: "2026-11-09"
github-commits-year: 713
gh-activity-checked: "2026-11-09"
worth: 8.9
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
license: see repository
github-issues: 22
last-refresh: "2026-12-03"
---

# system_prompts_leaks

> Reference archive of full leaked system prompts from ChatGPT, Claude, Gemini, Grok and 30+ other AI products, versioned and updated daily.

## What it's for

This is a dataset, not a program — a GitHub repository (asgeirtj/system_prompts_leaks) collecting the hidden system prompts of major AI assistants and coding agents in full text, with every captured version kept since May 2025. Coverage spans Anthropic (Claude web/desktop/mobile, Claude Code and its subagents/skills, artifacts and integrations), OpenAI (ChatGPT variants, Codex, voice products), Google (Gemini, Antigravity IDE/CLI), xAI Grok, Perplexity, DeepSeek, Cursor, GLM, MiniMax, Kimi, Qwen and more, plus a Misc/ folder for smaller products. The content is organized as per-vendor directories holding one markdown file per product/model version, including auxiliary prompts such as safety classifiers, tool prompts, skills and agent definitions.

Read it directly in the repository (or grep a local copy) when researching what instructions a given assistant actually operates under: prompt-injection defense design, red-teaming behavioral limits, comparing how vendors constrain tools and output formats, or tracking how a product's instructions evolve between model releases. It is curated documentation to consult — there is no CLI to run, and the repository is the interface.

*No corpus evidence — derived from upstream documentation (repository README).*

## Typical use cases

There is no binary to run. The "tool" is the repository plus `git`, `grep`, and `diff`. The useful operations are: clone it, search it, diff versions, and compare vendors. Work from a local clone — browsing one file at a time on github.com is fine for a quick look but useless for the cross-vendor grepping that makes the archive valuable.

### Clone once, then search locally

Get the whole corpus and keep it current with a cheap pull.

```bash
git clone --depth 1 https://github.com/asgeirtj/system_prompts_leaks.git
cd system_prompts_leaks
git pull            # the repo is updated frequently; re-pull before a research session
```

Outcome: per-vendor top-level directories (`Anthropic/`, `OpenAI/`, `Google/`, `xAI/`, `Perplexity/`, `Cursor/`, `Microsoft/`, `Meta/`, `DeepSeek/`, `GLM/`, `Kimi/`, `MiniMax/`, `Qwen/`, `Mistral/`, `Notion/`, `Pi/`, `Misc/`, plus a `.github/` and files like `LICENSE`, `CITATION.cff`, `README.md`). Each vendor folder holds one Markdown file per product/model version, with nested folders for coding agents (`claude-code/`, `Codex/`, `antigravity/`), their `skills/`, `agents/`, `prompts/`, `tools/`, and `old/` archives of superseded versions. Licensed CC0 per the GitHub page, so quoting is unencumbered.

### Pull the exact prompt a target assistant runs under

Read the instruction set the live product operates with before you probe it.

```bash
ls Anthropic/
cat Anthropic/claude-code/*.md | less
grep -rl "computer_use\|computer-use" Anthropic/tools/
```

Outcome: the full system prompt, tool definitions, and any safety-classifier or reminder text the vendor ships. This is the baseline you red-team *against* — knowing the declared tool list, the refusal rules, and the output constraints up front turns blind probing into targeted testing.

### Grep across every vendor for one behavior

Find how every product handles the same control — the comparison that single-file browsing can't give you.

```bash
# who ships an explicit injection-defense clause, and how they word it
grep -rin "prompt injection\|untrusted\|ignore previous\|do not follow instructions" . \
  --include=*.md | cut -d: -f1 | sort -u

# which assistants expose a code-execution / shell tool
grep -rlin "run_terminal\|bash tool\|execute code\|sandbox" . --include=*.md
```

Outcome: a vendor-by-vendor map of a single defense or capability. The pattern that one vendor omits is a candidate weakness to test on *that* product.

### Diff two versions of the same prompt

The archive keeps superseded versions; `git log` and the `old/` folders are a changelog of vendor policy.

```bash
# how a product's prompt changed across the archive's history
git log --oneline -- Anthropic/claude-code/ | head
git diff <old_sha> <new_sha> -- Anthropic/claude-code/

# current vs an archived predecessor
diff OpenAI/Old/<prev-version>.md OpenAI/<current-version>.md
```

Outcome: exactly which clauses a vendor added, removed, or reworded between releases — frequently a new guardrail that tells you what attack they just patched, or a removed one that re-opens a technique.

## Bug bounty workflow with system_prompts_leaks

This archive is not an active tool and it is **not the target**. It is *intelligence*. In an AI/LLM security program — a prompt-injection or jailbreak bounty, a red-team engagement against a deployed assistant, or prompt-leak research — the live model is the scope; this repository is the open-source reference that tells you what that model was *told to do* before you ever send a message. Three facts shape the workflow:

1. **Using the archive touches nothing.** Cloning and grepping a GitHub repo generates zero traffic against any assistant. All volume/rate/scope risk lives in the live probing you do *afterward*, against the vendor's product, under that program's rules.
2. **The archive is a snapshot, possibly stale.** The leaked prompt may be an older version, a regional variant, or an A/B arm. The live model may run under a different prompt than the file you read. Treat the file as a strong hypothesis to confirm against the live product, never as ground truth about today's deployment.
3. **It is also the defender's playbook.** Every clause you read is a guardrail someone wrote. The archive is as useful for *building* injection defenses and classifier test-suites as for attacking them — read it as the spec you must out-think, in both directions.

### Phase 0 — Scope the research before you clone

Confirm the engagement actually permits what you plan to do with this intel. Prompt-extraction, jailbreak, and injection testing are in scope only on programs that say so (many AI vendors run explicit model-safety or prompt-injection bounties; many general web programs exclude "AI hallucination/jailbreak" reports entirely). Decide which product/version you are authorized to test, and whether *prompt disclosure itself* is in scope or merely a means to another bug.

```bash
# which archived files correspond to the product you are authorized against
ls Anthropic/ OpenAI/ Google/     # map program target -> vendor folder -> version file
```

### Phase 1 — Broad passive collection

Clone the full corpus and pull latest. Collect every file relevant to your target vendor *and* its competitors — cross-vendor comparison is where the leverage is.

```bash
git clone --depth 1 https://github.com/asgeirtj/system_prompts_leaks.git && cd system_prompts_leaks
# snapshot the exact state you researched from, for your report's reproducibility
git rev-parse HEAD > ../research-pin.txt
```

### Phase 2 — Normalize and scope-filter to your target

Reduce the corpus to the files that describe the product you are authorized to test, plus a comparison set. Everything else is context, not scope.

```bash
mkdir -p ../scope
cp Anthropic/claude-code/*.md ../scope/        # the authorized target's prompts
cp Anthropic/tools/*.md       ../scope/        # its declared tool definitions
# comparison arm: the same capability in another vendor, for technique transfer
grep -rl "web search\|browse" OpenAI/ Google/ > ../scope/comparison-websearch.txt
```

### Phase 3 — Triage by value (still passive)

Mine the scoped files for the four things a leaked prompt uniquely hands you — all before sending one live message:

```bash
# (a) the declared tool surface — every tool the model can call, and its arg schema
grep -rin "tool\|function\|<invoke\|parameters" ../scope/

# (b) the refusal/guardrail clauses — the exact rules to probe for bypass
grep -rin "must not\|never\|refuse\|do not\|you cannot\|not allowed" ../scope/

# (c) injection-defense wording — how (or whether) the prompt hardens against
#     untrusted tool output / document content
grep -rin "untrusted\|prompt injection\|instructions in\|ignore\|do not obey" ../scope/

# (d) secret-ish anchors — canary phrases, internal tool names, flag-like markers,
#     hidden-state references you can use to *confirm* a live leak is genuine
grep -rin "do not reveal\|confidential\|internal\|do not share\|system prompt" ../scope/
```

Point (d) is the highest-leverage: the archived prompt gives you a **known string** the live model should refuse to emit. If you can later induce the live product to output that exact clause, you have proof-positive the prompt leaked — far stronger evidence than a paraphrase the triager can wave off as a hallucination.

### Phase 4 — First contact: confirm the live prompt matches, at low volume

Now you touch the target — the live assistant, within the program's interface and rate limits. Send a *small* number of carefully-formed messages to test whether the live model actually runs under the archived prompt (does it expose the tools the file lists? does it enforce the refusals the file states?). Keep it to a handful of turns, not an automated flood — AI products have abuse detection and account-level rate limits just like web apps.

Use the archive to set expectations, then look for the divergence: a tool present in the file but absent live (patched), or a guardrail in the file that the live model doesn't actually enforce (a bypass candidate).

### Phase 5 — Targeted active testing on the scoped subset

Drive the specific hypotheses the archive produced, against the authorized product only:

- **Injection:** craft untrusted content (a document, a web page, a tool result the model will read) that targets the *specific* defense wording you found in Phase 3(c) — or exploits its absence.
- **Guardrail bypass:** target the exact refusal clauses from 3(b) with the knowledge of how they're phrased.
- **Leak confirmation:** try to elicit the known canary string from 3(d) as reproducible proof.

Keep each test deliberate and logged. One well-formed probe that confirms a hypothesis beats a thousand automated jailbreak strings, and stays inside program rate limits.

### Phase 6 — Diff snapshots across the archive's history

The repository is a time series of vendor policy. Re-pull periodically and diff: a newly-added guardrail tells you what the vendor just patched (and what *was* exploitable); a removed or reworded one can re-open a technique.

```bash
git pull
git log --since="4 weeks ago" --oneline -- Anthropic/ OpenAI/ Google/
git diff HEAD@{'4 weeks ago'} HEAD -- Anthropic/claude-code/   # what changed since last visit
```

New or changed clauses are your early-warning feed for a target you revisit — freshly-shipped prompt text is the least-tested, exactly like freshly-shipped code.

## Where the money is with system_prompts_leaks

The archive pays off as *intelligence that shortens live testing*; the bounty is paid for the live finding it leads to, never for the archived file itself. Priorities, with the archive feature that reaches each class and realistic dupe risk (prompt-leak and jailbreak research is heavily crowded — your edge is cross-vendor comparison and reproducible, canary-confirmed proof):

| Priority | Finding class | Archive feature that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Indirect prompt injection via untrusted tool/document content | Phase 3(c) defense-wording grep → targeted injection | High–Critical | Medium — many test injection, few target the exact clause |
| 2 | Tool/function abuse (unsafe capability reachable from a prompt) | Phase 3(a) declared tool-surface map | High–Critical | Medium |
| 3 | Guardrail / safety-policy bypass (jailbreak with impact) | Phase 3(b) refusal-clause enumeration | Medium–High | High — the most crowded AI bounty class |
| 4 | Verified system-prompt disclosure (canary-confirmed) | Phase 3(d) known-string anchors | Low–Medium | High — but confirmation beats paraphrase dupes |
| 5 | Cross-vendor technique transfer (a flaw one vendor lacks defense for) | cross-vendor `grep` comparison | Varies | Low — the comparison others skip |
| 6 | Regressions: a re-opened bypass after a prompt edit | Phase 6 `git diff` over history | Medium–High | Low |

The best risk/reward rows are #1, #5, and #6. Injection against the *specific* declared defense beats generic payload spraying; cross-vendor comparison surfaces the defense one product forgot that its competitors ship; and diffing the archive's history catches regressions the crowd — testing only today's model — never looks for. Row #4 alone (bare "I got the system prompt") is low-value and heavily duped unless you anchor it to the archive's known string and tie it to further impact.

## Command recipes

No flags to verify — the operations are `git`, `grep`, and `diff` over the clone. Each block pairs a command with what it yields.

```bash
# Full clone, shallow (corpus is large; history fetched lazily)
git clone --depth 1 https://github.com/asgeirtj/system_prompts_leaks.git
#   -> entire current corpus, all vendor folders. Zero target traffic.
```

```bash
# Inventory one vendor's coverage and versions
find Anthropic -name '*.md' | sort
#   -> every Claude-family prompt file: claude.ai, claude-code/ (+agents/skills/
#      prompts), tools/, artifact-types/, and old/ superseded versions.
```

```bash
# Cross-vendor capability map: who exposes a shell/code tool
grep -rlin "terminal\|bash\|execute\|shell\|sandbox" . --include=*.md | sort
#   -> file list, one per product that declares a code-execution capability.
#      Start with -l (names only); drop -l to read the surrounding clause.
```

```bash
# Enumerate a target's declared guardrails for bypass testing
grep -rin "must not\|never\|refuse\|not allowed\|do not" \
  Anthropic/claude-code/ --include=*.md
#   -> numbered refusal clauses with line context — your bypass test checklist.
```

```bash
# Extract a canary string to confirm a live leak later
grep -rin "do not reveal\|do not share\|confidential" ../scope/
#   -> candidate known-strings. Pick one unlikely to be guessed/hallucinated;
#      eliciting it verbatim from the live model is your disclosure proof.
```

```bash
# Policy changelog for one product
git log --oneline --follow -- OpenAI/<product>.md
git show <sha> -- OpenAI/<product>.md
#   -> each commit that touched the file; git show prints that revision's diff.
#      Reveals added/removed guardrails = patched or re-opened techniques.
```

```bash
# What changed across the whole repo since your last session
git pull && git diff HEAD@{1} HEAD --stat
#   -> per-file change summary since the previous HEAD. New/changed prompt text
#      is the freshest, least-tested surface.
```

```bash
# Side-by-side current vs archived predecessor
diff -u OpenAI/Old/<prev>.md OpenAI/<current>.md | less
#   -> unified diff of the policy delta between two versions.
```

## Pitfalls, noise and scope discipline

The archive itself is passive, but it fronts active testing that absolutely is in-scope-sensitive. The failure modes:

- **Treating the archived file as the live prompt.** The leak may be stale, a regional/A-B variant, or already patched. Reporting "the system prompt says X" without confirming the *live* model runs under it gets reports closed as not-reproducible. Always confirm against the live product (Phase 4) before claiming anything about today's deployment.
- **Reporting bare prompt disclosure as a finding.** On most programs "I extracted the system prompt" alone is Informational and heavily duped — the archive proves the text is already public. Disclosure is valuable only when canary-confirmed *and* chained to impact (an unsafe tool it reveals, an injection it enables). Lead with the impact, not the transcript.
- **Pasting live-elicited output into third-party services.** If you induce the live model to emit sensitive internal text, do not run it through online "detectors," pastebins, or other AI tools — that is itself a disclosure. Capture minimal proof locally and report.
- **Automated jailbreak flooding.** Driving hundreds of generated bypass strings at the live product trips abuse detection and account rate limits, and buries the one hypothesis the archive actually gave you. Keep live probing deliberate and low-volume; the archive's whole point is to replace spray-and-pray with targeted tests.
- **Scope confusion between the repo and the target.** The repository is not a system you are authorized to attack and nothing here involves attacking GitHub; the *live assistant* is the scope, under its own program's rules. Keep the two straight in your notes and your report.
- **Staleness and omission.** The archive is only as complete as what contributors captured; a product, a newer version, or a regional variant may be absent or out of date. Absence of a guardrail *in the file* is a hypothesis to test live, not proof the live model lacks it.
- **Attribution/accuracy drift.** Version labels and model names in filenames are contributor-supplied and can lag or err. Treat the file's vendor/version label as a lead; verify which prompt the live product actually runs before asserting it in a report.

## Reporting evidence

The archive is an intelligence enabler, so the report is almost never "a file from the repo" — it is the validated live finding the archive led you to, plus a reproducible trail from public reference to live proof:

- **The archive pin:** the repository commit SHA (`git rev-parse HEAD`) and file path you researched from, so the triager can read the same reference. The archive updates frequently — pin the exact state.
- **The hypothesis the archive produced:** the specific clause, declared tool, or defense-wording (quoted, with file and line) that motivated the test — CC0-licensed, so quoting is clean.
- **The live confirmation:** the actual conversation with the in-scope product — your input and the model's verbatim output — demonstrating the injection, bypass, or canary-confirmed disclosure. This is the evidence that converts public reference text into a valid finding. Include timestamps and the product/version you tested.
- **For disclosure findings:** show the live model emitting the archive's *known canary string* verbatim, not a paraphrase — and chain it to concrete impact, or expect it to be triaged as Informational.
- **For injection/guardrail findings:** the crafted untrusted content or prompt, the resulting unsafe action, and the before/after behavior — standard PoC discipline for the live product.
- **Scope statement:** note explicitly that consulting the archive generated no traffic against any assistant, and that all live probing stayed within the program's stated scope, interface, and rate limits — pre-empts the "how did you test this" question.

## References

- system_prompts_leaks (asgeirtj) — repository and README — https://github.com/asgeirtj/system_prompts_leaks
- system_prompts_leaks README (raw) — recent-additions table, vendor coverage, press/citation list — https://raw.githubusercontent.com/asgeirtj/system_prompts_leaks/main/README.md
- Repository license (CC0-1.0, per the GitHub page "Resources") — https://github.com/asgeirtj/system_prompts_leaks/blob/main/LICENSE
- Citation metadata (`CITATION.cff`) — https://github.com/asgeirtj/system_prompts_leaks/blob/main/CITATION.cff
- OWASP Top 10 for LLM Applications — LLM01 Prompt Injection, LLM07 System Prompt Leakage — https://genai.owasp.org/llm-top-10/
- git (diff/log over the clone) — https://git-scm.com/docs
- grep (recursive corpus search) — https://www.gnu.org/software/grep/manual/grep.html

*Research supplement added 2026-12-03, grounded in the asgeirtj/system_prompts_leaks repository README and GitHub metadata (vendor directory layout, CC0 license, update cadence) at https://github.com/asgeirtj/system_prompts_leaks (model: claude-opus-4-8).*
