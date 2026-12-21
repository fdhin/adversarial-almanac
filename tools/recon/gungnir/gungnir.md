---
name: "gungnir"
categories:
  - recon
version: "v1.4.0"
homepage: "https://github.com/g0ldencybersec/gungnir"
origin: "github"
recipe: "upstream"
packaged-by: []
build-system: go
meta-checked: "2026-12-21"
github-repo: "g0ldencybersec/gungnir"
github-stars: 611
github-pushed: "2025-12-26"
github-archived: false
github-issues: 0
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 1
gh-activity-checked: "2026-12-21"
worth: 5.7
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: "MIT"
---

# gungnir

> Live certificate-transparency log monitor with domain filtering

## What it's for

Gungnir connects to certificate transparency (CT) logs in real time and extracts domains from the Common Name and Subject Alternative Names of every newly issued certificate. It filters results against a user-supplied list of root domains, printing only in-scope matches to stdout, which makes it easy to pipe into downstream recon tools. It does NOT actively probe any target infrastructure — CT log data is public and read passively, so the target never sees any traffic from gungnir. As of v1.4.0 gungnir supports static CT API logs (the newer tiled log format), so coverage should not shrink as CT logs migrate away from the legacy RFC 6962 endpoint. It can publish discovered domains to a NATS server for integration with larger pipelines. The root-domain file supports hot-reload (`-f`), allowing scope changes without restarting the process.

## Typical use cases

### Monitor CT logs for a set of root domains

Watch all CT logs and print only certificates matching your target roots.

```
gungnir -r roots.txt
```

Outcome: Streams matching domains (CN and SANs) to stdout as certificates appear in CT logs.

### Follow root-domain file changes

Enable hot-reload so scope changes take effect without restarting.

```
gungnir -r roots.txt -f
```

Outcome: Reloads `roots.txt` when it changes on disk and applies the updated filter to incoming certificates.

### Produce JSONL output for structured processing

Emit full certificate metadata as one JSON object per line.

```
gungnir -r roots.txt -j
```

Outcome: Writes JSONL records containing domain, SAN, and certificate details to stdout.

### Publish domains to a NATS subject

Forward discovered domains to a NATS server for distributed consumption.

```
gungnir -r roots.txt -nu nats://198.51.100.10:4222 -ns certs.domains
```

Outcome: Each matching domain is published to the `certs.domains` subject on the specified NATS server.

### Unfiltered firehose with debug logging

Capture all certificates across all logs with CT-log lag diagnostics.

```
gungnir -debug
```

Outcome: Prints every domain from every certificate to stdout and writes CT-log synchronisation status to stderr.

### Write per-host output files

Save discovered hostnames to individual files in an output directory.

```
gungnir -r roots.txt -o ./output
```

Outcome: Creates one file per hostname in `./output`, useful for feeding host-specific workflows.

*No corpus evidence — upstream-only. Rewritten from the owner's 2026-12 research report; commands and flags verified against upstream g0ldencybersec/gungnir.*
