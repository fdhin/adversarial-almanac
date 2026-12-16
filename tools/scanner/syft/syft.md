---
name: "syft"
categories:
  - scanner
version: "v1.57.2"
homepage: "https://github.com/anchore/syft"
origin: "aw-junaid"
recipe: "upstream"
packaged-by: [arch, nixpkgs]
build-system: go
meta-checked: "2026-12-15"
github-repo: "anchore/syft"
github-stars: 10071
github-pushed: "2026-12-16"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-15"
github-commits-year: 609
gh-activity-checked: "2026-12-15"
github-issues: 827
worth: 8.7
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-15"
license: Apache-2.0
---

# syft

> Anchore's SBOM generator: inventories every package inside a container image, filesystem, or archive and emits the bill of materials — in CycloneDX, SPDX or its own JSON — that scanners, auditors and attestations consume. It lists what is present; it never decides what is vulnerable.

## What it's for

syft (Anchore) generates a Software Bill of Materials from a scan target — a container image pulled from a registry, an image in a local container store, a filesystem directory, or an archive — across dozens of packaging ecosystems (apk, dpkg, RPM, Go, Python, Java, JavaScript, Ruby, Rust, PHP, .NET and more) and across OCI, Docker and Singularity image formats. Output lands in CycloneDX, SPDX or Syft JSON, is convertible between those formats, and can be wrapped as a signed in-toto attestation attached to an image.

On a bug-bounty engagement syft is the **inventory front end** of the dependency-audit workflow: generate the SBOM once, then consume it many times — match it against vulnerability feeds with grype (its sibling in this folder), convert it for a consumer that wants a different format, diff it against another build, or feed it to manual review. The tech vault's package-managers methodology owns the matching craft; syft owns the inventory.

What syft does **not** do bounds everything downstream. It does not match CVEs (that is grype's job), does not rank or score anything, does not exercise a code path, and never talks to a running service. An SBOM is a *claim about what files are present*, not evidence that any of it is vulnerable, reachable, or even actually loaded at runtime. It is the start of the work, not a finding.

## Typical use cases

### List the packages in an image

One-glance answer to "what does this container actually ship" before any deeper audit.

```
syft alpine:latest
```

Outcome: pulls the image and prints a package table (name, version, type, found-by) to stdout — the full inventory of OS and language packages in the image.

### Inventory a project directory

The same inventory without any container runtime.

```
syft dir:./my-project
```

Outcome: walks the local tree — language manifests, lockfiles, binaries — and prints the package table for everything it recognizes. No network, no runtime.

### Emit an SBOM for a scanner

Produce the artifact grype (and any CycloneDX/SPDX consumer) takes as input.

```
syft example/api:latest -o cyclonedx-json
```

Outcome: writes the CycloneDX SBOM to stdout. Route to a file by suffixing `=<path>`, and request several formats in one run:

```
syft example/api:latest -o spdx-json=./spdx.json -o cyclonedx-json=./cdx.json
```

Outcome: both files written — the SPDX and CycloneDX views of the same inventory, reusable offline. (`--file` still works but is deprecated; prefer `-o FORMAT=PATH`.)

### Convert an existing SBOM to another format

Re-encode an SBOM you already hold without re-inventorying the target.

```
syft convert api.syft.json -o cyclonedx-json=api.cdx.json
```

Outcome: reads the Syft-JSON SBOM and writes the CycloneDX view — no pull, no filesystem walk. `syft convert` is marked experimental, and converting *away* from Syft JSON is lossy (Syft JSON is the richest format; round-tripping through SPDX/CycloneDX drops fields).

### Scan an image from a local container store

Audit images built locally with Podman/Buildah without a registry round-trip.

```
syft --from containers-storage localhost/myimage:latest
```

Outcome: reads the image straight from the local containers-storage store. Rootless stores must be read from inside the builder's user namespace: `podman unshare syft --from containers-storage localhost/myimage:latest`.

*No corpus evidence — derived from upstream documentation (anchore/syft README and the CLI reference at oss.anchore.com).*

## Bug bounty workflow with syft

The single most important fact about syft on an authorized program: **it is an inventory, not an assessment.** It answers "what packages, at what versions, are present in this artifact?" and nothing more. It does not know which of them is vulnerable, which is reachable, or which is even loaded. That shapes the whole workflow:

1. **An SBOM entry is a fact about presence, never a finding.** "`log4j-core 2.14.1` is in the image" is true and useful, but it is not a vulnerability — the CVE match comes later (grype), and the *proof* that the vulnerable path is reachable comes later still. The value of syft is that it produces a clean, reproducible, re-matchable inventory; the payout lives several steps downstream.
2. **The only live traffic syft generates is an image pull.** Scanning a registry image pulls layers from that registry (ordinary pull traffic); scanning a `dir:`, a `file:`, an archive, or an existing SBOM touches no network at all. The scope/volume risk is in *which* artifacts you pull and what you do with the inventory afterward — not in running syft.
3. **Generate once, consume many.** An SBOM is cacheable and portable. Pull the image a single time, emit a Syft-JSON SBOM, and from then on re-match against a fresh vulnerability DB, convert formats, and diff against other builds entirely offline — no further pulls against the target's registry. This is both faster and quieter than re-scanning the live image on every pass.

### Phase 0 — Scope the artifacts before you touch them

syft inventories *artifacts*, so the scope question is "which artifacts belong to this program?" On a bounty that usually means: container images the target publishes (their Docker Hub / GHCR / ECR namespaces), SBOMs or release archives they ship, firmware or app bundles you are explicitly authorized to analyze, and the filesystem of a host you already have authorized access to. A public image under *someone else's* namespace, or a base image the target merely inherits, is not automatically in scope — pulling it is live traffic to a registry, and reporting against it can be a scope violation even though syft's inventory is passive.

```bash
# in-scope published image references, pinned by digest where possible
printf '%s\n' \
  'example/web@sha256:<digest>' \
  'example/api:latest' \
  'ghcr.io/example/worker:stable' > images.txt
```

Set a config so defaults are consistent across every run. syft reads `./.syft.yaml`, `./.syft/config.yaml`, `~/.syft.yaml`, then `$XDG_CONFIG_HOME/syft/config.yaml` (first found wins; `-c/--config` points elsewhere; every key also has a `SYFT_`-prefixed env var).

```yaml
# ~/.syft.yaml
output:
  - "syft-json=./sbom/${name}.syft.json"   # rich, re-matchable primary
  - "cyclonedx-json"                        # portable secondary to stdout
scope: "squashed"        # squashed | all-layers | deep-squashed
enrich: []               # keep offline by default; enrichment calls out to Maven Central / npm
```

### Phase 1 — Inventory: build the SBOMs once

Emit Syft JSON as the canonical, lossless record and keep it — it is the format you re-match and convert from. One pull per image:

```bash
while read -r img; do
  syft "$img" -o syft-json="sbom/$(echo "$img" | tr '/:@' '___').syft.json"
done < images.txt
```

If the program **publishes its own SBOMs** in release assets (increasingly common), you may not need to pull or inventory anything — their document already lists exactly what they claim to ship. Convert it to a format your tooling likes and feed it straight to the matcher:

```bash
syft convert ./released.spdx.json -o syft-json=released.syft.json
```

For a host or app bundle you are authorized to analyze, inventory the extracted tree with `dir:` — no runtime, no network:

```bash
syft dir:/path/to/extracted/rootfs -o syft-json=rootfs.syft.json
```

### Phase 2 — Understand the attack surface the inventory reveals

Before any CVE matching, the SBOM itself is a map. Read it for *what is present and where the real surface is*: which language ecosystems ship (each is an attack surface), which components are network-facing vs. build-time, and which third-party dependencies are pinned to old versions. Slice the Syft JSON:

```bash
# every package with its ecosystem and the file that proved it
jq -r '.artifacts[] | [.type, .name, .version, (.locations[0].path // "")] | @tsv' \
  api.syft.json | sort

# count packages per ecosystem — where is the dependency surface concentrated?
jq -r '.artifacts[].type' api.syft.json | sort | uniq -c | sort -rn
```

This is the step where syft earns its place independent of grype: the inventory tells you *what to go read*, which deployed services pull which libraries, and which components are worth a manual look regardless of whether a CVE is on file yet.

### Phase 3 — Hand the inventory to the matcher

syft stops at "these packages are present." grype (sibling folder) takes the SBOM and asks the vulnerability DB which of them have known CVEs — offline, as many times as you like, against a DB you keep fresh:

```bash
grype sbom:api.syft.json --sort-by kev     # match the stored SBOM, no re-pull
```

Matching the *stored SBOM* rather than the live image means you never re-pull, you can re-run after every DB update, and the two tools agree on exactly one inventory. The CVE triage craft — KEV/EPSS prioritization, backport false positives, reachability proof — lives in the grype note; syft's job is to make that inventory trustworthy and reproducible.

### Phase 4 — Diff two builds: what newly shipped

Two SBOMs taken at different versions are a regression and early-warning feed. The packages present in a *new* build but not the old one are the freshly-introduced, least-reviewed dependencies — exactly where a new vulnerable component or an accidental version downgrade hides, and the surface the one-shot `scan latest` crowd never looks at:

```bash
syft example/api:1.4.0 -o syft-json=old.syft.json
syft example/api:1.5.0 -o syft-json=new.syft.json

# packages (name@version) in the new build but not the old — newly-shipped surface
comm -13 \
  <(jq -r '.artifacts[] | "\(.name)@\(.version)"' old.syft.json | sort -u) \
  <(jq -r '.artifacts[] | "\(.name)@\(.version)"' new.syft.json | sort -u)
```

Then run only the new/changed components through grype — a focused match on the least-reviewed code rather than the whole image again.

### Phase 5 — Verify what the program itself attests

If the target ships signed SBOM attestations, syft and cosign let you confirm the published inventory matches the shipped image — and a mismatch (an attestation that omits a component the image actually contains) is itself worth a look:

```bash
syft attest --output cyclonedx-json example/api:latest --key cosign.key > attestation.json
# cosign attach attestation --attestation attestation.json example/api:latest
```

`syft attest` builds the SBOM and wraps it as an in-toto predicate in a DSSE envelope (keyless via Sigstore OIDC, or key-based with `--key`); verification is `cosign verify-attestation`. On the offensive side the useful move is comparing *their* published attestation against *your own* fresh syft run of the same digest.

## Where the money is with syft

syft never pays a bounty by itself — it is the enabler. The payouts come from what the inventory *unlocks*, so the priorities below are ranked by how directly the SBOM leads to a provable, low-dupe finding (the matching and reachability proof happen in grype and by hand):

| Priority | What syft unlocks | syft feature that reaches it | Dupe risk |
|---|---|---|---|
| 1 | The program's **own published SBOM/release artifact**, matched as shipped | `syft convert` on their document, then `grype sbom:` | Low — few hunters scan the shipped inventory |
| 2 | **Newly-shipped dependency** in a fresh release (version diff) | Phase 4 SBOM diff | Low — the regression nobody re-checks |
| 3 | Vulnerable language dependency behind a reachable endpoint | `dir:`/image language cataloging → grype | Medium |
| 4 | Attestation vs. actual-image mismatch | `syft attest` + cosign verify | Low — rarely checked |
| 5 | Outdated base image / unpatched OS packages | default OS-package cataloging → grype | High — the most-automated class |
| 6 | Components hidden in intermediate layers | `-s all-layers` | Medium |
| 7 | Pure inventory feeding manual code/version review | `-o syft-json`, the package table | Info (enabler) |

Rows 1 and 2 have the best risk/reward: scanning the program's **own published SBOM** matches exactly what they ship (no guessing which image is live) and almost nobody bothers; the **version diff** surfaces freshly-introduced components in the least-reviewed new code, which the `scan latest once` crowd never sees. Row 5 is where everyone piles in — obvious critical CVEs in popular base images dupe within hours, so win on reachability and on the components others skip, never on being first to run the scanner.

## Command recipes

Each block pairs a command with what you should see and the setting that keeps it program-safe. Flags verified against the syft CLI reference (docs generated from syft 1.54.0; current release line v1.x — confirm the exact version against the releases page before pinning).

```bash
# Inventory a published image to the canonical lossless format — one registry pull
syft example/api:latest -o syft-json=api.syft.json
#   -> api.syft.json: full package set (name, version, type, found-by, locations, purl).
#      Only live traffic is the image pull. Scope: pull only images in the
#      program's own namespaces, pinned by digest where you can.
```

```bash
# Emit several formats in one pass — stdout plus files
syft example/api:latest -o syft-json=api.syft.json -o spdx-json=api.spdx.json -o cyclonedx-json
#   -> two files written plus a CycloneDX document on stdout, all one inventory.
#      Formats: syft-json cyclonedx-json cyclonedx-xml spdx-json spdx-tag-value
#      github-json purls syft-table syft-text template.
```

```bash
# Inventory a local tree or extracted rootfs — zero network, zero runtime
syft dir:/path/to/extracted/rootfs -o syft-json=rootfs.syft.json
#   -> catalogs manifests, lockfiles and binaries in the tree. file: targets a single
#      archive/file. No pull, safe to run on anything you are authorized to read.
```

```bash
# Convert an SBOM you already hold — no re-inventory, no pull (experimental)
syft convert api.syft.json -o cyclonedx-json=api.cdx.json
#   -> re-encodes the existing SBOM. Convert FROM syft-json to avoid field loss;
#      converting away from syft-json is lossy. Reads STDIN with '-' as the source.
```

```bash
# See vulns/components hidden in intermediate layers, not just the squashed FS
syft example/api:latest -s all-layers -o syft-json=api.all-layers.syft.json
#   -> catalogs every layer (default 'squashed' is final-filesystem only; also
#      'deep-squashed'). Surfaces a package added then deleted in a later layer but
#      still shipped in the image history.
```

```bash
# Pin the platform for a multi-arch image — inventory the arch you actually care about
syft example/api:latest --platform linux/arm64 -o syft-json=api.arm64.syft.json
#   -> catalogs the arm64 manifest, not the host's default arch. Matters when the
#      vulnerable build only ships on one architecture.
```

```bash
# Read a locally-built image from the container store — no registry round-trip
podman unshare syft --from containers-storage localhost/myimage:latest -o syft-json=local.syft.json
#   -> reads the image from containers-storage. Other --from sources: registry,
#      docker, podman, oci-archive, oci-dir, docker-archive, singularity, dir, file.
```

```bash
# Trim noise and keep the run offline — exclude paths, no enrichment
syft dir:./app --exclude './**/test/**' --exclude './**/vendor/**' -q -o syft-json=app.syft.json
#   -> drops matching globs from the walk; -q silences logs so only the SBOM remains.
#      Enrichment (--enrich all|golang|java|javascript|python|vcpkg) is OFF by default
#      and makes outbound calls (Maven Central, npm) — leave it off unless you need it.
```

```bash
# List what will (and will not) be cataloged before you commit to a run
syft cataloger list -o json
#   -> enumerates active catalogers; -s/--show-hidden adds de-selected ones.
#      --select-catalogers / --override-default-catalogers tune the active set.
```

## Pitfalls, noise and scope discipline

syft rarely gets a hunter *banned* — it barely touches the target — but its output is routinely mistaken for a finding. The failure modes:

- **Treating the SBOM as a vulnerability report.** An inventory entry proves a version is *present*, nothing more. The CVE match (grype) and the reachability proof (yours, by hand) are separate, mandatory steps. A bare "your image contains `openssl 3.0.1`" submission is informational and gets closed.
- **Scanning out-of-scope artifacts.** Pulling and reporting against an image in a third party's namespace, or a base image the target merely inherits and does not maintain, is a scope violation even though the inventory is passive — and the pull is real registry traffic. Inventory only artifacts the program owns or that you are explicitly authorized to analyze.
- **`squashed`-scope blind spot.** The default scope sees only the final filesystem. A secret or vulnerable binary added then deleted in a later layer is still shipped in the image history; use `-s all-layers` when layer hygiene is what you are chasing.
- **Lossy format conversion.** Syft JSON carries the most detail; SPDX and CycloneDX drop fields. Convert *from* Syft JSON, keep the Syft JSON as the source of truth, and do not round-trip an SBOM through a lossy format and back. `syft convert` is experimental — regenerate from the artifact when you can.
- **Catalogers miss things, and absence is not proof.** An SBOM lists what syft's catalogers recognized. A vendored dependency with no manifest, a statically-linked library, a renamed binary, or an ecosystem syft does not catalog will be *absent from the SBOM but present in the artifact*. "Not in the SBOM" never means "not shipped."
- **Accidental enrichment traffic.** `--enrich` reaches out to package registries (Maven Central, npm) to fill in metadata. On an engagement where you are keeping a low and auditable network footprint, that is unexpected outbound traffic to third parties — it is off by default; keep it off unless you deliberately want it.
- **Stale inventory.** An SBOM is a snapshot of one digest at one moment. Scanning `:latest` yesterday says nothing about `:latest` today. Pin by digest and note when the SBOM was generated, or you will match CVEs against an image the program no longer runs.

## Reporting evidence

syft is the inventory enabler, so what goes in the report is the *downstream, validated* vulnerability — but syft supplies the reproducible spine from artifact to proof:

- **The exact syft invocation and target**, including the artifact reference pinned by digest (`example/api@sha256:...`, not just a mutable tag), the `--from` source, and the `--scope` used, so the triager reproduces the same inventory.
- **The SBOM itself** (Syft JSON preferred) as the canonical record of what was present, with the specific package entry — name, exact version, type, and the `locations[].path` that proves where it was found — called out. The `locations` detail pre-empts "is this component actually in the shipped image?"
- **The matcher output**, i.e. the grype run against that SBOM showing the CVE, the affected range, and the fixed version — plus the note that it matched the *stored SBOM*, anchoring the finding to one inventory.
- **The reachability proof** — the request/response, trace, or config excerpt showing the vulnerable code is actually invoked and exposed in the running target. This converts a presence claim into a valid finding; without it the report is informational.
- **Scope statement:** note that syft itself generated only an image pull (or no traffic at all, for a `dir:`/`file:`/`convert` run) and that any active reachability testing stayed within the program's stated scope and rate.
- **Provenance when relevant:** if you compared the program's published SBOM or attestation against your own fresh syft run, include both documents and the digest they describe so the mismatch is reproducible.

## References

- syft (anchore/syft) — official repository and README — https://github.com/anchore/syft
- syft CLI reference (all subcommands, flags, output formats) — https://oss.anchore.com/docs/reference/syft/cli/
- syft configuration reference (`.syft.yaml`, search order, `SYFT_*` env) — https://oss.anchore.com/docs/reference/syft/configuration/
- syft SBOM attestation guide (`syft attest`, cosign, in-toto/DSSE) — https://oss.anchore.com/docs/guides/sbom/attestation/
- syft releases (current version line) — https://github.com/anchore/syft/releases
- grype (anchore/syft's sibling) — matches a syft SBOM against CVEs — https://github.com/anchore/grype
- CycloneDX SBOM standard — https://cyclonedx.org/
- SPDX SBOM standard — https://spdx.dev/
- in-toto attestation framework — https://in-toto.io/

*Research supplement added 2026-12-15, grounded in the anchore/syft README and the CLI, configuration and attestation references at https://oss.anchore.com/docs/ (flags verified against the CLI reference generated from syft 1.54.0, which wins over the README where they differ; current release line v1.x) (model: claude-opus-4-8).*
