---
name: "caduceus"
categories:
  - recon
version: "v1.0.5"
homepage: "https://github.com/g0ldencybersec/Caduceus"
origin: "github"
recipe: "upstream"
packaged-by: []
build-system: go
meta-checked: "2026-12-21"
github-repo: "g0ldencybersec/Caduceus"
github-stars: 223
github-pushed: "2024-10-07"
github-archived: false
github-issues: 3
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 0
gh-activity-checked: "2026-12-21"
worth: 4.4
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: "none detected"
---

# Caduceus

> Grab TLS certificates from IP/CIDR ranges and extract hostnames

## What it's for

Caduceus scans IP addresses and CIDR ranges for TLS certificates and extracts the Common Name, Subject Alternative Names, and organisation fields from each certificate it encounters. It accepts targets from stdin, a file, or a comma-separated argument, making it easy to integrate into recon pipelines. It does NOT perform DNS resolution, web crawling, or any active probing beyond the TLS handshake on the specified ports. Use it on the target's own ASN or IP ranges that fall within the scope of an authorized engagement; sweeping merged cloud-provider ranges (e.g. large AWS or Azure prefixes) will touch millions of third-party hosts and is out of scope for most authorized programmes. The related tool certsweep wraps Caduceus with /24 neighbourhood scans, which introduces third-party contact risk. CloudRecon, by the same author, is effectively superseded by Caduceus.

## Typical use cases

### Enumerate certificates across a CIDR block

Scan a target-owned subnet to discover hostnames exposed via TLS.

```
echo "198.51.100.0/24" | caduceus
```

Outcome: Prints one line per certificate with CN and SAN fields to stdout.

### Export certificate data as JSONL

Produce structured output for downstream processing or storage.

```
echo "198.51.100.0/24" | caduceus -j
```

Outcome: Emits one JSON object per certificate containing CN, SANs, and organisation to stdout.

### Scan a file of IPs on a non-standard port

Feed a target list from a file and scan a custom TLS port.

```
caduceus -i targets.txt -p 8443
```

Outcome: Connects to port 8443 on each IP in `targets.txt` and prints extracted certificate fields.

### High-concurrency sweep with debugging

Increase parallelism and enable failure logging for large ranges.

```
caduceus -i targets.txt -c 500 -debug
```

Outcome: Runs 500 concurrent goroutines and prints timeout/failure details to stderr alongside certificate results on stdout.

### Extract only wildcard certificates

Filter output to show only certificates with wildcard SANs.

```
echo "198.51.100.0/24" | caduceus -wc
```

Outcome: Prints only wildcard hostnames (e.g. `*.example.com`) found in certificate SANs.

*No corpus evidence — upstream-only. Rewritten from the owner's 2026-12 research report; commands and flags verified against upstream g0ldencybersec/Caduceus.*
