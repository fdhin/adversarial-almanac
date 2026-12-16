---
name: "kics"
categories:
  - code-audit
version: "v2.2.3"
homepage: "https://github.com/Checkmarx/kics"
origin: "aw-junaid"
recipe: "upstream"
packaged-by: [nixpkgs]
build-system: go
meta-checked: "2026-12-15"
github-repo: "Checkmarx/kics"
github-stars: 2764
github-pushed: "2026-12-15"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-15"
github-commits-year: 136
gh-activity-checked: "2026-12-15"
github-issues: 376
worth: 8.2
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-15"
license: Apache-2.0
---

# kics

> Checkmarx's open-source infrastructure-as-code scanner: static security, compliance and misconfiguration analysis of Terraform, Kubernetes, Dockerfiles, CloudFormation and a dozen more IaC formats, driven by an editable query set.

## What it's for

KICS (Keep Infrastructure as Code Secure, Checkmarx) statically scans infrastructure-as-code for security vulnerabilities, compliance issues and misconfigurations. Supported platforms include Terraform/OpenTofu, Kubernetes, Dockerfile and docker-compose, CloudFormation, Ansible, Helm, Azure ARM/Bicep/Blueprints, Google Deployment Manager, AWS CDK and SAM, OpenAPI, gRPC, Pulumi, Serverless Framework, Crossplane, Knative and GitHub Workflows. Detection runs on an extensible query set — every rule is a document you can read, edit, or extend. On a bounty engagement it is the pre-deployment audit for cloud-config surfaces: run it over a target's published IaC repos (or the CI configs they leak) to surface exposed-storage, permissive-IAM and insecure-default classes that the deployed cloud then inherits — the tech vault's aws/azure/gcp/kubernetes units own the environment-specific pivots. It reads files and reports findings; it never talks to a live cloud, and it does not prove a deployed resource is actually exposed.

## Typical use cases

### Scan an IaC project directory

Full query pass over a repository of templates.

```
kics scan -p ./terraform-project --report-formats json -o ./results
```

Outcome: walks the path, applies the query set to every supported file, and writes results.json to ./results — one record per finding with severity, query ID, file, line, and the offending snippet.

### Scan via Docker without installing

The official image, with the target directory mounted in.

```
docker run -t -v "$PWD":/path checkmarx/kics:latest scan -p /path -o "/path/"
```

Outcome: same scan against the mounted directory; result files land in the mounted folder. Image variants: `latest` is the small Wolfi base; `-alpine`, `-debian` and `-ubi8` tags when you need that package manager inside the container.

### Scan a single template

The one-file check of a template that caught your eye.

```
docker run -t -v "$PWD":/path checkmarx/kics:latest scan -p /path/main.tf -o "/path/"
```

Outcome: queries run against just that file — a fast verdict without the full-project pass.

*No corpus evidence — derived from upstream documentation (Checkmarx/kics README and docs/getting-started.md, flags verified against master at fetch time).*
