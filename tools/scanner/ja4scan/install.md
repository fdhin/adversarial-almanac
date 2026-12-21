---
tool: "ja4scan"
build-system: "python"
upstream: "https://github.com/FoxIO-LLC/ja4"
recipe: "upstream"
version: "v1.1.0"
license: "FoxIO License 1.1"
---

# Installing ja4scan

> Active TLS and QUIC server fingerprint scanner from the JA4+ family.

Source: upstream [`FoxIO-LLC/ja4`](https://github.com/FoxIO-LLC/ja4).

## From source

```bash
git clone https://github.com/FoxIO-LLC/ja4.git
cd ja4
```

Check the repository for current installation instructions — the JA4Scan component was not located as a standalone CLI at the time of writing (2026-12-21).

## Related: JA4+ Wireshark and Zeek plugins

The JA4+ repository includes Wireshark and Zeek plugins for passive JA4+ fingerprinting (including JA4S server fingerprints). See [releases](https://github.com/FoxIO-LLC/ja4/releases) for plugin downloads.

## Related: ja4tscan (TCP fingerprinting)

The sibling tool [`FoxIO-LLC/ja4tscan`](https://github.com/FoxIO-LLC/ja4tscan) provides active TCP server fingerprinting via a Zmap probe module with a Python wrapper.

## Licence caveat

The FoxIO License 1.1 permits personal, academic, testing, and internal business use. Any use that directly or indirectly monetises the software — including hosted/managed services — requires a commercial licence from FoxIO.

Backlinks: [[scanner]] · [[ja4scan]]
