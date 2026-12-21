---
name: "porch-pirate"
categories:
  - recon
version: "0.0.1"
homepage: "https://github.com/WatchDogSecurity/porch-pirate"
origin: "github"
recipe: "upstream"
packaged-by: []
build-system: python
meta-checked: "2026-12-21"
github-repo: "WatchDogSecurity/porch-pirate"
github-stars: 478
github-pushed: "2024-01-25"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 0
gh-activity-checked: "2026-12-21"
worth: 4.6
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: "GPL-3.0"
github-issues: 5
---

# porch-pirate

> Search public Postman workspaces for an organisation's API endpoints, globals, and collections.

## What it's for

A Python CLI and library that searches publicly accessible Postman workspaces, collections, requests, users, and teams for a target organisation's API surface — endpoints, query parameters, headers, and global environment variables. Stale upstream (last commit January 2024, PyPI version 0.0.1) but functional against the current Postman public API. It does not require authentication to search. Workspaces belong to third parties who published them; run in URL/host-only mode (`--urls`) to stay within recon scope — the `--globals` and `--dump` modes collect secrets and credentials, which crosses into credential territory. Always verify that a workspace actually belongs to the target before treating its contents as in-scope evidence.

## Typical use cases

### Search for a target's public workspaces

Find Postman workspaces mentioning the target domain.

```
porch-pirate -s "target.example.com"
```

Outcome: queries the Postman public API and prints matching workspace metadata — IDs, names, and descriptions.

### Extract URLs from search results

Pull API endpoint URLs from all matching workspaces for export to a fuzzer.

```
porch-pirate -s "target.example.com" --urls
```

Outcome: prints extracted URLs from matching workspaces and collections — stays in URL-only territory without dumping credentials or global secrets.

### Dump a specific workspace

Retrieve all collections and requests from a known workspace.

```
porch-pirate -w WORKSPACE_ID --dump
```

Outcome: dumps full workspace contents including collections, requests, and environment variables. Review the output for in-scope relevance before acting on any credentials found — workspaces belong to third parties and secrets cross into credential territory.

### List collections in a workspace

Enumerate collections without dumping full contents.

```
porch-pirate -w WORKSPACE_ID --collections
```

Outcome: prints collection names and IDs from the workspace, useful for scoping before a full dump.

### Extract globals from search results

Find workspaces with global environment variables defined.

```
porch-pirate -s "target.example.com" --globals
```

Outcome: dumps only workspaces that have globals defined — may contain API keys, tokens, and internal URLs. Treat discovered secrets as credential territory; verify workspace ownership before use.

### Convert a request to curl

Export a Postman request as a runnable curl command.

```
porch-pirate -r REQUEST_ID --curl
```

Outcome: prints the request formatted as a curl command, including headers and body — useful for replaying against the target's API.

*No corpus evidence — upstream-only. Rewritten from the owner's 2026-12 research report; commands and flags verified against upstream WatchDogSecurity/porch-pirate.*
