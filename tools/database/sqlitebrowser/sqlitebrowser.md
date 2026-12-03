---
name: "sqlitebrowser"
categories:
  - database
  - forensics
  - web
version: "3.13.1-3"
homepage: "https://sqlitebrowser.org"
origin: "arch"
arch-repo: "extra"
packaged-by: [arch, kali, nixpkgs]
arch-builddate: "2026-02-24"
build-system: cmake
license: GPL-3.0-only
meta-checked: "2026-11-09"
github-repo: "sqlitebrowser/sqlitebrowser"
github-stars: 24762
github-pushed: "2026-11-07"
github-archived: false
github-issues: 815
github-match: "search"
gh-checked: "2026-11-07"
worth: 9.0
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 142
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# sqlitebrowser

> Visual editor for SQLite database files (DB Browser for SQLite).

## What it's for

DB Browser for SQLite (DB4S) is a GUI application for creating, browsing,
searching, and editing SQLite database files through a spreadsheet-like
interface — no SQL knowledge required. Reach for it whenever you hold a
`.db`/`.sqlite` file (application data, browser stores, tool databases,
forensic artefacts) and want to see its tables and rows immediately, run
ad-hoc queries in an Execute SQL tab, or export to CSV and SQL dumps. It
is primarily interactive: heavy automation belongs to the `sqlite3` CLI,
though the `sqlitebrowser` binary does accept a database path and a small
set of command-line flags for opening files read-only, jumping to a table,
running an SQL script, and importing CSV.

## Typical use cases

### Open a database in the GUI

Inspect an unknown SQLite file visually.

```
sqlitebrowser appdata.db
```

Outcome: launches the DB Browser window with the database already loaded —
the schema appears in the structure tab and every table's rows are viewable
and editable from the Browse Data tab, no SQL needed.

### Open a file without risk of modifying it

Protect originals and evidence from accidental edits.

```
sqlitebrowser -R evidence.db
```

Outcome: opens the database in read-only mode, so browsing, searching, and
querying cannot alter the original file.

### Start focused on one table

Skip clicking through the table list for a known table.

```
sqlitebrowser -t users appdata.db
```

Outcome: opens the database with the Browse Data tab already showing the
named table instead of the first table in the schema.

### Run a saved SQL script and exit

Use it from a script without sitting in the GUI.

```
sqlitebrowser -s export.sql -q appdata.db
```

Outcome: executes the statements in `export.sql` against the database right
after opening it, then (`-q`) quits instead of waiting for the user — the
script-friendly corner of an otherwise graphical tool.

### Import a CSV file

Bring spreadsheet data into a SQLite database.

```
sqlitebrowser --import-csv contacts.csv target.db
```

Outcome: runs the CSV import into the given database; if no database file
is passed, the CSV is imported into an in-memory database for quick
inspection.

## Bug bounty workflow with sqlitebrowser

The single most important fact about DB Browser on an authorized program:
**it is an offline analysis tool for artefacts you already hold.** It never
talks to the target. Every SQLite file you open came from somewhere else —
an Android app pulled off a device, an iOS backup, an Electron desktop app's
profile directory, a browser-extension store, a `.sqlite`/`.db` file exposed
by a directory listing or a leaked backup, a database dumped from an
extracted firmware image, or a file committed to a public git repo. That
framing shapes the whole workflow:

1. **The value is in what the app *stored*, not in the file format.** The
   payouts come from secrets, tokens, PII and authorization data that a
   client-side (or improperly-secured server-side) database kept where it
   shouldn't have. DB4S is how you *read* that; the finding is the exposure.
2. **The database is evidence — treat it as immutable.** Open originals
   read-only (`-R`) and work on copies. An accidental cell edit in the Browse
   Data tab destroys the integrity of what you'll later show a triager, and
   on forensic/legal-adjacent artefacts it can invalidate the whole finding.
3. **Active testing happens elsewhere.** DB4S surfaces a session token, an
   API key, an object-id pattern or a feature flag; *validating* that against
   the live in-scope target (one minimal request) is the only step that
   touches the program, and that is where all rate/scope discipline applies.

### Phase 0 — Establish provenance and protect the artefact

Before opening anything, record where the file came from and lock it against
modification. Provenance is what makes the finding reportable; read-only is
what keeps it clean.

```bash
# work on a copy, never the original evidence
cp ./pulled/webappdb ./work/webappdb.sqlite
sha256sum ./pulled/webappdb ./work/webappdb.sqlite   # record hash in notes

# confirm it really is SQLite before launching the GUI
file ./work/webappdb.sqlite
#   -> "SQLite 3.x database" ; header bytes are "SQLite format 3\000"
```

Then open the copy read-only so browsing can never alter it:

```bash
sqlitebrowser -R ./work/webappdb.sqlite
```

`-R` / `--read-only` is the discipline flag for this entire workflow — make
it a habit on every artefact you did not create yourself.

### Phase 1 — Inventory the schema (broad, offline)

Get the full picture of what the app persists before hunting for specifics.
In the GUI this is the **Database Structure** tab; for a fast textual
inventory the bundled `sqlite3` CLI is quicker and scriptable (DB4S and
`sqlite3` are companions — use the CLI to triage hundreds of files, the GUI
to inspect the interesting ones):

```bash
sqlite3 -readonly ./work/webappdb.sqlite '.tables'      # table list
sqlite3 -readonly ./work/webappdb.sqlite '.schema'      # full DDL
```

Watch for table and column names that advertise sensitive storage:
`*token*`, `*session*`, `*auth*`, `*password`, `*secret*`, `*apikey*`,
`*card*`, `*ssn*`, `*cookie*`, `*oauth*`, `*refresh*`, `*jwt*`. On mobile
apps also note WebView/`Cache`/`CacheStorage` tables and the common
`cookies` table shipped by embedded Chromium.

### Phase 2 — Normalize and scope-filter the contents

Dump the interesting tables to a reviewable, greppable form. Keep everything
offline and keep it scoped to the one app/host the artefact belongs to —
a shared device database can mix in data from apps that are **not** in your
program's scope, and that data is off-limits.

```bash
# dump the whole DB to SQL text for grepping (read-only source)
sqlite3 -readonly ./work/webappdb.sqlite '.dump' > dump.sql

# or export one table to CSV for a spreadsheet view (GUI: File > Export > CSV)
sqlite3 -readonly ./work/webappdb.sqlite -header -csv \
  'SELECT * FROM auth_tokens;' > auth_tokens.csv
```

In DB4S itself, the **Execute SQL** tab is where you run the scoping queries
and the **Browse Data** tab's per-column filter row lets you narrow visually
without writing SQL.

### Phase 3 — Triage by value (still offline)

Mine the dump for the classes a stored database is uniquely good at leaking —
all before any live request:

```bash
# (a) credentials / tokens / keys sitting in cleartext
grep -iE '(password|passwd|secret|api[_-]?key|token|bearer|authorization|private[_-]?key)' dump.sql

# (b) JWTs (three base64url segments) — often still valid refresh/access tokens
grep -oE 'eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+' dump.sql

# (c) PII that shouldn't live client-side
grep -iE '([0-9]{3}-[0-9]{2}-[0-9]{4}|[0-9]{13,19}|@[a-z0-9.-]+\.[a-z]{2,})' dump.sql

# (d) object-id / IDOR patterns — sequential or guessable identifiers
sqlite3 -readonly ./work/webappdb.sqlite '.schema' | grep -iE 'id|uuid|user|account'
```

Four high-value targets specific to SQLite artefacts:

- **Embedded auth material.** Mobile and desktop apps routinely cache OAuth
  access/refresh tokens, session cookies and API keys in a local SQLite DB —
  frequently in plaintext, sometimes "protected" by a static key you can
  recover from the same artefact. A live refresh token is account takeover.
- **PII at rest on the client.** Full card numbers, SSNs, health data, or
  other users' records cached locally violate the app's own data model and
  are reportable on their own merits.
- **Feature flags / entitlements.** A `features` or `entitlements` table that
  gates premium or admin functionality client-side hints at a server-side
  authorization bug — flip the concept, not the file, and test the API.
- **IDOR seed data.** Real object IDs, account numbers and tenant IDs from
  the owner's session are perfect, valid inputs for authorization testing
  against the live endpoints (Phase 5).

Treat any credential hit as sensitive: do not paste it into online JWT
decoders, pastebins or "is this key valid" services — that is itself a
disclosure. Decode and validate only locally / against the in-scope target.

### Phase 4 — First contact: validate a lead at low volume

Now, and only now, you touch the target — one minimal request to prove a
recovered secret or object reference is live:

```bash
# does the recovered access token still authenticate? (single request)
curl -s -o /dev/null -w '%{http_code}\n' \
  -H "Authorization: Bearer <recovered-token>" \
  https://api.example.com/v1/me
#   -> 200 proves the client-stored token grants live access -> ATO-class finding
```

This single call is the boundary where rate and scope discipline begin. Keep
it to the minimum needed to demonstrate impact; do not script a sweep.

### Phase 5 — Targeted active testing on the scoped subset

Feed only the specific, scoped leads into active testing — the object IDs,
endpoints and parameters the database revealed — against in-scope hosts only,
at the program's stated rate:

```bash
# IDOR: try another tenant's object id (recovered from the DB) under YOUR session
curl -s -H "Authorization: Bearer <your-session>" \
  https://api.example.com/v1/documents/<other-users-id-from-db>
#   -> 200 with someone else's document = IDOR. Test one id, capture, stop.

# feature-flag / entitlement bypass: call the gated endpoint the flag hints at
curl -s -H "Authorization: Bearer <your-session>" \
  https://api.example.com/v1/admin/export
```

Keep concurrency at one and the rate program-polite. The database told you
*where* to look; a handful of controlled requests proves the bug.

### Phase 6 — Diff snapshots: what the app writes, and when

A SQLite database is a point-in-time state. Capture it before and after an
in-app action to find what gets persisted client-side — session tokens
written on login, PII cached on a screen view, data that survives logout.
`sqldiff` ships with SQLite and shows exactly what changed:

```bash
# snapshot, perform the action in the app, snapshot again, then diff
cp app.sqlite before.sqlite
# ... log in / open the sensitive screen in the app ...
cp app.sqlite after.sqlite
sqldiff before.sqlite after.sqlite          # SQL statements that transform before -> after
```

New `INSERT`s into a tokens/cookies/cache table after login — especially if
the row survives logout — is a concrete "sensitive data stored insecurely at
rest / not cleared on logout" finding. In DB4S you can open both snapshots
and compare the suspect tables visually.

## Where the money is with sqlitebrowser

DB4S is an analysis enabler; the payouts come from what the stored data
*reveals*. Priorities, with the class, how the DB surfaces it, and realistic
dupe risk (client-storage review is less automated than URL recon, so the
findings skew lower-dupe but require you to actually obtain and read the
artefact):

| Priority | Finding class | How the DB surfaces it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Live auth token / session in client-stored DB | Phase 3(a)(b) grep over dump | High–Critical | Low–Medium |
| 2 | Exposed `.sqlite`/`.db` backup reachable over HTTP | file found in recon → opened offline | High–Critical | Medium |
| 3 | PII / payment data cached client-side at rest | table/column triage, Browse Data | High | Low |
| 4 | Hardcoded secret/API key in app-shipped DB | schema + value grep | High | Low–Medium |
| 5 | IDOR via real object IDs recovered from DB | Phase 3(d) → Phase 5 test | Medium–High | Medium |
| 6 | Sensitive data not cleared on logout | Phase 6 snapshot diff | Medium | Low |
| 7 | Client-side feature-flag / entitlement gating | `features`/`entitlements` table | Medium–High | Low |
| 8 | Weak/custom crypto keys stored alongside data | schema + value inspection | Medium–High | Low |

The best risk/reward rows are #1/#2 (a *validated* live token or an exposed
DB backup is unambiguous, high-impact, and often overlooked by hunters who
never pull or open the artefact) and #6 (the logout-persistence diff is a
clean, reproducible finding almost nobody checks).

## Command recipes

Each block pairs a command with what you should see. Flags are verified
against the DB Browser for SQLite CLI documentation (v3.13.x).

```bash
# Always-safe default: open an artefact read-only
sqlitebrowser -R ./work/evidence.sqlite
#   -> GUI opens; browsing/querying cannot modify the file. (-R == --read-only)
```

```bash
# Jump straight to a table of interest, read-only
sqlitebrowser -R -t auth_tokens ./work/app.sqlite
#   -> Browse Data tab opens on auth_tokens. (-t/--table also names the
#      target table for an import.)
```

```bash
# Run a saved analysis script and quit (scriptable corner of the GUI)
sqlitebrowser -R -s queries/triage.sql -q ./work/app.sqlite
#   -> executes triage.sql after opening, then (-q/--quit) exits.
#      -s/--sql takes a FILE, not an inline statement.
```

```bash
# Confirm the version you're documenting against
sqlitebrowser -v
#   -> prints the DB4S version (-v/--version). Current stable line: 3.13.x.
```

```bash
# Temporarily flip a setting for one run without persisting it
sqlitebrowser -o MainWindow/syncenc=1 ./work/app.sqlite
#   -> -o/--option sets group/setting=value for this run only;
#      -O/--save-option persists it; -S/--settings points at a settings file.
```

```bash
# Companion CLI triage (sqlite3 ships alongside) — fast, scriptable, read-only
sqlite3 -readonly ./work/app.sqlite '.tables'
sqlite3 -readonly ./work/app.sqlite '.schema auth_tokens'
sqlite3 -readonly ./work/app.sqlite -header -csv 'SELECT * FROM auth_tokens;'
#   -> use the CLI to sweep many files; open the interesting ones in DB4S.
```

```bash
# Recover deleted/dropped rows that may linger in free pages
strings ./work/app.sqlite | grep -iE 'token|password|secret'
#   -> SQLite does not zero freed pages by default; deleted sensitive rows
#      can survive in the file. For structured recovery use a WAL-aware tool;
#      `strings` is the quick first look. Check the -wal/-shm sidecar files too.
```

```bash
# Diff two snapshots to see what an app action persisted
sqldiff before.sqlite after.sqlite
#   -> emits the INSERT/UPDATE/DELETE statements turning before into after.
#      (sqldiff is a standard SQLite utility, separate from sqlitebrowser.)
```

## Pitfalls, noise and scope discipline

DB4S can't get you banned by the target — it never connects — but careless
handling destroys findings or crosses scope lines:

- **Editing the original artefact.** Opening evidence read-write and nudging
  a cell in Browse Data silently mutates the file and its hash. Always `-R`,
  always on a copy. This is the number-one way a good finding becomes
  unreportable.
- **Mixing out-of-scope data.** A device-wide or multi-tenant database
  contains records for apps and users that are not in your program. Reading
  them is already questionable; *testing* with another real user's data
  beyond a minimal authorization PoC is a scope and privacy violation. Scope
  your queries to the in-scope app and redact third-party data in the report.
- **Leaking recovered secrets.** Tokens, keys and JWTs pulled from the DB are
  real. Do not paste them into online decoders, pastebins, or third-party
  validators — decode locally, validate only against the in-scope target,
  redact in the report.
- **Ignoring the WAL/sidecars.** SQLite's `-wal` and `-shm` files hold
  committed-but-not-checkpointed changes; the most recent (often most
  interesting) rows can live there, not in the main `.sqlite`. Pull the whole
  set, and be aware DB4S may checkpoint on open — copy first.
- **Assuming the data is current.** A pulled database is a snapshot; a token
  in it may be expired, a cached record stale. As with any recon, confirm
  liveness (Phase 4) before claiming impact — a decoded-but-dead token is a
  weaker finding than a validated one.
- **Trusting "encrypted" at face value.** Some apps use SQLCipher or a custom
  scheme; a file that opens as garbage may be encrypted (header won't read
  `SQLite format 3`). Note it, look for the key in the same artefact, but
  don't claim exposure you can't demonstrate.
- **Over-automating in the GUI.** DB4S is interactive by design; for sweeping
  many artefacts or repeatable extraction, drive `sqlite3`/`sqldiff` from a
  script and reserve the GUI for the files that warrant a human look.

## Reporting evidence

DB4S is an analysis enabler, so the report centers on the exposed data and a
reproducible chain from artefact to live impact — not on screenshots of the
tool for their own sake:

- **Artefact provenance:** exactly where the database came from (app + version,
  the on-device path or the exposed URL, how it was obtained), plus its
  SHA-256, so the triager can see you analysed the real thing.
- **The specific table, column and row** that holds the exposure — a focused
  DB Browser screenshot of the relevant cells (with other users' data and the
  live secret redacted) is the clearest artefact. Include the query you ran.
- **The decoded content where relevant** — e.g. a JWT's header/payload claims
  (locally decoded, signature redacted) showing scope/expiry — to establish
  why the stored value matters.
- **The live confirmation** — the single minimal request/response proving a
  recovered token still authenticates or an object ID is accessible, with the
  secret redacted in the report body. This converts "the app stores X" into a
  demonstrated impact.
- **For logout/persistence findings:** the `sqldiff` output (or before/after
  DB Browser screenshots) showing the row written on login and still present
  after logout.
- **Scope statement:** note that all database analysis was performed offline
  on a copy opened read-only (no target traffic), and that the only live
  requests were the minimal in-scope validation steps at the program's rate.

## References

- DB Browser for SQLite — official site — https://sqlitebrowser.org
- DB Browser for SQLite — repository — https://github.com/sqlitebrowser/sqlitebrowser
- Command-line interface (flags, usage) — https://github.com/sqlitebrowser/sqlitebrowser/wiki/Command-Line-Interface
- Releases (current stable 3.13.x) — https://github.com/sqlitebrowser/sqlitebrowser/releases
- SQLite CLI (`sqlite3`) dot-commands reference — https://sqlite.org/cli.html
- sqldiff utility (snapshot diffing) — https://sqlite.org/sqldiff.html
- SQLite file format (header, free pages, WAL) — https://sqlite.org/fileformat2.html

*Research supplement added 2026-12-03, grounded in the DB Browser for SQLite repository, the Command-Line-Interface wiki page, and the SQLite CLI/sqldiff/file-format documentation (model: claude-opus-4-8).*
