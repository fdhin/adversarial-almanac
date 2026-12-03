---
name: "mobsf"
categories:
  - blackarch-mobile
version: "v4.5.3.r82.g0898efa"
homepage: "https://github.com/MobSF/Mobile-Security-Framework-MobSF"
packaged-by: [blackarch, nixpkgs]
blackarch-builddate: "2026-10-31"
build-system: scripts
license: GPL-3.0-or-later
meta-checked: "2026-11-09"
github-repo: "MobSF/Mobile-Security-Framework-MobSF"
github-stars: 22160
github-pushed: "2026-11-07"
github-archived: false
github-issues: 2
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.9
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 320
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# mobsf

> All-in-one mobile application security platform: static, dynamic and web API analysis of Android and iOS apps through a web UI and a REST API.

## What it's for

MobSF (Mobile Security Framework, by Ajin Abraham and the MobSF organisation) is a self-hosted web application for mobile app security testing, penetration testing, malware analysis and privacy analysis. The static analyzer accepts APK, XAPK, AAB, JAR, AAR, DEX, SO, IPA, DYLIB, static-library and APPX binaries as well as zipped Android and iOS source code. The dynamic analyzer drives Android apps on Genymotion or Android Studio emulators, Corellium, or physical devices — rooted, or stock non-rooted from v4.6.0 via an injected Frida Gadget — with instrumented exploration and live web traffic capture; jailbroken iOS devices are supported from v4.5.1. A REST API (documented in-app at `/api_docs`) and helper scripts tie it into CI/CD pipelines. Historical note: v1.x releases shipped a `scripts/mobsfy.py` helper (later a "MobSFy Android Runtime" button in the web UI) that prepared rooted Android 4.03–4.4 runtimes by pushing a MITM CA and Xposed; both are gone from current releases, which auto-configure supported runtimes at analysis time, and neither a `mobsfy` script nor any `mobsfars` component exists in the current tree.

## Typical use cases

### Start the analysis web app

Launch the server that serves both the browser UI and the REST API.

```
./run.sh
```

Outcome: the first run performs setup, then the web app is served on `http://127.0.0.1:8000` and the REST API key is printed to the console — drag a binary into the static analyzer view, or open the Dynamic Analyzer page to work with a connected runtime.

### Batch static analysis over the REST API

Sweep a directory of binaries through an already-running MobSF instance.

```
python3 scripts/mass_static_analysis.py -s 127.0.0.1:8000 -k <rest_api_key> -d /path/to/binaries/
```

Outcome: uploads every mobile binary or zipped source tree in the directory and triggers a scan on each; completed scans show up under the server's recent scans and are retrievable via the REST API (`-r 1` forces a fresh rescan of already-seen files).

### Boot an emulator for dynamic analysis

Start a rooted Android VM that the dynamic analyzer can attach to.

```
scripts/start_avd.sh Pixel_5_API_30
```

Outcome: with no argument the script lists the available AVDs; with an AVD name it boots it (a start port and an OpenGApps zip can be passed as further arguments). Note the emulator serial from the output (e.g. `emulator-5554`) and export it as `MOBSF_ANALYZER_IDENTIFIER` when starting MobSF so the Dynamic Analyzer targets that runtime.

*No corpus evidence — derived from upstream documentation.*

### Pull a full JSON report over the REST API

Drive a scan end-to-end from the shell against a running instance.

```
curl -F 'file=@target.apk' http://127.0.0.1:8000/api/v1/upload -H "Authorization: $MOBSF_API_KEY"
curl -X POST --data "hash=<md5>" http://127.0.0.1:8000/api/v1/scan -H "Authorization: $MOBSF_API_KEY"
curl -X POST --data "hash=<md5>" http://127.0.0.1:8000/api/v1/report_json -H "Authorization: $MOBSF_API_KEY" -o report.json
```

Outcome: `/api/v1/upload` returns a JSON object with `hash`, `scan_type` and `file_name`; `/api/v1/scan` runs the static analysis for that hash (blocking until complete); `/api/v1/report_json` returns the structured report (findings, secrets, trackers, permissions, certificate, network-security config). The API key is sent in the `Authorization` header (raw key, not `Bearer`), and is printed to the console on startup and shown under the server's API docs page (`/api_docs`).

## Bug bounty workflow with mobsf

The organising fact for bounty work: **MobSF static analysis of a binary you already hold is local and touches nothing of the target's backend.** Unzipping an APK/IPA, decompiling it, and grepping its code, resources and manifest generates zero traffic against the program's infrastructure — the same way archive recon does for web targets. The volume and scope risk begins the moment you take what static analysis *found* — a hardcoded endpoint, an API key, a firebase URL — and send a live request to it, and it rises sharply when you move to **dynamic analysis**, which runs the real app against the real backend. That split drives the whole workflow.

Three consequences:

1. **Static analysis is safe to run freely; its findings are leads, not confirmed bugs.** A hardcoded URL in `strings` or a secret in `res/values/strings.xml` proves the value shipped in the binary — not that it is still valid, still reachable, or in scope. Treat every static finding as a lead to validate at low volume.
2. **Mobile programs have narrow, explicit scope.** A bounty brief that lists the Android/iOS app almost always scopes *that app and its first-party backend* — not the third-party SDKs, ad networks, analytics and crash-reporters MobSF will also surface. A leaked key for a bundled third-party SDK is usually that SDK vendor's problem, not an in-scope finding. Filter MobSF's output to the program's own domains and package before you act on anything.
3. **Dynamic analysis drives the live backend.** Instrumented exploration, API monitoring and traffic capture send real, authenticated requests from a real session. This is live testing and all of the program's rate and scope rules apply — plus you need an emulator/device you control, never the victim's.

### Phase 0 — Scope and obtain the binary legitimately

Confirm the app is in scope and get the binary through a legitimate channel — a public store download, a build the program provides, or a device you own. Record the exact version/build; findings are version-specific and the triager will ask. Stand up MobSF locally so nothing leaves your host:

```bash
# local Docker instance — analysis stays on your machine
docker run -it --rm -p 8000:8000 opensecurity/mobile-security-framework-mobsf:latest
#   web UI + REST API on http://127.0.0.1:8000 ; API key printed to console.
#   Default web creds are mobsf/mobsf — change them; never expose :8000 publicly.
export MOBSF_API_KEY='<key from console>'
```

Express the program's scope as something you can grep the report against — first-party hosts and the app's own package id:

```bash
printf '%s\n' 'example.com' 'api.example.com' 'com.example.app' > scope.txt
```

### Phase 1 — Static analysis (local, zero backend traffic)

Upload and scan the binary. This is pure decompilation and pattern-matching on bytes you already have:

```bash
HASH=$(curl -s -F 'file=@target.apk' http://127.0.0.1:8000/api/v1/upload \
       -H "Authorization: $MOBSF_API_KEY" | jq -r .hash)
curl -s -X POST --data "hash=$HASH" http://127.0.0.1:8000/api/v1/scan \
     -H "Authorization: $MOBSF_API_KEY" > /dev/null
curl -s -X POST --data "hash=$HASH" http://127.0.0.1:8000/api/v1/report_json \
     -H "Authorization: $MOBSF_API_KEY" -o report.json
```

The report holds the manifest analysis (exported components, permissions, `android:debuggable`, `usesCleartextTraffic`), the network-security config, the code-analysis findings, the hardcoded-secrets and possible-secrets lists, trackers, URLs/domains/emails harvested from the code, and the signing certificate. For a directory of related builds, `python3 scripts/mass_static_analysis.py -s 127.0.0.1:8000 -k "$MOBSF_API_KEY" -d ./binaries/` sweeps them all.

### Phase 2 — Normalize and scope-filter the findings

MobSF surfaces everything in the package, including third-party SDK noise. Pull the high-value structured fields and cut them to the program's scope before you act:

```bash
# first-party hosts the app talks to (drop SDK/CDN/analytics domains)
jq -r '.urls[].urls[]?, .domains | keys[]?' report.json 2>/dev/null \
  | grep -Ef <(sed 's/\./\\./g' scope.txt) | sort -u > inscope-endpoints.txt

# the app's own secrets, not a bundled vendor's
jq -r '.secrets[]?' report.json | sort -u > secrets.txt
```

A finding only counts if it lives in the in-scope app/backend. A Firebase or S3 URL for a third-party component is a lead about *that* vendor, not the program — set it aside unless the brief says otherwise.

### Phase 3 — Triage by value (still local)

Mine the report for the classes mobile static analysis is uniquely good at, all before any live request:

```bash
# (a) hardcoded secrets / API keys / tokens shipped in the binary
jq -r '.secrets[]?' report.json

# (b) exported components reachable by any app on the device (IPC attack surface)
jq -r '.android_api, .manifest_analysis.manifest_findings[]?
       | select(.title? // "" | test("exported";"i"))' report.json

# (c) insecure network posture — cleartext, debuggable, weak TLS pinning
jq -r '.network_security, .manifest_analysis.manifest_findings[]?
       | select(.title? // "" | test("cleartext|debuggable";"i"))' report.json

# (d) backend endpoints, storage buckets and deep links harvested from code
jq -r '.urls[].urls[]?' report.json | grep -iE 'firebaseio|s3|/api/|/v[0-9]+/|graphql'
```

Point (a) matters most: MobSF routinely extracts **real, live credentials** baked into shipped apps — cloud keys, backend tokens, signing material. Treat each as sensitive: do not paste it into third-party "is this key valid" services (that is itself a disclosure), validate it only against the in-scope backend, and report it as information disclosure with a minimal proof.

### Phase 4 — First contact: validate the leads at low volume

Now you touch the backend. Confirm a discovered endpoint is live, or a discovered key still works, one careful request at a time — program-polite:

```bash
# is the hardcoded endpoint reachable? (rate-limited, in-scope only)
httpx -l inscope-endpoints.txt -silent -rl 10 -timeout 10 \
      -mc 200,201,204,301,302,401,403 -o live-endpoints.txt

# does a leaked key authenticate? ONE minimal call, secret redacted in notes
curl -s -i 'https://api.example.com/v1/me' -H 'Authorization: Bearer <REDACTED_KEY>'
```

This single step is the boundary where all rate and scope discipline begins — cap the rate, stay inside the stated scope, and stop at proof.

### Phase 5 — Dynamic analysis on a runtime you control

Only now, and only against an emulator/device you own, drive the app at runtime to confirm what static analysis implied — insecure storage, cleartext traffic, bypassable pinning, broken auth. Point MobSF at a runtime and start the dynamic analyzer:

```bash
scripts/start_avd.sh Pixel_5_API_30        # boot a rooted AVD; note the serial
export MOBSF_ANALYZER_IDENTIFIER=emulator-5554
# then, via the Dynamic Analyzer UI or REST:
curl -s -X POST --data "hash=$HASH" http://127.0.0.1:8000/api/v1/dynamic/start_analysis \
     -H "Authorization: $MOBSF_API_KEY"
```

Dynamic analysis MITMs the app's HTTPS, runs Frida instrumentation (`/api/v1/frida/instrument`), exercises exported activities (`/api/v1/android/start_activity`) and captures live traffic. Every request it makes goes to the *real backend* — keep it on in-scope hosts, keep volume sane, and never point it at production data that isn't yours. Stock non-rooted Android is supported via an injected Frida Gadget; jailbroken iOS and Corellium have their own endpoint families (`/api/v1/ios/...`).

### Phase 6 — Diff versions for newly-shipped surface

The app is a time series: each release adds code, endpoints and sometimes fresh bugs in the least-reviewed paths. Scan two builds and diff them — MobSF has a first-class comparison:

```bash
# scan the old and new build, then compare the two hashes
curl -s -X POST --data "hash=$OLD_HASH&new_hash=$NEW_HASH" \
     http://127.0.0.1:8000/api/v1/compare -H "Authorization: $MOBSF_API_KEY" -o diff.json
```

The comparison highlights what changed between versions — new permissions, new exported components, new endpoints, new or removed secrets. New rows are fresh, least-tested surface and a cheap early-warning feed for a target you revisit.

## Where the money is with mobsf

MobSF's job is to turn an opaque binary into a map; the payouts come from what the map reveals. Priorities, with the MobSF feature that reaches each class and the realistic dupe risk (static mobile recon is heavily automated, so secret-grepping dupes fast — your edge is validating the finding and chasing runtime/IPC bugs the grep crowd never confirms):

| Priority | Finding class | MobSF feature that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Live hardcoded credentials (cloud keys, backend tokens) | static secrets / possible-secrets extraction | High–Critical | Medium — many grep, few validate |
| 2 | Misconfigured cloud storage / Firebase from embedded URLs | harvested URLs → Phase 4 validation | High–Critical | Medium |
| 3 | Exported components → IPC auth bypass / intent injection | manifest analysis + dynamic activity tester | Medium–High | Low — needs runtime proof |
| 4 | Insecure data storage (plaintext DB, prefs, logs) | dynamic analysis runtime file/DB inspection | Medium–High | Low |
| 5 | Cleartext traffic / broken TLS pinning | network-security config + dynamic MITM | Medium | Medium |
| 6 | Hardcoded deep links / webview issues → redirect/RCE | code analysis + deep-link testing | Medium–High | Medium |
| 7 | Deprecated/undocumented backend endpoints still live | harvested URLs grep → httpx | Medium–High | Medium |
| 8 | Weak crypto / insecure random in app code | static code-analysis rules | Low–Medium | High |

The best risk/reward sits at #1 validated and #3–#4: a *validated* live key converts from "theoretical, rejected" to "confirmed impact," and exported-component / insecure-storage bugs are the long tail the `upload | grep secrets` automation never confirms because they need a runtime. Those are where thorough MobSF work out-earns the crowd.

## Command recipes

Each block pairs a command with what you should see and the setting that keeps it program-safe. Endpoint paths are verified against the MobSF `urls.py` route table.

```bash
# Local instance, analysis stays on your host
docker run -it --rm -p 8000:8000 opensecurity/mobile-security-framework-mobsf:latest
#   -> UI + REST on 127.0.0.1:8000; API key printed to console. Bind to
#      localhost only — an exposed MobSF is a decompiler for anyone.
```

```bash
# Upload -> scan -> JSON report (the core static triad)
curl -s -F 'file=@target.apk' http://127.0.0.1:8000/api/v1/upload -H "Authorization: $MOBSF_API_KEY"
curl -s -X POST --data "hash=<md5>" http://127.0.0.1:8000/api/v1/scan -H "Authorization: $MOBSF_API_KEY"
curl -s -X POST --data "hash=<md5>" http://127.0.0.1:8000/api/v1/report_json -H "Authorization: $MOBSF_API_KEY"
#   -> upload returns {hash, scan_type, file_name}; scan blocks until done;
#      report_json returns the full structured report. Key in Authorization header.
```

```bash
# PDF report for the writeup
curl -s -X POST --data "hash=<md5>" http://127.0.0.1:8000/api/v1/download_pdf \
     -H "Authorization: $MOBSF_API_KEY" -o report.pdf
#   -> binary PDF (bypasses the JSON wrapper). Good triager-facing artifact.
```

```bash
# View a specific decompiled source file by scan hash
curl -s -X POST --data "hash=<md5>&file=com/example/app/Api.java&type=apk" \
     http://127.0.0.1:8000/api/v1/view_source -H "Authorization: $MOBSF_API_KEY"
#   -> returns the decompiled source for that path — cite exact file+line in reports.
```

```bash
# List prior scans / search / delete
curl -s http://127.0.0.1:8000/api/v1/scans      -H "Authorization: $MOBSF_API_KEY"   # recent scans
curl -s -X POST --data "query=example"    http://127.0.0.1:8000/api/v1/search       -H "Authorization: $MOBSF_API_KEY"
curl -s -X POST --data "hash=<md5>" http://127.0.0.1:8000/api/v1/delete_scan -H "Authorization: $MOBSF_API_KEY"
#   -> delete_scan removes a result; use it to purge a client's binary after reporting.
```

```bash
# Compare two builds (version-diff surface)
curl -s -X POST --data "hash=<new>&new_hash=<old>" \
     http://127.0.0.1:8000/api/v1/compare -H "Authorization: $MOBSF_API_KEY"
#   -> structured diff of permissions/components/secrets/endpoints between versions.
```

```bash
# Suppress known/accepted findings so the report shows only what's new
curl -s -X POST --data "hash=<md5>&rule=<rule_id>&type=code" \
     http://127.0.0.1:8000/api/v1/suppress_by_rule -H "Authorization: $MOBSF_API_KEY"
curl -s -X POST --data "hash=<md5>" http://127.0.0.1:8000/api/v1/list_suppressions -H "Authorization: $MOBSF_API_KEY"
#   -> quiet the third-party/library noise so real findings stand out. Also
#      suppress_by_files, delete_suppression.
```

```bash
# Batch static sweep over a directory of builds
python3 scripts/mass_static_analysis.py -s 127.0.0.1:8000 -k "$MOBSF_API_KEY" -d ./binaries/
#   -> uploads + scans each binary; -r 1 forces a rescan of already-seen files.
```

```bash
# Dynamic analysis against a runtime YOU control
scripts/start_avd.sh                     # no arg -> lists AVDs
scripts/start_avd.sh Pixel_5_API_30      # boots that AVD; note the serial
export MOBSF_ANALYZER_IDENTIFIER=emulator-5554
curl -s -X POST --data "hash=<md5>" http://127.0.0.1:8000/api/v1/dynamic/start_analysis \
     -H "Authorization: $MOBSF_API_KEY"
#   -> drives the live app+backend. In-scope hosts only, sane volume, your device.
```

## Pitfalls, noise and scope discipline

MobSF rarely gets a hunter banned on the static side — it never touches the target's backend — but the leads it produces, and dynamic analysis, absolutely can. The failure modes:

- **Treating a static hit as a finding.** A hardcoded URL or key proves the value *shipped in the binary*, not that it is live, valid, or in scope. Reporting "the app contains `apikey=...`" with no validation gets closed as theoretical. Always attach a live, in-scope proof (Phase 4).
- **Reporting third-party SDK noise as the program's bug.** MobSF flags everything in the package — ad networks, analytics, crash reporters, bundled libraries. A leaked key or weak-crypto call inside a third-party SDK is usually that vendor's issue, not the program's. Filter to the app's own package and the program's first-party hosts before acting; set suppressions for the library rules.
- **Mishandling extracted secrets.** Secrets MobSF pulls are often real and live. Do not paste them into online validators, pastebins, or third-party key-checkers — that is itself a disclosure. Validate only against the in-scope backend, one minimal call, and redact the secret in the report body.
- **Pointing dynamic analysis at production / out-of-scope data.** Dynamic analysis sends real authenticated requests. Run it against a test account and an emulator/device you own, never a victim's session or data, and keep it on in-scope hosts — the "it's just analysis" framing does not survive a scope review.
- **Exposing the MobSF instance.** MobSF is a full decompiler and secret extractor behind a web UI; the default creds are `mobsf/mobsf`. Bind it to `127.0.0.1`, change the credentials, and never run it on a public interface — an exposed instance hands anyone your (and the client's) binaries and reports.
- **Scan artifacts linger.** Uploaded binaries and reports persist in MobSF's database. After reporting, `delete_scan` the client's binary so it isn't sitting on your analysis host indefinitely.
- **Decompilation is lossy / obfuscation hides things.** R8/ProGuard, packers and native code (`.so`) mean MobSF's Java/Smali view and string extraction are incomplete. A clean report is not proof of no bug — complement MobSF with manual Frida work and native reversing on hardened targets.

## Reporting evidence

MobSF is an analysis platform, so the report is the *validated* finding it led you to, plus a reproducible trail from binary to live proof:

- **Binary identity:** the exact app version/build and the MobSF scan hash, so the triager can reproduce from the same artifact. State where you obtained the binary (store, provided build).
- **The static evidence:** the specific decompiled file and line (via `view_source`), the manifest entry, or the secrets-list row that surfaced the lead — cite the path, not "MobSF said so." The PDF report (`download_pdf`) is a clean triager-facing attachment.
- **The live confirmation:** the httpx/curl request-response proving a discovered endpoint is reachable or a discovered key authenticates against the **in-scope** backend — status, relevant headers, redacted body. This converts a static lead into a valid finding.
- **For dynamic findings (IPC, insecure storage, MITM):** the Frida/activity-tester output, the intercepted request, or the on-device file/DB dump, from a runtime you control, with the reproduction steps.
- **Secret handling:** redact the credential in the report body; prove validity with one minimal authenticated call; state where in the binary it shipped.
- **Scope statement:** note that static analysis was local and generated no target-backend traffic, and that all validation and dynamic testing stayed within the program's stated scope, rate, and on infrastructure/accounts you control.

## References

- MobSF (Mobile-Security-Framework-MobSF) — official repository and README — https://github.com/MobSF/Mobile-Security-Framework-MobSF
- MobSF README (raw) — features, supported file types, Docker run, default creds — https://raw.githubusercontent.com/MobSF/Mobile-Security-Framework-MobSF/master/README.md
- MobSF REST API route table (`mobsf/MobSF/urls.py`) — verified `api/v1/*` endpoint paths — https://raw.githubusercontent.com/MobSF/Mobile-Security-Framework-MobSF/master/mobsf/MobSF/urls.py
- MobSF `scripts/` directory — `mass_static_analysis.py`, `start_avd.sh`, helpers — https://github.com/MobSF/Mobile-Security-Framework-MobSF/tree/master/scripts
- MobSF documentation — REST API, static/dynamic analysis guides — https://mobsf.github.io/docs/
- httpx (ProjectDiscovery) — liveness/probe with rate limiting — https://github.com/projectdiscovery/httpx

*Research supplement added 2026-12-03, grounded in the MobSF repository, README, verified REST API route table (`mobsf/MobSF/urls.py`) and `scripts/` directory at https://github.com/MobSF/Mobile-Security-Framework-MobSF (model: claude-opus-4-8).*
