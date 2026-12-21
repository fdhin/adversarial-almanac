---
name: "claude-code-expert-bounty"
categories:
  - ai
version: "git (2026-12-18)"
homepage: "https://github.com/masriyan/claude-code-expert-bounty"
origin: "kitploit"
recipe: "upstream"
packaged-by: []
build-system: none
meta-checked: "2026-12-21"
github-repo: "masriyan/claude-code-expert-bounty"
github-stars: 0
github-pushed: "2026-12-18"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 10
gh-activity-checked: "2026-12-21"
worth: 4.0
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: Proprietary
github-issues: 0
---

# claude-code-expert-bounty

> Claude Code skill that walks a bug bounty case from scope preflight through evidence gates to a triager-ready report, with bounded autonomy levels.

## What it's for

Claude-code-expert-bounty (by Masriyan / sudo3rs) is a Claude Code skill invoked as `/bountyexpert`. It structures bug bounty work into twelve decision gates (Scope through Follow-up) and five autonomy levels (A0 records-only review through A4 weaponized PoC), escalating one level at a time and advancing a gate only when its exit record exists. The skill handles scope preflight, hypothesis testing, evidence collection, reproduction, and report drafting — but it does not submit to portals, publish findings, or buy infrastructure. Reports are drafted only for Confirmed findings and always go to a human reviewer. Adoption is zero — this is a brand-new single-author repo with no community validation. The author released this alongside two other small security tools the same week. The autonomy levels are instructions to the LLM, not a sandbox; the README is explicit about this limitation.

## Typical use cases

### Start a new bounty case with scope preflight

Invoke `/bountyexpert` in Claude Code with no arguments. Paste the program scope clause including automation and safe-harbor terms. The skill writes a preflight block quoting the controlling scope clause before any network activity.

Outcome: A scope-locked case is initialized at autonomy level A0 (records-only). The skill will not send packets until the preflight block exists.

### Validate an observation at passive recon level

After preflight, ask the skill to validate a suspected vulnerability. At A1 (passive recon) it uses `curl` and `python3` through Claude Code's shell to gather evidence without authentication.

Outcome: The skill tests the hypothesis against the target, records evidence at each gate, and renders a status (Confirmed, Suspected, Informational, or False Positive) with a decision (Advance, Hold, Refine, or Close).

### Develop a minimal proof of concept

With a confirmed finding and appropriate scope authorization, escalate to A3 (exploitation). The skill builds and runs the smallest test that proves the vulnerability, staying within the program's rules of engagement.

Outcome: A minimal PoC is produced with reproduction steps, constrained to the authorized scope. The skill will not exceed the declared autonomy ceiling.

### Draft a triager-ready report

Once a finding reaches Confirmed status with a reproduced PoC, ask the skill to draft the report. It structures the output for the target platform (HackerOne, Bugcrowd, Intigriti).

Outcome: A Markdown report with scope reference, reproduction steps, evidence chain, and impact assessment. Submission and payout remain with the researcher.

*No corpus evidence — upstream-only. Admitted from the KitPloit feed triage 2026-12-21; rewritten from the feed entry and verified against upstream masriyan/claude-code-expert-bounty.*
