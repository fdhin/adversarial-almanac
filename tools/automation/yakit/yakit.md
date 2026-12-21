---
name: "yakit"
categories:
  - automation
version: "v1.4.9-1219 (pre-release)"
homepage: "https://github.com/yaklang/yakit"
origin: "kitploit"
recipe: "upstream"
packaged-by: []
build-system: electron
meta-checked: "2026-12-21"
github-repo: "yaklang/yakit"
github-stars: 7959
github-pushed: "2026-12-21"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 2479
gh-activity-checked: "2026-12-21"
worth: 6.3
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: AGPL-3.0
github-issues: 137
---

# yakit

> All-in-one interactive security testing platform built on the Yaklang security DSL, with a GUI that replaces BurpSuite-style workflows.

## What it's for

Yakit is the graphical client for the Yaklang engine — a security-focused domain-specific language with its own stack virtual machine and gRPC server. The GUI exposes Yaklang's capabilities (MITM interception, web fuzzing, reverse-connection handling, plugin-driven scanning) without requiring users to write code. It is an Electron desktop application that connects to a local or remote Yaklang gRPC backend; there is no standalone CLI for the core workflows — management and testing happen through the desktop GUI. Yakit does not replace single-purpose exploit frameworks; it is a testing workbench for authorized interactive and automated security assessments.

## Typical use cases

### Intercept and modify HTTP traffic

Open the MITM console in Yakit and configure the browser to proxy through it. Browse the target application; Yakit intercepts each request for inspection, editing, and forwarding — replicating the BurpSuite intercept-to-History-to-Repeater workflow.

Outcome: HTTP and HTTPS traffic is captured in the History view, where individual requests can be replayed, edited, or sent to the Web Fuzzer for further testing.

### Fuzz web parameters with Fuzztag

Open the Web Fuzzer, paste a captured request, and replace parameter values with Fuzztag placeholders such as integer-range generators or file-based wordlists. Multiple tagged parameters produce a Cartesian product of payloads.

Outcome: Yakit sends all generated requests and displays the responses side by side, highlighting anomalies in status code, length, or content that indicate injection points or misconfigurations.

### Run passive scanning plugins against proxied traffic

Enable a scanning plugin from the plugin store while the MITM proxy is active. Yakit feeds captured traffic through the plugin in real time, with hot-reload support for iterating on detection logic.

Outcome: The plugin processes each proxied request/response and flags findings (XSS, SQLi, header issues) in the results panel as traffic flows through the proxy.

### Handle reverse connections on a single listener

Configure the reverse-connection module to listen on one port. Yakit's protocol multiplexer identifies the protocol of each inbound connection — reverse shell, TCP callback, DNSLog query, or ICMP ping-back — and routes it to the correct handler.

Outcome: A single listener receives and distinguishes reverse shells, DNS callbacks, and ICMP callbacks from planted payloads, centralizing exploit-callback management during an engagement.

*No corpus evidence — upstream-only. Admitted from the KitPloit feed triage 2026-12-21; rewritten from the feed entry and verified against upstream yaklang/yakit.*
