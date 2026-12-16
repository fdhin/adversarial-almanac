---
tool: "syft"
build-system: "go"
upstream: "https://github.com/anchore/syft"
recipe: "upstream"
version: "v1.57.2"
license: "Apache-2.0"
---

# Installing syft

> SBOM generation for container images and filesystems.

Source: aw-junaid sweep (owner-gated admission); upstream [`anchore/syft`](https://github.com/anchore/syft).

## Prebuilt / releases

The vendor install script (Linux/macOS):

```bash
curl -sSfL https://get.anchore.io/syft | sudo sh -s -- -b /usr/local/bin
```

Release binaries for all platforms: [upstream releases](https://github.com/anchore/syft/releases) (current line v1.57.x). Homebrew (`brew install syft`), Docker (`anchore/syft`), Scoop/Chocolatey (Windows) and Nix are documented in the [installation docs](https://oss.anchore.com/docs/installation/syft/).

## Distro packages

Packaged by Arch (extra) and nixpkgs:

```bash
pacman -S syft          # Arch
nix-shell -p syft       # nixpkgs
```

## Build from source

```bash
git clone https://github.com/anchore/syft.git
cd syft
go build -o ./syft .
```

Note: the `--from containers-storage` support needs the `containers_image_openpgp,exclude_graphdriver_btrfs` build tags when building from source (the release binaries ship it).
