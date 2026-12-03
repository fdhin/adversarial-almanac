---
name: "python2-jsbeautifier"
categories:
  - blackarch-webapp
version: "1.13.4"
homepage: "https://github.com/beautify-web/js-beautify"
packaged-by: [blackarch, arch, nixpkgs]
blackarch-builddate: "2021-01-18"
arch-builddate: "2026-07-01"
build-system: scripts
license: MIT
meta-checked: "2026-11-09"
github-repo: "beautify-web/js-beautify"
github-stars: 9007
github-pushed: "2026-10-19"
github-archived: false
github-issues: 452
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.7
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 102
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# python2-jsbeautifier

> Python 2 build of js-beautify: the classic JavaScript beautifier/unobfuscator as a CLI and library.

## What it's for

Recovering readable JavaScript from minified or lightly obfuscated code — webshells, tracker blobs, deobfuscated page scripts. This package pins the last Python-2-compatible release (1.13.4) of the beautify-web/js-beautify project, giving legacy hosts a `js-beautify` CLI and the `jsbeautifier` library. It reindentation-forms JavaScript only (the Python port does not handle HTML or CSS, unlike the JS sibling), supports `.jsbeautifyrc`-style editorconfig integration, and can unpack common packer wrappers so `eval(...)` blobs become plain source. On BlackArch the binary is installed as `js-beautify2` to coexist with the Python 3 package; on PyPI (`pip install jsbeautifier`) the entry point is `js-beautify`.

## Typical use cases

### Beautify a file to stdout

Quick one-off readability pass on a suspicious script.

```
js-beautify2 obfuscated.js
```

Outcome: prints the reformatted JavaScript with consistent indentation and preserved/normalized newlines to standard output; reading it as a pipe (`cat obfuscated.js | js-beautify2`) works when no filename is given.

### Rewrite files in place

Clean up a whole directory of minified scripts.

```
js-beautify2 -r '*.min.js'
```

Outcome: with `-r/--replace` each matched file is overwritten with its beautified version (globs supported); redirection to an output file is available via `-o/--outfile` when you want to keep the original.

### Control formatting

Match the project's style instead of the defaults.

```
js-beautify2 -s 4 -t obfuscated.js
```

Outcome: reformats with 4-space indent (`-s/--indent-size`) and tab indentation (`-t/--indent-with-tabs`); related knobs include `-d/--disable-preserve-newlines` and `-k/--keep-array-indentation` — combine with `-o pretty.js` to write the result elsewhere.

### Deobfuscate from Python code

Use it as a library inside a Python 2 analysis script.

```
python2 -c 'import jsbeautifier; print(jsbeautifier.beautify(open("obfuscated.js").read()))'
```

Outcome: the `jsbeautifier.beautify()` call returns the beautified source as a string, so unpacking/reformatting can be embedded in larger triage pipelines instead of shelling out.

*Provenance: no corpus evidence — derived from upstream documentation (README Python section + 1.13.4 `jsbeautifier/__init__.py` getopt CLI, verified 2026-11).*

## Bug bounty workflow with js-beautify

The one fact that shapes everything: **js-beautify is an offline reformatter.** It never touches the target. It takes JavaScript you already hold — a `.js` file, a blob from Burp, a script you pasted from a page — and reindents it into something readable. All the traffic risk lives *upstream* (how you collected the scripts) and *downstream* (what you do with the endpoints and secrets it reveals). The beautify step itself is pure local compute. That gives the workflow a clean shape: harvest JS with other tools, beautify it here to make it analyzable, mine the readable output for leads, then confirm those leads against the live target at a polite rate.

Two safety facts about *this* tool specifically, before anything else:

1. **`--eval-code` executes the target's JavaScript.** The flag is in the "Rarely needed options" block and its own help text warns it "poses a potential security issue." You are beautifying hostile, attacker-controlled, often deliberately-obfuscated code. Do **not** pass `--eval-code` on a bounty target's scripts — it runs them. Default beautify is a pure text transform and is safe; `--eval-code` is not. Leave it off.
2. **Beautifying is reading, not confirming.** A recovered endpoint or key is a *lead*. The script may be stale, dead code, a decoy, or client-side only. Nothing is a finding until you hit the live target and reproduce it.

### Phase 0 — Scope the harvest before you run it

Decide which scripts are in scope *before* you collect them. In-scope JavaScript means scripts served by in-scope hosts; a bundled third-party library (analytics, a CDN SDK, a payment widget) is usually **out of scope** and its secrets belong to someone else's program. Keep the source host next to every file you save so you never lose track of provenance:

```bash
mkdir -p js/{raw,beautified}
# save each script under a name that encodes its origin host
#   js/raw/app.example.com__main.a3f1.js
```

Beautifying is local and generates zero target traffic, so this phase is about discipline, not rate limits: only pull scripts from hosts the program lists, and quarantine them as untrusted input (see Pitfalls).

### Phase 1 — Collect the JavaScript (upstream tools)

js-beautify does not crawl; feed it. Gather the target's live scripts and the archived ones the site no longer links:

```bash
# live scripts referenced by the app
katana -u https://app.example.com -jc -silent \
  | grep -iE '\.js(\?|$)' | sort -u > js/urls-live.txt

# historical scripts the archives remember (passive)
gau --subs example.com | grep -iE '\.js(\?|$)' | sort -u > js/urls-archived.txt

# fetch them politely into js/raw/ (rate-limited; this IS target traffic)
httpx -l js/urls-live.txt -silent -rl 10 -srd js/raw
```

The archived set is pure gold for a beautifier: old bundles routinely reference endpoints and feature flags the current app has removed from the UI but not the backend.

### Phase 2 — Beautify and normalize

Turn the minified wall-of-text into reviewable source. Beautify every raw file in place into the `beautified/` tree so the originals stay pristine:

```bash
for f in js/raw/*.js; do
  js-beautify2 -s 2 -n "$f" -o "js/beautified/$(basename "$f")"
done
```

`-o/--outfile` keeps the original; `-r/--replace` would overwrite in place (use it only on copies). Add `-x/--unescape-strings` when the script hides string literals in `\xNN` hex notation — a common lightweight-obfuscation trick — so `\x61\x70\x69` becomes the readable `api`:

```bash
js-beautify2 -x -s 2 js/raw/obfuscated.js -o js/beautified/obfuscated.js
```

For `eval()`/packer-wrapped payloads, beautify first to expose the wrapper, then unpack the inner string by hand (copy the packed argument out and beautify *that*) — do **not** reach for `--eval-code` to do it automatically; that runs the payload.

### Phase 3 — Triage by value (still offline)

Mine the beautified tree for the four things client-side JS leaks, all before sending a live request:

```bash
# (a) hardcoded secrets and keys baked into the bundle
grep -rniE '(api[_-]?key|secret|token|bearer|aws_|authorization|client_secret|private_key)' js/beautified/

# (b) endpoints, API routes and hosts the UI never exposes
grep -rhoE 'https?://[a-zA-Z0-9./_-]+|["'\''`]/(api|v[0-9]+|internal|admin|graphql)[a-zA-Z0-9./_-]*' js/beautified/ | sort -u

# (c) parameter names for injection/IDOR mining
grep -rhoE '[?&][a-zA-Z0-9_]+=' js/beautified/ | sort -u

# (d) feature flags, debug toggles, commented-out routes
grep -rniE '(debug|staging|internal|test_?mode|feature[_-]?flag|is_?admin)' js/beautified/
```

Beautification is what makes (c) and (d) tractable at all: in minified code the parameter names and string constants are intact but welded into one line with mangled variable names; reindenting separates the data (URLs, keys, routes — which minifiers keep verbatim) from the renamed logic.

### Phase 4 — First contact: confirm the leads live

Now you touch the target. Convert recovered endpoints into a live surface at a program-polite rate:

```bash
httpx -l js/beautified-endpoints.txt -silent -rl 10 -timeout 10 \
      -mc 200,201,204,301,302,401,403 -o live-endpoints.txt
```

For a recovered secret, validate it with a single authenticated call against the in-scope API only — never paste it into an online "is this key valid" service; that is itself a disclosure.

### Phase 5 — Targeted active testing

Feed only the confirmed, in-scope endpoints and parameters into active testing — one controlled probe at a time, low concurrency, program rate honored. The beautified source tells you the *expected* parameter shapes, so you test deliberately instead of fuzzing blind.

### Phase 6 — Diff snapshots across deploys

A beautified bundle is a stable, line-oriented artifact, which makes it diffable — minified bundles are not (one line, variable hashes churn). Beautify the app's main bundle on each visit and diff; new lines are newly-shipped, least-reviewed code:

```bash
js-beautify2 -s 2 -n js/raw/main.$(date +%Y%m%d).js -o snap-$(date +%Y%m%d).js
diff snap-20260101.js snap-20260601.js | grep '^>'   # routes/flags added since
```

New endpoints, feature flags, or key names appearing in a diff are an early-warning feed for a target you revisit — often the fastest route to a fresh, un-dup'd finding.

## Where the money is with js-beautify

js-beautify is an enabler; the payout is in what the readable source reveals. Priorities, each with the step that reaches it and the realistic dupe risk (client-side secret hunting is heavily automated, so chase validity and the long tail):

| Priority | Finding class | Step that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Hardcoded secrets / API keys in the bundle | Phase 3(a) grep over beautified source | High–Critical | Medium — many grep, few validate |
| 2 | Hidden/undocumented API endpoints and admin routes | Phase 3(b) + Phase 4 liveness | Medium–High | Medium |
| 3 | Deobfuscated logic exposing auth/signing/crypto flaws | `-x` + manual read of beautified source | High | Low — needs real reading, rarely automated |
| 4 | Parameter names → IDOR/injection candidates | Phase 3(c) param mining | Medium–High | High |
| 5 | Feature flags / debug toggles enabling hidden functionality | Phase 3(d) grep | Medium–High | Low |
| 6 | New endpoints shipped since last review | Phase 6 snapshot diff | Varies | Low — the long tail |

Rows #3 and #5 are the best risk/reward: deobfuscating a signing or auth routine to understand *how* the client computes a token is manual work the `grep | report` crowd skips, and feature flags that flip on hidden server behavior are rarely in anyone else's automation.

## Command recipes

Each block pairs a command with what you should see. Flags are verified against the 1.13.4 `jsbeautifier/__init__.py` getopt definitions. On BlackArch the binary is `js-beautify2`; a `pip install jsbeautifier` names it `js-beautify`.

```bash
# Baseline beautify to stdout — pure local text transform, zero target traffic
js-beautify2 obfuscated.js
#   -> reindented source on stdout. Reading from stdin also works:
#      cat obfuscated.js | js-beautify2 -i     (-i / --stdin forces stdin read)
```

```bash
# Beautify to a new file, keeping the original (2-space to match most bundlers)
js-beautify2 -s 2 -n obfuscated.js -o pretty.js
#   -> pretty.js written; obfuscated.js untouched. -s/--indent-size sets width,
#      -n/--end-with-newline terminates the file cleanly. -t uses tabs instead.
```

```bash
# Decode \xNN-escaped string literals while beautifying
js-beautify2 -x obfuscated.js -o pretty.js
#   -> -x / --unescape-strings turns \x61\x70\x69 into "api" in the output,
#      exposing endpoint and key strings hidden by hex-escape obfuscation.
```

```bash
# Rewrite a whole directory in place (use on COPIES, never originals)
js-beautify2 -r -s 2 js/copies/*.js
#   -> -r / --replace overwrites each file with its beautified form.
#      Keep an untouched raw/ copy so you can always re-diff against source.
```

```bash
# Suppress "unchanged" chatter when batch-processing
js-beautify2 --quiet -r js/copies/*.js
#   -> --quiet drops the per-file "no change" notices; cleaner batch logs.
```

```bash
# Readability tweaks for dense/one-liner code
js-beautify2 -b expand -m 2 crammed.js
#   -> -b/--brace-style=expand puts braces on their own lines; valid styles:
#      collapse (default), expand, end-expand, none. -m/--max-preserve-newlines
#      caps consecutive blank lines kept (default 10).
```

## Pitfalls, noise and scope discipline

- **`--eval-code` runs the target's code — never use it on bounty scripts.** You are feeding this tool hostile, obfuscated JavaScript. `--eval-code` evaluates it in a JS interpreter; its own help text flags the security risk. Default beautify is a safe text transform. If a packed `eval(...)` blob needs unwrapping, beautify to expose the wrapper and extract the inner string manually — do not automate it with `--eval-code`.
- **Treat every input file as untrusted data.** Downloaded scripts are attacker-controlled. Save each in its own directory, never run or `import` from that directory, and pass paths as arguments — a beautifier reads text, but the surrounding triage (your own helper scripts) must not accidentally execute anything the bundle planted. Pass filenames as positional arguments, not by sourcing the directory.
- **Beautified ≠ deobfuscated.** js-beautify reindents and can undo `\xNN` escaping and packer wrappers, but it does **not** rename mangled variables, undo control-flow flattening, or decode string-array obfuscation (the heavy obfuscator.io style). For those, beautify first for readability, then reach for a dedicated deobfuscator. Reporting "I beautified it and saw a key" is only valid if the key is genuinely there, not an artifact you misread in flattened control flow.
- **Out-of-scope third-party bundles.** A target's page loads analytics, ad, and SDK scripts from other origins. Secrets and endpoints in those belong to a different program (or are meant to be public). Filter to in-scope hosts before you mine, and never test a credential you found in a third-party library against anything but the issuer you're authorized for.
- **This version's broken long flags.** In 1.13.4 the `--wrap-line-length` and `--templating` long forms are declared without an argument and don't receive a value — only the short `-w` reaches the wrap logic. `-f` maps to `--file` (an input path), *not* `--keep-function-indentation` despite the usage text's label. Prefer the short forms shown in the recipes and verify anything exotic with `js-beautify2 --help` on your installed build.
- **Python-2 end of life.** This package pins the last Py2-compatible release purely for legacy hosts; it receives no upstream fixes. For current work prefer the Python-3 `jsbeautifier` or the Node `js-beautify` (which also handles HTML/CSS, which this Python port does not). Keep this one only where a Py2-only environment forces it.
- **Secrets handling.** Recovered keys are real. Don't paste them into online validators, pastebins, or decoders — that is a disclosure. Validate only against the in-scope target with a single minimal call, and redact in the report.

## Reporting evidence

js-beautify is a recon enabler, so the report is almost never "beautifier output" — it is the finding the readable source led you to, with a reproducible trail from bundle to live proof:

- **The source script's URL and the fetch date**, so the triager can retrieve the same bundle (note that deploys rotate hashed filenames — pin the exact URL and a hash of the file you analyzed).
- **The beautify command** (`js-beautify2 -x -s 2 ...`) so the reviewer gets the same readable form; state that beautifying is a local text transform that sent no traffic to the target.
- **The relevant beautified snippet** — the few lines holding the secret, endpoint, or logic — with line context, not the whole file. Redact live secrets in the body.
- **The live confirmation** — the httpx/curl request-response proving the recovered endpoint responds or the recovered key authenticates today. This converts a client-side lead into a valid finding.
- **For injection/IDOR leads:** the parameter you recovered from the source, the payload, and before/after responses — standard PoC discipline from the downstream test.
- **Scope statement:** note that the scripts were served by in-scope hosts, that beautification was offline, and that `--eval-code` was not used (you did not execute target code).

## References

- js-beautify (beautify-web) — official repository and README — https://github.com/beautify-web/js-beautify
- jsbeautifier Python CLI/options (v1.13.4 `python/jsbeautifier/__init__.py`, getopt definitions and usage text) — https://github.com/beautify-web/js-beautify/blob/v1.13.4/python/jsbeautifier/__init__.py
- jsbeautifier on PyPI (`pip install jsbeautifier`, `js-beautify` entry point) — https://pypi.org/project/jsbeautifier/
- js-beautify Python manpage (option reference, incl. `--eval-code`, `--unescape-strings`) — https://manpages.debian.org/bookworm/jsbeautifier/js-beautify.1
- katana (ProjectDiscovery) — crawl to collect in-scope JavaScript — https://github.com/projectdiscovery/katana
- httpx (ProjectDiscovery) — rate-limited liveness/fetch — https://github.com/projectdiscovery/httpx

*Research supplement added 2026-12-03, grounded in the beautify-web/js-beautify repository and the verified v1.13.4 `python/jsbeautifier/__init__.py` getopt CLI (usage text, option-parsing block, `--eval-code`/`-x` semantics), cross-checked against the Debian/PyPI packaging (model: claude-opus-4-8).*
