---
name: "cloud_enum"
categories:
  - blackarch-recon
version: "0.9.r0.g21af4f9"
homepage: "https://github.com/initstring/cloud_enum"
packaged-by: [blackarch]
blackarch-builddate: "2026-10-25"
meta-checked: "2026-11-09"
github-repo: "initstring/cloud_enum"
github-stars: 2159
github-pushed: "2026-10-04"
github-archived: false
github-issues: 0
github-match: "exact"
gh-checked: "2026-11-07"
worth: 5.7
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 3
gh-activity-checked: "2026-11-09"
---

# cloud_enum

> Keyword-driven enumeration of public cloud resources across AWS, Azure and Google Cloud.

## What it's for

cloud_enum takes keywords — company names, product names, domains — and checks the big three providers for resources named after them: AWS S3 buckets (open and protected) and awsapps endpoints (WorkMail, WorkDocs, Connect); Azure storage accounts, open blob containers, hosted databases, VMs and web apps; and GCP buckets, Firebase Realtime Databases, App Engine sites, Cloud Functions and Firebase apps. Keywords are mutated with a built-in fuzz list (`enum_tools/fuzz.txt`) or your own `-m` file; services needing a second brute-force round (Azure containers, GCP functions) use `-b` and are throttled by editable region lists in the source. The author has shifted maintenance toward Nuclei templates, but the tool remains packaged and functional.

## Typical use cases

### Enumerate a target by keywords

Check all three clouds for resources named after a company.

```
cloud_enum -k example -k example.com
```

Outcome: mutations of both keywords are tested against AWS, Azure and GCP; found resources print grouped by provider as the scan progresses (buckets, storage accounts, Firebase databases and so on).

### Drive from keyword and mutation files

Control the whole search surface yourself.

```
cloud_enum -kf keywords.txt -m mutations.txt -b brute.txt
```

Outcome: replaces the built-in defaults with your keyword list, first-level mutation list and second-level brute-force list — better results than the bundled fuzz strings for targeted engagements.

### Scoped, fast scan with a JSON log

Limit providers and record findings for tooling.

```
cloud_enum -k example --disable-azure -qs -l findings.txt -f json
```

Outcome: skips Azure checks and disables all mutations and second-level scans (`-qs`), then appends confirmed findings to findings.txt in JSON — a quick AWS/GCP-only pass suitable for scripting.

*No corpus evidence — derived from upstream documentation.*

## Supplement (2026-12-21) — project status and alternatives

*Additions-only — upstream state re-verified 2026-12-21; nothing above was rewritten. Commands verified against upstream initstring/cloud_enum.*

### Project status

The cloud_enum README's "Future of cloud_enum" section states that the author has not actively used the tool in some time and is migrating its functionality into Nuclei templates (nuclei-templates PR #6865). Bug-fix PRs are still reviewed on a best-effort basis, but no major changes are planned.

For new pipelines, prefer Nuclei cloud-resource templates or BBOT's bucket and cloud-enum modules (`-p cloud-enum`), both of which are actively maintained and cover the same provider surfaces. Bucket Stream (eth0izzle/bucket-stream), the CT-log-driven bucket-guessing tool, is explicitly unmaintained per its own README; its last functional commit was February 2020 (the sole change since was a 2025 README update marking it as such).

*Supplement sourced from the upstream cloud\_enum README (raw.githubusercontent.com/initstring/cloud\_enum/master/README.md) and the Bucket Stream repository (github.com/eth0izzle/bucket-stream, last functional commit 2020-02-03, "no longer maintained" notice added 2025-02-28). (model: claude-opus-4-6).*
