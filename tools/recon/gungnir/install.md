---
parent: gungnir
---

# Install — gungnir

Install with the Go toolchain:

```
go install github.com/g0ldencybersec/gungnir/cmd/gungnir@latest
```

Verify the install:

```
gungnir -h
```

Create a root-domain file for filtering (one apex per line):

```
echo "example.com" > roots.txt
```
