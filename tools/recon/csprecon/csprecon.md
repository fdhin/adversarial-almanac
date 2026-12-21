---
name: "csprecon"
categories:
  - recon
version: "v0.5.0"
homepage: "https://github.com/edoardottt/csprecon"
origin: "github"
recipe: "upstream"
packaged-by: []
build-system: go
meta-checked: "2026-12-21"
github-repo: "edoardottt/csprecon"
github-stars: 578
github-pushed: "2026-12-16"
github-archived: false
github-issues: 1
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 155
gh-activity-checked: "2026-12-21"
worth: 5.7
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: "MIT"
---

# csprecon

> Discover domains from Content-Security-Policy headers

## What it's for

csprecon extracts domain names from Content-Security-Policy headers, including Content-Security-Policy-Report-Only headers and `http-equiv` meta tags in HTML. It makes one HTTP request per input URL, parses every CSP directive, and outputs the unique domains it finds. The `-d` flag filters results to only domains matching specified roots, surfacing sibling apex domains, API hosts, and SaaS tenant subdomains that the target trusts. It also accepts CIDR ranges as input. The tool does NOT crawl, spider, or follow links — it reads only the response headers and HTML of the URLs you supply, so it generates minimal traffic. Since v0.5.0 it can report known CSP bypass gadgets from the CSPBypass dataset using `-b`.

## Typical use cases

### Extract CSP domains from a single URL

Discover what domains a target trusts via its CSP policy.

```
csprecon -u https://example.com
```

Outcome: Prints each unique domain found in the CSP headers and meta tags of the target URL.

### Filter results to a target domain

Show only CSP domains that match a specific root.

```
csprecon -u https://example.com -d example.com
```

Outcome: Prints only domains containing `example.com`, filtering out third-party CDN and analytics domains.

### Scan a list of URLs with JSON output

Process a file of URLs and emit structured JSON results.

```
csprecon -l urls.txt -j
```

Outcome: Outputs one JSON object per discovered domain to stdout.

### Scan a CIDR range

Treat the input as a CIDR block and scan each IP for CSP headers.

```
csprecon -u 198.51.100.0/24 -cidr
```

Outcome: Connects to each IP in the range on port 80/443 and extracts CSP domains.

### Rate-limited scan through a proxy

Throttle requests and route through a proxy to avoid triggering rate limits.

```
csprecon -l urls.txt -rl 5 -px socks5://198.51.100.10:1080
```

Outcome: Sends at most 5 requests per second through the specified SOCKS5 proxy.

### Detect CSP bypass gadgets

Report known CSP bypass techniques applicable to the target's policy.

```
csprecon -u https://example.com -b
```

Outcome: Prints discovered domains alongside any matching CSP bypass gadgets from the CSPBypass dataset.

*No corpus evidence — upstream-only. Rewritten from the owner's 2026-12 research report; commands and flags verified against upstream edoardottt/csprecon.*
