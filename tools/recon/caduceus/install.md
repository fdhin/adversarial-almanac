---
parent: caduceus
---

# Install — Caduceus

Caduceus requires Go and CGO (a C compiler). On Debian/Ubuntu, install gcc first:

```
sudo apt install gcc
```

Set `GOPATH` if not already configured:

```
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
```

Install with the Go toolchain (CGO must be enabled):

```
CGO_ENABLED=1 go install github.com/g0ldencybersec/Caduceus/cmd/caduceus@latest
```

Verify the install:

```
caduceus -h
```
