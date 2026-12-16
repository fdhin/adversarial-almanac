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

> Checkmarx's open-source infrastructure-as-code scanner: reads Terraform, Kubernetes, Dockerfiles, CloudFormation and a dozen more IaC formats on disk and flags insecure defaults, misconfigurations and compliance gaps against an editable query set — static analysis of what the config *says*, never a probe of what the cloud *runs*.

## What it's for

KICS (Keep Infrastructure as Code Secure, Checkmarx) statically scans infrastructure-as-code for security vulnerabilities, compliance issues and misconfigurations. The `--type` platforms it parses are Terraform (and OpenTofu), Kubernetes, Dockerfile, DockerCompose, CloudFormation, Ansible, AzureResourceManager (ARM/Bicep), GoogleDeploymentManager, Crossplane, Pulumi, ServerlessFW, Knative, OpenAPI, GRPC, Buildah and CICD (GitHub Workflows); Helm charts are scanned by rendering to Kubernetes manifests. Detection runs on an extensible query set written in Rego — every rule is a document you can read, edit, or add to, and the whole default set ships under `./assets/queries`. On a bounty engagement it is the pre-deployment audit for cloud-config surfaces: run it over a target's published IaC repos (or the CI configs they leak) to surface exposed-storage, permissive-IAM and insecure-default classes that the deployed cloud then inherits — the tech vault's aws/azure/gcp/kubernetes units own the environment-specific pivots.

What it is **not**: KICS never talks to a cloud API, never authenticates to a provider, never looks at a running resource. It reads text files and matches query patterns. A hit means "this template, if applied unchanged, would create a resource with this property" — it does not prove the template was ever deployed, that it was deployed without override, or that the resulting resource is reachable. Turning a KICS finding into a report is entirely about supplying that deployment context; KICS supplies the lead.

## Typical use cases

### Scan an IaC project directory

Full query pass over a repository of templates, JSON on disk for later slicing.

```
kics scan -p ./terraform-project --report-formats json -o ./results
```

Outcome: walks the path, applies the query set to every supported file, and writes `results.json` (base name set by `--output-name`, default `results`) to `./results` — one record per finding with severity, query ID, file, line, and the offending key. Exit status encodes the top severity seen (see recipes).

### Scan via Docker without installing

The official image, with the target directory mounted in.

```
docker run -t -v "$PWD":/path checkmarx/kics:latest scan -p /path -o "/path/"
```

Outcome: same scan against the mounted directory; result files land in the mounted folder. Since v1.3.0 the image does not scan by default — you must pass the `scan` subcommand explicitly. Image variants: `latest` is the small Wolfi base; `-alpine`, `-debian` and `-ubi8` tags when you need that package manager inside the container.

### Scan a single template

The one-file check of a template that caught your eye.

```
docker run -t -v "$PWD":/path checkmarx/kics:latest scan -p /path/main.tf -o "/path/"
```

Outcome: queries run against just that file — a fast verdict without the full-project pass.

*No corpus evidence — derived from upstream documentation (Checkmarx/kics README and docs.kics.io; flags verified against the current CLI reference at fetch time).*

## Bug bounty workflow with KICS

The single most important fact about KICS on an authorized program: **it audits the blueprint, not the building.** It reads infrastructure-as-code and asks "does any query pattern match an insecure property in this file?" It never queries the provider, never checks whether the template was applied, and never confirms the resource exists or is reachable. That has three consequences that shape the whole workflow:

1. **A KICS hit is a config assertion, not a live exposure.** "This `aws_s3_bucket` template has no `block_public_acls`" is a statement about a *file*, not about a deployed bucket. The repo may be a disused example, the module may be overridden at apply time by a variable or a wrapper, the resource may sit behind an SCP or an org policy that KICS cannot see. Triagers close raw IaC scanner output as *theoretical*; the payout comes from the one hit you tie to a resource that is actually deployed and actually exposed.
2. **KICS generates zero network traffic against the target.** The only I/O is reading files you already have — a cloned repo, a downloaded CI config, a release archive. The scope risk is not traffic volume; it is *which files you cloned and whether you are authorized to act on what they reveal.* Pulling a target's public IaC repo is ordinary; using a leaked internal template, or pivoting a discovered credential, is not.
3. **Results are only as good as the query set and the input completeness.** The default queries miss what no rule covers; a Terraform file that references variables or modules KICS cannot resolve is scanned partially (watch `files_failed_to_scan` / `queries_failed_to_execute` in the JSON). A clean scan of an incomplete tree is not a clean bill.

### Phase 0 — Scope the repositories before you scan them

KICS scans *files*, so the scope question is "which IaC belongs to this program and am I authorized to act on it?" On a bug-bounty program that usually means: public IaC repositories the target publishes (their GitHub/GitLab org — `terraform/`, `k8s/`, `helm/`, `.github/workflows/`), IaC embedded in a product repo, deployment manifests shipped in a release archive, and CI/CD workflow files that reveal pipeline secrets handling. A fork of someone else's module, or a public example repo the target merely references, is not automatically in scope — and a *leaked* private template is a different authorization question entirely.

```bash
# in-scope repos to clone and audit, as a reminder list
printf '%s\n' \
  'https://github.com/example/infra-terraform' \
  'https://github.com/example/k8s-manifests' > repos.txt
```

### Phase 1 — Broad scan, machine-readable, nothing excluded yet

Scan the full in-scope tree into JSON so later passes filter without re-scanning. Do a complete first pass — no query exclusions — so you see the whole surface including the noise:

```bash
kics scan -p ./infra-terraform --report-formats json -o ./out --output-name infra
#   -> ./out/infra.json: full result set. Check severity_counters and
#      files_failed_to_scan before trusting completeness.
```

`--report-formats json` captures the full structured result (`severity_counters`, per-query `query_id`/`query_name`/`category`/`cwe`, per-file `file_name`/`line`/`search_key`/`issue_type`) that the terminal view truncates to a few preview lines — this is your corpus for Phase 2. Add `sarif` or `html` alongside it for a report-ready artifact: `--report-formats json,sarif,html`.

### Phase 2 — Triage by value (still no cloud interaction)

A real IaC repo yields dozens to hundreds of findings, most of them INFO/LOW best-practice nits. Cut to what pays before you spend a minute on deployment context. Slice the JSON for the exposure classes that matter:

```bash
# Critical/high only, grouped by query, with file:line
jq -r '.queries[]
  | select(.severity=="CRITICAL" or .severity=="HIGH")
  | . as $q | .files[]
  | [$q.severity, $q.query_name, (.file_name+":"+(.line|tostring))] | @tsv' \
  ./out/infra.json | sort -u
```

The severity ladder KICS uses is CRITICAL, HIGH, MEDIUM, LOW, INFO (plus TRACE). Lead with the classes that become real exposure when deployed: public storage (S3/GCS/blob with public ACL or policy), `0.0.0.0/0` ingress on sensitive ports, wildcard IAM (`Action: "*"` / `Resource: "*"`), unencrypted data stores, hardcoded secrets in templates, and disabled logging/audit. Re-run a focused scan with just those query IDs to drop the rest:

```bash
kics scan -p ./infra-terraform -i <queryID1>,<queryID2> --report-formats json -o ./out
#   -> -i/--include-queries runs ONLY those queries. Mutually exclusive with the
#      --exclude-* flags. Get IDs from the query_id field of the Phase-1 JSON.
```

### Phase 3 — Supply the deployment context (the step that makes it a report)

This is where a KICS finding becomes a vulnerability or stays noise, and it is work KICS cannot do for you. For each surviving high-value hit, establish:

- **Is this template actually deployed?** A finding in a repo that maps to a live, in-scope resource is a report; a finding in an `examples/` folder or a dead module is not. Tie the resource to something you can observe within scope (a known bucket name, a published endpoint, a service the program lists).
- **Is the insecure property present after apply?** Terraform variables, `tfvars`, module wrappers and CI overrides can change the applied value. KICS reads one file's literal; the pipeline may set it differently. Trace the variable to its default and any override.
- **Does the insecure property create *reachable* exposure?** A public-ACL bucket behind an org-wide "block public access" account setting is not exposed. A `0.0.0.0/0` security-group rule on a subnet with no public route is not reachable. The tech vault's cloud units own these pivots — KICS points, they confirm.

A finding that survives all three — deployed, un-overridden, reachable — graduates from "scanner output" to "candidate finding."

### Phase 4 — Audit the CI/CD workflow surface

The CICD platform type scans GitHub Actions workflow files, a surface many hunters skip. Point KICS at `.github/workflows` for pipeline-specific classes — unpinned third-party actions (`uses: foo/bar@main` instead of a commit SHA), secrets echoed into logs, `pull_request_target` with checkout of untrusted code, over-broad `permissions`:

```bash
kics scan -p ./repo/.github/workflows -t CICD --report-formats json -o ./out
#   -> -t/--type restricts parsing to the CICD platform; faster and less noisy
#      than letting KICS auto-detect across a whole repo.
```

These findings are closer to directly actionable than most cloud-config hits: a workflow that runs attacker-influenced code with repo secrets is a concrete supply-chain path, not a "if-deployed" inference.

### Phase 5 — Extend the query set for the target's own patterns

The default queries are generic. If a target uses a specific module, naming convention, or internal control you can express as a rule, a custom query finds every instance across their repos at once. A custom query is three files under a queries tree — `metadata.json` (`id` UUID, `queryName`, `severity`, `category`, `platform`, `cwe`, `riskScore`, `descriptionText`), `query.rego` (Rego, package `Cx`), and a `test/` folder with positive/negative fixtures plus `positive_expected_result.json` — pointed at with `-q`:

```bash
kics scan -p ./infra-terraform -q ./my-queries --report-formats json -o ./out
#   -> -q/--queries-path replaces the default ./assets/queries with your tree.
#      Point it at a directory that also contains the defaults if you want both.
```

This is where a hunter who understands the target's conventions pulls ahead of the one running stock KICS once.

## Where the money is with kics

KICS's job is read-and-match on config files; the payouts come from the small fraction of findings you tie to a *deployed, reachable* resource. Priorities, with the KICS capability that reaches each class and the realistic dupe risk (public IaC repos are heavily auto-scanned, so obvious critical misconfigs in popular repos dupe fast — your edge is deployment proof and the surfaces others skip):

| Priority | Finding class | KICS capability that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Public storage (S3/GCS/blob) in deployed IaC | storage/ACL queries, `--include-queries` | High–Critical | Medium — many flag it, few prove it's live |
| 2 | Hardcoded secret / key in a template | secrets queries (on by default) | High–Critical | Medium — depends on validity + scope |
| 3 | CI/CD workflow supply-chain hole | `-t CICD`, GitHub Workflows queries | High | Low — few scan `.github/workflows` |
| 4 | Wildcard IAM / over-broad policy in live infra | IAM/access-control queries | High | Medium |
| 5 | `0.0.0.0/0` ingress on a sensitive port | networking/firewall queries | Medium–High | High — the most-automated class |
| 6 | Target-specific misconfig via custom query | `-q` custom Rego query | Varies | Low — nobody else wrote the rule |
| 7 | Missing encryption / logging / audit | insecure-defaults queries | Low–Medium | High |
| 8 | Pure config inventory feeding manual review | `-o json`, `--bom` | Info (enabler) | — |

The rows with the best risk/reward are #3 and #6: the **CI/CD workflow** surface is under-scanned and its findings are often directly exploitable supply-chain paths, not if-deployed inferences; and a **custom query** encoding the target's own naming/module conventions finds instances the stock query set never had a rule for. #1, #2 and #5 pay well per finding but dupe fast — win them on deployment proof, not on being first to run the scanner.

## Command recipes

Each block pairs a command with what you should see and the setting that keeps it program-safe. Flags verified against the KICS CLI reference at docs.kics.io/latest/commands/.

```bash
# Full project scan to a machine-readable corpus — zero network, reads files only
kics scan -p ./infra -o ./out --output-name infra --report-formats json
#   -> ./out/infra.json. Top-level severity_counters {CRITICAL,HIGH,MEDIUM,LOW,
#      INFO,TRACE}, queries[] with query_id/severity/category, files[] with
#      file_name/line/search_key. --path (-p) is repeatable/comma-separated.
```

```bash
# Multiple report formats in one pass — JSON to slice, HTML/SARIF to attach
kics scan -p ./infra -o ./out --report-formats json,sarif,html
#   -> three files in ./out. Formats: all, asff, codeclimate, csv, cyclonedx,
#      glsast, html, json (default), junit, pdf, sarif, sonarqube.
```

```bash
# Restrict to one platform — faster, far less noise than auto-detect
kics scan -p ./repo -t Terraform -o ./out
#   -> -t/--type parses only Terraform. Values include Ansible, CloudFormation,
#      DockerCompose, Dockerfile, Kubernetes, CICD, OpenAPI, Pulumi, ServerlessFW,
#      AzureResourceManager, GoogleDeploymentManager, Crossplane, Knative, GRPC,
#      Buildah. --exclude-type is the inverse (cannot be combined with --type).
```

```bash
# Run only the queries that pay — IDs come from the Phase-1 JSON
kics scan -p ./infra -i <id1>,<id2> -o ./out --report-formats json
#   -> -i/--include-queries runs ONLY those query IDs. Mutually exclusive with
#      every --exclude-* flag. Use to turn a 300-finding dump into the 5 you care about.
```

```bash
# Drop known-irrelevant noise by category or path
kics scan -p ./infra --exclude-categories "Best Practices" -e "**/examples/**" -o ./out
#   -> --exclude-categories drops whole categories; -e/--exclude-paths takes globs
#      (repeatable/comma-separated). Cannot be combined with --include-queries.
```

```bash
# Suppress a specific false-positive result without hiding the whole query
kics scan -p ./infra -x <similarity_id> -o ./out
#   -> -x/--exclude-results drops one result by its similarity_id (the per-file
#      similarity_id field in the JSON) — surgical, keeps the rule live elsewhere.
```

```bash
# Gate a pipeline / triage pass on severity — control the exit code
kics scan -p ./infra --fail-on critical,high --ci -o ./out
#   -> non-zero exit only if a CRITICAL or HIGH result exists. --fail-on accepts
#      critical,high,medium,low,info (default: all five). --ci trims CLI output to
#      log lines. Default exit codes: 0 none, 20 INFO, 30 LOW, 40 MEDIUM, 50 HIGH,
#      60 CRITICAL, 126 engine error, 130 interrupt.
```

```bash
# Ignore the severity exit code when you only want the report artifact
kics scan -p ./infra --report-formats json -o ./out --ignore-on-exit results
#   -> --ignore-on-exit {all,results,errors,none} (default none). 'results' makes
#      KICS exit 0 on findings; only an engine error then returns non-zero.
```

```bash
# Audit the CI/CD surface specifically — the under-scanned win
kics scan -p ./repo/.github/workflows -t CICD -o ./out --report-formats json
#   -> GitHub Workflows queries: unpinned actions, secret leakage, broad permissions.
```

```bash
# Custom queries for the target's own patterns
kics scan -p ./infra -q ./my-queries -o ./out --report-formats json
#   -> -q/--queries-path swaps in your Rego tree (metadata.json + query.rego +
#      test/). -b/--libraries-path adds custom Rego libraries (<platform>.rego).
```

```bash
# Add a bill of materials to the output — inventory of every resource parsed
kics scan -p ./infra --bom -o ./out --report-formats json
#   -> -m/--bom appends parsed-resource inventory (total_bom_resources in JSON).
#      Useful as a manual-review map even where no query fired.
```

## Pitfalls, noise and scope discipline

KICS almost never gets a hunter *banned* — it touches no target system — but it is a reliable way to file reports that get closed. The failure modes:

- **Reporting raw scanner output as a vulnerability.** The classic rejection: "this Terraform file sets a public S3 ACL" with no evidence the file is deployed, un-overridden, or reachable. Triagers close these as theoretical/informational. KICS proves a *property in a file*, never a *live exposure* — always attach deployment context (Phase 3).
- **Scanning an incomplete tree.** Terraform that references unresolved variables or external modules scans partially; a Dockerfile `FROM` an unanalyzed base hides its packages. Check `files_failed_to_scan`, `queries_failed_to_execute` and `lines_ignored` in the JSON before calling a scan clean — a clean result on a half-parsed repo means "I checked part of it."
- **`examples/` and test fixtures.** Repos are full of deliberately-insecure example templates and query test fixtures. A critical finding in `examples/`, `test/`, or a `*.tftest` file is almost always a decoy; exclude those paths (`-e "**/examples/**"`) before triage.
- **Overridden-at-apply false positives.** The literal value KICS reads may be replaced by a variable default, a `tfvars` file, a wrapper module, or a CI step. Trace the value to what actually gets applied before reporting an IaC misconfig as live.
- **Account/org controls KICS cannot see.** A public-ACL bucket under an account with "block public access" on, or a wide security group on a subnet with no public route, is not exposed. KICS has no view of the deployed guardrails — the cloud-specific tech units establish reachability.
- **Severity label ≠ real risk.** KICS severity is a per-query property set by the rule author, not a judgment about *this* deployment. A HIGH in a dev-only module matters less than a MEDIUM on a production ingress. Prioritize by *where the resource runs and whether it is reachable*, not by the label alone.
- **Scope of what you cloned.** KICS makes no traffic, but acting on a *leaked* private template, or pivoting a secret it surfaces, is a separate authorization question. Scan only repositories the program owns or that you are explicitly authorized to analyze, and treat any credential it finds as reportable, not usable.

## Reporting evidence

KICS is a config-audit enabler, so what goes in the report is the *validated, deployed, reachable* misconfiguration KICS led you to — plus a reproducible trail from file to proof:

- **The exact KICS invocation and target**, including the repo (and commit SHA), the `-p` path, `-t` platform, and any `--include-queries`/`--exclude-*` flags, so the triager reproduces the finding against the same tree.
- **The specific result**, from the JSON: `query_id`, `query_name`, `severity`, `category`, and the per-file `file_name`, `line`, `search_key` and `issue_type` — this pins the finding to an exact line and rule, pre-empting "which config did you mean?".
- **The KICS version** (`kics_version` in the JSON header), since the query set evolves and a rule may be new or changed between releases.
- **The deployment proof** — the evidence that this template is applied, un-overridden, and the resulting resource is reachable: a resolved variable trace, a mapping from module to a known in-scope resource, and an observation (within scope) that the exposure is real. This is what converts a config assertion into a valid finding; without it the report is informational.
- **Scope statement:** note that KICS generated no traffic against the target (it read files only) and that all deployment confirmation stayed within the program's stated scope — pre-empts the "what did you touch" question.
- **Remediation is in the finding:** cite the query's expected vs. actual value (`expected_value` / `actual_value` in the JSON) so the report ships with the concrete fix.

## References

- KICS (Checkmarx/kics) — official repository and README — https://github.com/Checkmarx/kics
- KICS documentation home — https://docs.kics.io/latest/
- KICS commands & CLI options (all `scan` flags, `--fail-on`, `--report-formats`, `--type`) — https://docs.kics.io/latest/commands/
- KICS results format & exit status codes (JSON fields, severity, exit codes) — https://docs.kics.io/latest/results/
- KICS creating custom queries (metadata.json, query.rego, test layout) — https://docs.kics.io/latest/creating-queries/
- KICS supported platforms & queries catalogue — https://docs.kics.io/latest/queries/all-queries/
- KICS on Docker Hub (image variants, `scan` subcommand change) — https://hub.docker.com/r/checkmarx/kics

*Research supplement grounded in the Checkmarx/kics README and the command, results and query-authoring references at https://docs.kics.io/latest/ (flags verified against the current CLI reference, which wins over the README on any disagreement; fetched 2026-12-15) (model: claude-opus-4-8).*
