---
name: "archivebox"
categories:
  - blackarch-misc
version: "903.59da482"
homepage: "https://github.com/pirate/ArchiveBox"
packaged-by: [blackarch, aur]
blackarch-builddate: "2026-01-12"
build-system: scripts
license: MIT
meta-checked: "2026-11-09"
github-repo: "pirate/ArchiveBox"
github-stars: 28973
github-pushed: "2026-11-07"
github-archived: false
github-issues: 160
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.9
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 4679
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# archivebox

> Self-hosted web archive: save pages as HTML, PDF, screenshots, media and more.

*No corpus evidence — derived from upstream documentation.*

## What it's for

ArchiveBox is an open-source, self-hosted archiving system: you feed it URLs (one at a time, from files, stdin, browser exports, RSS) and it stores each page as ordinary files in a local collection — a SingleFile HTML render, a headless-Chrome PDF and screenshot, a wget clone with WARC, extracted article text, media via yt-dlp, and even git clones of linked repositories. A built-in web UI (`archivebox server`) plus a CLI and Python API manage the collection. It preserves content, not trust: archived JavaScript stays dangerous to replay, and sites that actively block archiving may need per-site workarounds. Use it to keep durable, offline copies of pages you cite or expect to disappear.

## Typical use cases

### Start a collection and archive a page

Initialize once per collection directory, then add URLs.

```
archivebox init
archivebox add 'https://example.com/some/page'
```

Outcome: `init` creates the data directory and index; `add` fetches the page and writes a snapshot folder containing the single-file HTML, PDF, screenshot and metadata. Repeat `add` for further pages.

### Bulk-import a list of URLs

Ingest URLs from stdin or any text file containing them.

```
cat urls.txt | archivebox add
```

Outcome: every URL found in the input (plain lists, HTML, RSS, JSON — the parser picks them out of arbitrary text) is queued and archived; already-snapshotted URLs are skipped by default.

### Crawl one level deep

Follow links off a seed page to capture what it references.

```
archivebox add --depth=1 'https://example.com'
```

Outcome: archives the seed page plus every linked page on the same output path set, multiplying coverage for entry pages like link lists or feeds; deeper crawls grow quickly, so scope with `--depth` deliberately.

### Serve the web UI for browsing the archive

Run the collection's viewer.

```
archivebox server 0.0.0.0:5797
```

Outcome: starts the Django server; the collection is browsable at `http://127.0.0.1:5797` with search, tags and snapshot replay. Guests see nothing public by default — permissions are widened via `archivebox config --set PUBLIC_INDEX=True` and friends.

### Export the collection index

Get the snapshot list out in a machine-usable format.

```
archivebox list --csv=timestamp,url,title > index.csv
```

Outcome: writes one row per snapshot with the requested columns; `--json` and `--html` variants emit the same index as a JSON blob or a static HTML table for keeping a published copy of what the archive contains.

## Bug bounty workflow with archivebox

The single most important fact about ArchiveBox on an authorized program is the inverse of a passive archive-miner like gau: **ArchiveBox is an active fetcher.** When you `archivebox add` a live URL, it does not read a third-party archive — it renders the page in headless Chrome, clones it with wget+WARC, pulls the favicon, snapshots a PDF and a screenshot, dumps the DOM, extracts readable text, and — by default — *submits the URL to the public Wayback Machine*. One `add` of one URL fires roughly a dozen extractors, each of which is live traffic against the target (and, for `archive_org`, a disclosure to a third party). That reframes the entire workflow: ArchiveBox's bounty value is **durable, timestamped evidence and offline analysis**, and the discipline is **deciding which extractors are allowed to run, and against which URLs, before you add anything.**

Three facts shape everything below:

1. **Every `add` generates target traffic — a lot of it.** The default method set is 14 extractors (`favicon, headers, singlefile, pdf, screenshot, dom, wget, title, readability, mercury, htmltotext, git, media, archive_org`). Several of those are heavy: `wget` recursively clones, `media` runs yt-dlp, `git` runs `git clone` on any git URL it detects. Scope and rate discipline apply to *you*, the fetcher — not, as with gau, only to a downstream tool.
2. **The `archive_org` extractor phones a URL out to a public, permanent, third party.** `SAVE_ARCHIVE_DOT_ORG` defaults to `True`; it POSTs each archived URL to `web.archive.org/save/`, and ArchiveBox does **not** filter which URLs it sends. Archiving an in-scope URL that contains a session token, a signed link, or an internal hostname permanently publishes that string to the internet. **Disable it for any bounty target** (Phase 0).
3. **ArchiveBox stores snapshots as plain, timestamped files.** That is its superpower for bounty work: once a page is archived, you grep, diff, and re-read it offline forever without re-touching the target — and two snapshots of the same URL taken weeks apart diff at the file level to surface shipped code.

### Phase 0 — Scope the extractor set before you add anything

Initialize a dedicated collection for the engagement, then **turn off the extractors that leak, wander, or balloon**, and keep only what produces evidence. This is the most important step; the defaults are tuned for personal archiving, not for touching someone else's scoped asset.

```bash
archivebox init                                   # one collection per engagement
archivebox config --set SAVE_ARCHIVE_DOT_ORG=False   # STOP leaking in-scope URLs to public Wayback
archivebox config --set SAVE_GIT=False               # don't git-clone discovered repos (scope + size)
archivebox config --set SAVE_MEDIA=False             # don't yt-dlp videos (bandwidth, scope)
archivebox config --set SAVE_WGET=False              # optional: skip recursive wget clone; keep singlefile
archivebox config --set TIMEOUT=120                  # bound each extractor
archivebox config --set ONLY_NEW=True                # never re-fetch URLs already snapshotted
```

What to keep on for a web-app engagement: `singlefile` (self-contained rendered HTML — the reviewer-friendly artifact), `dom` (post-JS DOM), `headers` (the raw response headers — invaluable for missing-security-header and server-banner evidence), `screenshot` and `pdf` (visual proof), `title`/`readability`/`htmltotext` (cheap, text for grepping). Confirm what will run:

```bash
archivebox config | grep -E 'SAVE_(ARCHIVE_DOT_ORG|GIT|MEDIA|WGET|SINGLEFILE|DOM|HEADERS|SCREENSHOT|PDF)'
```

If the target requires auth, give ArchiveBox a dedicated session rather than your main browser profile: point Chrome at an isolated profile (`CHROME_USER_DATA_DIR`) and select it per-add with `--persona`, so you control exactly which cookies reach the scope.

### Phase 1 — Build the seed list; never let it crawl wild

ArchiveBox archives the URLs you give it. **Feed it an explicit, pre-filtered, in-scope list** — do not point `--depth=1` at a target and let it decide what to fetch. The seed list comes from your other recon (gau/katana/manual), already scope-filtered:

```bash
# scoped, deduped URL list produced by upstream passive recon, filtered to program scope
grep -E '://([a-z0-9.-]+\.)?example\.com(/|:|$)' recon-urls.txt | sort -u > seeds.txt
```

`--depth` only accepts `0` or `1` (there is no deeper crawl), but even `--depth=1` follows **every** outlink on the page — including links to out-of-scope third parties, which ArchiveBox will then fetch. Reserve `--depth=1` for a single trusted entry page whose outlinks you have reason to want, and prefer `--depth=0` (the default) with an explicit seed list for anything scope-sensitive.

### Phase 2 — Archive at a controlled rate (this is active traffic)

Add the seed list at low concurrency. This is the step that touches the target; treat it like any active scan.

```bash
archivebox config --set CRAWL_MAX_CONCURRENT_SNAPSHOTS=1   # one page at a time
archivebox add --tag 'example-engagement' --depth=0 < seeds.txt
```

`--tag` labels every snapshot from this run so you can filter them later. For a one-off capture that you don't want in the main collection at all, use `oneshot` (Phase 4). Keep concurrency at 1–2 and let it run slowly rather than parallelizing — remember each URL is ~10 live sub-requests.

### Phase 3 — Triage the archived files offline (zero further target traffic)

Everything from here is file analysis on your own disk. The snapshots live under `archive/<timestamp>/` with one subfolder per extractor. Mine them:

```bash
# (a) harvest every archived JS/asset for secret and endpoint mining — no re-requests
find archive -type f \( -name '*.js' -o -name '*.json' -o -name '*.html' \) > assets.txt
grep -rniE '(api[_-]?key|secret|token|authorization|aws_access|bearer)' $(cat assets.txt) 2>/dev/null

# (b) pull endpoints out of archived JS bundles for your route map
grep -rhoE '"/[a-zA-Z0-9_./-]+"' archive/*/singlefile/ archive/*/dom/ | sort -u > js-endpoints.txt

# (c) read the captured response headers for missing-header / banner findings
cat archive/*/headers/headers.json | jq -r '. | {Server, "X-Powered-By", "Content-Security-Policy", "Strict-Transport-Security"}'
```

The `headers` extractor is quietly one of the most useful for bounty: it stores the server's real response headers at capture time, which is exactly the evidence a "missing CSP / HSTS / leaking version banner" report needs — captured once, cited forever, no re-request.

### Phase 4 — Capture immutable evidence at the moment of discovery

When you find a bug, snapshot the exact vulnerable URL/state **immediately**, before it gets patched or the content rotates. The archive's value here is the timestamp and the self-contained render: a reviewer opens the SingleFile HTML and sees exactly what you saw. For a single page you want isolated from the main collection:

```bash
archivebox oneshot --extract=singlefile,dom,screenshot,headers \
  --out-dir ./finding-01 'https://example.com/vuln/endpoint?id=victim'
```

`oneshot` archives one URL into its own folder without touching the collection index. Use it for the PoC page, the affected account's view, the misconfigured response — anything you cite in the report. (Keep `SAVE_ARCHIVE_DOT_ORG=False` here too: you do not want the vulnerable URL in public Wayback.)

### Phase 5 — Scheduled re-archive and snapshot diffing for change detection

Because snapshots are timestamped files, ArchiveBox doubles as a change monitor for a target you revisit — the analog of diffing archive snapshots over time. Re-archive the same seed list on a cadence and diff the renders to catch newly-shipped JS (fresh, least-reviewed code; new endpoints; freshly-leaked secrets):

```bash
# schedule a periodic re-archive of the scoped seed list
archivebox schedule --every=week --depth=0 'https://example.com/app/main.js'

# or re-run manually, then diff the latest two snapshots of the same URL
archivebox update --only-new
diff <(cat archive/<older_ts>/singlefile/singlefile.html) \
     <(cat archive/<newer_ts>/singlefile/singlefile.html)
```

New or changed lines in a bundle between two snapshots are your early-warning feed: a new route, a new parameter, a new feature flag, or a secret that wasn't there last week.

## Where the money is with archivebox

ArchiveBox rarely *finds* the bug itself — it preserves, monitors, and lets you mine offline. The payouts cluster where durability and diffing matter:

| Priority | Finding class | ArchiveBox feature that reaches it | Typical severity | Notes |
|---|---|---|---|---|
| 1 | Irreproducible findings that would otherwise be closed (transient misconfig, content fixed before triage, race-window state) | `oneshot` / `add` immutable timestamped snapshot at discovery | Varies — often High | The core value: converts "it was there, trust me" into reviewable proof |
| 2 | Secrets / endpoints in JS bundles | archive once → grep `archive/` offline | High–Critical | Archive the bundle, mine it forever without re-hitting the target |
| 3 | Newly-shipped code (new route/param/secret) via snapshot diffing | `schedule` + `update` + file diff of `singlefile`/`dom` | Medium–High | Fresh code is least-reviewed; diffing catches it early |
| 4 | Missing security headers / version-banner disclosure | `headers` extractor output | Low–Medium | Captured response headers are the exact evidence the report needs |
| 5 | Visual/state evidence for a report (defaced view, IDOR'd account, open redirect landing) | `screenshot` + `pdf` + `singlefile` | Varies (enabler) | Reviewer-friendly, self-contained PoC artifact |
| 6 | Content that disappears (feature-flagged page, leaked doc, misconfig) | immediate `add`/`oneshot` before it's pulled | Varies | Timestamped capture proves the state existed |

The highest-leverage rows are #1 and #3. #1 because the difference between a closed report and a paid one is frequently just reproducible, timestamped evidence — and ArchiveBox's self-contained SingleFile render is better proof than a cropped screenshot. #3 because file-level snapshot diffing is a cheap, durable change-detection feed that most hunters don't run.

## Command recipes

Each block pairs a command with what you should see and the setting that keeps it program-safe. Flags are verified against the ArchiveBox `stable` CLI source (`archivebox add`, `archivebox list`, extractor registry).

```bash
# Scoped engagement setup — disable the extractors that leak/wander/balloon
archivebox init
archivebox config --set SAVE_ARCHIVE_DOT_ORG=False SAVE_GIT=False SAVE_MEDIA=False
#   -> config written to ArchiveBox.conf. SAVE_ARCHIVE_DOT_ORG=False is the one
#      that matters most: it stops in-scope URLs being POSTed to public Wayback.
```

```bash
# Archive an explicit, scope-filtered seed list at low concurrency
archivebox config --set CRAWL_MAX_CONCURRENT_SNAPSHOTS=1
archivebox add --tag 'engagement-x' --depth=0 < seeds.txt
#   -> one snapshot folder per URL under archive/<timestamp>/. --depth=0 (default)
#      fetches ONLY the listed URLs; --depth accepts only 0 or 1.
```

```bash
# One-off immutable evidence capture, isolated from the main collection
archivebox oneshot --extract=singlefile,dom,screenshot,headers \
  --out-dir ./finding-01 'https://example.com/vuln?id=victim'
#   -> a single self-contained archive folder. --extract limits which methods run;
#      an unknown method name is silently ignored. Does not write the main index.
```

```bash
# Select a non-default extractor subset for a lightweight, text-only pass
archivebox add --extract=title,headers,htmltotext,readability < seeds.txt
#   -> skips the heavy Chrome/wget/media extractors; fast, low-traffic corpus
#      for offline grepping. Valid names: favicon, headers, singlefile, pdf,
#      screenshot, dom, wget, title, readability, mercury, htmltotext, git,
#      media, archive_org.
```

```bash
# Export the snapshot index for your own records / reporting trail
archivebox list --csv=timestamp,url,title --sort=timestamp > index.csv
archivebox list --json --with-headers > index.json
#   -> one row per snapshot. --csv/--json/--html are mutually exclusive;
#      --with-headers requires one of them. --before/--after (float timestamps)
#      and --filter-type (default 'exact') narrow the listing.
```

```bash
# Filter the index to one host and archived-only snapshots
archivebox list --status=archived --filter-type=domain example.com
#   -> --status choices include indexed, archived, unarchived, present, valid,
#      invalid, duplicate, orphaned, corrupted. --filter-type: exact, domain,
#      substring, regex, tag, search.
```

```bash
# Re-archive new URLs only, then diff two snapshots of the same page
archivebox update --only-new
diff archive/<old_ts>/dom/output.html archive/<new_ts>/dom/output.html
#   -> --only-new skips already-archived URLs. The diff surfaces shipped changes
#      (new routes/params/secrets) between captures.
```

```bash
# Serve the collection UI locally for browsing evidence — keep it private
archivebox server 127.0.0.1:8000
#   -> Django UI with search, tags, snapshot replay. Bind to 127.0.0.1, NOT
#      0.0.0.0, on an engagement box. Guests see nothing unless PUBLIC_INDEX=True
#      is set — leave it False so scoped captures aren't exposed.
```

## Pitfalls, noise and scope discipline

ArchiveBox is an active fetcher wearing an "archive" label — that mismatch is where operators get into trouble:

- **Leaking in-scope URLs to the public Wayback Machine.** The default `SAVE_ARCHIVE_DOT_ORG=True` POSTs every URL you archive to `web.archive.org/save/`, unfiltered. Archive one URL containing a signed S3 link, a password-reset token, a session id, or an internal hostname and you have *permanently published it to the public internet* — a disclosure you cannot undo, and potentially a bigger incident than the bug you were chasing. **Set `SAVE_ARCHIVE_DOT_ORG=False` before the first `add` on any target**, and verify it with `archivebox config | grep ARCHIVE_DOT_ORG`.
- **Underestimating per-URL traffic.** One `add` fans out to ~14 extractors — headless Chrome loads (singlefile, pdf, screenshot, dom), a recursive wget clone, favicon, yt-dlp media, a git clone. A seed list of 500 URLs at default concurrency is thousands of live requests, easily enough to trip a WAF or blow a rate limit. Disable the heavy extractors you don't need, set `CRAWL_MAX_CONCURRENT_SNAPSHOTS=1`, and stage large lists.
- **The `git` and `media` extractors wandering off-scope.** `git` runs `git clone` on git URLs it detects in a page; `media` runs yt-dlp on media links — both can reach out-of-scope third-party hosts and both can pull gigabytes. Leave `SAVE_GIT`/`SAVE_MEDIA` off on a bounty unless you have a specific, in-scope reason.
- **`--depth=1` following outlinks to third parties.** Depth-1 archives every link on the page, including links that leave the scope — ArchiveBox will fetch them. Prefer an explicit, scope-filtered seed list at `--depth=0`; use `--depth=1` only on a single page whose outlinks you have vetted.
- **Running untrusted target JS in your headless browser, and replaying it later.** The Chrome-based extractors execute the target's live JavaScript on your machine; the archived copy still contains that (now dangerous) JS. Never serve the collection publicly (`PUBLIC_INDEX`/`PUBLIC_ADD_VIEW` stay `False`), bind `archivebox server` to `127.0.0.1`, and treat archived pages as untrusted content, not as a safe sandbox.
- **Treating the archive as the finding.** A snapshot proves a URL rendered a certain way at a certain time on *your* fetch — it is excellent corroboration, not a substitute for a clean, scoped repro. Pair every archived artifact with the request/response that demonstrates the bug.
- **Collection sprawl and stale config.** Config is per-collection (`ArchiveBox.conf` in the data dir). If you reuse one collection across targets, you risk carrying an unsafe default (like `SAVE_ARCHIVE_DOT_ORG`) into a new scope. Use a fresh `archivebox init` per engagement and re-apply the safe config each time.

## Reporting evidence

ArchiveBox's output *is* report-grade evidence, which is most of its bounty value — but what you attach is the self-contained artifact plus a clear provenance trail, never a dump of the whole collection:

- **The SingleFile HTML of the affected page/state** — a single self-contained `.html` the reviewer opens offline and sees exactly what you saw, with the capture timestamp. This is stronger than a cropped screenshot because it is inspectable.
- **The captured response headers** (from the `headers` extractor) for header/banner findings — the raw `Server`, `X-Powered-By`, missing `Content-Security-Policy`/`Strict-Transport-Security`, etc., as recorded at capture time.
- **The screenshot and/or PDF** for a quick visual, alongside the SingleFile render — belt and suspenders for a triager skimming the report.
- **The capture timestamp and the exact `add`/`oneshot` command**, so the finding's state is pinned to a moment (critical for transient or since-fixed issues). State that `SAVE_ARCHIVE_DOT_ORG` was disabled, so the triager knows the scoped URL was not published externally.
- **For change-detection findings**, the two timestamped snapshots and the diff showing the newly-shipped route/parameter/secret.
- **Scope statement:** note which extractors were enabled (so the reviewer knows what traffic the capture generated), that archiving was confined to the scoped seed list, and that no in-scope URL was submitted to third-party archives.

## References

- ArchiveBox — official repository and README — https://github.com/ArchiveBox/ArchiveBox
- ArchiveBox Usage guide (add, server, config, personas, depth) — https://docs.archivebox.io/dev/Usage.html
- ArchiveBox `add` CLI source (flags: `--depth` 0/1, `--tag`, `--extract`, `--parser`, `--overwrite`, `--update`, `--index-only`) — https://github.com/ArchiveBox/ArchiveBox/blob/stable/archivebox/cli/archivebox_add.py
- ArchiveBox `list` CLI source (flags: `--csv`/`--json`/`--html`, `--with-headers`, `--sort`, `--before`/`--after`, `--status`, `--filter-type`) — https://github.com/ArchiveBox/ArchiveBox/blob/stable/archivebox/cli/archivebox_list.py
- ArchiveBox extractor registry (`get_default_archive_methods`: favicon, headers, singlefile, pdf, screenshot, dom, wget, title, readability, mercury, htmltotext, git, media, archive_org) — https://github.com/ArchiveBox/ArchiveBox/blob/stable/archivebox/extractors/__init__.py
- ArchiveBox Security Overview (`SAVE_ARCHIVE_DOT_ORG` unfiltered submission to public Wayback; disabling it) — https://docs.archivebox.io/dev/Security-Overview.html
- ArchiveBox Configuration reference (`SAVE_*` toggles, `TIMEOUT`, `ONLY_NEW`, `PUBLIC_INDEX`, `CHROME_USER_DATA_DIR`) — https://github.com/ArchiveBox/ArchiveBox/wiki/Configuration

*Research supplement added 2026-12-03, grounded in the ArchiveBox repository, Usage/Security docs, and verified `stable`-branch CLI source (`archivebox_add.py`, `archivebox_list.py`, `extractors/__init__.py`) at https://github.com/ArchiveBox/ArchiveBox (model: claude-opus-4-8).*
