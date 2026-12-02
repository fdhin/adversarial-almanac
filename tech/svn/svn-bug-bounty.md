---
technology: "Subversion (SVN)"
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
family: network-services
evidence: "1 file (see ../internal coverage ledger) — thin unit per standing rule; the evidence base supplies one executed chain (anonymous checkout → revision mining → on-disk repo loot), upstream (svnbook, Apache httpd docs, Subversion 1.7 release notes) supplies the rest"
provenance: "mined from 1 evidence file + upstream-verified: svnbook svnserve reference (default port 3690, -r/--root, conf/svnserve.conf defaults anon-access=read/auth-access=write, password-db), svnbook mod_dav_svn reference (SVNParentPath, SVNListParentPath default Off, SVNPathAuthz), svnbook repository hooks reference (post-commit REPOS REV; pre-revprop-change default-deny), Subversion 1.7 release notes (single .svn/wc.db), SANS .svn/wc.db pristine-reconstruction technique. Accessed 2026-11-12. Enrichment pass 2026-12-02: expanded to the methodology standard (triage table, deepened phases with expected outputs and evidence-capture notes, VULNERABLE/SECURE config and hook pairs, noise/scope discipline, enduring-CVE table, coverage closeout, References) from established Subversion knowledge — svnbook server-configuration and repository-hooks references, Apache mod_dav_svn directive reference, Subversion security-advisory index; framing moved detection-first/audit-first. No new web retrieval this pass: every version and CVE claim is flagged for confirmation against the official Subversion advisory before it is cited in a report, and nothing above the enrichment line was rewritten."
last-refresh: 2026-12-02
---

Companion page: [[svn|SVN overview]] — what the service is and where you will meet it. Tool reference notes live in the separate tools vault; Appendix A names the relevant tools in prose.

# SVN Bug Bounty Methodology

**Scope:** the Subversion serving surface — svnserve on 3690 (`svn://`), Apache mod_dav_svn (`http(s)://…/svn`), working-copy metadata exposure (`.svn/`, `wc.db`) on web roots, and repository internals (conf/passwd, authz, hooks) once on disk. **Out of scope:** Git services (git-exposed unit), generic Apache (http-proxy unit), the CI systems repositories feed (the observed chain continued into Azure DevOps — that is the jenkins/devops surface, not SVN's).

**Authorization:** presume written permission. Checkout/log phases are read-only and low-impact; hook modification and commits touch shared developer infrastructure — never commit to a production repo, and treat `svn update -r` working copies as disposable. Everything below is single-connection, low-volume, and evidence-oriented: the goal is to *detect and confirm* a misconfiguration with the minimum number of requests, not to exercise it at scale.

## Where the money is (triage priority)

SVN findings cluster around one structural fact: **the service defaults to anonymous read, and history is immutable**, so a quiet read often equals full source plus every secret ever committed. Work the table top-down on a fresh target.

| Priority | Class | Typical SVN shape | Typical severity |
|---|---|---|---|
| 1 | Anonymous full-repo read | `svnserve.conf` inherits the compiled default `anon-access = read`; `svn checkout svn://host/` returns the whole tree + history unauthenticated | High–Critical (Critical if tree holds live secrets) |
| 2 | Web-exposed `.svn/` metadata | A working copy was deployed (not `svn export`ed) onto a web root; `wc.db` + `pristine/` reconstruct full source — same class as an exposed `.git/` | High |
| 3 | Revision-mined secrets | A credential/key committed in an early revision and "removed" later survives forever; `svn log` + `svn cat -r` recover it | High–Critical |
| 4 | On-disk `conf/passwd` + `authz` | Post-foothold: plaintext `[users]` passwords and the path-ACL file in `conf/` | High |
| 5 | Writable hook scripts | `hooks/` writable by the service account → code execution as the svnserve/httpd user | Critical (requires write access) |
| 6 | Path-authz gaps | `mod_authz_svn` misconfigured, `SVNPathAuthz` off, or a copyfrom-path disclosure — restricted paths readable via another URL/revision | Medium–High |
| 7 | Weak / reused `password-db` creds | Plaintext passwords guessable from project vocabulary, or reused on the same host | Medium |
| 8 | Repo enumeration | `SVNListParentPath On` (upstream default Off) turns `GET /svn/` into a repo index | Low–Info |
| 9 | Service-robustness CVEs | svnserve / mod_dav_svn DoS classes — demonstrate carefully, never flood production | Low–Medium |
| 10 | `svn+ssh://` URL handling | Client-side command-injection class when a victim opens a hostile URL (CVE-2017-9800 lineage) | Context-dependent |

Phases 1–2 are the anonymous-read money path; Phases 3–4 cover authenticated and Apache-fronted surfaces; Phases 5–6 are the metadata-exposure and post-foothold loot.

## Decision tree (one screen)

1. `3690/tcp open svnserve` or an `<Location /svn>` vhost → Phase 1 (protocol probe).
2. Anonymous read works → Phase 2 (checkout + `svn log` revision mining).
3. Auth required → Phase 3 (passwd-file guesses, credential reuse from other loot).
4. Web server + suspected deployed checkout → Phase 5 (`.svn/wc.db` fetch chain).
5. On-host filesystem access → Phase 6 (repo conf/passwd, authz, hooks).

Decision point at each hop: if the quiet read (greeting, `svn ls`, one `.svn/wc.db` GET) already proves exposure, **stop escalating and capture evidence** — a single anonymous `svn ls` that returns a tree is a reportable finding on its own; you do not need the full checkout to prove anonymous read is on.

## Phase 1 — Service probe

**Precondition:** a host in scope with 3690/tcp and/or an HTTP vhost you suspect fronts SVN. Goal: confirm the service, fingerprint the capability/version band, and decide the anonymous-vs-auth branch with the fewest packets.

```bash
nmap -p 3690 -sV 198.51.100.10                         # service: svnserve Subversion
(printf ''; sleep 2) | nc 198.51.100.10 3690           # raw protocol banner
svn ls svn://198.51.100.10/                            # anonymous read test (default anon-access=read)
svn ls http://example.com/svn/                         # Apache + SVNListParentPath On → repo index
curl -s http://example.com/.svn/entries                # pre-1.7 working copy probe
curl -s -o wc.db http://example.com/.svn/wc.db         # 1.7+ probe (WC-NG)
```

Expected outputs and what they mean:

- `nmap -sV` prints `3690/tcp open svnserve Subversion` when svnserve answers. A filtered/closed 3690 with a live HTTP vhost means the Apache path (Phase 4) is the only surface.
- The raw `nc` connect returns svnserve's greeting tuple — a single line of the form `( success ( 2 2 ( ) ( edit-pipeline svndiff1 absent-entries commit-revprops depth log-revprops atomic-revprops … ) ) )`. The leading `2 2` is the *protocol* min/max version and the parenthesised tokens are the server's capability list. **Correction over the prior wording "banners leak version on connect":** svnserve does not emit a product-version string on connect; it leaks the protocol version and capability tokens, from which the Subversion release *band* is inferred, not an exact build. Record the greeting verbatim — it is your capability baseline.
- `svn ls svn://host/` on an anonymous-read repo prints the top-level entries (`trunk/ branches/ tags/` or project dirs). When anonymous read is off, `svn` instead prompts for credentials on an interactive terminal, or returns an authentication-required error non-interactively → take the Phase 3 branch.
- `svn ls http://example.com/svn/` lists repositories only when `SVNListParentPath On` (upstream default is **Off**); an index here is finding #8 and hands you every repo name.

svnserve banners leak version on connect (grab with nc: `( success ( 2 ( ) ... )` protocol line). Apache form: `SVNParentPath` locations guess repo names (`/svn/<project>`); `SVNListParentPath On` (upstream default Off) lists them for you — also try `GET /svn/!svn/vcc/default` style requests to confirm DAV svn behavior without names.

For the Apache surface, confirm DAV-svn without needing a repo name by asking the server what it is, not by brute force:

```bash
curl -s -i -X OPTIONS http://example.com/svn/                       # DAV: / Allow: headers prove mod_dav_svn
curl -s -i -X PROPFIND http://example.com/svn/<repo>/ -H 'Depth: 1' # 207 Multi-Status XML = DAV svn live
```

An `OPTIONS` response carrying a `DAV:` header and an `Allow:` list that includes `PROPFIND, REPORT, MKACTIVITY` is mod_dav_svn. A `PROPFIND` returning `207 Multi-Status` confirms the repo responds to DAV; `401` means auth is enforced at the location (Phase 3), `403`/`404` narrows the mount path.

**Evidence to capture:** the verbatim svnserve greeting; the exact `svn ls` result or auth-failure; the `OPTIONS`/`PROPFIND` status and headers. These are your fingerprint and your anonymous-read proof.

## Phase 2 — Anonymous checkout + revision mining (observed chain)

**Precondition:** Phase 1 showed anonymous read (a tree from `svn ls`). Goal: convert read access into the actual finding — source and, more valuably, the *history*, where rotated-but-immutable secrets live. Decision point: mine targeted revisions with `log`/`cat -r` before pulling a full working copy; a full `checkout` is only needed when you must prove the whole tree is disclosed.

```bash
svn checkout svn://198.51.100.10/ repo        # full tree + history, unauthenticated
cd repo && svn log                            # commit messages: rotation events, migrations, TODOs
svn log -v                                    # verbose: which paths changed per revision
svn diff -r 3:2                               # what changed between revisions
svn update -r 2                               # roll the working copy back to older creds (the observed chain did exactly this)
svn cat -r 1 conf/production.ini              # read any old file version without checkout surgery
```

Quiet-first ordering (fewer bytes, same intelligence): `svn log -l 50 svn://host/` reads recent history without a checkout; `svn log -v` names the changed paths per revision so you can target `svn cat -r <n> <path>` at exactly the config/credential files instead of rolling a working copy back and forth. Reach for `svn checkout` only to demonstrate full-tree disclosure.

Expected signals worth capturing:

- `svn log` commit messages that name systems, migrations, rotation events, or ticket IDs — these are both evidence and pivots (the observed chain's migration note named the next target's FQDN).
- A `svn diff -r N:M` on a config path showing a secret *added* in an old revision and *changed/removed* later — the textbook "deleted ≠ gone" finding. Name the exact revision in the report.
- `svn cat -r <n> <path>` returning a credential, key, or connection string from a historical revision.

Observed evidence: anonymous `svn checkout` on 3690 → `svn log` showed interesting early revisions → `svn update -r 2` recovered credentials committed then and changed later. Rules: never trust HEAD to be the interesting revision; diff old vs new for config/credential paths; commit messages name systems (migration notes in the evidence pointed at the next target's FQDN).

**Evidence to capture:** the exact `svn://` URL, the revision number(s) holding the secret, the file path, and a redacted excerpt proving the value was present — never paste the live secret into the report body; cite `r<N>:<path>` so the fix (rotation, not deletion) is actionable. Keep the working copy disposable and delete it when done.

## Phase 3 — Authentication attacks (when anon-access=none)

**Precondition:** anonymous read is off (Phase 1 forced a credential prompt). Goal: get a credential cheaply and within rules — prefer reuse and vocabulary-guided guesses over volume.

- `password-db` files are `[users] name = password` plaintext; guesses follow the project's own vocabulary (names in `svn log` output from Phase 2 if you have read-only, repo README, commit authors). Reuse credentials harvested elsewhere on the box.
- SASL-enabled svnserve (`use-sasl = true`) fronts system auth — different loot path, same reuse rule.
- Apache-fronted repos: HTTP Basic against `/svn/<repo>` — hydra-class rate-limited testing where the engagement allows.

Decision point: commit authorship (`svn log -q` shows `rN | author | …`) is a free username list even when bodies are restricted. Treat those names as the candidate set, test credential *reuse* first (the same person's leaked password elsewhere on the host), and only then consider guided guessing — never an unthrottled wordlist. See the noise-discipline section before touching HTTP Basic at any rate.

### 3.1 Config audit — the server-side control that failed (VULNERABLE/SECURE)

The whole phase exists because `svnserve.conf` inherits anonymous read by default. When you reach the file (Phase 6) or review it in an authorized config audit, this is the pair to flag:

```ini
# VULNERABLE — a freshly created repo whose conf was never tightened:
# every line of the sample is commented, so svnserve's compiled defaults apply
[general]
# anon-access = read      ← default when omitted: ANONYMOUS READ is ON
# auth-access = write
# password-db = passwd
# authz-db = authz
# realm = My First Repository
```

```ini
# SECURE — anonymous access explicitly denied; auth + path-authz required
[general]
anon-access = none          # no unauthenticated access at all
auth-access = write
password-db = passwd        # (and move real auth to SASL/system where possible)
authz-db = authz            # path-based ACLs enforced
realm = example-prod        # distinct realm → no password-file sharing across repos
```

The audit takeaway: an omitted `anon-access` line is not "unset," it is `read`. A repo is secure only when `anon-access = none` (or `read` is a deliberate, documented decision for genuinely public source). Shared `realm` values mean shared `password-db` — one cracked password unlocks every repo in that realm.

## Phase 4 — Apache mod_dav_svn enumeration

**Precondition:** an HTTP(S) vhost fronting SVN (Phase 1 `OPTIONS`/`PROPFIND` confirmed DAV svn). Goal: enumerate repos and map the per-path authorization, which on Apache is layered and frequently inconsistent across URLs.

- Directory browsing: navigate `GET /svn/<repo>/` — mod_dav_svn serves basic listings (upstream: "limited repository browsing experience" — no revision properties, but files and dirs visible).
- `SVNIndexXSLT` styling confirms the module; `SVNReposName` shows in listing titles.
- Authorization is layered: httpd auth + optional `mod_authz_svn` (`AuthzSVNAccessFile`) + `SVNPathAuthz` subrequests — different URLs can sit behind different rules; probe `/svn/<repo>/trunk` vs `/svn/<repo>/conf` separately.

Probe the layering directly: the finding is a path that *should* be restricted but answers to an anonymous or low-privilege request on one URL form while another is gated.

```bash
# same object, different access paths — mismatched results = a path-authz gap
curl -s -o /dev/null -w '%{http_code} trunk\n'   http://example.com/svn/<repo>/trunk/
curl -s -o /dev/null -w '%{http_code} secrets\n' http://example.com/svn/<repo>/trunk/secrets/
curl -s -o /dev/null -w '%{http_code} r-old\n'   "http://example.com/svn/<repo>/!svn/bc/1/trunk/secrets/"  # via an old revision resource
```

If a path is `403`/`401` at HEAD but readable through an older revision resource or a copied location, that is a path-authz disclosure (the copyfrom-path class; see CVE row). Capture both requests side by side as the proof.

### 4.1 Authz audit — layered rules that leak (VULNERABLE/SECURE)

```apache
# VULNERABLE — a bare DAV svn location with no Require: fully anonymous,
# and SVNPathAuthz short_circuit disabled means authz subrequests can be skipped
<Location /svn>
    DAV svn
    SVNParentPath /srv/svn/repos
    SVNListParentPath On            # turns GET /svn/ into a repo index
    # (no AuthzSVNAccessFile, no Require → anyone reads everything)
</Location>
```

```apache
# SECURE — authentication required, path ACLs enforced, listing off
<Location /svn>
    DAV svn
    SVNParentPath /srv/svn/repos
    SVNListParentPath Off           # upstream default; do not advertise repo names
    AuthzSVNAccessFile /etc/svn/authz
    Require valid-user
    SVNPathAuthz On                 # enforce path authz on every subrequest
</Location>
```

The `AuthzSVNAccessFile` (`authz`) itself is the ACL to read in an audit: `[repo:/trunk/secrets]` sections grant `r`/`rw` per user/group, and a `[/]` `* = r` line re-opens everything. Report the exact section that over-grants.

## Phase 5 — Web-exposed .svn/ (the .git-class finding)

**Precondition:** an HTTP(S) web root you suspect was populated by `svn checkout` rather than `svn export`. Goal: detect the leaked metadata and, only as far as needed to prove it, reconstruct source from pristine blobs.

Working copy deployed instead of `svn export` → metadata fetch chain (SANS-documented, upstream WC-NG format):

```bash
curl -s -o wc.db http://example.com/.svn/wc.db
sqlite3 wc.db 'select local_relpath, ".svn/pristine/" || substr(checksum,7,2) || "/" || substr(checksum,7) || ".svn-base" from NODES;'
curl -s -o file.svn-base "http://example.com/.svn/pristine/<2hex>/<sha1>.svn-base"   # per file
```

Detection first: before reconstructing anything, confirm the file is really a working-copy database, not an HTML error page.

```bash
curl -s -o wc.db http://example.com/.svn/wc.db
file wc.db                                   # expect: "SQLite 3.x database"
sqlite3 wc.db '.tables'                       # expect: NODES PRISTINE REPOSITORY WCROOT …
sqlite3 wc.db 'select root, uuid from REPOSITORY;'   # the source repo URL + UUID → pivot to Phase 1
```

The `NODES` query emits one `local_relpath → .svn/pristine/<2hex>/<sha1>.svn-base` mapping per versioned file (the `checksum` column stores `$sha1$<hex>`; `substr(...,7,...)` strips the `$sha1$` prefix). Add `where checksum is not null` to skip directory rows. Fetch **one or two** pristine blobs to demonstrate source recovery — not the whole tree — then stop.

`REPOSITORY` table gives the source repo URL/UUID (pivot to Phase 1 against it); `NODES` gives the full tree; pristine blobs are the unmodified base files (pre-local-edits source). Report parity with an exposed `.git/`: full source disclosure, credential mining into every config file in tree.

**Evidence to capture:** the `.svn/wc.db` URL and HTTP 200, the `file`/`.tables` output proving it is a real WC-NG database, the `REPOSITORY.root` value, and one reconstructed file proving the pristine chain works. Pre-1.7 variant: `GET /.svn/entries` (plaintext) plus `/.svn/text-base/<file>.svn-base` is the same finding on an older client.

## Phase 6 — On-disk repository loot (post-foothold)

**Precondition:** filesystem access on the host (shell, LFI, or an authorized assumed-breach stage). Goal: read the repository's own secret store and audit the execution surface (hooks).

```bash
cat /srv/svn/repos/<repo>/conf/svnserve.conf   # anon-access? password-db? realm?
cat /srv/svn/repos/<repo>/conf/passwd          # [users] plaintext passwords
cat /srv/svn/repos/<repo>/conf/authz           # path-based ACLs (who can read /trunk/secrets)
ls -la /srv/svn/repos/<repo>/hooks/            # post-commit, pre-commit, pre-revprop-change
```

Observed form: Windows host, repo root `w:\svnrepos\`, `www\conf\passwd` held usernames + hashes used for the next hop. Hooks: `post-commit REPOS-PATH REV` executes as the svnserve/httpd user — write access to `hooks/` is code execution as that user; a missing `pre-revprop-change` means revision metadata edits are blocked (default-deny), which is your gate for history-rewrite findings. `svnadmin` on disk can dump full repo history (`svnadmin dump <repo>`) — the complete secret archive in one file.

### 6.1 Hook execution surface — audit, don't trigger (VULNERABLE/SECURE)

Two independent failure modes live in `hooks/`: **filesystem permissions** (a hook writable by the service account is code execution as that account) and **unsafe scripting** (a hook that passes commit-controlled data to a shell). Audit both; do not fire a hook on production to "prove" it.

```bash
# PERMISSION AUDIT — a hook writable by the serving user is the finding
ls -la /srv/svn/repos/<repo>/hooks/
stat -c '%U %a %n' /srv/svn/repos/<repo>/hooks/*   # owner + mode of each hook
ps -o user= -C svnserve                            # which account runs the daemon
# if that account can write any executable hook → code exec as that account
```

```sh
#!/bin/sh
# VULNERABLE post-commit — commit-controlled author string reaches a shell
REPOS="$1"; REV="$2"
AUTHOR=$(svnlook author -r "$REV" "$REPOS")         # attacker controls this at commit time
eval "notify_${AUTHOR}"                             # command injection as the daemon user
```

```sh
#!/bin/sh
# SECURE post-commit — svnlook output treated as untrusted data, passed as argv, never eval'd
set -eu
REPOS="$1"; REV="$2"
AUTHOR=$(svnlook author -r "$REV" "$REPOS")
printf 'commit r%s by %s\n' "$REV" "$AUTHOR" | mail -s "commit r$REV" admin@example.com
# and: hooks owned by an admin account, NOT writable by the svnserve/httpd user
```

The `pre-revprop-change` hook is the inverse audit: Subversion refuses revision-property edits unless this hook *exists and exits 0* (default-deny). Its **absence** is the secure state for history metadata; its presence with a permissive body is what enables `svn propset --revprop` log-message rewrites. `svnadmin dump` reads the entire history to one file — treat that file as top-secret loot, store it inside your engagement workspace, and delete it on teardown.

**Evidence to capture:** the `conf/passwd` file path and user count (never the passwords themselves), the over-granting `authz` section, and for hooks the `stat` output showing owner/mode plus the daemon user — the permission mismatch *is* the proof, no execution required.

## Noise and scope discipline (what not to do at volume)

SVN surfaces are quiet and usually unmonitored, which makes restraint both polite and tactically correct — one clean request is better evidence than a thousand noisy ones.

- **One greeting, one `svn ls`.** Fingerprint with a single connect; do not reconnect-loop svnserve.
- **Mine history with `log`/`cat -r`, don't mass-checkout.** A full `svn checkout` of a large repo, repeated per revision, is heavy and unnecessary — `svn log -v` + targeted `svn cat -r` gets the same secrets for a fraction of the bytes.
- **Fetch one or two pristine blobs**, not the whole `NODES` tree, to prove `.svn/` reconstruction.
- **No unthrottled HTTP Basic brute** against Apache-fronted repos — guided, rate-limited, program-permitted guesses only; prefer credential reuse.
- **Never commit to a production repo**, never modify hooks or revprops on shared infrastructure, and treat every working copy as disposable.
- **Do not trigger DoS-class CVEs on production** to demonstrate them; describe the version exposure and, if a PoC is required, request an isolated instance.
- **`svnadmin dump` copies every secret to disk** — run it only post-foothold, with permission, and clean it up.

## CVE / known-weakness quick table

Per the methodology's "techniques over CVE archaeology" rule, this is intentionally short: Subversion is mature and slow-moving, the enduring findings are *configuration* (anonymous read, exposed `.svn/`, revision-mined secrets), and no current-year Subversion-core advisory was verified this pass. The rows below are the durable *classes* worth a version check. **Confirm every version/fixed detail against the official Subversion security advisory before citing it in a report** (see References) — do not quote a fixed version from memory.

| Component | CVE (class) | Problem (one line) | Note |
|---|---|---|---|
| svn client | CVE-2017-9800 | `svn+ssh://` URL handling → command execution when a victim opens a crafted URL/externals ref | Client-side; the enduring reason to distrust `svn:externals` and tunnel URLs. Fixed in a 1.8/1.9 patch — verify exact release |
| mod_dav_svn | CVE-2022-24070 (class) | Malicious request sequence → crash / use-after-free (DoS) | Service-robustness; demonstrate only on an isolated instance. Verify affected/fixed band |
| mod_authz_svn | CVE-2020-17525 (class) | NULL-deref DoS with in-repo authz + anonymous read on unreadable paths | Ties to the Phase 4 authz layering. Verify band |
| mod_dav_svn | CVE-2021-28544 (class) | Path-authz regression: copied (copyfrom) paths can disclose otherwise-restricted source paths/metadata | This is the Phase 4 "readable via another URL/revision" finding. Verify band |
| svnserve | CVE-2019-0203 (class) / CVE-2018-11782 (class) | Unauthenticated remote crash (DoS) in `ra_svn` request handling | Robustness only; never flood production |

The reusable point is not the CVE number: it is that **svnserve and mod_dav_svn are reachable, often old, and the authz layer is where disclosure (not just DoS) lives** — fingerprint the version band in Phase 1, then decide whether a careful, isolated-instance robustness check is even in scope.

## Disclosure notes

- Anonymous checkout = full source + history disclosure: rate critical when the tree contains credentials (state which), medium otherwise.
- `.svn/wc.db` exposure severity matches `.git/` exposure on the same host — consistent rating.
- Repo `conf/passwd` plaintext: report file path + user count, not the passwords themselves.
- History-mined credentials: name the revision so the fix (rotation, not deletion — old revisions keep it forever without a dump/filter cycle) is actionable.

## Coverage closeout — falsifiable claims

Frame coverage as claims you actively tried to *disprove*: a claim you attacked and could not break is evidence; a ticked checklist is not. For each, record the method, the request(s), and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| An unauthenticated client can read repository contents | `svn ls`/`checkout` and `GET /svn/<repo>/` require credentials (anon-access = none; Apache `Require valid-user`) |
| A deleted/rotated secret survives in history and is reachable | every credential-bearing path in `svn log -v` is either absent from history or behind auth |
| A working copy's `.svn/` metadata is served over HTTP | `GET /.svn/wc.db` and `/.svn/entries` return 403/404, and the deploy used `svn export` (no `.svn/` on the root) |
| A restricted path is readable through an alternate URL/revision | trunk/secrets returns the same 401/403 at HEAD, via `!svn/bc` old-revision resources, and via copied paths |
| The serving account can modify a hook (exec primitive) | `hooks/*` are not writable by the svnserve/httpd user; `pre-revprop-change` is absent or restrictive |
| The service version band carries a known unauth defect | the Phase 1 capability band is above the fixed release confirmed in the Subversion advisory |

The claim you can rarely close from outside: whether `conf/passwd` on disk is plaintext and who can read it — that is a host-filesystem property, stated as a deployment requirement on the operator (move to SASL/system auth, restrict `conf/` permissions), not a property observable over `svn://`.

## Appendix A — Tool mapping (prose)

- **svn client** (`ls`, `checkout`, `log -v`, `diff`, `update -r`, `cat -r`, `export`) — the entire network surface; log/diff/cat are the quiet history miners.
- **nmap / nc** — 3690 service detection, raw banner grab.
- **curl / wget** — `.svn/wc.db` and pristine blob fetches, Apache `/svn/` probing (`OPTIONS`/`PROPFIND` to confirm DAV svn).
- **sqlite3** — `wc.db` REPOSITORY/NODES/PRISTINE queries.
- **svnlook / svnadmin** — on-disk inspection and repo dumps: `svnlook author/changed/cat -r` read history without a working copy; `svnadmin dump` is the complete-history loot (post-foothold, permission-gated, clean up after).
- **hydra** — HTTP Basic testing against Apache-fronted repos (rate-limit-aware, program-permitted only).

## References

Primary sources consulted for this methodology (canonical locations; no new web retrieval this enrichment pass — version and CVE specifics are flagged above for confirmation against the advisory index before report use):

- Apache Subversion project — https://subversion.apache.org
- Subversion security advisories (authoritative for affected/fixed versions) — https://subversion.apache.org/security/
- Version Control with Subversion ("svnbook"), Server Configuration chapter — svnserve.conf (`anon-access`/`auth-access`/`password-db`/`authz-db`/`realm`), mod_dav_svn directives (`SVNParentPath`, `SVNListParentPath` default Off, `SVNPathAuthz`), repository hooks (`post-commit REPOS REV`, `pre-revprop-change` default-deny) — https://svnbook.red-bean.com
- Subversion 1.7 release notes — single `.svn/` with `wc.db` (WC-NG) — https://subversion.apache.org/docs/release-notes/1.7.html
- CVE records (confirm IDs and fixed versions at NVD / the Subversion advisory): CVE-2017-9800, CVE-2018-11782, CVE-2019-0203, CVE-2020-17525, CVE-2021-28544, CVE-2022-24070 — https://nvd.nist.gov/vuln/detail/CVE-2017-9800
- SANS technique: reconstructing source from an exposed `.svn/wc.db` via `NODES` + `pristine/` (companion [[svn|overview]] records this in the evidence base)
