---
name: "certstream-server-go"
categories:
  - recon
version: "v1.10.2"
homepage: "https://github.com/d-Rickyy-b/certstream-server-go"
origin: "github"
recipe: "upstream"
packaged-by: []
build-system: go
meta-checked: "2026-12-21"
github-repo: "d-Rickyy-b/certstream-server-go"
github-stars: 247
github-pushed: "2026-12-08"
github-archived: false
github-issues: 22
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 198
gh-activity-checked: "2026-12-21"
worth: 5.4
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: "MIT"
---

# certstream-server-go

> Self-hosted certificate-transparency firehose over WebSocket

## What it's for

certstream-server-go is a self-hosted server that aggregates certificate data from Certificate Transparency logs and streams it to clients over WebSocket in the CaliDog certstream JSON format. It replaces CaliDog's public certstream server, which has suffered repeated outages. The server exposes three WebSocket endpoints: a full stream with complete certificate details, a lite stream without DER and chain fields, and a domains-only stream. Since v1.9.0 it supports static CT API logs (the newer tiled log format), so it already handles the migration away from legacy RFC 6962 endpoints without needing a separate fork. Since v1.10.0 it can forward certificate events to Kafka or NSQ for stream processing. It does NOT perform any active probing of targets — it passively reads public CT log data from Google's log list and third-party CT log operators. A Prometheus metrics endpoint is exposed at `/metrics` for monitoring.

## Typical use cases

### Run with default configuration

Start the server monitoring all logs from Google's CT log list.

```
./certstream-server-go
```

Outcome: Begins streaming certificates on WebSocket at `ws://localhost:8080/` (lite), `/full-stream` (full), and `/domains-only`.

### Run with a custom config file

Point the server at a custom configuration that adds extra CT logs or changes the listen port.

```
./certstream-server-go -config config.yaml
```

Outcome: Loads CT log sources and server settings from `config.yaml` and starts streaming.

### Run via Docker

Deploy using the published Docker image with a mounted configuration.

```
docker run -v $(pwd)/config.yaml:/app/config.yaml -p 8080:8080 0rickyy0/certstream-server-go
```

Outcome: Runs the server in a container, exposing the WebSocket endpoints on host port 8080.

### Connect a client to the domains-only stream

Use a WebSocket client to consume only the domain names from new certificates.

```
websocat ws://198.51.100.10:8080/domains-only
```

Outcome: Prints domain names extracted from new certificates as they appear in CT logs.

### Inspect the example message format

Retrieve a sample JSON message to understand the output schema.

```
curl http://198.51.100.10:8080/example.json
```

Outcome: Returns a sample `certificate_update` JSON object showing the lite-stream structure.

*No corpus evidence — upstream-only. Rewritten from the owner's 2026-12 research report; commands and flags verified against upstream d-Rickyy-b/certstream-server-go.*
