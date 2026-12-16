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

> Anchore's SBOM generator: inventories every package inside a container image, filesystem, or archive, and emits the bill of materials that scanners and auditors consume.

## What it's for

syft (Anchore) generates a Software Bill of Materials from a scan target — a container image pulled from a registry, a local filesystem directory, or an archive — across dozens of packaging ecosystems (apk, dpkg, RPM, Go, Python, Java, JavaScript, Ruby, Rust, PHP, .NET and more), in OCI, Docker and Singularity image formats. Output lands in CycloneDX, SPDX or Syft JSON, convertible between formats, and can be attached to images as signed in-toto attestations. On a bug-bounty engagement it is the inventory front end of the dependency-audit workflow: generate the SBOM once, then match it against vulnerability feeds with grype (its sibling in this folder) — the tech vault's package-managers methodology owns that chain's craft. It inventories and reports; it does not match CVEs, exercise code paths, or talk to running services.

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
syft ./my-project
```

Outcome: walks the local tree — language manifests, lockfiles, binaries — and prints the package table for everything it recognizes.

### Emit an SBOM for a scanner

Produce the artifact grype (and any CycloneDX/SPDX consumer) takes as input.

```
syft example/api:latest -o cyclonedx-json
```

Outcome: writes the CycloneDX SBOM to stdout. Route to files by suffixing `=<path>`, and request several formats in one run:

```
syft example/api:latest -o spdx-json=./spdx.json -o cyclonedx-json=./cdx.json
```

Outcome: both files written — the SPDX and CycloneDX views of the same inventory, reusable offline.

### Scan an image from a local container store

Audit images built locally with Podman/Buildah without a registry round-trip.

```
syft --from containers-storage localhost/myimage:latest
```

Outcome: reads the image straight from the local containers-storage store. Rootless stores must be read from inside the builder's user namespace: `podman unshare syft --from containers-storage localhost/myimage:latest`.

*No corpus evidence — derived from upstream documentation (anchore/syft README, flags verified against main at fetch time).*
