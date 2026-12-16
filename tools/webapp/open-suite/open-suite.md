---
name: "open-suite"
categories:
  - webapp
version: "20261216-043017"
homepage: "https://github.com/open-web-security/open-suite"
origin: "kitploit"
recipe: "upstream"
packaged-by: []
build-system: java
meta-checked: "2026-12-16"
github-repo: "open-web-security/open-suite"
github-stars: 2721
github-pushed: "2026-12-16"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-16"
github-commits-year: 1089
gh-activity-checked: "2026-12-16"
github-issues: 333
worth: 8.1
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-16"
license: AGPL-3.0
---

# open-suite

> An open-source Burp-class web security testing suite — intercepting proxy, Repeater, Intruder, Collaborator, Sequencer — with the ZAP engine doing the crawling and auditing, under AGPL with no paid tier.

## What it's for

Open Suite is a desktop application for testing the security of web applications: it sits between your browser and the target as an intercepting proxy (HTTP/1.1, HTTP/2, WebSockets) for capture, inspection, editing and replay, and crawls and audits with the ZAP engine for vulnerability scanning. The tool set mirrors the Burp workflow — Dashboard, Target (site map + issues + scope), Proxy, Scanner, Intruder, Repeater, Collaborator (out-of-band), Sequencer, Decoder, Comparer, Logger, Organizer, Locator, Extensions — with custom scan checks writable in Java, a built-in browser that is pre-configured to use the proxy, and a DOM XSS tracer showing where input reaches code that runs it. It is aimed at penetration testers, bug bounty hunters and AppSec engineers. What it is not: there is no command-line interface — it is a GUI application, and the scan engine underneath is ZAP's, so detection behavior follows ZAP's rules, not a novel engine.

## Typical use cases

### Intercept and replay traffic with zero setup

```
Proxy → Intercept → Open browser
```

Outcome: a browser opens already routed through the proxy and already trusting Open Suite's certificate — every request it makes lands in the Intercept view, where it can be held, edited, and forwarded, or sent to Repeater/Intruder via right-click.

### Run an authenticated crawl-and-audit

```
Scanner → New scan (wizard) → configuration: Lightweight | Fast | Balanced | Deep | Custom
```

Outcome: the ZAP engine crawls and audits the site; the scan uses the browser's session or its own login, and if the logged-in marker text disappears it pauses, logs in again, and carries on. Findings appear beside the exact request and response that show them, and the page the crawl has open is visible while it runs.

### Confirm blind vulnerabilities out-of-band

```
Collaborator → generate payload
```

Outcome: an out-of-band endpoint catches the DNS/HTTP interactions triggered by payloads planted through the proxy tools — the confirmation half of blind XSS/SSRF/injection findings.

### Trace DOM XSS sinks

```
Proxy → built-in browser → tracer
```

Outcome: the tracer shows where your input travels through the page's JavaScript to the code that executes it — the taint path for DOM XSS, visible while you browse rather than inferred afterward.

### Add your own scan checks

```
Extensions → custom scan check (Java)
```

Outcome: a Java check registered into the audit engine; during scans it can also send requests of its own. Extensions can also load Python and Ruby scripts with your own Jython/JRuby, plus the engine's add-ons.

*No corpus evidence — derived from upstream documentation (open-web-security/open-suite README, main branch at fetch time).*
