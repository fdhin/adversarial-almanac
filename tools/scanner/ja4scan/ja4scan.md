---
name: "ja4scan"
categories:
  - scanner
version: "v1.1.0"
homepage: "https://github.com/FoxIO-LLC/ja4"
origin: "github"
recipe: "upstream"
packaged-by: []
build-system: python
meta-checked: "2026-12-21"
github-repo: "FoxIO-LLC/ja4"
github-stars: 2217
github-pushed: "2026-12-17"
github-archived: false
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 154
gh-activity-checked: "2026-12-21"
worth: 6.0
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: "FoxIO License 1.1"
github-issues: 14
---

# ja4scan

> Active TLS and QUIC server fingerprint scanner from the JA4+ family, replacing JARM.

## What it's for

JA4Scan-TLS and JA4Scan-QUIC are the active server fingerprinting methods in FoxIO's JA4+ suite, designed to replace JARM (created by the same author, John Althouse, while at Salesforce). Where JARM sends crafted TLS ClientHellos and hashes the server responses into a single fingerprint, JA4Scan extends this to QUIC and produces richer JA4+-format fingerprints that can cluster hosts by TLS stack — useful for attributing unbranded IPs to the same infrastructure. The JA4+ methods (excluding JA4 TLS client fingerprinting, which is BSD 3-Clause) are licensed under the FoxIO License 1.1: free for personal, academic, testing, and internal business use, but any use that directly or indirectly monetises the software — including hosted/managed services — requires a commercial licence from FoxIO. At the time of writing (2026-12-21), no standalone `ja4scan` CLI binary was found in public FoxIO repositories; JA4Scan-TLS and JA4Scan-QUIC are listed in the JA4+ methods table but their code was not located — check the upstream repo for current availability. The sibling tool `ja4tscan` (FoxIO-LLC/ja4tscan) covers active TCP fingerprinting via a Zmap probe module.

## Typical use cases

No CLI ships for JA4Scan-TLS / JA4Scan-QUIC in the public FoxIO
repositories (verified 2026-12-21: the FoxIO-LLC org lists no ja4scan
repo, and the `ja4` repo carries only the Wireshark/Zeek JA4 plugin
code, `technical_details`, and `ja4plus-mapping.csv`). The methods are
defined in the JA4+ suite and named in that mapping file, but no
scanner code is linked. Until FoxIO publishes the scanner:

- Treat `JA4Scan-TLS` and `JA4Scan-QUIC` as fingerprint NAMES to match
  in log/output of tooling that adopts the methods, not as a command
  you can run today.
- For active probing you can actually run, the sibling repo
  `FoxIO-LLC/ja4tscan` ships an active TCP fingerprint probe (Zmap
  module) under the same licence terms.
- For passive JA4 (client-side TLS fingerprints), the `ja4` repo's
  Wireshark plugin and `ja4-zeek-scripts` are the shipping surfaces.

Check the upstream repo for current availability before planning a
pipeline around JA4Scan output.

*No corpus evidence — upstream-only. Rewritten from the owner's 2026-12 research report; method/licence facts verified against upstream FoxIO-LLC/ja4 (org listing, repo contents, LICENSE, ja4plus-mapping.csv) on 2026-12-21. No CLI exists to verify commands against — the note is description-only by design.*
