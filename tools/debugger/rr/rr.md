---
name: "rr"
categories:
  - blackarch-debugger
version: "6869.556551e4"
homepage: "https://github.com/mozilla/rr"
packaged-by: [blackarch, aur, nixpkgs]
blackarch-builddate: "2024-07-20"
build-system: cmake
license: custom
meta-checked: "2026-11-09"
github-repo: "rr-debugger/rr"
github-stars: 10739
github-pushed: "2026-11-09"
github-archived: false
github-issues: 483
github-match: "exact"
gh-checked: "2026-11-09"
worth: 8.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 155
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# rr

> Record a Linux process tree once, then replay it deterministically under GDB, with reverse execution and cheap hardware watchpoints.

*No corpus evidence — derived from upstream documentation.*

## What it's for

rr is a record-and-replay debugger: it records the execution of an application (including all its child processes and threads) to a trace on disk, then replays that trace under GDB so every run is bit-for-bit identical. The payoff for hard-to-reproduce bugs — races, memory corruption that only strikes on the Nth run, heisenbugs that vanish under a breakpoint — is that you record the failure once and then debug it forever. Inside a replay session GDB gains efficient reverse-execution commands (`reverse-continue`, `reverse-step`) and hardware data watchpoints that stop exactly when a watched address is written. It works on whole process trees, so one trace covers a parent and its children. What it does not do: it is Linux-only (kernel 4.7+), needs an Intel Nehalem-or-later, AMD Zen-or-later, or supported AArch64 CPU with virtualised performance counters, and it does not debug across machines.

## Typical use cases

### Record a failing execution once

```
rr record ./program arg1 arg2
```

Outcome: the program runs to completion under rr's scheduler; on exit rr prints the trace directory it wrote (under `~/.local/share/rr/<program>_N`). The recorded program behaves like a normal run — same output, same exit code — but the whole execution is now captured.

### Replay the last trace under GDB

```
rr replay
```

Outcome: opens GDB attached to the most recent trace with symbols for the traced process tree loaded. Every replay of this trace reproduces exactly the same registers, memory, and syscalls, so breakpoints and watchpoints hit at the same points every time. The bare form `rr /path/to/trace_dir` also replays that trace directory.

### Debug backwards from the crash

```
rr replay
(gdb) watch -l *global_ptr
(gdb) continue
(gdb) reverse-continue
```

Outcome: after hitting the crash or the point of interest, `reverse-continue` runs the trace backwards until the watched location is written or an earlier breakpoint hits — usually landing directly on the instruction that planted the bad value. `reverse-step`/`reverse-next` walk backwards one statement at a time.

### Record to a named trace directory

```
rr record -o /tmp/trace ./program
```

Outcome: writes the trace to `/tmp/trace` instead of the default location, so you can keep several traces side by side. Use `-p /tmp/trace` (`--print-trace-dir`) to print the trace directory without renaming it.

### List the processes in a trace

```
rr ps /tmp/trace
```

Outcome: prints the recorded process tree (pids, ppid, exit status, command lines) of the trace, so you can see which children were spawned and where each died before attaching in a replay session.

### Pack a trace for transport

```
rr pack /tmp/trace
```

Outcome: deduplicates files inside the trace directory and adds anything needed to replay it elsewhere, shrinking it for archiving or copying to another machine (replay there with `rr replay /tmp/trace`).

## Bug bounty workflow with rr

rr is not a recon tool. You reach for it **after** a target has already crashed, to turn an unexplained fault into a root-caused, severity-justified vulnerability report. It applies to the slice of bounty and VDP work where you run the target yourself: open-source and self-hostable server software, CLI parsers, desktop apps — anything you can feed a crafted input to on your own Linux box, usually a crashing case that fell out of a fuzzer (AFL++, libFuzzer, honggfuzz). Three facts shape the whole workflow:

1. **rr debugs a local process you run — never the program's production host.** You record your own instance consuming a malicious input; no remote target is touched. Scope discipline here is about *what you are authorized to run and instrument locally*, not about traffic.
2. **A trace is a complete recording of process memory** — every byte the program read or wrote, including environment variables, keys, tokens and file contents. Trace directories are sensitive artifacts, not share-anywhere logs.
3. **Determinism is the product.** Record the failure once and it reproduces bit-for-bit forever, so you hunt the bug backwards at leisure instead of racing to catch it live under a breakpoint.

### Phase 0 — Confirm you can run and record the target

Authorization for rr work means the program is in scope to **run and instrument locally** (self-hostable OSS, your own licensed copy) — distinct from web-target scope, since rr generates no network traffic to anyone's host. Then confirm the box is rr-capable: rr needs access to CPU hardware performance counters, which locked-down hosts, some cloud VMs and nested virtualization may not expose. On first run rr validates the CPU/kernel configuration and prints exact remediation if perf counters are unavailable. Smoke-test before committing a session:

```bash
rr record /bin/true && rr replay -a    # clean record + autopilot replay == box is rr-ready
```

### Phase 1 — Capture the crash into a trace

For a self-contained crashing input, record the target directly:

```bash
rr record ./target ./crash-input
```

For a server that faults on a request, record the server and drive it from a second shell, then let it exit or stop it:

```bash
rr record ./target-server --port 8080
# (separate shell)  curl --data-binary @payload http://127.0.0.1:8080/
```

**Decision point — deterministic vs intermittent.** If the crash reproduces on every run, a plain `rr record` captures it. If it only strikes sometimes (a race, a scheduler-dependent use-after-free), use **chaos mode** (`--chaos`, short form `-h`), which randomizes thread scheduling to provoke timing-dependent bugs. Loop until a run records the fault — after that, replay is deterministic no matter how flaky the original bug was:

```bash
rr record --chaos ./target ./input
```

**Fidelity knob.** `-n` / `--no-syscall-buffer` disables rr's syscall-buffering fast path: slower, but more faithful. Reach for it only when a crash that happens live refuses to record normally — the fast path occasionally perturbs the bug away.

### Phase 2 — Replay and land on the fault

```bash
rr replay            # most recent trace, opens gdb with symbols loaded
(gdb) continue       # runs forward to the SIGSEGV / abort
```

`rr -M replay` prefixes program stdio with `[rr PID EVENT]` markers (the `-M` / `--mark-stdio` is a *global* option, before the `replay` subcommand) so you can map output lines to rr event numbers. `rr replay -a` (autopilot) replays with no debugger — use it to confirm the trace still reproduces, or inside a triage script. For a multi-process target, list the recorded tree with `rr ps <trace>` first, then attach gdb at a specific process with `rr replay -p <pid>` (`--onprocess`) or `-f <pid>` (`--onfork`).

### Phase 3 — Reverse-execute to the root cause

This is rr's signature move. Rather than re-running from the top guessing where memory went bad, set a **hardware data watchpoint** on the corrupted location and run the trace *backwards*:

```bash
(gdb) watch -l *victim_ptr   # -l watches the location (important for reverse execution)
(gdb) reverse-continue       # runs backward to the last write of that address
(gdb) when                   # prints rr's event number here — the "when did it go bad" anchor
```

`reverse-continue` usually lands directly on the instruction that planted the bad value — the overflowing `memcpy`, the dangling-pointer write, the off-by-one store. `reverse-step` / `reverse-next` / `reverse-finish` walk back finer. Decision tree by bug class:

- **OOB write / heap overflow:** watch the adjacent object or heap metadata that got clobbered; `reverse-continue` to the writing loop/`memcpy`; inspect the length and whether it is attacker-controlled.
- **Use-after-free:** watch the freed object (or the stale pointer); `reverse-continue` finds the use, reverse again finds the `free()`. Record each one's `when` event — the two numbers *are* the proof of ordering.
- **Wild / controlled-pointer deref:** at the fault, ask whether the faulting address is attacker-influenced; `reverse-continue` on the memory backing that register finds where the value entered.

### Phase 4 — Classify exploitability

Reverse execution answers the question triagers actually pay for: **how much does the attacker control?** Walk back from the crash and establish, with evidence:

- the primitive (OOB read/write, UAF, type confusion, …),
- whether the **faulting address** is attacker-controlled (write-what-where) or fixed (deterministic null deref),
- whether the **written value** is attacker-controlled,
- how far program input reaches the sink.

A controlled write-what-where reverse-traced to an attacker-supplied length field is a critical; a null-pointer deref that only aborts is a low-severity DoS. rr lets you state the severity with a backward trace instead of adjectives.

### Phase 5 — Minimize and lock the repro

- Inspect recorded events with `rr dump <trace>` to find a useful event number, then `rr replay -g <event>` (`--goto`) jumps straight there next session, skipping the long warm-up.
- Inside gdb, `checkpoint` bookmarks a pre-crash state and `restart <n>` returns to it, so you re-explore without replaying from zero.
- Shrink the crashing input with your fuzzer's minimizer, then **re-record the minimal input** so the trace is small and the report is tight.

### Phase 6 — Package the trace for the maintainer

```bash
rr pack /tmp/uaf-trace
```

`rr pack` copies the executable and its shared-library dependencies into the trace directory, removing external file dependencies so it replays on another machine. A replayable trace attached to a report lets a maintainer reproduce and fix in minutes — but the trace embeds everything the process touched (env, keys, file bytes), so scrub or regenerate it with dummy secrets before sharing outside your own machine. `rr pack` does not sanitize.

## Where the money is with rr

rr does not find bugs; it makes the bugs you already have **credible and severe**. The payout differential is between "it crashes, here's a stack trace" (often closed as a low-value DoS or not-reproducible) and "here is the write-what-where primitive, reverse-traced to this attacker-controlled length field, with a replayable trace attached."

| Priority | What rr buys you | rr feature that reaches it | Severity effect |
|---|---|---|---|
| 1 | Root cause + controllability of a memory-corruption crash — upgrades a "DoS" to an RCE-class primitive | `watch -l` + `reverse-continue` | High → Critical |
| 2 | Use-after-free ordering proof (free precedes use, both attacker-reachable) | hardware watchpoint + reverse execution, two `when` events | High |
| 3 | An intermittent race / TOCTOU made reproducible and then deterministic | chaos mode (`--chaos`) | Med → High |
| 4 | A minimal, deterministic repro that survives handoff to the maintainer | `rr pack`, `rr replay -g <event>` | Fewer "can't reproduce" closes |
| 5 | Distinguishing exploitable corruption from a benign null-deref abort | fault analysis + reverse execution | Avoids over/under-claiming |

The highest-leverage row is **#1**: most hunters stop at the crash. The ones who reverse-execute to a controlled-write primitive and *say so, with the event trail* get the critical rating and the critical payout.

## Command recipes

Each block pairs a command with what you should see. Flag spellings are verified against rr 5.10.0 source (`RecordCommand.cc`, `ReplayCommand.cc`, `DumpCommand.cc`).

```bash
# Record a single crashing input — deterministic fault
rr record ./target ./crash-input
#   -> runs target to the fault; on exit prints the trace dir, default under
#      $HOME/.local/share/rr/target-<N> (override with $_RR_TRACE_DIR or -o).
#      Same stdout/exit code as a normal run; the whole execution is captured.
```

```bash
# Chaos mode — surface an intermittent / racy crash, then pin it forever
rr record --chaos ./target ./input
#   -> --chaos (short -h) randomizes thread scheduling to provoke timing bugs.
#      Loop until a run records the fault; every replay is then deterministic.
```

```bash
# Record to a named trace dir (keep several side by side)
rr record -o /tmp/uaf-trace ./target ./input
#   -> writes the trace to /tmp/uaf-trace. Replay with: rr replay /tmp/uaf-trace
```

```bash
# Higher-fidelity record when the fast path hides the bug
rr record -n ./target ./input
#   -> -n/--no-syscall-buffer disables syscallbuf: slower, more faithful.
#      Use only if a live crash refuses to record under the default fast path.
```

```bash
# Replay the last trace under gdb
rr replay
#   -> gdb attached to the trace, symbols loaded. `continue` runs to the fault.
#      `rr replay /tmp/uaf-trace` replays a specific trace directory instead.
```

```bash
# Replay with event markers on stdio (-M is a GLOBAL option, before `replay`)
rr -M replay
#   -> prefixes program stdout/stderr with [rr PID EVENT] so you can map
#      program output to rr event numbers while reverse-debugging.
```

```bash
# Autopilot replay — confirm determinism / scripted triage, no gdb
rr replay -a
#   -> replays start to finish without a debugger server. Reproducing the
#      same fault/exit proves the trace is good before you invest in gdb.
```

```bash
# Reverse-debug from the crash (inside gdb, after `continue` hits the fault)
watch -l *corrupted_ptr
reverse-continue
when
#   -> hardware watchpoint on the location; reverse-continue runs the trace
#      backward to the LAST write of that address; `when` prints the event #.
```

```bash
# Inspect trace events, then jump forward to one next session
rr dump /tmp/uaf-trace
rr replay -g <N>
#   -> dump lists recorded events/frames; -g/--goto <N> runs forward to event
#      N before handing you gdb, skipping the warm-up on each re-attach.
```

```bash
# List the recorded process tree before attaching in a multi-process target
rr ps /tmp/uaf-trace
#   -> pids, ppids, exit status, command lines. Then attach at one with
#      rr replay -p <pid> (--onprocess) or -f <pid> (--onfork).
```

```bash
# Package a trace so a maintainer can replay it elsewhere
rr pack /tmp/uaf-trace
#   -> copies the executable + shared-lib deps into the trace, removing
#      external file dependencies. NOTE: the trace embeds all process memory
#      (env, keys, file bytes) — scrub / regenerate with dummy secrets first.
```

## Pitfalls, noise and scope discipline

- **Traces are sensitive artifacts.** A trace is a full memory recording — env vars, API keys, tokens, private keys, every file byte the process read. Never post a raw trace to a public issue tracker. `rr pack` makes a trace *portable* but does **not** sanitize it; re-record with placeholder secrets if you must share one.
- **rr is for local targets you are authorized to run.** It records a process on your machine; it is not a tool to point at someone's production server. Confirm the software is in scope to run and instrument locally (self-hostable OSS, your own copy). Recording a process generates no traffic to any remote host — so the scope question is the right to run it, not request volume.
- **Determinism has hardware prerequisites.** rr needs CPU hardware performance counters; locked-down CI boxes, some cloud VMs and nested virtualization may not expose virtualized perf counters. rr prints exact remediation on startup — always smoke-test with `rr record /bin/true` before committing a session to a new host.
- **"It doesn't crash under rr."** rr serializes all threads onto a single logical core, so heavily-threaded, timing-sensitive code behaves differently; a race that fires live may not fire under default recording — that is exactly what chaos mode (`--chaos`) is for. Conversely, a few bugs appear *only because* of rr's scheduling; validate the crash also reproduces outside rr before reporting it as real.
- **Do not over-claim from a crash alone.** A SIGSEGV is not automatically exploitable. Null-pointer and read-only-deref faults are usually DoS, not RCE. Use reverse execution to establish controllability before assigning severity — labeling a null-deref "RCE" gets reports downgraded and burns credibility with the triage team.
- **Big traces.** Long runs and chaos loops produce large trace directories under `$_RR_TRACE_DIR` (default `~/.local/share/rr`). Minimizing the crashing input is the real fix; note that `rr pack` *increases* a trace's size (it copies binaries in) rather than shrinking it.
- **Platform limits.** Linux only (kernel ≥ 4.7), Intel Nehalem-or-later / AMD Zen-or-later / supported AArch64 (e.g. Neoverse N1, Apple M-series). No native Windows/macOS targets, no kernel debugging, and no cross-machine replay unless the trace was `rr pack`-ed.

## Reporting evidence

rr's output is not the finding — the root-caused, severity-justified vulnerability is. What belongs in the report:

- **The minimal crashing input and the exact `rr record` command** (note `--chaos` if the bug is intermittent), so the maintainer can reproduce the capture.
- **The root-cause location:** the function/line of the planting write, reached by `watch -l` + `reverse-continue`, with the rr `when` event number as an anchor the maintainer can navigate to.
- **The exploitability analysis:** the primitive (OOB write / UAF / type confusion / …), whether the faulting address and the written value are attacker-controlled, and the backward path from the sink to attacker input — this is the evidence that sets severity.
- **For use-after-free:** the two `when` events (the `free`, then the use) proving the order, plus the backtrace captured at each.
- **A packaged trace** (`rr pack`) attached where the program allows binary artifacts — **with secrets scrubbed** — lets the maintainer replay the exact failure deterministically, which collapses triage time.
- **Scope statement:** note that all analysis ran against a local instance you are authorized to run, and that rr generated no traffic to any production host — pre-empting the "what did you send the target" question that a web finding would raise.

## References

- rr (rr-debugger) — official repository and README (CPU/kernel requirements, install) — https://github.com/rr-debugger/rr
- rr README (raw) — kernel ≥ 4.7, Nehalem/Zen/AArch64 requirements — https://raw.githubusercontent.com/rr-debugger/rr/master/README.md
- rr project homepage — overview, chaos mode, install packages — https://rr-project.org/
- rr Usage wiki — replay, reverse execution, `-M`, `watch -l`, `when`, `rr ps`, `rr pack` — https://github.com/rr-debugger/rr/wiki/Usage
- rr `record` option table (source) — `--chaos`, `--no-syscall-buffer`, `--output-trace-dir`, `--num-cores` — https://raw.githubusercontent.com/rr-debugger/rr/master/src/RecordCommand.cc
- rr `replay` option table (source) — `--autopilot`, `--goto`, `--onprocess`, `--onfork` — https://raw.githubusercontent.com/rr-debugger/rr/master/src/ReplayCommand.cc
- rr `dump` option table (source) — event/frame inspection — https://raw.githubusercontent.com/rr-debugger/rr/master/src/DumpCommand.cc
- rr `rerun` option table (source) — debugger-less replay with state dumps — https://raw.githubusercontent.com/rr-debugger/rr/master/src/RerunCommand.cc
- rr 5.10.0 release — https://github.com/rr-debugger/rr/releases/tag/5.10.0

*Research supplement added 2026-12-03, grounded in the rr-debugger repository, README, Usage wiki, and verified option-table source (`RecordCommand.cc`, `ReplayCommand.cc`, `DumpCommand.cc`, `RerunCommand.cc`) at https://github.com/rr-debugger/rr, latest release 5.10.0 (model: claude-opus-4-8).*
