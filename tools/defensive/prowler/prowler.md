---
name: "prowler"
categories:
  - blackarch-defensive
version: "9309.669df91ac9"
homepage: "https://github.com/prowler-cloud/prowler"
packaged-by: [blackarch, nixpkgs]
blackarch-builddate: "2026-10-31"
build-system: scripts
license: Apache
meta-checked: "2026-11-09"
github-repo: "prowler-cloud/prowler"
github-stars: 15200
github-pushed: "2026-11-09"
github-archived: false
github-issues: 487
github-match: "exact"
gh-checked: "2026-11-09"
worth: 8.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
last-refresh: "2026-12-03"
github-commits-year: 2309
gh-activity-checked: "2026-11-09"
---

# prowler

> Open-source cloud security platform whose CLI audits accounts across AWS, Azure, GCP, Kubernetes and more.

## What it's for

Prowler runs thousands of ready-made configuration and security checks — 662 across 86 AWS services in the current release, with smaller sets for Azure, GCP, Kubernetes, GitHub, M365 and a dozen other providers — and maps findings to 50+ compliance frameworks (CIS, NIST, PCI-DSS, GDPR, ISO 27001, MITRE ATT&CK, and others) with severity scoring and remediation guidance. The current CLI is Python (`prowler <provider>`, installable from PyPI, Python 3.10–3.12); the pre-3.0 bash implementation no longer exists upstream. Note the historical naming: the upstream repo moved from the alfresco fork location to prowler-cloud/prowler, and older distro packages that launch a top-level `prowler` bash script predate that rewrite and cannot run current sources.

## Typical use cases

### Audit an AWS account

Run the full check catalogue against the account your credentials point to.

```
prowler aws
```

Outcome: Executes the AWS check set, printing per-check PASS/FAIL findings grouped by service and writing the result files for later review; the account used is whatever the standard AWS credential chain resolves to.

### Discover what can be scanned

Enumerate checks, services, or frameworks before committing to a scan.

```
prowler aws --list-checks
```

Outcome: Prints every AWS check identifier available in this version; `--list-services`, `--list-compliance`, and `--list-categories` enumerate the other dimensions the same way.

### Focus on the worst findings

Cut the report down to what needs triage first.

```
prowler aws --severity critical high
```

Outcome: The scan runs as usual but only critical- and high-severity findings are reported, giving the short list to work through before broader cleanup.

### Audit a non-AWS cloud

Apply the same workflow to another provider.

```
prowler azure
```

Outcome: Audits the Azure subscriptions your `az` login can reach, with findings in the same format as AWS scans; `gcp`, `kubernetes`, `github`, `m365` and the other supported providers work identically as the positional argument.

### Browse results in the local dashboard

Turn scan output into an interactive view.

```
prowler dashboard
```

Outcome: Starts the local dashboard web UI so completed scans can be explored and filtered in the browser instead of reading raw output files.

*No corpus evidence — derived from upstream documentation.*

## Bug bounty workflow with prowler

The single most important fact about Prowler on an engagement: **it is a credential-based tool, not an external scanner.** Prowler authenticates to the cloud provider's own control-plane APIs (STS/IAM, ARM, Resource Manager, the Kubernetes API) with credentials *you supply*, then reads configuration metadata. It does not touch the target's data-plane endpoints, does not send a single packet at the application, and cannot be run blind from the outside. That has three consequences that shape the whole workflow:

1. **The credential *is* the authorization boundary.** Prowler scans exactly the account(s) the loaded credential can see — nothing more. On a bounty/engagement you run it only where you have been given access: your own org's accounts, a client-provided read-only audit role, or a program that explicitly grants a scoped IAM role for cloud-config review. There is no external-recon mode. Running it against an account you were not given credentials for is not possible and not the point.
2. **Every finding is a configuration fact, read from the provider's API.** A FAIL is not a probe result that might be stale — it is the current state of the resource as the control plane reports it (a bucket policy that allows `*`, a security group open to `0.0.0.0/0`, a user without MFA). This makes Prowler output high-signal and directly reportable, but it also means the finding's severity depends on *context the API doesn't know* (is that "public" bucket actually serving a static marketing site on purpose?). Triage is yours.
3. **Prowler's own calls can throttle, and some checks can touch secrets.** Thousands of `Describe*`/`List*`/`Get*` calls against a large account will hit provider API rate limits — a self-inflicted slowdown, and on a shared account something the client's own tooling may notice. Use the AWS retry/timeout knobs rather than hammering. Separately, a couple of opt-in features make *outbound* calls using discovered data (`--scan-secrets-validate` tests found secrets against provider APIs; `--shodan` queries a third party with the account's public IPs) — never enable those without explicit authorization.

### Phase 0 — Scope the run before you launch it

Decide which account(s), which provider, and which credential *before* you type `prowler`. The read-only managed policy Prowler needs on AWS is `arn:aws:iam::aws:policy/SecurityAudit` plus a small supplement; the engagement should tell you which role to assume. Confirm the identity first so you never scan the wrong account:

```bash
aws sts get-caller-identity          # prove which account/identity the creds resolve to
prowler aws --list-checks | head     # confirm the CLI runs and sees the provider
```

For a client-provided cross-account audit role, assume it explicitly rather than baking keys into the environment:

```bash
prowler aws -R arn:aws:iam::111122223333:role/ProwlerAuditRole \
            --role-session-name ProwlerAssessmentSession -T 3600 -I <external-id>
```

`-R/--role` assumes the ARN; `-I/--external-id` supplies the external ID the trust policy requires; `-T/--session-duration` (900–43200s) bounds the session. `-I`, `-T`, and a non-default `--role-session-name` all require `-R`.

### Phase 1 — Broad, read-only baseline sweep

Run the full catalogue once to get the lay of the land, writing machine-readable output you can post-process:

```bash
prowler aws -M csv json-ocsf html -o ./prowler-out -F baseline-$(date +%Y%m%d)
```

`-M/--output-formats` takes any of `csv json-asff json-ocsf html sarif` (default `csv json-ocsf html`); `-o/--output-directory` (default `./output`) and `-F/--output-filename` (extension-less) name the artifacts. The HTML report is the shareable overview; the CSV and JSON-OCSF are what you grep and diff. This single pass is read-only and safe to run first on any provider: `aws`, `azure`, `gcp`, `kubernetes`, `github`, `m365`, and the rest take the same flags as the positional argument.

### Phase 2 — Normalize and scope-filter the findings

The baseline is large. Cut it to what matters without re-scanning. Filter at the source where you can, and grep the CSV where you can't:

```bash
# re-report only actionable FAILs at the severities you triage first
prowler aws --status FAIL --severity critical high -M csv -o ./prowler-out

# bound a huge account to the regions/services actually in scope
prowler aws -f us-east-1 eu-west-1 -s s3 iam ec2 rds -M csv -o ./prowler-out
```

`--status` takes `PASS FAIL MANUAL MUTED`; `--severity` takes `critical high medium low informational`; `-f/--region` and `-s/--service` bound the run. Scope-filtering here matters because a cloud account routinely holds resources outside the engagement's remit (a shared-services account, a sandbox sub-account surfaced via Organizations) — report only what you were asked to assess.

### Phase 3 — Triage by value (the control-plane findings that pay)

Mine the FAIL set for the classes that convert cleanly into findings. Target specific services rather than re-reading the whole report:

```bash
# public exposure: open buckets, public snapshots, world-open security groups
prowler aws -s s3 ec2 rds --status FAIL --severity critical high -M csv -o ./out

# identity weaknesses: no-MFA users, wildcard policies, stale keys, root usage
prowler aws -s iam --status FAIL -M csv -o ./out

# secrets at rest in config: unencrypted stores, plaintext in launch data
prowler aws -s secretsmanager kms ec2 --status FAIL -M csv -o ./out
```

Then narrow a confirmed concern to one check for a clean, reproducible PoC artifact:

```bash
prowler aws -c s3_bucket_public_access --status FAIL -M csv json-ocsf -o ./out
```

`-c/--check` runs a single check by its identifier (`--list-checks` enumerates them); `--compliance cis_3.0_aws` instead pivots the same account against a named framework when the program asks for a standards gap rather than raw misconfigurations.

### Phase 4 — Confirm each finding out-of-band

A Prowler FAIL is a lead you must corroborate before reporting, because the severity depends on intent and reachability the control plane can't see. Confirm with a second, independent read — a targeted provider-API call or a (authorized) data-plane check — and capture it:

```bash
# Prowler says this bucket allows public read — corroborate with the live policy
aws s3api get-bucket-policy --bucket example-assets --output text
aws s3api get-public-access-block --bucket example-assets
```

This converts "Prowler flagged it" into "here is the resource's actual policy today," which is the evidence a report needs. Keep these confirmations within the credentials and scope you were granted.

### Phase 5 — Suppress accepted risk with a mutelist, don't delete it

As triage proceeds, some FAILs are known-and-accepted (the intentionally-public marketing bucket). Mute them so the signal stays clean, rather than silently dropping them — muted findings still appear, tagged `MUTED`:

```yaml
# mutelist.yaml
Mutelist:
  Accounts:
    "*":
      Checks:
        s3_bucket_public_access:
          Regions: ["*"]
          Resources: ["example-marketing-assets"]
          Tags: []
```

```bash
prowler aws -w mutelist.yaml --status FAIL -M csv -o ./out
```

`-w/--mutelist-file` takes the YAML path (on AWS it can also read the policy from a DynamoDB table, Lambda ARN, or S3 URI). This keeps the "accepted risk" decisions auditable in the deliverable.

### Phase 6 — Diff snapshots across time or remediation

Prowler output is a point-in-time posture; two runs diffed show what changed — remediation progress, drift, or newly-shipped misconfigurations (fresh, least-reviewed infra). Keep the timestamped CSVs and diff the finding IDs:

```bash
prowler aws --status FAIL -M csv -o ./out -F week1
# ... remediation window / redeploy ...
prowler aws --status FAIL -M csv -o ./out -F week2
comm -13 <(cut -d';' -f<check_id_col> out/week1.csv | sort -u) \
         <(cut -d';' -f<check_id_col> out/week2.csv | sort -u) > newly-failing.txt
```

New rows are findings that appeared since the baseline — a cheap early-warning feed for an account you reassess, and the proof-of-remediation artifact when FAILs *disappear* between runs.

## Where the money is with prowler

Prowler's job is posture assessment; the payouts come from the misconfigurations it surfaces that have real, demonstrable impact. Priorities, with the Prowler feature that reaches each class and the realistic triage note (cloud-config findings are heavily automated across hunters, so "scanner said public" dupes fast — your edge is proving reachable impact, not just citing the FAIL):

| Priority | Finding class | Prowler feature that reaches it | Typical severity | Triage note |
|---|---|---|---|---|
| 1 | Public data stores (S3/blob/bucket, snapshots, RDS) exposing real data | `-s s3 rds ec2 --status FAIL --severity critical` | Critical | Must prove the data is sensitive + reachable, not an intentional static site |
| 2 | Over-permissive IAM (wildcard `Action`/`Resource`, privilege-escalation paths) | `-s iam --status FAIL` | High–Critical | Demonstrate the escalation path, not just the policy text |
| 3 | Exposed secrets / unencrypted secret stores | `-s secretsmanager kms`, `--scan-secrets-validate` (authorized only) | High–Critical | Validate only against the in-scope account; redact in report |
| 4 | Management-plane exposure (public RDP/SSH/DB ports `0.0.0.0/0`) | `-s ec2 --check *security_group*` | High | Pair with the open security group + a reachability note |
| 5 | Missing MFA on privileged/root identities | `-s iam --check *mfa*` | Medium–High | Clear win; low dupe only if others missed the account |
| 6 | Logging/trail disabled (CloudTrail off, no flow logs) | `-s cloudtrail --status FAIL` | Medium | Often "accepted risk" — confirm it's actually a gap |
| 7 | Compliance-framework gaps for a required standard | `--compliance cis_3.0_aws`, `--list-compliance` | Varies | The deliverable when the ask is a standards attestation |
| 8 | Posture baseline / drift over time | Phase 6 snapshot diff, `-M csv` | Info (enabler) | — |

The best risk/reward rows are #1 and #2: public data stores because the impact is immediate and demonstrable, and IAM privilege-escalation because few hunters bother to *chain* the wildcard policy into an actual escalation PoC (they report the policy string, which triagers downgrade as theoretical). The thing that gets Prowler findings rejected is reporting the raw FAIL with no proof of reachable impact — the control plane says "public," but the report has to say "and here is the sensitive data / the escalation it enables."

## Command recipes

Each block pairs a command with what you should see and the setting that keeps it engagement-safe. Flag names and value lists are verified against the prowler-cloud/prowler v5 source (`parser.py`, AWS `arguments.py`, `config.py`).

```bash
# Baseline read-only sweep with shareable + machine-readable output
prowler aws -M csv json-ocsf html -o ./prowler-out -F baseline
#   -> three artifacts in ./prowler-out. Default -M is "csv json-ocsf html".
#      Valid formats: csv json-asff json-ocsf html sarif. Read-only, safe first run.
```

```bash
# Assume a client-provided cross-account audit role
prowler aws -R arn:aws:iam::111122223333:role/ProwlerAuditRole \
            --role-session-name ProwlerAssessmentSession -T 3600 -I EXTERNAL_ID
#   -> scans account 111122223333 via STS. -T is 900..43200s. -I/-T/--role-session-name
#      all require -R. Confirm the identity with `aws sts get-caller-identity` first.
```

```bash
# Highest-value triage: critical/high FAILs only, specific services
prowler aws --status FAIL --severity critical high -s s3 iam ec2 rds -M csv -o ./out
#   -> --status: PASS FAIL MANUAL MUTED ; --severity: critical high medium low informational
#      Cuts the full catalogue to the short list worth reporting.
```

```bash
# Bound a large account to in-scope regions (avoids API throttling + out-of-scope noise)
prowler aws -f us-east-1 eu-west-1 --aws-retries-max-attempts 5 -M csv -o ./out
#   -> -f/--region limits the sweep; --aws-retries-max-attempts raises Boto3 retries
#      (default 3; 0 disables) when a big account rate-limits your Describe/List calls.
```

```bash
# Run (or inventory) a single check for a clean PoC artifact
prowler aws -c s3_bucket_public_access --status FAIL -M csv json-ocsf -o ./out
prowler aws --list-checks            # enumerate valid check IDs first
#   -> one check, one finding set. --list-checks/--list-services/--list-compliance/
#      --list-categories enumerate the dimensions; --list-checks-json for machine use.
```

```bash
# Assess against a named compliance framework instead of raw misconfigs
prowler aws --compliance cis_3.0_aws -M csv html -o ./out
prowler aws --list-compliance        # valid framework IDs (framework_version_provider)
#   -> maps findings to the framework's requirements. Format: e.g. cis_3.0_aws.
```

```bash
# Suppress accepted risk with a mutelist (findings become MUTED, not dropped)
prowler aws -w mutelist.yaml --status FAIL MUTED -M csv -o ./out
#   -> -w/--mutelist-file takes a YAML path (AWS also accepts DynamoDB/Lambda/S3 URI).
#      Muted findings stay visible under the MUTED status for an auditable trail.
```

```bash
# Non-AWS providers take the same flags as the positional argument
prowler azure --status FAIL --severity critical high -M csv -o ./out
prowler kubernetes -M csv -o ./out
prowler gcp --compliance cis_3.0_gcp -M html -o ./out
#   -> auth differs per provider (az login / kubeconfig / gcloud ADC) but the
#      filtering/output flags are identical. Scan only clouds you're authorized for.
```

```bash
# Explore results interactively after the scans
prowler dashboard
#   -> local web UI over the output files. No target traffic; reads ./output.
```

## Pitfalls, noise and scope discipline

Prowler rarely gets an operator in trouble on the application side — it never touches the data plane — but it reads a cloud account with real credentials, and misuse there has real consequences:

- **Scanning the wrong account.** The credential chain silently resolves to *some* identity; if it's the wrong profile or an unintended Organizations member, you've read an account you weren't authorized to. Always `aws sts get-caller-identity` (or the provider equivalent) before the scan, and prefer an explicit `-R`/`-p` over ambient environment credentials.
- **Crossing the authorization boundary via Organizations.** `-O/--organizations-role` and a broad assumed role can pull metadata for sibling accounts. On an engagement scoped to one account, that is a scope violation even though the reads are passive. Confirm the role's reach matches the written scope.
- **Enabling outbound/third-party features without authorization.** `--scan-secrets-validate` sends discovered secrets to provider APIs to test them; `--shodan` sends the account's public IPs to a third party; `--push-to-cloud`/`--slack`/`--security-hub` export findings off the host. None should run without explicit sign-off — they move the client's data outside the assessment.
- **Throttling the account's API.** A full sweep of a large account is thousands of control-plane calls and can hit provider rate limits, slowing the account's own tooling. Bound with `-f`/`-s`, and raise `--aws-retries-max-attempts`/`--aws-connect-timeout`/`--aws-read-timeout` rather than re-running blindly.
- **Reporting the raw FAIL as the finding.** A Prowler FAIL is a configuration fact, not proof of impact. "Bucket is public" with no evidence the data is sensitive or reachable gets closed as informational. Always corroborate out-of-band (Phase 4) and show the impact.
- **Wrong/old binary.** Older distro packages shipped the pre-3.0 bash `prowler`, which cannot run current sources; the current CLI is Python (`prowler <provider>`, `prowler -v` should report a 5.x version). If `prowler` behaves nothing like this note, you're on the legacy script — install `prowler` from PyPI (Python ≥3.10, <3.14).
- **Treating MANUAL/MUTED as PASS.** `MANUAL` checks need a human decision Prowler can't automate; `MUTED` are ones you suppressed. Neither is a clean bill of health — review them explicitly rather than filtering to `FAIL` and assuming the rest is fine.

## Reporting evidence

Prowler produces report-ready output, but the deliverable is the triaged, corroborated finding — not the raw scan dump:

- **The exact command**, including provider, `-R`/`-p` (which account/role), `--compliance` or `-c`/`-s` scoping, and the run date — posture changes over time, so date-stamp it.
- **The specific finding** from the JSON-OCSF/CSV: the check ID, the resource ARN/ID, the region, the severity, and Prowler's remediation text. JSON-OCSF is the machine-readable record; the HTML report is the human overview.
- **Out-of-band corroboration** (Phase 4): the independent provider-API call and its response proving the resource is in the flagged state *today* — e.g. the actual `get-bucket-policy` output, not just Prowler's verdict.
- **Impact proof**, scaled to the class: for public data, evidence the data is sensitive and reachable (redacted); for IAM, the escalation chain the policy enables; for exposed management ports, the open security group plus a reachability note. This is what separates a Critical from an informational.
- **For secret findings:** proof the credential still works against the in-scope account only (one minimal authenticated call), secret redacted in the report body, plus where it was found.
- **Scope statement:** note that Prowler is credential-based and read-only against the control plane, which account(s) were in scope, and that no outbound/third-party export features were enabled unless authorized — pre-empts the "what did you touch" question.
- **Accepted-risk trail:** if you muted findings, include the mutelist so the triager sees what was suppressed and why.

## References

- Prowler (prowler-cloud/prowler) — official repository and README — https://github.com/prowler-cloud/prowler
- Prowler README (raw) — install, providers, dashboard, check counts — https://raw.githubusercontent.com/prowler-cloud/prowler/master/README.md
- Prowler documentation — https://docs.prowler.com/projects/prowler-open-source/en/latest/
- Prowler CLI parser (`prowler/lib/cli/parser.py`) — common flags: `-M/--output-formats`, `--status`, `--severity`, `-c/--check`, `-s/--service`, `-w/--mutelist-file`, `--compliance`, list options — https://raw.githubusercontent.com/prowler-cloud/prowler/master/prowler/lib/cli/parser.py
- Prowler AWS arguments (`prowler/providers/aws/lib/arguments/arguments.py`) — `-R/--role`, `-I/--external-id`, `-T/--session-duration`, `-f/--region`, `-O/--organizations-role`, `--aws-retries-max-attempts`, `--scan-unused-services` — https://raw.githubusercontent.com/prowler-cloud/prowler/master/prowler/providers/aws/lib/arguments/arguments.py
- Prowler config (`prowler/config/config.py`) — `available_output_formats = ["csv","json-asff","json-ocsf","html","sarif"]`, `prowler_version` — https://raw.githubusercontent.com/prowler-cloud/prowler/master/prowler/config/config.py
- Prowler `Severity` enum (`prowler/lib/check/models.py`) — critical/high/medium/low/informational — https://raw.githubusercontent.com/prowler-cloud/prowler/master/prowler/lib/check/models.py
- Prowler `Status` enum (`prowler/lib/outputs/common.py`) — PASS/FAIL/MANUAL/MUTED — https://raw.githubusercontent.com/prowler-cloud/prowler/master/prowler/lib/outputs/common.py
- AWS managed policy `SecurityAudit` — read-only baseline Prowler needs on AWS — https://docs.aws.amazon.com/aws-managed-policy/latest/reference/SecurityAudit.html

*Research supplement added 2026-12-03, grounded in the prowler-cloud/prowler repository, README, and verified source (`prowler/lib/cli/parser.py`, `prowler/providers/aws/lib/arguments/arguments.py`, `prowler/config/config.py` at v5.54.0) at https://github.com/prowler-cloud/prowler (model: claude-opus-4-8).*
