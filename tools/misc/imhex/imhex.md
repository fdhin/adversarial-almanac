---
name: "imhex"
categories:
  - blackarch-misc
version: "nightly.r0.g34483cb"
homepage: "https://github.com/WerWolv/ImHex"
packaged-by: [blackarch, aur, nixpkgs]
blackarch-builddate: "2026-10-25"
build-system: cmake
license: GPL-2.0-or-later
meta-checked: "2026-11-09"
github-repo: "WerWolv/ImHex"
github-stars: 55771
github-pushed: "2026-10-09"
github-archived: false
github-issues: 423
github-match: "exact"
gh-checked: "2026-11-07"
worth: 9.2
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 772
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# imhex

> Reverse-engineering hex editor with a pattern language — and a real set of CLI utilities inside the GUI binary.

*No corpus evidence — derived from upstream documentation.*

## What it's for

ImHex (by WerWolv) is a hex editor built for reverse engineers: the Pattern Language declaratively decodes structures onto raw bytes, and the editor adds disassembly, YARA rules, data analysis, a node-based file patcher and a plugin API. It is primarily a GUI application, but the same binary exposes headless subcommands — hashing, hexdumping, file-type identification via the magic database, math evaluation, a full Pattern Language CLI and an MCP server — so many binary-inspection jobs run without opening a window. Files given as bare arguments open in the GUI (implicit `--open`); anything following a subcommand flag belongs to that subcommand. Run `imhex --help` for the complete, live subcommand table.

## Typical use cases

### Open files in the GUI

Start a reverse-engineering session with one or more binaries.

```
imhex firmware.bin
```

Outcome: the ImHex window opens with `firmware.bin` loaded; if an instance is already running, the file is forwarded to it instead of starting a second window.

### Hash a file without opening the GUI

Compute a checksum from the shell.

```
imhex --hash sha256 firmware.bin
```

Outcome: prints the SHA-256 digest of the file and exits. Available algorithms: md5, sha1, sha224, sha256, sha384, sha512.

### Hexdump a slice of a file

Get a canonical dump of one region without loading the editor.

```
imhex --hexdump firmware.bin 0 256
```

Outcome: prints a hex dump of the first 256 bytes at offset 0. Offset and size are optional (defaults: 0 and the whole file) and accept `0x`-prefixed hex values.

### Identify an unknown file

Use the magic database instead of `file`.

```
imhex --magic desc sample.bin
```

Outcome: prints the human-readable description derived from the file's magic signature; `--magic mime sample.bin` returns the MIME type instead.

### Run the Pattern Language CLI

Work with pattern files headlessly.

```
imhex --pl
```

Outcome: with no further arguments this prints the Pattern Language CLI's own usage — the entry point for validating and evaluating `.hexpat` patterns outside the GUI.

### Expose ImHex to an AI client over MCP

Start the built-in MCP interface.

```
imhex --mcp
```

Outcome: runs an MCP server over stdin/stdout — the process an MCP-capable AI client launches to inspect and manipulate data with ImHex; it exits when the client disconnects.

## Bug bounty workflow with imhex

The single most important fact about ImHex on an authorized program: **it operates on local artifacts, not the live target.** Everything it does — hashing, hexdumping, magic identification, Pattern Language decoding, YARA scanning, disassembly — happens offline against files you have already lawfully obtained (a downloaded firmware image, an extracted APK's native library, a desktop app's binary, a serialized blob captured in Burp, a thick-client installer). That has three consequences that shape the whole workflow:

1. **ImHex generates zero traffic against the scope.** Running any of its subcommands cannot violate a rate limit, trip a WAF, or DoS the target. The volume/scope risk lives entirely in how you *acquired* the artifact (the download, the APK pull, the proxied capture) and in what you do with what you *find* (a hardcoded endpoint you then probe). The binary analysis itself is inert.
2. **Everything it decodes is static evidence.** A string, an offset, a struct field, a disassembled function — ImHex shows you what is *in the file*, not what the running program does at runtime. Treat a decoded key or an interesting function as a *lead*: confirm it is live and exploitable before you report it.
3. **Headless-first saves the GUI for the hard part.** The subcommands (`--hash`, `--magic`, `--file-info`, `--hexdump`, `--pl`) triage dozens of artifacts from the shell in seconds; open the GUI only for the handful that warrant interactive pattern-authoring and disassembly. This is the opposite of launching the window on every file.

### Phase 0 — Scope the artifact set before you open anything

ImHex's offline nature does not make every file you hold in-scope to *act on*. A firmware blob may bundle third-party components the program excludes; an APK may embed SDKs you must not test. Decide the boundary first, and keep untrusted artifacts isolated:

```bash
# one artifact per directory — extracted archives/firmware are untrusted input
mkdir -p ~/scope/example-fw && cd ~/scope/example-fw
# (place the single acquired artifact here; never run build/interpreter tools from inside it)
```

Record provenance now — where each file came from and the program scope it falls under — because the report will need it.

### Phase 1 — Broad headless triage (zero GUI, zero target traffic)

Fingerprint everything from the shell before deciding what deserves the editor. Loop the cheap subcommands over the artifact set:

```bash
for f in ~/scope/example-fw/*; do
  printf '%s  ' "$(imhex --hash sha256 "$f")"
  imhex --magic desc "$f"
done
```

`--hash <algo> <file>` prints `sha256(<name>) = <hex>` (algorithms: `md5`, `sha1`, `sha224`, `sha256`, `sha384`, `sha512`); `--magic desc <file>` prints the magic-DB description (`--magic mime <file>` gives the MIME type instead). `--file-info <file>` (short `-i`) rolls several facts into one call. This pass tells you which blobs are ELF/PE/Mach-O, which are compressed/encrypted containers, and which are plain config — before you spend any interactive time.

### Phase 2 — Normalize and scope-filter the findings

Carve the interesting regions headlessly so you review structure, not a firehose of bytes. `--hexdump <file> [offset] [size]` dumps a slice (offset and size accept `0x` hex):

```bash
imhex --hexdump ~/scope/example-fw/image.bin 0x0 0x200   # header region
```

> **Argument gotcha (verified against source):** `--hexdump`'s third argument is treated as an **end offset**, not a byte length — internally it dumps `generateHexView(start, size - start, …)`. With a start of `0` the two coincide (`0 256` → 256 bytes), but with a non-zero start, pass the *ending* offset, not a count. An end below the start underflows; always give `end > start`.

For file formats you recognize, decode structure instead of eyeballing hex — point the Pattern Language CLI at a `.hexpat`:

```bash
imhex --pl run -p image.hexpat -i ~/scope/example-fw/image.bin
```

`--pl` forwards to the Pattern Language CLI, whose subcommands are `run`, `format`, `info`, and `docs` (`imhex --pl` with no args prints that CLI's help). `run` executes a pattern over an input file; `format` emits the decoded data in a chosen formatter (`-f`), turning a binary blob into inspectable JSON for `jq`.

### Phase 3 — Triage by value (still offline)

Mine the artifact for the classes a hex/structure editor is uniquely good at surfacing — all before touching the live app:

- **Hardcoded secrets and endpoints.** Strings view, byte search, and YARA rules (GUI *File → Import → YARA*, or the strings/search tooling) over the binary surface embedded API keys, bearer tokens, private keys, S3 buckets, and internal hostnames baked into firmware and thick clients.
- **File-format / parser structure.** Author a `.hexpat` for the target's custom format; a struct that trusts an attacker-controlled length or offset field is a parsing-vulnerability lead you can then fuzz. `imhex --pl info -p fmt.hexpat` summarizes a pattern; `--pl docs` generates its documentation.
- **Crypto and encoding.** The Data Processor (node graph) and `--encode`/`--decode` (`base64`, `hex`) unwrap layered encodings; the data-information/entropy view flags packed or encrypted regions worth deeper work.
- **Symbols.** `--demangle <identifier>` resolves a mangled C++/Rust symbol pulled from a binary into a readable name while you map the attack surface.

### Phase 4 — First contact: validate a lead against the live, in-scope target

Now, and only now, you touch the program — and only to confirm something ImHex *found*. If you extracted an endpoint or a credential, validate it at low volume within scope:

```bash
# a hostname/endpoint ImHex surfaced in the binary — confirm it resolves/responds, politely
curl -s -o /dev/null -w '%{http_code}\n' https://internal-api.example.com/v1/status
```

A decoded secret is validated with a *single* minimal authenticated call against the in-scope target — never pasted into third-party "is this key valid" services, which is itself a disclosure.

### Phase 5 — Targeted active testing driven by the structure you decoded

Feed only what the analysis justified into active testing. A length/offset field your `.hexpat` proved is attacker-controlled becomes a focused malformed-input case; a deserialization format you mapped becomes a crafted-payload test — one controlled request at a time, within the program's stated rate, not a blind fuzz of the live endpoint.

### Phase 6 — Diff artifact versions for newly-shipped (least-reviewed) code

Binaries are a time series too. Hash and structurally diff two releases of the same app/firmware to spot what changed — new code is the least-reviewed code. The cheap first cut is headless:

```bash
imhex --hash sha256 old/app.bin
imhex --hash sha256 new/app.bin        # differ? the artifact changed — investigate
```

Then open both in the GUI (or run the same `.hexpat` over each and `diff` the `--pl format` JSON) to localize *what* moved: a new config field, an added endpoint table, a changed struct. Re-run your Phase 3 secret/format triage on the delta.

## Where the money is with imhex

ImHex's job is static artifact analysis; the payouts come from what that analysis *reveals* and you then validate. Priorities, with the ImHex feature that reaches each class:

| Priority | Finding class | ImHex feature that reaches it | Typical severity |
|---|---|---|---|
| 1 | Hardcoded secrets in firmware/thick-client (API keys, private keys, tokens) | Strings/byte search, YARA, `--pl format` over config structs | High–Critical |
| 2 | Custom file-format parsing bugs (length/offset trust, OOB) | Pattern Language (`.hexpat`) decode of attacker-controlled structs | High–Critical |
| 3 | Insecure deserialization / proprietary wire format | Pattern Language + Data Processor node graph | High |
| 4 | Embedded internal endpoints / hidden API surface | Strings + `--magic`/`--file-info` triage, then live validation | Medium–High |
| 5 | Weak/rolled-your-own crypto, hardcoded IVs/keys | Entropy view, `--decode`, disassembly | Medium–High |
| 6 | Firmware secrets after extraction (keys, certs, creds in a blob) | `--hexdump` + pattern decode of extracted regions | High |
| 7 | Symbol/structure recovery enabling further RE | `--demangle`, disassembler, Pattern Language | Info (enabler) |

The two best risk/reward rows are #1 and #2: hardcoded secrets because the finding is concrete and often high-impact once you *validate* the credential (presence alone gets triaged as theoretical), and custom-format parsing bugs because a `.hexpat` that proves a field is attacker-controlled turns a vague "it parses binary input" into a demonstrable, reproducible defect few hunters bother to model.

## Command recipes

Each block pairs a verified subcommand with what you should see. All are offline and generate no target traffic. Flag names are verified against the `IMHEX_PLUGIN_SUBCOMMANDS()` registration table in `plugin_builtin.cpp`.

```bash
# Fingerprint an artifact set headlessly (hash + type), no GUI
for f in ./artifacts/*; do imhex --hash sha256 "$f"; imhex --magic desc "$f"; done
#   -> sha256(<name>) = <hex>, then the magic description, per file.
#      --magic takes exactly: mime | desc, then the file.
```

```bash
# Roll up file facts in one call
imhex --file-info ./artifacts/app.bin        # short form: imhex -i ./artifacts/app.bin
#   -> consolidated information about the file.
```

```bash
# Hex-dump a header/region (offset + END offset, both accept 0x)
imhex --hexdump ./artifacts/image.bin 0x0 0x100
#   -> canonical dump of bytes 0x0..0x100. Third arg is an END offset, not a length.
#      With offset 0 it coincides with a count; with a non-zero start, give the end.
```

```bash
# Decode a custom format with the Pattern Language CLI
imhex --pl run -p ./patterns/image.hexpat -i ./artifacts/image.bin
imhex --pl format -p ./patterns/image.hexpat -i ./artifacts/image.bin -f json | jq .
#   -> run executes the pattern; format emits decoded data (here JSON) for scripting.
#      Subcommands: run, format, info, docs. `imhex --pl` alone prints the CLI help.
```

```bash
# Summarize / document a pattern you are authoring
imhex --pl info -p ./patterns/fmt.hexpat
imhex --pl docs -p ./patterns/fmt.hexpat -o fmt-docs.md
#   -> info prints a summary of the pattern; docs renders its documentation.
```

```bash
# Peel layered encodings pulled from a binary
imhex --decode base64 'ZXhhbXBsZQ=='      # algorithms: base64, hex
imhex --encode hex 'example'
#   -> the decoded/encoded string. --encode/--decode each take: <algorithm> <string>.
```

```bash
# Resolve a mangled symbol lifted from the binary
imhex --demangle _ZN7example3fooEv
#   -> the demangled, human-readable symbol name.
```

```bash
# Evaluate an offset/size calculation without a calculator
imhex --calc '0x8000 + 512 * 4'
#   -> the numeric result; all trailing args are joined and evaluated.
```

```bash
# Diff two releases: cheap hash first, then structural
imhex --hash sha256 ./old/app.bin ; imhex --hash sha256 ./new/app.bin
#   -> compare digests; if they differ, decode both with the same .hexpat and diff.
```

```bash
# Expose ImHex to an MCP-capable AI client (stdin/stdout)
imhex --mcp
#   -> runs the MCP server; it exits when the client disconnects. Launched BY the
#      client, not typed interactively.
```

## Pitfalls, noise and scope discipline

ImHex never touches the target, so it won't get a *hunter* throttled — but sloppy handling of what it reveals absolutely can burn a report or breach scope. The failure modes:

- **Treating a decoded string as a finding.** A hardcoded-looking key or endpoint in a binary is a *lead*. Reporting "the APK contains `API_KEY=...`" without proving the key still works, or that the endpoint is live and in-scope, gets closed as theoretical. Always attach a live validation.
- **`--hexdump`'s end-offset trap.** The third argument is an **end offset**, not a byte count (verified in source). `--hexdump f 0x1000 0x40` dumps *nothing useful* if you meant 0x40 bytes — pass `0x1040` as the end. An end below the start underflows the size. When in doubt, dump from offset 0.
- **Untrusted artifacts are untrusted input.** Firmware images, extracted archives, and downloaded binaries are hostile data. Keep each in its own directory, never run an interpreter or build tool from inside it (a planted `json.py`/`CMakeLists.txt` can execute on import/build), and pass paths as arguments — which is exactly how ImHex's subcommands consume them.
- **Leaking secrets during analysis.** A credential ImHex surfaces must not be pasted into online decoders, pastebins, or validity-checker sites — that is a disclosure. Decode and validate only locally and against the in-scope target; redact it in the report.
- **Acquisition is where scope lives.** ImHex is inert, but *getting* the artifact may not be: pulling an APK, downloading firmware, or capturing a blob must itself be authorized and in-scope. The analysis being passive does not retroactively authorize the acquisition.
- **Scope creep via bundled third parties.** Firmware and apps embed SDKs, libraries, and components the program excludes. A secret or bug in a third-party component is often out of scope or belongs to a different vendor — check the program boundary before you act on it.
- **Nightly/rolling builds.** The packaged build string here (`nightly.r0.g...`) is a rolling snapshot; the upstream stable line is the 1.3x series (latest release v1.38.1). Subcommand behavior can shift between nightlies — `imhex --help` prints the live, authoritative subcommand table for *your* build, and the flag names above are verified against the current registration source.

## Reporting evidence

ImHex is an analysis enabler, so the report is almost never "ImHex output" — it is the validated finding ImHex *led you to*, plus a reproducible trail from artifact to live proof:

- **Artifact provenance and integrity:** the exact file analyzed, where it was lawfully obtained (the download URL / APK source / capture), and its hash (`imhex --hash sha256 <file>`) so the triager can confirm they are looking at the same bytes.
- **The exact subcommand or pattern** that surfaced the lead — the `--hexdump` offsets, the `.hexpat` you ran, or the strings/YARA rule — so the discovery is reproducible rather than asserted.
- **The decoded evidence in context:** the struct/offset or the located secret, shown as the hex region plus its Pattern Language interpretation, so the triager sees *why* the bytes mean what you claim.
- **The live confirmation** — for an embedded endpoint, the request/response proving it exists and is in-scope; for a parsing bug, the malformed input and the crash/misbehavior; for a secret, one minimal authenticated call proving validity (secret redacted in the report body).
- **Scope statement:** note explicitly that the ImHex analysis was offline and generated no target traffic, that the artifact was acquired within authorization, and that all live validation stayed within the program's stated scope and rate.

## References

- ImHex (WerWolv/ImHex) — official repository and README — https://github.com/WerWolv/ImHex
- ImHex CLI subcommand registration (`IMHEX_PLUGIN_SUBCOMMANDS()`), verified flag table — https://raw.githubusercontent.com/WerWolv/ImHex/master/plugins/builtin/source/plugin_builtin.cpp
- ImHex CLI handlers (`--hash`/`--magic`/`--hexdump`/`--encode`/`--decode`/`--demangle`/`--calc`/`--mcp` behavior and arg handling) — https://raw.githubusercontent.com/WerWolv/ImHex/master/plugins/builtin/source/content/command_line_interface.cpp
- ImHex latest release (v1.38.1) — https://github.com/WerWolv/ImHex/releases/latest
- Pattern Language CLI (`run`/`format`/`info`/`docs` subcommands) — https://github.com/WerWolv/PatternLanguage/tree/master/cli/source/subcommands
- ImHex Pattern Language documentation — https://docs.werwolv.net/pattern-language
- ImHex project documentation — https://docs.werwolv.net/imhex

*Research supplement added 2026-12-03, grounded in the WerWolv/ImHex repository — the `IMHEX_PLUGIN_SUBCOMMANDS()` registration table (`plugin_builtin.cpp`), the CLI handler source (`command_line_interface.cpp`), and the WerWolv/PatternLanguage CLI subcommand sources — at https://github.com/WerWolv/ImHex (model: claude-opus-4-8).*
