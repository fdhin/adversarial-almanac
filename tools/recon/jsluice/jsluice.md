---
name: "jsluice"
categories:
  - recon
version: "git (no releases)"
homepage: "https://github.com/BishopFox/jsluice"
origin: "github"
recipe: "upstream"
packaged-by: []
build-system: go
meta-checked: "2026-12-21"
github-repo: "BishopFox/jsluice"
github-stars: 2007
github-pushed: "2024-05-22"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 0
gh-activity-checked: "2026-12-21"
worth: 5.0
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: "MIT"
github-issues: 9
---

# jsluice

> Extract URLs, paths, and secrets from JavaScript using tree-sitter AST analysis instead of regex.

## What it's for

A Go CLI and library that parses JavaScript with tree-sitter (via go-tree-sitter) to extract URLs, paths, API keys, and secrets — catching string concatenation and expression-built URLs that regex-based extractors miss. Upstream is dormant (last commit May 2024, zero commits in the past year) but the tool is stable and functional. It operates offline against already-fetched JavaScript files, so after the initial download there is no further contact with the target. Active forks extend the tool: `hadriansecurity/jsluice` and `0xshdax/jsluice` (adds ~40 extra secret matchers, DOM-XSS sink detection, and source-map recovery). BBOT includes JavaScript analysis capabilities that complement jsluice's extraction.

## Typical use cases

### Extract URLs and paths from a JavaScript file

Pull every URL and path from a local JS file.

```
jsluice urls app.bundle.js
```

Outcome: prints JSONL to stdout — one JSON object per URL/path found, including those assembled from string concatenation (unknown expressions replaced with the placeholder `EXPR`).

### Extract URLs with full source context

Include the source code location of each extracted URL for manual review.

```
jsluice urls -S -R https://example.com /tmp/js/*.js
```

Outcome: each JSONL line includes the source snippet that produced the URL and paths are resolved against the base URL provided with `-R`.

### Scan for secrets and API keys

Find hardcoded credentials and API keys in JavaScript.

```
jsluice secrets app.js
```

Outcome: prints JSONL with each secret's type, value, and severity — covers common patterns like AWS keys, Slack tokens, and Google API keys.

### Scan secrets with custom patterns

Extend the built-in secret matchers with organisation-specific patterns.

```
jsluice secrets -p custom-patterns.json app.js
```

Outcome: matches both the built-in patterns and the user-defined tree-sitter query patterns from the JSON file.

### Process multiple files with concurrency

Speed up extraction across a large set of downloaded JavaScript files.

```
find /tmp/js-files/ -name '*.js' | jsluice urls -c 10
```

Outcome: reads file paths from stdin, processes up to 10 files concurrently, and streams JSONL results to stdout.

### Run a tree-sitter query against JavaScript

Use tree-sitter's query language to find specific AST patterns.

```
jsluice query -q '(call_expression function: (identifier) @fn)' app.js
```

Outcome: prints matching AST nodes as raw output, useful for writing custom matchers or understanding JavaScript structure before building extraction rules.

*No corpus evidence — upstream-only. Rewritten from the owner's 2026-12 research report; commands and flags verified against upstream BishopFox/jsluice.*
