---
name: "hakoriginfinder"
categories:
  - recon
version: "git (2026-08-05)"
homepage: "https://github.com/hakluke/hakoriginfinder"
origin: "github"
recipe: "upstream"
packaged-by: []
build-system: go
meta-checked: "2026-12-21"
github-repo: "hakluke/hakoriginfinder"
github-stars: 1115
github-pushed: "2026-08-05"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 4
gh-activity-checked: "2026-12-21"
worth: 5.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: "not specified"
github-issues: 1
---

# hakoriginfinder

> Find origin servers behind CDNs and WAFs by Host-header matching and Levenshtein response comparison.

## What it's for

Discovers the real origin IP of a web application hidden behind a CDN or WAF. It fetches the target URL to capture a baseline response, then sends the same request (with the original Host header) to every candidate IP piped in on stdin, scoring each response against the baseline using Levenshtein distance. IPs whose responses fall within the threshold are likely the origin server. Output is plain-text columns (MATCH/NOMATCH, URL, score) — there is no JSON mode. Candidate IP lists typically include third-party hosts; many bug-bounty programmes explicitly forbid WAF/CDN bypass, so restrict candidates to the target's own ASN ranges and confirm scope before testing.

## Typical use cases

### Scan a CIDR range for the origin server

Test every IP in a /24 against the target.

```
prips 198.51.100.0/24 | hakoriginfinder -h https://example.com
```

Outcome: each IP is contacted on ports 80 and 443 with the Host header set to `example.com`; lines printed as `MATCH` or `NOMATCH` with the Levenshtein score — a score of 0 means an identical response to the baseline.

### Use a stricter similarity threshold

Lower the Levenshtein threshold for fewer false positives.

```
prips 198.51.100.0/24 | hakoriginfinder -h https://example.com -l 2
```

Outcome: only responses within Levenshtein distance 2 of the baseline are marked `MATCH` (default threshold is 5).

### Scan additional ports

Test non-standard ports alongside the defaults.

```
prips 198.51.100.0/24 | hakoriginfinder -h https://example.com:8443/app -p 80,443,8080,8443
```

Outcome: each IP is probed on all four ports; the Host header includes the port from the `-h` URL.

### Control concurrency

Reduce thread count to avoid rate-limiting or detection.

```
prips 198.51.100.0/24 | hakoriginfinder -h https://example.com -t 5
```

Outcome: runs with 5 threads instead of the default 32, trading speed for a lower request rate.

*No corpus evidence — upstream-only. Rewritten from the owner's 2026-12 research report; commands and flags verified against upstream hakluke/hakoriginfinder.*
