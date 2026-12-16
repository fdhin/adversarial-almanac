---
tool: "kics"
build-system: "go"
upstream: "https://github.com/Checkmarx/kics"
recipe: "upstream"
version: "v2.2.3"
license: "Apache-2.0"
---

# Installing kics

> Keep Infrastructure as Code Secure — static IaC scanning (Terraform, Kubernetes, Dockerfile, CloudFormation, and more).

Source: aw-junaid sweep (owner-gated admission); upstream [`Checkmarx/kics`](https://github.com/Checkmarx/kics).

## Prebuilt / releases

Official Docker image (recommended path):

```bash
docker pull checkmarx/kics:latest
```

Variants: `checkmarx/kics:alpine`, `:debian`, `:ubi8` when the scan needs that package manager in the container; versioned tags `v{VERSION}` available. Binaries per platform ship in [upstream releases](https://github.com/Checkmarx/kics/releases) (current line v2.2.x).

## Distro packages

Packaged by nixpkgs:

```bash
nix-shell -p kics
```

## Build from source

```bash
git clone https://github.com/Checkmarx/kics.git
cd kics
go mod vendor
go build -o ./bin/kics cmd/console/main.go
```

Requires Go 1.22+ (docs floor is 1.16, 1.22 recommended).
