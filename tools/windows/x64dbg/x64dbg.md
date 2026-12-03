---
name: "x64dbg"
categories:
  - blackarch-windows
version: "2025.07.04"
homepage: "https://github.com/x64dbg/x64dbg/releases"
packaged-by: [blackarch]
blackarch-builddate: "2025-07-26"
build-system: windows
license: GPL3
meta-checked: "2026-11-09"
github-repo: "x64dbg/x64dbg"
github-stars: 50232
github-pushed: "2026-10-28"
github-archived: false
github-issues: 576
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.9
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 547
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# x64dbg

> Open-source x64/x32 debugger for Windows — dynamic analysis of binaries with a familiar, scriptable, plugin-capable UI.

## What it's for

x64dbg is an open-source user-mode debugger for Windows PE files (EXE/DLL), shipping as two binaries: `x32dbg.exe` for 32-bit targets and `x64dbg.exe` for 64-bit ones. It is the standard free dynamic-analysis workbench in the OllyDbg ([[ollydbg]]) tradition: break on entry or anywhere, step, inspect registers/memory/stack, follow the memory map and references (including a strings view that dynamically recognizes strings in modules), patch executables, dump memory, rebuild imports with the integrated Scylla, match patterns with Yara, and automate with the built-in scripting language and plugin API. Typical uses: understanding a sample's logic while it runs (decryption loops, license checks, C2 configuration parsing), unpacking, and unpacked-dump repair. It is a GUI debugger for interactive work — no headless batch mode.

## Typical use cases

### Analyze a binary's runtime behavior

Load the sample in the matching-bitness debugger and trace the logic of interest.

```
x64dbg.exe sample.exe
```

Outcome: the binary loads and breaks at the system/entry breakpoint; from there set breakpoints (e.g. on the API calls or the address range you identified statically), run, and use stepping plus the register/memory/stack views to observe behavior — e.g. locating a loop that decrypts a buffer and reading the plaintext from memory once the loop completes. Use `x32dbg.exe sample.exe` for 32-bit samples.

### Locate a routine via references and strings

Find where interesting data is used before deciding what to breakpoint.

```
x32dbg.exe sample.exe
```

Outcome: with the sample loaded, the References/strings search lists string and call cross-references across the module; jumping to a hit shows the surrounding disassembly (with jump arrows and token highlighting), letting you pick exact addresses/imports to breakpoint on instead of guessing.

*Corpus evidence: prose reports of loading a program in x64dbg to inspect its runtime behavior (locating and understanding a decision loop) and reaching for x32dbg as the debugger of choice; features verified against the x64dbg README.*

## Bug bounty workflow with x64dbg

The single most important fact about x64dbg on an authorized program: **it is a local, offline tool.** It debugs a binary on your own machine; it sends nothing to the target's infrastructure. Where gau-style web recon worries about rate limits and WAFs, x64dbg's discipline is different in kind — the risk lives in *what you attach to* and *what you run*, not in traffic to a remote host. That reshapes the workflow around three facts:

1. **x64dbg touches no network scope.** Loading `app.exe` and stepping through it generates zero requests to the program's servers. The scope question is instead "am I authorized to reverse, instrument and patch *this binary*?" — many programs scope desktop/thick-client apps, installers, auto-updaters, agents and services explicitly, and many others exclude client-side RE entirely. Read the program's RE/binary policy first; that is the boundary.
2. **The binary under analysis is untrusted code.** Bounty targets include real malware-adjacent samples, obfuscated updaters and packed agents. Debug them in an **isolated VM with no credentials and no network path to anything you care about**, not on your working host. Running a sample is executing attacker-influenceable code.
3. **Static first, dynamic second.** x64dbg is a GUI debugger with no headless/batch mode — every session is hands-on and slow. Burning it on a binary you haven't triaged statically wastes the most expensive step. Pair it with a disassembler/decompiler ([[ghidra]], [[ida-free]], [[cutter]]/[[rizin]]) to pick addresses *before* you break.

### Phase 0 — Scope and isolate before you load

Confirm the binary is in scope and that client-side RE is permitted, then stand up a disposable Windows VM with a snapshot you can revert. Work only on your **own copy** of the binary — never patch or instrument a shared/production install. Pick the right bitness up front: `x64dbg.exe` for 64-bit PEs, `x32dbg.exe` for 32-bit (check with a PE viewer or `file`; loading the wrong one just fails).

### Phase 1 — Static triage to choose breakpoint targets

Open the binary in a disassembler and in x64dbg's own static views (it analyzes on load). Harvest the addresses worth breaking on *before* running:

- **Imports** — `bp` on `CreateFileW`, `RegOpenKeyExW`, `CryptDecrypt`, `WinHttpSendRequest`, `CreateProcessW`, `OpenProcessToken`, `ShellExecuteW` tell you where the app touches files, registry, crypto, network, child processes and privilege.
- **Strings** — x64dbg's References/strings view (right-click → Search for → All Modules → String references) recognizes strings per-module; license text, error messages, URLs, registry paths and format strings anchor you to the interesting routine.
- **References** — cross-references to an API or string let you pick the *exact* call site to breakpoint instead of breaking on every call to a hot function.

### Phase 2 — Launch vs. attach, and break at the right place

```
x64dbg.exe app.exe "cmdline args" C:\workdir   # launch with args + working dir
x64dbg.exe -p 4321                             # attach to a running PID
```

x64dbg breaks at the system breakpoint, then (by default) the entry point. For a service or an app that spawns the interesting work in a child process, attach to the live PID instead. Set your statically-chosen breakpoints (`bp <addr>` / `bp CreateFileW`), then run (`g`). To change the target's arguments mid-session use File → Change Command Line.

### Phase 3 — Observe the sensitive operation (passive, logging)

The highest-value move is a **logging breakpoint that never pauses** — it records every hit without turning a 30-second run into an hour of manual continues. A break condition of `0` logs/runs-command only:

```
bp CryptDecrypt
SetBreakpointCondition CryptDecrypt, 0
SetBreakpointLog CryptDecrypt, "key handle={p:[esp+4]} data={p:[esp+C]}"
```

(`SetBreakpointCondition`/`bpcond`, `SetBreakpointLog`/`bplog` — numbers are **hex by default**, decimal needs a leading dot.) Use conditional breaks to stop only on the input you care about — `arg.get(0)==1`, `strstr(utf16(ECX), "example")`, `($breakpointcounter%3)==0` — rather than on all traffic through a shared routine.

### Phase 4 — Confirm the bug with controlled input

Now drive the app with the input you suspect is mishandled and watch state:

- **Auth/license/feature-flag logic** — break on the comparison or the branch, flip the flag or the ZF, and see whether a gated path opens. A single conditional jump (`jnz` → `jmp`) that unlocks functionality is a client-side authorization-logic finding.
- **Memory corruption** — feed an over-long/edge-case input, enable the right exception handling, and catch the access violation; the fault address, the controlled register(s) and the call stack are the crash triage. Break on the copy (`memcpy`, `wcscpy`, `sprintf`) to see the overflow form.
- **Secret handling** — dump the buffer at the decrypt/compare site to recover hardcoded keys, tokens or the plaintext of an "encrypted" local store.

### Phase 5 — Trace, record, and reconstruct for the PoC

For loops, deobfuscation and "how did it get here" questions, use conditional tracing and the trace record instead of single-stepping by hand:

```
TraceIntoConditional eip==<target>        # tic: trace-into until condition
TraceSetLogFile trace.txt
StartTraceRecording trace.trace64          # opentrace: records executed instructions
```

For a packed/obfuscated target, run to the OEP, then dump the process and rebuild its import table with the integrated **Scylla** (Plugins → Scylla) to produce a statically-analyzable unpacked binary. Patches you prove in-debugger can be written back with Edit → Patches → Patch File for a standalone repro.

### Phase 6 — Diff versions to find the fix and the regression

x64dbg's analog of snapshot diffing is **version/patch diffing**. Keep the analysis database (`.dd64`/`.dd32`) and your comments/labels across versions, and compare a patched build against the vulnerable one to locate exactly what changed — either in a BinDiff-style static tool or by re-running the same trace-record scenario against both builds and diffing the instruction logs. A freshly added bounds check or a changed branch in version N+1 points straight at the bug class that was live in version N (and at sibling code paths the vendor missed).

## Where the money is with x64dbg

x64dbg's job is dynamic analysis of in-scope **client-side** software; the payouts come from what running the binary reveals that static review alone could not confirm. Priorities, with the x64dbg capability that reaches each class:

| Priority | Finding class | x64dbg capability that reaches it | Typical severity |
|---|---|---|---|
| 1 | Hardcoded secrets / keys recovered at runtime (decrypt, compare, buffer dump) | logging breakpoints on crypto/compare APIs, memory dump | High–Critical |
| 2 | Memory corruption in a parser/handler (stack/heap overflow, UAF) | break on copy routines, catch the AV, inspect registers/stack | High–Critical |
| 3 | Client-side auth / license / integrity bypass (flip a branch) | breakpoint the decision, patch the jump, verify unlock | Medium–High |
| 4 | Insecure IPC / local privilege escalation in a service or helper | attach to the privileged process, break on the IPC/handle API | High |
| 5 | Insecure auto-update (unsigned/unverified payload, downgrade) | break on the download/verify path, inspect what is (not) checked | High |
| 6 | Weak local crypto / insecure credential storage | observe key derivation and storage at runtime | Medium–High |
| 7 | Unpacking an obfuscated agent to enable further analysis | run-to-OEP, dump, Scylla import rebuild | Info (enabler) |

The best risk/reward rows are #1 and #2: a recovered key or a reproducible memory-corruption crash is concrete, high-severity and hard to dispute, whereas a "the branch can be patched" logic bypass is easily dismissed as "requires local access / self-attack" unless you tie it to a real trust boundary (another user's data, a licensed feature with revenue impact, a signed-update bypass).

## Command recipes

Command names and syntax verified against the x64dbg command reference. Debugger-command arguments are **comma-separated**; wrap any argument containing commas/semicolons/spaces in double quotes. Numbers are hex unless prefixed with `.`.

```
# Launch with a command line and working directory
x64dbg.exe app.exe "--config C:\path\conf.ini" C:\workdir
#   -> debugs app.exe with those args; breaks at system bp then entry point.

# Attach to an already-running target (service / spawned worker)
x64dbg.exe -p 4321
#   -> attaches to PID 4321; set breakpoints, then g (go).
```

```
# Software breakpoint on an import, then run
bp WinHttpSendRequest
g
#   -> stops at the first call; inspect args on the stack / in registers.
```

```
# Non-pausing logging breakpoint (passive instrumentation)
bp CreateFileW
SetBreakpointCondition CreateFileW, 0
SetBreakpointLog CreateFileW, "open {s:[esp+4]}"
#   -> condition 0 never pauses; every call is logged to the Log view.
#      bpcond / bplog are the short aliases. {s:...} formats a string arg.
```

```
# Conditional breakpoint — stop only on the input you care about
bp sub_401000
SetBreakpointCondition sub_401000, "arg.get(0)==1 && $breakpointcounter>.5"
#   -> breaks only when first arg is 1 after the 5th hit (decimal .5).
```

```
# Conditional trace into a target address, logged to file
TraceSetLogFile trace.txt
TraceIntoConditional eip==401234
#   -> ticnd; records each step's {p:cip} {i:cip} until EIP hits the target.
#      Use TraceOverConditional/tocnd to step over calls (no logging inside them).
```

```
# Search for a byte/instruction pattern across memory
findall 0, 68??????00 e8          # find a push imm32 / call pattern from addr 0
findasm "call eax"                 # asmfind: locate an assembled instruction
refstr                             # strref: list string references in the module
#   -> findall/findallmem enumerate every match; setmaxfindresult caps the count.
```

```
# Memory ops: fill, copy, free, save a region
memset 00401000, 90, 10           # Fill 0x10 bytes with NOP (0x90)
savedata dump.bin, 00400000, 1000 # write 0x1000 bytes of memory to a file
#   -> alloc/free manage scratch memory; minidump writes a crash dump.
```

```
# Analysis passes (populate xrefs, control flow, handlers)
cfanalyze                          # control-flow analysis
analxrefs                          # analx: build cross-references
exinfo                             # dump exception info / SEH chain
#   -> run after load if the auto-analysis missed the region you're in.
```

## Pitfalls, noise and scope discipline

x64dbg rarely gets a *hunter* banned by traffic — it sends none — but it has its own discipline failures, most of them about authorization and safe handling:

- **Debugging out-of-scope or disallowed binaries.** Many programs forbid client-side reverse engineering, or scope only specific apps. Instrumenting, patching or decompiling a binary outside that permission is a scope violation even though x64dbg is offline. Confirm the RE policy before you load anything.
- **Running untrusted samples on your host.** A bounty target can be packed, obfuscated or outright malicious; `g` executes it. Use a disposable VM with a clean snapshot, no real credentials and no network path to anything sensitive. Revert after each run.
- **Treating a client-side patch as a server impact.** Flipping a license branch in your own debugger proves only that *you* can change *your* copy. Triagers reject "I patched the jump" unless it crosses a real trust boundary (another user, server-enforced entitlement, signed-update bypass). Always connect the local finding to server/other-user impact.
- **Wrong-bitness debugger.** `x64dbg.exe` will not load a 32-bit PE and vice versa; `x32dbg.exe` handles 32-bit targets. Mismatches look like load failures, not a bug in the binary.
- **Unstable breakpoint commands.** The docs warn against execution-control commands (`run`/`g`) inside a breakpoint or trace command field — they are unstable there. Keep breakpoint commands to logging/state edits; drive execution from the main command bar.
- **Hex-vs-decimal confusion.** Every number in conditions/commands is hex unless prefixed with `.`. A condition of `10` means 16, not ten — a silent logic error in your breakpoint filter.
- **Anti-debug tripwires.** Targets commonly call `IsDebuggerPresent`, check `PEB.BeingDebugged`, timing or `NtQueryInformationProcess`. Breaking on these (or using an anti-anti-debug plugin such as ScyllaHide) is part of the work; a sample that "behaves differently under the debugger" is usually detecting you, not misbehaving.
- **No headless/batch mode.** x64dbg is interactive GUI-only. For scripted/automated triage of many samples, that's the wrong tool — reach for a scriptable framework; use x64dbg for the deep, hands-on single-target dig.

## Reporting evidence

x64dbg is a dynamic-analysis workbench, so the report is the **validated client-side finding** plus a reproducible path from binary to proof — not a screenshot dump:

- **Exact target identity:** the binary name, version, and a hash (SHA-256) of the exact file analyzed, so the triager reproduces against the same build. Note the OS/VM.
- **The static anchor:** the address/function/import you broke on and *why* (the string, xref or import that led there), so the finding isn't "trust my single-step."
- **The dynamic proof:** for a crash, the faulting instruction address, the controlled register(s)/stack, and the call stack at the access violation (a `savedata`/`minidump` artifact backs it). For a logic bypass, the before/after of the branch and the state change it caused.
- **Recovered secrets:** the memory location and the extracted value **redacted** in the report body, plus proof it is a real key/credential (validated only against the in-scope target), not a decoy.
- **A minimal PoC:** the smallest reproduction — an input file/sequence, or a documented patch (Patch File output) with the one-instruction change — so the vendor reproduces without re-deriving your whole session.
- **Trust-boundary statement:** spell out whose data or which server-enforced control the client-side bug actually breaks, pre-empting the "that's just local self-modification" rejection.
- **Scope statement:** note that analysis was performed offline on your own copy in an isolated VM, within the program's reverse-engineering policy, and generated no traffic to the target's infrastructure.

## References

- x64dbg — official repository and README — https://github.com/x64dbg/x64dbg
- x64dbg documentation (help.x64dbg.com) — https://help.x64dbg.com/en/latest/
- x64dbg command line (launch forms, `-p` attach, args, working dir) — https://help.x64dbg.com/en/latest/introduction/Commandline.html
- Conditional breakpoints (bpcond/bplog, condition 0, `$breakpointcounter`, `arg.get()`, hex default) — https://help.x64dbg.com/en/latest/introduction/ConditionalBreakpoint.html
- Conditional tracing (`$tracecounter`, `$tracecondition`, log file, `{p:cip} {i:cip}`) — https://help.x64dbg.com/en/latest/introduction/ConditionalTracing.html
- Conditional Breakpoint Control commands (SetBreakpointCondition/bpcond, SetBreakpointLog/bpl, SetBreakpointName) — https://help.x64dbg.com/en/latest/commands/conditional-breakpoint-control/index.html
- Tracing commands (TraceIntoConditional/ticnd, TraceOverConditional/tocnd, StartTraceRecording/opentrace, TraceSetLogFile) — https://help.x64dbg.com/en/latest/commands/tracing/index.html
- Searching commands (find/findall, findasm/asmfind, refstr/strref, reffind, setmaxfindresult) — https://help.x64dbg.com/en/latest/commands/searching/index.html
- Memory operations (alloc/free, Fill/memset, memcpy, savedata, minidump) — https://help.x64dbg.com/en/latest/commands/memory-operations/index.html
- Analysis commands (analyze, cfanalyze, analxrefs, exinfo) — https://help.x64dbg.com/en/latest/commands/analysis/index.html
- Scylla (import reconstruction, bundled) — https://github.com/NtQuery/Scylla

*Research supplement added 2026-12-03, grounded in the x64dbg repository README and the official command/introduction documentation at https://help.x64dbg.com (model: claude-opus-4-8).*
