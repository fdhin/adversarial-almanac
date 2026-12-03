---
name: "grype"
categories:
  - blackarch-scanner
version: "0.33.1"
homepage: "https://github.com/anchore/grype"
packaged-by: [blackarch, aur, nixpkgs]
blackarch-builddate: "2022-03-05"
build-system: go
license: Apache
meta-checked: "2026-11-09"
github-repo: "anchore/grype"
github-stars: 13204
github-pushed: "2026-11-07"
github-archived: false
github-issues: 450
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 459
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# grype

> Anchore's vulnerability scanner for container images, filesystems and SBOMs: inventories the software inside a target and matches it against a CVE database.

## What it's for

grype (Anchore) takes a scan target — a container image from a registry, a local filesystem
directory, an image in containers-storage, or an SBOM — inventories the software in it (OS
packages across Alpine/Debian/RHEL-family ecosystems plus language packages from Ruby, Java,
JavaScript, Python, Go and more) and matches it against known vulnerabilities, with EPSS and KEV
context available for prioritizing what matters. It is the standard building block for
vulnerability scanning in CI pipelines and container hygiene: point it at what you ship and get
a per-package table of CVEs. It finds and reports; remediation and policy decisions (failing a
build on severity) belong to the pipeline around it.

## Typical use cases

### Scan a container image

Check a registry image for known vulnerabilities.

```
grype alpine:latest
```

Outcome: pulls the image, inventories its packages and prints a table of matches — severity,
package name and version, and the vulnerability IDs with links, one row per finding.

### Scan a filesystem

Audit a project directory or an extracted root filesystem.

```
grype ./my-project
```

Outcome: same matching against the packages found in the local tree (language manifests,
lockfiles, binaries), no container runtime involved.

### Scan an SBOM

Skip re-inspection by scanning an existing software bill of materials.

```
grype sbom:./sbom.json
```

Outcome: matches the Syft-generated SBOM against the vulnerability database directly — the
fastest path; `cat ./sbom.json | grype` does the same with the document piped on stdin.

### Scan an image in local containers-storage

Audit an image built or present locally with Buildah/Podman.

```
grype --from containers-storage localhost/myimage:latest
```

Outcome: reads the image from the local containers-storage store instead of a registry — for
rootless stores, run it inside the builder's user namespace (`podman unshare grype ...`).

*No corpus evidence — derived from upstream documentation (anchore/grype README).*

## Bug bounty workflow with grype

The single most important fact about grype on an authorized program: **it is an SBOM-matcher, not a prover.** It inventories software and asks a vulnerability database "does any known CVE touch this package at this version?" It never sends a request to the target's *running* application, never exercises the vulnerable code path, and never confirms the CVE is reachable. That has three consequences that shape the whole workflow:

1. **A grype hit is a lead, not a finding.** "`openssl 3.0.1` is installed and CVE-X affects `< 3.0.7`" is a version inference, not an exploit. Backported distro patches, compile-time mitigations, unreachable code, and non-default configs routinely make a "vulnerable" version unexploitable. Triagers close raw scanner output as *theoretical*; the payout comes from the one hit you prove reachable.
2. **The only live traffic grype generates is an image pull.** Scanning a registry image pulls layers from that registry (ordinary pull traffic); scanning an SBOM, a `dir:`, or a local image touches no network at all. The volume/scope risk lives in what you do *after* grype — pulling images you are not authorized to touch, or active-probing a service grype flagged.
3. **Results are only as fresh as the DB.** grype matches against a locally cached vulnerability DB (`~/.cache/grype/db`, auto-updated by default). A stale DB silently misses recent CVEs; an air-gapped run with `GRYPE_DB_AUTO_UPDATE=false` and no imported DB matches against nothing. Confirm DB freshness before trusting a clean scan.

### Phase 0 — Scope the artifacts before you scan them

grype scans *artifacts*, so the scope question is "which artifacts belong to this program?" On a bug-bounty program that usually means: container images the target publishes (their Docker Hub / GHCR / ECR namespaces), SBOMs or release archives they ship, firmware or app bundles you are explicitly authorized to analyze, and the filesystem of a host you already have authorized access to. A public image under *someone else's* namespace, or a base image the target merely inherits, is not automatically in scope — pulling and reporting against it can be a scope violation even though grype's match is passive.

```bash
# in-scope published image namespaces, as a reminder list
printf '%s\n' 'example/web:latest' 'example/api:latest' 'ghcr.io/example/worker:stable' > images.txt
```

Set a config so defaults are consistent and the DB policy is explicit. grype reads `./.grype.yaml`, `./.grype/config.yaml`, `~/.grype.yaml`, then `$XDG_CONFIG_HOME/grype/config.yaml` (first found wins; `-c/--config` points elsewhere).

```yaml
# ~/.grype.yaml
output: ["table"]
sort-by: "risk"          # options: package severity epss risk kev vulnerability
db:
  auto-update: true      # set false + import a DB for air-gapped/offline engagements
check-for-app-update: false
ignore:
  - vulnerability: CVE-2008-4318   # example: a known-FP you have already dispositioned
    reason: "backported fix in distro package"
```

### Phase 1 — Inventory: build or collect the SBOMs

Scan the SBOM, not the image, wherever you can — it is faster, cache-able, and lets you re-match against a fresh DB later without re-pulling. Generate SBOMs once with syft (grype's sibling), store them, and scan those:

```bash
syft example/api:latest -o syft-json=api.sbom.json   # one pull, reusable inventory
grype sbom:api.sbom.json
```

If the program publishes its own SBOMs (increasingly common in release assets), scan those directly — zero pulls, and you are matching exactly what they claim to ship:

```bash
grype sbom:./released-sbom.cdx.json
cat ./released-sbom.cdx.json | grype      # stdin works too
```

For a host or app bundle you are authorized to analyze, scan the extracted tree with `dir:` — no runtime, no network:

```bash
grype dir:/path/to/extracted/rootfs
```

### Phase 2 — Broad scan, machine-readable, DB confirmed fresh

Scan the full in-scope set into JSON so later passes filter without re-scanning. Verify the DB first:

```bash
grype db status        # prints DB build date / schema — confirm it is recent
grype db update        # pull the latest if stale

while read -r img; do
  grype "$img" -o json --file "scan-$(echo "$img" | tr '/:' '__').json"
done < images.txt
```

`-o json` captures the full match set (package, version, vuln ID, fix version, severity, EPSS, KEV, matched-by detail) that the table view truncates — this is your corpus for Phase 3.

### Phase 3 — Triage by value (still no target interaction)

A clean image has dozens to hundreds of matches; almost all are noise. grype's own prioritization fields do the first cut before you spend a minute on reachability:

```bash
# (a) known-exploited first — KEV is the highest-signal sort for a bounty
grype sbom:api.sbom.json --sort-by kev

# (b) exploit-likelihood ordering via EPSS
grype sbom:api.sbom.json --sort-by epss

# (c) only vulns with a fix available — these are the "you are behind" cases,
#     the easiest to argue and the hardest for the vendor to dispute
grype sbom:api.sbom.json --only-fixed

# (d) collapse vendor-specific IDs to the canonical CVE for cross-referencing
grype sbom:api.sbom.json --by-cve --sort-by risk

# (e) gate a set and surface only serious artifacts
grype sbom:api.sbom.json --fail-on high   # non-zero exit if any >= high
```

Then slice the JSON for the classes that actually pay:

```bash
# critical/high with a known fix and non-trivial EPSS
jq -r '.matches[]
  | select(.vulnerability.severity=="Critical" or .vulnerability.severity=="High")
  | select((.vulnerability.fix.versions|length) > 0)
  | [.artifact.name, .artifact.version, .vulnerability.id,
     (.vulnerability.fix.versions|join(",")),
     (.vulnerability.epss[0].epss // 0)] | @tsv' scan-example__api__latest.json \
  | sort -t$'\t' -k5 -rn
```

Pull KEV membership straight out of the same document (grype annotates known-exploited matches):

```bash
jq -r '.matches[] | select(.vulnerability.knownExploited != null and (.vulnerability.knownExploited|length)>0)
  | [.vulnerability.id, .artifact.name, .artifact.version] | @tsv' scan-example__api__latest.json
```

Point (a)/(e) deserve emphasis: a **KEV-listed, fixed, network-reachable** CVE in a service the program exposes is the grype finding most likely to pay. A negligible-severity match in an unreachable build tool is the one triagers reject on sight.

### Phase 4 — Confirm the version really is affected

Before touching anything live, kill the false positives grype cannot see. Use `grype explain` to read *why* grype matched and *what fix* resolves it:

```bash
grype sbom:api.sbom.json -o json | grype explain --id CVE-2021-44228
```

Then sanity-check against the package's own ecosystem: is this the distro's backported package (RHEL/Debian often patch without bumping the upstream version, so grype's CPE match over-fires)? Is the component the fixed fork? Cross-reference the exact build with `grype db search` offline:

```bash
grype db search --pkg log4j --vuln CVE-2021-44228
```

A match that survives this — right package, right version range, no backport, no mitigating config — graduates from "scanner noise" to "candidate finding."

### Phase 5 — Targeted reachability / exploitability proof

Now, and only now, you establish that the vulnerable code is actually *reachable* — the step that converts a version inference into a bounty-worthy report. grype does not do this; you do, within scope and at low volume:

- **Network-reachable services:** confirm the vulnerable component is exposed and the affected feature is enabled — a single, program-polite probe (a version banner, a benign canary payload against your own interactsh/collaborator listener), never a scanner fan-out.
- **Libraries in a web app:** show the vulnerable path is invoked (e.g. the Log4Shell input actually reaches the logger), with one controlled request.
- **Keep the proof minimal.** One request/response that demonstrates reachability beats a replayed exploit that risks the target.

grype's role ends at "this version with this CVE is present"; the report stands on *your* reachability proof plus grype's reproducible inventory.

### Phase 6 — Diff snapshots: what changed between versions

grype over two points in time is a regression/early-warning feed. Compare an old and a new image tag to see which CVEs were introduced (fresh, least-reviewed dependency bumps) or silently fixed (confirming a quietly-patched issue worth checking elsewhere):

```bash
grype example/api:1.4.0 -o json --file old.json
grype example/api:1.5.0 -o json --file new.json

# CVEs present in the new build but not the old — newly-shipped exposure
comm -13 \
  <(jq -r '.matches[].vulnerability.id' old.json | sort -u) \
  <(jq -r '.matches[].vulnerability.id' new.json | sort -u)
```

For the *database* side, `grype db diff old_db new_db` shows which vulnerabilities the DB itself gained between two pulls — useful to re-check a previously-clean target after a big CVE drop without re-pulling the image: refresh the DB and re-scan the stored SBOM.

## Where the money is with grype

grype's job is inventory-and-match; the payouts come from the small fraction of matches you prove *reachable*. Priorities, with the grype feature that reaches each class and the realistic dupe risk (container scanning is heavily automated, so obvious critical CVEs in popular images dupe fast — your edge is proving reachability and chasing the components others skip):

| Priority | Finding class | grype feature that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | KEV-listed CVE in an exposed, reachable service | `--sort-by kev`, `knownExploited` in JSON | High–Critical | Medium — many flag it, few prove reachability |
| 2 | Critical RCE in a web-facing library with a fix out | `--only-fixed --sort-by risk` | Critical | High — the most-automated class |
| 3 | Leaked/published SBOM revealing vulnerable deps | `grype sbom:` on their own artifact | Varies | Low — few scan the *shipped* SBOM |
| 4 | Outdated base image / unpatched OS packages | default OS-package matching | Medium–High | High |
| 5 | High-EPSS vuln in a reachable component | `--sort-by epss` | Medium–High | Medium |
| 6 | Vulnerable language dep behind a reachable endpoint | `dir:`/`sbom:` language matching | Medium–High | Medium |
| 7 | Newly-introduced CVE in a fresh release (version diff) | Phase 6 snapshot diff | Varies | Low — the regression nobody re-checks |
| 8 | Pure inventory feeding manual review | `-o json`, `syft` SBOM | Info (enabler) | — |

The two rows with the best risk/reward are #3 and #7: scanning the program's **own published SBOM/release artifact** matches exactly what they ship (no guessing which image is live) and few hunters bother; and the **version-diff** surfaces freshly-introduced CVEs in the least-reviewed new code, which the one-shot `grype image | report` crowd never sees. #1 and #2 pay the most per finding but dupe the fastest — win them on reachability proof, not on being first to run the scanner.

## Command recipes

Each block pairs a command with what you should see and the setting that keeps it program-safe. Flags verified against the grype CLI reference (docs generated from grype 0.119.0; current release line v0.122.x).

```bash
# Scan a published image to a machine-readable corpus — one registry pull
grype example/api:latest -o json --file api.json
#   -> api.json: full match set (package, version, vuln id, fix, severity, EPSS, KEV).
#      Only live traffic is the image pull from the registry. Scope: pull only
#      images in the program's own namespaces.
```

```bash
# Scan an SBOM — zero network, re-matchable against a fresh DB later
syft example/api:latest -o syft-json=api.sbom.json   # one pull now
grype sbom:api.sbom.json                              # scan offline forever after
#   -> same matches, no further pulls. Preferred for iteration and diffing.
```

```bash
# Prioritize: known-exploited first, then exploit-likelihood
grype sbom:api.sbom.json --sort-by kev
grype sbom:api.sbom.json --sort-by epss
#   -> reorders the table so KEV / high-EPSS matches surface first.
#      sort-by options: package severity epss risk kev vulnerability (default risk).
```

```bash
# Only fixable, canonical-CVE view — the "you are behind" argument
grype sbom:api.sbom.json --only-fixed --by-cve
#   -> drops matches with no available fix; --by-cve collapses vendor IDs to CVE.
#      --only-notfixed is the inverse (wont-fix / no-patch surface).
```

```bash
# Gate an artifact set in a check — fail on serious findings
grype sbom:api.sbom.json --fail-on high -q
#   -> non-zero exit code if any match is >= high severity; -q silences logs so
#      only the report (and exit status) matter. Severities: negligible low
#      medium high critical.
```

```bash
# Suppress known false positives and show what was suppressed (table only)
grype sbom:api.sbom.json --show-suppressed
#   -> prints ignored matches annotated with the rule that hid them, so your
#      ignore: config is auditable. --ignore-states fixed,wont-fix skips by fix state.
```

```bash
# Explain a single CVE match — why grype matched, which fix resolves it
grype sbom:api.sbom.json -o json | grype explain --id CVE-2021-44228
#   -> expands the match: affected package, version range, fix version, matched-by
#      detail. The Phase-4 false-positive killer.
```

```bash
# Layer scope — see vulns hidden in intermediate layers, not just the squashed FS
grype example/api:latest -s all-layers
#   -> scans every layer (default 'squashed' is final-filesystem only; also
#      'deep-squashed'). Surfaces packages deleted in a later layer but still shipped.
```

```bash
# Offline / air-gapped engagement — import a DB, no auto-update
GRYPE_DB_AUTO_UPDATE=false grype db import ./vulnerability-db.tar.zst
GRYPE_DB_AUTO_UPDATE=false grype sbom:api.sbom.json
#   -> matches against the imported DB only; no network. Confirm freshness first
#      with `grype db status`. Default cache dir: ~/.cache/grype/db.
```

```bash
# Local / rootless image store (Podman/Buildah) — no registry round-trip
podman unshare grype --from containers-storage localhost/myimage:latest
#   -> reads the image straight from containers-storage. Other --from sources:
#      docker, registry, podman, oci-dir, oci-archive, docker-archive, singularity,
#      dir, file, sbom, purl, cpes.
```

```bash
# Multi-arch targets — pin the platform you actually care about
grype example/api:latest --platform linux/arm64
#   -> scans the arm64 manifest, not the host's default arch. Matters when the
#      vulnerable build only ships on one architecture.
```

## Pitfalls, noise and scope discipline

grype rarely gets a hunter *banned* — it barely touches the target — but it is a reliable way to file reports that get closed. The failure modes:

- **Reporting raw scanner output as a vulnerability.** The classic rejection: "image ships `libfoo 1.2.3`, CVE-X affects `< 1.2.5`" with no proof the code is reachable or even the affected build. Triagers close these as theoretical/informational. grype proves *presence of a version*, never *exploitability* — always attach a reachability proof (Phase 5).
- **Distro backport false positives.** RHEL, Debian, Ubuntu and others backport security fixes without changing the upstream version string, so grype's CPE matching flags packages that are already patched. Verify against the distro's security tracker before reporting an OS-package CVE; use `grype explain` and `--by-cve` to cross-check.
- **Stale or empty DB.** A scan is only as current as `~/.cache/grype/db`. A clean result from a months-old DB — or an air-gapped run with `GRYPE_DB_AUTO_UPDATE=false` and no imported DB — means "I checked nothing," not "nothing is vulnerable." Run `grype db status` and treat an old build date as a blocker.
- **Scanning out-of-scope artifacts.** Pulling and reporting against an image in a third party's namespace, or a base image the target merely inherits and does not maintain, is a scope violation even though grype's match is passive. Scan only artifacts the program owns or that you are explicitly authorized to analyze.
- **Confusing presence with reachability.** A critical CVE in a build-time tool, a dev dependency, or a binary that is never invoked is not a finding. Prioritize by *where the component runs* (network-facing service > request-path library > build tooling), not by severity alone — `--sort-by risk`/`kev`/`epss` helps, but reachability is yours to establish.
- **`squashed`-scope blind spot.** The default scope sees only the final filesystem. A secret or vulnerable binary added then deleted in a later layer is still shipped in the image history; use `-s all-layers` when the artifact's layer hygiene matters.
- **Over-trusting severity strings.** grype's severity is sourced from the vulnerability feeds and can disagree with the real-world risk for *this* deployment. EPSS and KEV are better bounty signals than the raw severity label; lead with those.

## Reporting evidence

grype is an inventory-and-match enabler, so what goes in the report is the *validated, reachable* vulnerability grype led you to — plus a reproducible trail from artifact to proof:

- **The exact grype invocation and target**, including the artifact reference (image tag + digest, or the SBOM file), the `--from` source, and relevant flags, so the triager reproduces the match. Pin the image by digest (`example/api@sha256:...`), not just a mutable tag.
- **The DB provenance:** the `grype db status` output (DB build date / schema) at scan time, so the match is anchored to a known feed snapshot — vulnerability data changes daily.
- **The specific match**, ideally the `grype explain --id <CVE>` or JSON excerpt showing the vulnerable package, the exact installed version, the fixed version, and the matched-by detail (CPE vs. ecosystem match) — this pre-empts the "is this a backport false positive?" question.
- **The reachability proof** — the request/response, trace, or config excerpt showing the vulnerable code is actually invoked and exposed in the running target. This is the evidence that converts a version inference into a valid finding; without it the report is informational.
- **Scope statement:** note that grype itself generated only an image pull (or no traffic, for an SBOM/`dir:` scan) and that all active reachability testing stayed within the program's stated scope and rate — pre-empts the "how much did you send" question.
- **Remediation is already in the data:** cite the fixed version grype reports (`--only-fixed` makes this explicit) so the report ships with a concrete upgrade path.

## References

- grype (anchore/grype) — official repository and README — https://github.com/anchore/grype
- grype CLI reference (all flags, subcommands, output formats) — https://oss.anchore.com/docs/reference/grype/cli/
- grype configuration reference (`.grype.yaml`, ignore rules, `GRYPE_*` env, search order) — https://oss.anchore.com/docs/reference/grype/configuration/
- grype releases (current version line) — https://github.com/anchore/grype/releases
- grype supported scan targets / `--from` sources — https://oss.anchore.com/docs/guides/vulnerability/scan-targets/
- syft (anchore/syft) — SBOM generation, grype's inventory front end — https://github.com/anchore/syft
- EPSS (Exploit Prediction Scoring System) — FIRST — https://www.first.org/epss/
- CISA Known Exploited Vulnerabilities (KEV) catalog — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- OpenVEX — vulnerability exploitability exchange, used by `--vex` — https://github.com/openvex

*Research supplement added 2026-12-03, grounded in the anchore/grype README and the CLI and configuration references at https://oss.anchore.com/docs/ (flags verified against docs generated from grype 0.119.0; current release line v0.122.x) (model: claude-opus-4-8).*
