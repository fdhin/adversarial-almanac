---
name: "ghidra"
categories:
  - respond
version: "12.1.2-2"
homepage: "https://ghidra-sre.org/"
origin: "arch"
arch-repo: "extra"
packaged-by: [arch, kali, nixpkgs]
arch-builddate: "2026-06-29"
build-system: java
meta-checked: "2026-11-09"
github-repo: "NationalSecurityAgency/ghidra"
github-stars: 98508
github-pushed: "2026-11-06"
github-archived: false
github-issues: 2190
github-match: "search"
gh-checked: "2026-11-07"
worth: 9.4
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 3192
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# ghidra

> Reverse-engineering workbench with a rich GUI, a code decompiler, and a scriptable headless mode for batch analysis.

## What it's for

Understanding unknown binaries: import a PE/ELF/Mach-O/firmware image, let auto-analysis map code and data, then read C-like decompiled source, walk cross-references and defined strings, rename and retype variables to recover intent, and patch or export the result. Analysis state is saved in a local project directory so work resumes where it left off, and the same engine runs without the GUI via `analyzeHeadless` for scripted batch triage and exports. It is an analysis workbench, not a debugger and not a hardened sandbox — analyze untrusted binaries in a disposable VM, and treat project archives (`.gpr`/zip) received from others as untrusted input, since the XML inside projects has historically been a working attack vector against the analyst's own machine.

## Typical use cases

### Launch the GUI and analyze a binary interactively

Open a project and import a sample for interactive reversing.

```
./ghidraRun
```

Outcome: the project window opens; File → New Project creates a local project, File → Import File loads the binary with a format/loader summary, and answering Yes to the analysis prompt runs full auto-analysis. The program then opens in the Code Browser with disassembly, the decompiler pane, and the symbol tree; for Windows PE files with symbols, File → Load PDB File restores function names before you start reading code.

### Analyze a single binary headlessly

Run the full import-and-analyze pipeline with no GUI, e.g. on a server or inside a triage script.

```
analyzeHeadless /cases/ghidra Triage -import target.exe
```

Outcome: the project is created on the fly at the given location (named `Triage`) if it does not already exist, `target.exe` is imported, auto-analysis runs, and the analyzed program is saved into the project. Progress and the import/analysis summary go to the console and a log file; a nonzero exit code flags import or analysis failure.

### Import and analyze a directory of samples

Process a whole batch of binaries in one run.

```
analyzeHeadless /cases/ghidra Batch -import /cases/samples -recursive
```

Outcome: every binary found under `/cases/samples` is imported and analyzed into the `Batch` project; add `-overwrite` to re-import a program that already exists instead of having it skipped.

### Run a script after analysis (postScript)

Attach scripted triage to the import pipeline instead of clicking through the GUI.

```
analyzeHeadless /cases/ghidra Triage -import target.exe -postScript FindPotentialDecompilerProblems.java
```

Outcome: after auto-analysis completes, the script runs inside the tool with full access to the program; `FindPotentialDecompilerProblems.java` ships with the decompiler and lists functions whose decompilation looks suspect, such as parameters it could not recover. For custom scripts pass `-scriptPath /cases/scripts` before `-postScript myscript.py`; tokens after the script name are handed to the script as arguments.

### Re-run scripts on an already-analyzed program

Iterate on scripts without paying for analysis twice.

```
analyzeHeadless /cases/ghidra Triage -process target.exe -noanalysis -readOnly -postScript myscript.py
```

Outcome: the saved program is opened and the script runs against the existing analysis; `-noanalysis` skips re-analysis entirely and `-readOnly` writes nothing back to the project — safe for repeated scripted queries over a stable corpus.

### Export decompiled source for a binary

Produce C-like source for review, grepping, or diffing outside the tool.

```
analyzeHeadless /cases/ghidra Triage -import target.exe -scriptPath /cases/scripts -postScript ExportDecompiledSource.py
```

Outcome: a custom postScript walks all functions through the decompiler API and writes source files to disk. The GUI equivalent is File → Export Program with format C/C++, which writes a single decompiled `.cpp` with no scripting at all.

### Patch a binary and export the patched copy

Apply the byte-level fix found during analysis and produce a runnable modified binary.

```
./ghidraRun
```

Outcome: in the Code Browser, patch instructions or data bytes in the listing via the context-menu patch commands, then File → Export Program in the original format (ELF, PE, ...) writes the patched binary to disk; deploy that exported file in place of the original to dynamically test the fix.

## Bug bounty workflow with ghidra

Most bug-bounty value flows through web and API testing, but a growing share of programs put **compiled artifacts** in scope: IoT/router firmware, thick desktop clients, Android/iOS native libraries (`.so`/dylib inside an APK/IPA), game and DRM clients, and vendored binaries shipped in a web app's download. Ghidra is the tool that turns those opaque blobs into readable code so you can find the memory-corruption, auth-bypass, hardcoded-secret and crypto bugs that a black-box fuzzer or web scanner never reaches. Three facts shape the whole workflow:

1. **Static analysis sends zero traffic to the target's live service.** Pulling a firmware image or an APK from the vendor's own download page and reversing it locally is passive against the production service — the risk lives in *how you got the artifact* (must be in scope and lawfully obtained) and in *what you do with the finding* (a PoC against a live device or endpoint is where active-testing rules apply).
2. **The decompiler is an interpretation, not ground truth.** Ghidra's C output is a best-effort reconstruction: it mislabels types, invents variables, mis-recovers stack layout, and silently drops code the analyzer could not reach. Every finding read off the decompiler is a *hypothesis* until you confirm it in the disassembly and, for anything you report, against a running instance.
3. **The sample is hostile and so is the project file.** You are importing attacker-controlled bytes into a Java application with a large parser surface, and `.gpr`/project archives from others have historically carried working exploits against the analyst's own machine. Isolation is not optional — see Phase 0.

### Phase 0 — Scope the artifact and isolate before you import

Confirm the binary itself is in scope and lawfully obtained (a firmware image from the vendor's public download portal; an APK the program authorizes you to decompile; a client the EULA/program rules permit reversing — some explicitly forbid it even when the web app is open). Then isolate:

```bash
# analyze untrusted samples in a disposable VM with no credentials and no host mounts.
# keep the sample and any received .gpr project archive OUT of your working tree until imported.
mkdir -p /cases/incoming && mv ~/Downloads/firmware.bin /cases/incoming/
```

Treat a project archive someone hands you (`.gpr`, zipped project) as untrusted input, not as pre-done work — import the raw binary yourself rather than opening their project where practical.

### Phase 1 — Broad static intake (headless, batched)

For a single target, import and auto-analyze; for a firmware root full of extracted binaries, batch it. Bound per-file analysis so one pathological binary can't stall the run:

```bash
# single artifact, create project on the fly
analyzeHeadless /cases/ghidra Bounty -import /cases/incoming/libtarget.so

# whole extracted-firmware tree, with a per-file ceiling and bounded CPU
analyzeHeadless /cases/ghidra Firmware -import /cases/rootfs -recursive \
  -analysisTimeoutPerFile 900 -max-cpu 4 -log /cases/ghidra/analysis.log
```

`-recursive` walks the directory; `-analysisTimeoutPerFile` (seconds) caps auto-analysis per binary; `-max-cpu` keeps the batch from saturating the VM. Add `-overwrite` to re-import binaries already in the project instead of skipping them. Firmware images are not binaries — extract the filesystem first (`binwalk`/`unblob`) and point Ghidra at the resulting ELF/`.so` tree.

### Phase 2 — Inventory and normalize (still static)

Before reading any function, build the cheap maps that tell you where to look. A postScript over the analyzed program is the headless way; the GUI equivalents are the Symbol Tree, Defined Strings, and the Imports/Exports in the Symbol Tree.

```bash
# re-run scripts against the saved analysis without paying for analysis again
analyzeHeadless /cases/ghidra Bounty -process libtarget.so -noanalysis -readOnly \
  -scriptPath /cases/scripts -postScript InventoryStringsAndImports.py
```

`-process` opens the already-analyzed program, `-noanalysis` skips re-analysis, and `-readOnly` guarantees the script writes nothing back — safe to repeat over a stable corpus. What you are harvesting: the imported-function list (which dangerous libc/OS calls are even present), the defined strings (format strings, paths, URLs, error text that names the subsystem), and the export table (the attack surface a caller can reach).

### Phase 3 — Triage by value (static sink- and secret-hunting)

Point the analysis at the four classes compiled targets leak that web recon never sees. All static, all before any live PoC:

```
# (a) dangerous sinks — xref each to find attacker-reachable call sites
#     memory: strcpy strcat sprintf vsprintf gets memcpy memmove alloca
#     format: printf/fprintf/syslog called with a NON-constant format arg
#     command: system popen exec* — classic in IoT/router firmware
#     Use Search → For Strings and the Symbol References (xrefs) on each import.

# (b) hardcoded secrets — defined strings + data xrefs
#     API keys, passwords, private keys, JWT secrets, hardcoded creds,
#     backdoor/maintenance accounts, AES/HMAC keys baked into .rodata.

# (c) weak/custom crypto — imports of DES/MD5/ECB, or a hand-rolled routine
#     reached from an auth/license/update path.

# (d) auth & update logic — functions named/stringed check_login, verify_sig,
#     is_admin, firmware_update: the decompiled control flow often reveals a
#     bypass (strcmp against a constant, signature check that ignores failure).
```

The workflow for each candidate is the same: find the sink (an import or a string), list its cross-references (right-click → References To, or the headless `getReferencesTo`), and decompile each calling function to see whether attacker-controlled input reaches it unchecked. A `system()` whose argument is built from an HTTP parameter in a router's web handler is a command-injection report; a `memcpy` whose length comes from an unchecked packet field is a buffer-overflow candidate.

Point (b) deserves the same care as any leaked-secret finding: a key extracted from `.rodata` is sensitive. Validate it only against the in-scope target, never paste it into third-party "is this valid" services, and report with the secret redacted.

### Phase 4 — Confirm the hypothesis (disassembly, then minimal dynamic proof)

A decompiler artifact is not a bug. Before reporting, confirm twice:

- **In the disassembly** — read the actual instructions at the sink to rule out a decompiler misread (a bounds check Ghidra hoisted out of view, a length that is actually constant). Retype variables and rename as you go so the C output stabilizes.
- **Against a running instance, at low volume** — this is the boundary where active-testing rules apply. Reproduce on a device/instance you are authorized to test: a single crafted request that triggers the crash, or one call that proves the hardcoded credential still authenticates. Keep it to the minimum needed to demonstrate impact; do not loop a crash against shared infrastructure.

Pair Ghidra with a debugger (gdb, or Ghidra's own Debugger module) to confirm the crash maps to the instruction you identified — the register state at the fault is the evidence that converts a static hypothesis into a reproducible vulnerability.

### Phase 5 — Targeted deep analysis on the scoped subset

For the handful of functions that survived triage, go deep: trace taint from the untrusted source (a packet field, an HTTP parameter, an IPC message) to the sink, decompiling every function on the path and retyping structures until the data flow is unambiguous. Export the decompiled source for the subsystem so you can grep and diff it outside the tool:

```bash
analyzeHeadless /cases/ghidra Bounty -process libtarget.so -noanalysis -readOnly \
  -scriptPath /cases/scripts -postScript ExportDecompiledSource.py
```

The GUI equivalent is File → Export Program, format C/C++, which writes one decompiled `.cpp`. Keep the exported source as the artifact you annotate and quote in the report.

### Phase 6 — Patch/version diffing for new and fixed bugs

Firmware and clients ship updates; the diff between two versions is a map to both freshly-introduced bugs and silently-patched ones (a 1-day you can weaponize against unpatched devices still in scope). Import both versions into the same project and correlate functions:

```bash
analyzeHeadless /cases/ghidra Diff -import /cases/fw-v1/libtarget.so
analyzeHeadless /cases/ghidra Diff -import /cases/fw-v2/libtarget.so
```

Then correlate: **Version Tracking** (GUI) matches functions between the two programs and flags those whose body changed; **BSim** finds structurally-similar functions across a corpus (useful to locate the same vulnerable routine in a sibling product). The lowest-tech, most reliable approach is to export decompiled C for both versions (Phase 5) and `diff` the two trees — changed functions between a vulnerable and a patched release concentrate exactly where the security fix landed.

## Where the money is with ghidra

Ghidra's job is to make compiled code readable; the payouts come from the bug classes that only static analysis of a binary surfaces. Priorities, with the Ghidra capability that reaches each and the realistic context:

| Priority | Finding class | Ghidra capability that reaches it | Typical severity | Where it lives |
|---|---|---|---|---|
| 1 | Command injection (`system`/`popen` on attacker input) | Import xref → decompile caller | High–Critical | IoT/router/CPE web handlers |
| 2 | Hardcoded secrets / backdoor accounts | Defined strings + data xrefs | High–Critical | Firmware, thick clients, native libs |
| 3 | Memory corruption (overflow in a parser) | `memcpy`/`strcpy` xref → taint trace | High–Critical | Packet/file-format parsers |
| 4 | Auth / signature-check bypass | Decompile the verify path, read control flow | High–Critical | Login, license, firmware-update logic |
| 5 | Weak/custom crypto, predictable keys | Crypto import or hand-rolled routine | Medium–High | Update, licensing, token signing |
| 6 | Patched 1-day reusable on in-scope devices | Version Tracking / BSim / source diff (Phase 6) | Varies | Across firmware versions |
| 7 | Format-string bugs (non-constant format arg) | `printf`-family xref review | Medium–High | Logging/error paths |
| 8 | Logic flaws from recovered business logic | Decompile + retype the relevant module | Medium–High | License checks, client-side gates |

The best risk/reward rows are #1 and #2: command injection and hardcoded credentials in consumer-network and IoT firmware are common, high-impact, and often missed because reversing the binary is more work than most hunters will do — the barrier to entry *is* the edge. #6 (patch diffing) is the specialist play: a fix in the latest firmware, understood via the diff, is directly reportable against the large population of in-scope devices that have not updated.

## Command recipes

Each block pairs a command with what you should see. Flag names and casing are verified against the Ghidra Headless Analyzer README.

```bash
# Single-artifact import + full auto-analysis, project created on the fly
analyzeHeadless /cases/ghidra Bounty -import /cases/incoming/libtarget.so
#   -> project "Bounty" created if absent; libtarget.so imported, analyzed, and
#      saved. Loader/analysis summary + a nonzero exit on failure go to console.
```

```bash
# Batch a firmware tree with per-file timeout and CPU cap
analyzeHeadless /cases/ghidra Firmware -import /cases/rootfs -recursive \
  -analysisTimeoutPerFile 900 -max-cpu 4 -log /cases/ghidra/analysis.log
#   -> every binary under rootfs imported+analyzed; each file capped at 900s of
#      analysis; at most 4 cores; full log written to analysis.log. Add -overwrite
#      to re-import files already present instead of skipping them.
```

```bash
# Re-run a script against a saved program WITHOUT re-analyzing (read-only, repeatable)
analyzeHeadless /cases/ghidra Bounty -process libtarget.so -noanalysis -readOnly \
  -scriptPath /cases/scripts -postScript MySink.py arg1 arg2
#   -> opens the stored analysis, runs MySink.py with args, writes nothing back.
#      -postScript takes the script NAME (found via -scriptPath / default dirs),
#      not a path; tokens after the name are passed to the script.
```

```bash
# Flag decompiler trouble spots (ships with Ghidra, no custom code)
analyzeHeadless /cases/ghidra Bounty -process libtarget.so -noanalysis -readOnly \
  -postScript FindPotentialDecompilerProblems.java
#   -> lists functions whose decompilation looks suspect (unrecovered params,
#      etc.) so you don't trust a misread sink. Confirm each in disassembly.
```

```bash
# Run a script BEFORE analysis (e.g. set loader/options) and one after
analyzeHeadless /cases/ghidra Bounty -import target.exe \
  -preScript SetUp.py -postScript Triage.py
#   -> -preScript runs before auto-analysis, -postScript after. Both repeatable.
```

```bash
# Force processor/loader for a raw/headerless blob (e.g. a flat firmware image)
analyzeHeadless /cases/ghidra FW -import /cases/incoming/flash.bin \
  -processor ARM:LE:32:v8 -loader BinaryLoader -loader-baseAddr 0x8000000
#   -> import a raw binary with an explicit language and base address. -cspec
#      (compiler spec) may be added and REQUIRES -processor. Loader args use the
#      -loader-<argName> form (BinaryLoader: -loader-baseAddr/-loader-length/...).
```

```bash
# Throwaway analysis: create a project just for this run and delete it after
analyzeHeadless /cases/ghidra Scratch -import sample.bin -deleteProject
#   -> imports, analyzes, then deletes the project created THIS session. A
#      pre-existing project is never deleted. Good for one-shot triage in a VM.
```

```bash
# Export decompiled C for offline review/grep/diff (custom postScript or GUI)
analyzeHeadless /cases/ghidra Bounty -process libtarget.so -noanalysis -readOnly \
  -scriptPath /cases/scripts -postScript ExportDecompiledSource.py
#   -> writes decompiled source to disk. GUI equivalent: File -> Export Program,
#      format C/C++ -> one .cpp. Diff two versions' exports for patch analysis.
```

## Pitfalls, noise and scope discipline

Ghidra won't get you banned from a program — it doesn't touch the live service — but the work around it has sharp edges:

- **Analyzing untrusted samples unisolated.** You are importing hostile bytes into a Java app with a broad parser surface; and received `.gpr`/project archives have been a *working* attack vector against the analyst's machine (malicious XML inside the project). Always work in a disposable VM with no host mounts and no credentials; prefer importing the raw binary over opening someone else's project.
- **Trusting the decompiler as ground truth.** Ghidra's C is a reconstruction — wrong types, invented variables, mis-recovered stack frames, and code the analyzer never reached are all routine. A "bug" visible only in the decompiler and never confirmed in disassembly (and against a running target) gets closed as not-reproducible. Confirm twice (Phase 4).
- **Reversing out-of-scope or disallowed artifacts.** The binary must itself be in scope and lawfully obtained. Some programs' rules — and some EULAs — forbid decompiling a client even when the web app is open; a firmware image must come from an authorized source, not a leaked or third-party dump. Check before you import.
- **Treating a static finding as a live finding.** A `system()` call reachable *in theory* is a lead, not a vulnerability. The report needs the live PoC — the crafted request or crash against an authorized instance — exactly as any active finding does. Don't report "the binary contains a call to strcpy."
- **Mishandling extracted secrets.** Keys and credentials pulled from `.rodata` are sensitive. Do not paste them into online decoders or validity-check services; validate only against the in-scope target, redact in the report.
- **Auto-analysis timeouts and resource blowups.** Large or obfuscated binaries can run auto-analysis for a very long time or exhaust memory. Bound batches with `-analysisTimeoutPerFile` and `-max-cpu`, and raise Ghidra's JVM max heap (`MAXMEM` in `support/analyzeHeadless`/launch config) for huge images rather than letting the run thrash.
- **Not the whole pipeline.** Firmware must be unpacked first (`binwalk`/`unblob`); packed/obfuscated code may need unpacking or dynamic dumping before Ghidra sees real code; and confirming reachability usually needs a debugger. Ghidra is the reading tool in a chain, not the chain.

## Reporting evidence

Ghidra findings are code-comprehension findings, so the report must let a triager re-derive the bug from the shipped artifact and see its live impact:

- **The artifact identity** — exact file name, version, and a hash (`sha256`) of the binary you analyzed, plus where it was obtained (the vendor download URL / APK), so the triager can reproduce from the same bytes.
- **The decompiled evidence** — the relevant decompiled function with the vulnerable line highlighted, the **address** of the sink, and the cross-reference chain from the untrusted source to it. Quote the disassembly at the sink too, since that is the ground-truth confirmation.
- **The live proof of impact** — the request/input that triggers the bug against an authorized instance, and the result (crash with register/stack state from the debugger, the injected command's output, the authenticated call proving a hardcoded credential works). This is what converts a static read into a valid vulnerability.
- **For secret/crypto findings** — where in the binary the key/credential lives (section + address), proof it is still valid against the in-scope target (minimal, redacted), and the affected code path.
- **For patch-diff (1-day) findings** — the two versions diffed, the changed function, and your reasoning that the change is a security fix, plus the PoC against still-vulnerable in-scope devices.
- **Scope statement** — note that static analysis generated no traffic against the production service and that all dynamic validation stayed within the program's authorized scope and rate.

## References

- Ghidra — official repository and releases — https://github.com/NationalSecurityAgency/ghidra
- Ghidra project site — https://ghidra-sre.org/
- Ghidra Headless Analyzer README (analyzeHeadless options, verified for flag names/casing) — https://ghidradocs.com/12.0_PUBLIC/support/analyzeHeadlessREADME.html
- Ghidra scripting / headless docs — https://github.com/NationalSecurityAgency/ghidra/tree/master/GhidraDocs
- Ghidra releases (version/build) — https://github.com/NationalSecurityAgency/ghidra/releases
- binwalk — firmware extraction (prerequisite to importing a firmware filesystem) — https://github.com/ReFirmLabs/binwalk
- unblob — firmware/container extraction — https://github.com/onekey-sec/unblob

*Research supplement added 2026-12-03, grounded in the NationalSecurityAgency/ghidra repository and the Headless Analyzer README (flag names and casing verified against support/analyzeHeadlessREADME.html) (model: claude-opus-4-8).*
