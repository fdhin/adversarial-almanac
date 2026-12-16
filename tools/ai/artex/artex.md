---
name: "artex"
categories:
  - ai
version: "v0.7.2"
homepage: "https://github.com/BaaRai/ARTEX"
origin: "kitploit"
recipe: "upstream"
packaged-by: []
build-system: go
meta-checked: "2026-12-16"
github-repo: "BaaRai/ARTEX"
github-stars: 43535
github-pushed: "2026-12-16"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-16"
github-commits-year: 2984
gh-activity-checked: "2026-12-16"
github-issues: 210
worth: 7.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-16"
license: AGPL-3.0
---

# artex

> Self-hosted multi-agent autonomous penetration testing that keeps its receipts: an LLM planner explores, workers run real tools, and every finding stays bound to the assets and HTTP traffic that prove it.

## What it's for

ARTEX is a self-hosted platform for autonomous offensive-security work. A planner agent explores the target, worker agents run real tools against it, and the state lives in two graphs — an exploration graph of what was tried and an asset graph of what was found — with durable attack chains and shared worker memory across restarts. The design center is evidence discipline: findings are bound to the assets and HTTP traffic that prove them ("evidence, not chat logs"), so the output is a reviewable record rather than an LLM's narrative. Workers are multi-provider (Anthropic/OpenAI keys, configurable in the UI; per-task multi-LLM rotation), tasks run in a container sandbox that is required by default (`ARTEX_SANDBOX=required`), and persistence is PostgreSQL. Optional Ghidra integration adds static binary analysis to the worker toolbox. What it is not: a CLI you point at a URL — it is a platform you deploy and drive through its web UI, and its findings are only as good as their evidence bindings; it runs against systems you own or are explicitly authorized to test (the maintainers' usage terms say so in bold).

## Typical use cases

### Deploy the stack

```
git clone https://github.com/BaaRai/ARTEX.git && cd ARTEX
cp .env.example .env            # set POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN (and optionally an LLM key)
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
```

Outcome: PostgreSQL, the panel and the runner come up; the worker and egress-proxy images are built for the runner to instantiate per task (skipping the build-only step is the classic first-task failure — `No such image: artex-egress-proxy:local`). Open `http://localhost:8787`; `/setup` asks for the one-time token printed at startup (`docker compose logs artex | grep "Setup token"`). On Docker Desktop (Windows/macOS) add the desktop overlay compose file or the isolation self-test crash-loops.

### Run a task across multiple LLM providers

```
System → LLM: configure provider profiles
System → Settings: concurrent worker count ≥ 2
Task creation → LLM config chain: select profiles, order them, enable multi-LLM worker rotation
```

Outcome: successive worker intents alternate across the selected providers (A, B, A, B, regardless of completion order); a provider that fails is skipped by pinned intents but the rotation keeps cycling the whole list. The API equivalent is `llm_rotate: true` alongside the ordered `llm_profile_ids` on task creation or `PUT /api/tasks/{id}/llm`.

### Review findings with their evidence

```
Task → findings / asset graph
```

Outcome: each finding carries the assets and captured HTTP traffic that produced it — the reviewable record that separates an ARTEX finding from a chat log, and the artifact you verify before reporting anything.

*No corpus evidence — derived from upstream documentation (BaaRai/ARTEX README: Quick start, Multi-provider workers, Installation; main branch at fetch time).*
