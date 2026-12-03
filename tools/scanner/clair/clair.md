---
name: "clair"
categories:
  - blackarch-scanner
version: "2223.4cec58a0"
homepage: "https://github.com/quay/clair"
packaged-by: [blackarch, aur, nixpkgs]
blackarch-builddate: "2026-10-31"
build-system: go
license: APACHE
meta-checked: "2026-11-09"
github-repo: "quay/clair"
github-stars: 11087
github-pushed: "2026-11-04"
github-archived: false
github-issues: 61
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 109
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# clair

> Static vulnerability-analysis service for container images (OCI and Docker), exposing indexing and matching over an HTTP API.

## What it's for

Clair (Project Quay, origin at CoreOS) is an open-source server that indexes container images and matches their installed packages against vulnerability databases, so registries and CI pipelines can flag vulnerable images before deployment. It is an API service, not a point-and-shoot scanner: you run the `clair` daemon with a YAML config file and clients submit image manifests over HTTP. The config (sample shipped at /etc/clair/config.yaml) selects the mode and the indexer/matcher/notifier components, backed by a Postgres database; Clair periodically updates its vulnerability data. The package also ships `clairctl`, a helper that talks to a Clair API and can generate config. It analyzes container images only — not running hosts, VMs or arbitrary binaries.

No corpus evidence — derived from upstream source and documentation.

## Typical use cases

### Start the Clair API service

Run the daemon against its config file.

```
clair -conf /etc/clair/config.yaml
```

Outcome: Clair validates the YAML, starts the configured indexer/matcher/notifier (or combined mode), begins downloading vulnerability databases, and serves its HTTP API on the configured port (default 6060) for clients to index manifests and fetch vulnerability reports. The config path can equivalently be supplied via the `CLAIR_CONF` environment variable; the run mode is chosen with `-mode` (or `CLAIR_MODE`): one of `indexer`, `matcher`, `notifier`, or `combo`.

### Scan one image end to end with clairctl

The fastest path from an image to a vulnerability report.

```
clairctl report --host http://localhost:6060/ registry.example.com/app:1.4.2
```

Outcome: `clairctl` fetches the image manifest, submits it to the indexer, waits for indexing, requests the matcher's vulnerability report, and prints a human-readable summary of vulnerable packages and their CVEs. `--host` defaults to `http://localhost:6060/` (env `CLAIR_API`); `--out`/`-o` switches the format to `text` (default), `json`, or `xml`. With PSK auth configured, add `--config <config.yaml>` so clairctl mints the JWT.

### Emit machine-readable output for a pipeline

Produce JSON you can post-process or diff.

```
clairctl report -o json registry.example.com/app:1.4.2 > app-1.4.2.json
```

Outcome: the full vulnerability report as JSON — per-package vulnerabilities, each with the matched CVE/advisory ID, severity, fixed-in version, and the updater that supplied it. This is the form you grep, `jq`, and diff across image tags.

### Run Clair fully offline (air-gapped updaters)

Pull vulnerability data once, carry it in.

```
clairctl export-updaters --strict updaters.gz      # on a connected host
clairctl import-updaters updaters.gz               # on the air-gapped Clair
```

Outcome: `export-updaters` runs every configured updater and writes the results to a file (`--strict` makes it exit non-zero if any updater errored); `import-updaters` loads that file (or an HTTP URI) into the air-gapped instance, which is also run with `indexer.airgap: true` so it never reaches out. Lets you scan in an isolated test environment.

## Bug bounty workflow with clair

The first thing to be honest about: **Clair is a defender's service, and in a bounty context it is an offline analysis tool, not a scanner you point at a live target.** It never touches the running application. It takes a *container image* you already possess and matches the versions of its installed OS and language packages against vulnerability databases. That framing drives everything:

1. **You need the image first.** Clair's value in a bounty depends entirely on legitimately obtaining in-scope container images — from an exposed or anonymously-pullable registry in scope, images the program publishes (public base images, a shipped product, a docker-compose in a repo), or artifacts you're authorized to analyze. Pulling an image from a third-party or out-of-scope registry is a scope decision, not a Clair feature.
2. **Clair reports *known-vulnerable packages*, not exploitability.** A report of 400 CVEs in an old `ubuntu:18.04` layer is almost entirely noise for a bounty: most are unreachable, unexploitable, or in packages the app never invokes. The finding is the handful that map to a *reachable, exploitable* path in the deployed service. Clair narrows; you prove.
3. **It generates zero traffic against the application.** Indexing and matching happen against the image's layers, locally, through Clair's own API. The target app sees nothing. The rate/scope risk is in how you *obtained* the image and in any follow-up probing of the live service.

### Phase 0 — Scope the source before you pull anything

Clair's passivity does not sanctify the image. Decide what you are allowed to pull and analyze:

```bash
# program scope expressed as a pull allowlist (in-scope registries/repos)
printf '%s\n' \
  'registry.example.com' \
  'ghcr.io/example-org' \
  > image-scope.txt
```

Only pull images whose registry/repo is in scope. A registry that allows anonymous pulls is still only in scope if the program says so. Record the digest of every image you analyze — tags move, digests don't, and the report is only meaningful pinned to a digest.

### Phase 1 — Stand up Clair (or reach for the one-shot path)

Clair is a server with a Postgres dependency, so for a one-off assessment the lightest route is a local `combo`-mode daemon that `clairctl` talks to:

```bash
# combo mode = indexer + matcher + notifier in one process, against a local Postgres
clair -conf ./clair-config.yaml -mode combo
# in another shell, point clairctl at it
clairctl report --host http://localhost:6060/ registry.example.com/app@sha256:<digest>
```

Give it time on first run: Clair downloads the full updater set (distro advisories, OSV, etc.) before matches are complete. A report produced before updaters finish will under-report. If you only need a single image and don't want the Postgres/daemon overhead, note that lighter single-binary scanners (Trivy, Grype) cover the same package-CVE ground with no server — Clair earns its keep when you're assessing *many* images continuously or auditing a registry's own scanning posture.

### Phase 2 — Index broad, then pull the structured report

Submit each in-scope image and collect JSON:

```bash
for img in $(cat in-scope-images.txt); do
  tag=$(echo "$img" | tr '/:@' '___')
  clairctl report -o json "$img" > "report-${tag}.json"
done
```

Each JSON report pins vulnerabilities to packages. Over the API directly, the two calls are `POST /indexer/api/v1/index_report` (submit the manifest) then `GET /matcher/api/v1/vulnerability_report/{digest}` — the manifest **must** be indexed before the matcher will report on it.

### Phase 3 — Triage by reachability, not by count

A raw report is dominated by low-value OS-package noise. Filter toward what a bounty actually rewards:

```bash
# (a) only fixable, high/critical vulns — drops the won't-fix OS backlog
jq -r '.vulnerabilities | to_entries[] | .value
       | select(.normalized_severity=="High" or .normalized_severity=="Critical")
       | select(.fixed_in_version != "" and .fixed_in_version != "0")
       | "\(.name)\t\(.package.name) \(.package.version)\t->\(.fixed_in_version)"' \
  report-app.json | sort -u

# (b) the application's OWN language packages, not the base OS
#     (vulns in the app's npm/pip/gem deps are far likelier to be reachable)
jq -r '.vulnerabilities | to_entries[] | .value
       | select(.package.name | test("^(python3?-|lib|perl-)" ) | not)
       | "\(.name)\t\(.package.name) \(.package.version)"' \
  report-app.json | sort -u
```

The second pass is the high-leverage one: a CVE in the app's own dependency tree (a web framework, a serialization library, an image parser) is far more likely to be reachable from the live service than a CVE in `libc` or `coreutils` that nothing user-facing calls.

### Phase 4 — Confirm the vulnerable code is actually deployed and reachable

Clair proves a vulnerable *version is installed in the image*. It does not prove the live service runs that image, nor that the vulnerable code path is reachable. Close both gaps with minimal, in-scope, low-volume probing:

```bash
# version/banner confirmation against the live service — one request, in scope
curl -sS -I https://app.example.com/ | grep -i -E 'server|x-powered-by'
```

Only after you've confirmed the running service corresponds to the analyzed image, and identified a concrete reachable sink for the CVE, do you have a candidate finding. A package-version match alone is a *lead*, the same way an archived URL is a lead — report it as a vulnerability only with a working trigger against the in-scope target.

### Phase 5 — Diff image tags for regressions and newly-shipped CVEs

Clair's reports are a time series over an image's release history. Diff two tags to see what a new build added or fixed:

```bash
clairctl report -o json registry.example.com/app:1.4.1 > old.json
clairctl report -o json registry.example.com/app:1.4.2 > new.json
# CVEs present in the new build but not the old one (fresh, least-reviewed deps)
comm -13 \
  <(jq -r '.vulnerabilities[].name' old.json | sort -u) \
  <(jq -r '.vulnerabilities[].name' new.json | sort -u)
```

A CVE that appears only in the newer tag points at a freshly-introduced dependency — the least-reviewed surface in the product. The server side of the same idea is the matcher's `GET /matcher/api/v1/internal/update_diff` (`prev`, `cur`), which diffs the *vulnerability database* between update operations rather than two images.

## Where the money is with clair

Clair's output is an inventory of known-vulnerable packages; the payout is the one that turns out to be deployed and reachable. Priorities, with the realistic dupe risk (container-CVE scanning is heavily commoditized — Trivy/Grype run in every CI, so plain "image has CVE-X" is almost always a dupe or an informational; your edge is reachability and the long tail):

| Priority | Finding class | How Clair reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Reachable RCE/auth-bypass CVE in the app's own language deps | Phase 3(b) language-package filter + Phase 4 reachability proof | High–Critical | Low–Medium — few hunters prove reachability |
| 2 | Exposed/anonymous in-scope registry leaking private images | legitimate pull → index any image you shouldn't have | High | Low — the registry exposure is the bug, Clair just confirms value |
| 3 | Outdated base image with a known, exploitable network-facing CVE | High/Critical + fixed-in filter, Phase 3(a) | Medium–High | High — everyone's scanner flags these |
| 4 | Newly-shipped vulnerable dependency in a fresh tag | Phase 5 tag diff | Medium–High | Medium |
| 5 | Vulnerable version confirmed behind a live banner | Phase 4 banner/version correlation | Varies | Medium |
| 6 | Pure "image contains CVE-X" with no reachability | raw report | Info (usually rejected) | Very high |

Rows 1 and 2 are the real earners. Row 1 because almost nobody does the reachability work that separates a valid finding from the won't-fix pile — the CVE in the app's own framework that you can actually trigger. Row 2 because an exposed in-scope registry is itself a finding, and Clair lets you quantify how bad the exposed images are. Row 6 — bare CVE presence with no exploitation — is what triagers reject all day; don't submit it.

## Command recipes

Each block pairs a command with what you should see. Flags are verified against the Clair v4 (`clairctl` 0.1.0) reference.

```bash
# Daemon, combo mode — one process does indexer+matcher+notifier
clair -conf ./clair-config.yaml -mode combo
#   -> serves the HTTP API on http_listen_addr (default :6060). First boot
#      downloads updaters; matches are incomplete until that finishes.
#      Env-var equivalent: CLAIR_CONF=... CLAIR_MODE=combo clair
```

```bash
# One-shot image report, human-readable
clairctl report --host http://localhost:6060/ registry.example.com/app:1.4.2
#   -> text table of vulnerable packages and CVEs. --host env is CLAIR_API.
#      Default host is http://localhost:6060/ if the flag is omitted.
```

```bash
# JSON report for a pipeline
clairctl report -o json registry.example.com/app:1.4.2 > app.json
#   -> full report as JSON. -o accepts: text (default), json, xml.
#      Consume with jq (.vulnerabilities is a map keyed by vuln id).
```

```bash
# Authenticated clairctl (server has auth.psk configured)
clairctl --config ./clair-config.yaml report registry.example.com/app:1.4.2
#   -> clairctl reads the PSK from the config and signs a JWT. The default
#      issuer is "clairctl" (override with --issuer/--iss); the server's
#      auth.psk.iss allowlist must include whatever issuer you use.
```

```bash
# Just the manifest clair would index (no server round-trip)
clairctl manifest registry.example.com/app:1.4.2
#   -> prints the Clair manifest JSON for the image. Useful to inspect what
#      layers/digests will be submitted before indexing.
```

```bash
# Export then import updater data for an air-gapped scan
clairctl export-updaters --strict updaters.gz
clairctl import-updaters updaters.gz
#   -> export runs every updater and writes results; --strict => non-zero exit
#      on updater errors. import loads from a file or HTTP URI. Pair with
#      indexer.airgap: true on the isolated instance.
```

```bash
# Direct API: index a manifest, then fetch its vulnerability report
curl -sS -X POST http://localhost:6060/indexer/api/v1/index_report \
     -H 'Content-Type: application/vnd.clair.manifest.v1+json' \
     --data-binary @manifest.json
curl -sS http://localhost:6060/matcher/api/v1/vulnerability_report/<digest>
#   -> POST returns 201 with the index_report; the matcher GET returns the
#      vulnerability_report. The manifest MUST be indexed before the match.
#      Check indexer liveness/state with GET /indexer/api/v1/index_state.
```

```bash
# Delete an index report when you're done (keeps the DB tidy / removes evidence of a test)
curl -sS -X DELETE http://localhost:6060/indexer/api/v1/index_report/<digest>
#   -> 204 No Content. Also accepts a JSON array of digests via
#      DELETE /indexer/api/v1/index_report with a body.
```

## Pitfalls, noise and scope discipline

- **Mistaking a CVE list for a finding.** Clair's whole output is "known-vulnerable version installed." That is a *lead*. Submitting a raw Clair report as a bug gets it closed as informational every time — the program's own CI already produces the same list. The finding is the reachable, triggerable subset, with a working PoC against the live service. Do the Phase 4 work.
- **Scanning out-of-scope images.** Clair happily indexes any image you hand it. Pulling and analyzing images from registries or repos the program didn't authorize is a scope violation regardless of Clair being passive. Keep to the Phase 0 allowlist and pin digests.
- **Reporting before updaters finish.** On a fresh instance the matcher under-reports until the full updater set has downloaded and the DB has migrated. A "clean" report on a first run is not clean — it's incomplete. Wait for updaters (watch the logs / `index_state`), or pre-seed with `import-updaters`.
- **Treating Clair as a secrets/misconfig scanner.** It is not. Clair matches *package versions* to vulnerability feeds. It does not find hardcoded credentials in layers, exposed `.env` files, world-writable paths, or runtime misconfigurations. For leaked secrets in image layers use a dedicated secret scanner; don't claim coverage Clair doesn't have.
- **Severity inflation.** A "Critical" in Clair's report is the feed's severity for the package, not the severity *in this deployment*. An unreachable critical is a non-issue; a reachable medium can be the real bug. Normalize severity to reachability before you rank.
- **Version/mode confusion.** `mode` is a CLI flag (`-mode`) / env var (`CLAIR_MODE`), not a config-file key — setting it in the YAML does nothing. Since 4.7.0 Clair *rejects unknown config keys*, so a typo'd key fails startup rather than being ignored. Current stable at time of writing is v4.9.0 (v4.10.0-rc.0 is a pre-release).
- **Postgres footprint.** Clair is not a single binary you run and forget — it needs a Postgres it can migrate. For a one-image bounty check that overhead rarely pays; reach for a single-binary scanner instead and keep Clair for registry-scale or continuous work.

## Reporting evidence

Clair is an analysis enabler, so the report is the validated vulnerability it led you to, with a reproducible trail from image to live proof:

- **The exact image reference pinned to a digest** (`registry.example.com/app@sha256:...`), not just a tag, plus the date analyzed and the Clair/updater state — vulnerability data changes over time, and tags move.
- **The specific package and CVE**: package name and installed version, the matched advisory/CVE ID, the fixed-in version, and the updater that supplied the match (all present in the JSON report). Attach the relevant JSON excerpt, not the whole dump.
- **The reachability proof**: evidence that the live, in-scope service runs the analyzed image (banner/version correlation) *and* a working trigger for the CVE against that service — the request/response that turns "vulnerable version installed" into "exploitable here."
- **For an exposed-registry finding**: how the image was pullable (anonymous pull, leaked creds — redacted), that the registry/repo is in scope, and what the exposed images contain of value. The registry exposure is the primary bug; Clair quantifies impact.
- **Scope statement**: note that Clair analysis was performed offline against images obtained within scope and generated no traffic against the live application, and that all liveness/reachability probing stayed within the program's stated scope and rate.

## References

- Clair (quay/clair) — official repository — https://github.com/quay/clair
- Clair releases (v4.9.0 stable, v4.10.0-rc.0 pre-release) — https://github.com/quay/clair/releases
- Clair documentation home — https://quay.github.io/clair/
- Getting started (combo mode, `clairctl report` invocation) — https://quay.github.io/clair/howto/getting_started.html
- clairctl reference (subcommands, flags) — https://quay.github.io/clair/reference/clairctl.html
- Clair config reference (`-mode`/`-conf`, top-level keys, airgap) — https://quay.github.io/clair/reference/config.html
- Clair API reference (index_report, vulnerability_report, index_state, update_diff) — https://quay.github.io/clair/reference/api.html
- Trivy (Aqua Security) — single-binary alternative for one-off image CVE scans — https://github.com/aquasecurity/trivy
- Grype (Anchore) — single-binary alternative for image/filesystem CVE scans — https://github.com/anchore/grype

*Research supplement added 2026-12-03, grounded in the quay/clair repository, release list, and the official documentation (clairctl, config, and API references) at https://github.com/quay/clair and https://quay.github.io/clair/ (model: claude-opus-4-8).*
