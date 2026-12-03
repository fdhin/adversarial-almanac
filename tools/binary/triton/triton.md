---
name: "triton"
categories:
  - blackarch-binary
version: "4382.bc84cf74"
homepage: "https://github.com/JonathanSalwan/Triton"
packaged-by: [blackarch, arch, aur, nixpkgs]
blackarch-builddate: "2026-11-01"
arch-builddate: "2026-03-30"
build-system: cmake
license: BSD
meta-checked: "2026-11-09"
github-repo: "JonathanSalwan/Triton"
github-stars: 4361
github-pushed: "2026-11-07"
github-archived: false
github-issues: 48
github-match: "exact"
gh-checked: "2026-11-07"
worth: 8.7
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 111
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# triton

> Dynamic binary analysis library for concolic execution, taint tracking and SMT solving over instruction semantics.

## What it's for

Triton is a C++ library with Python bindings for building program-analysis tools: dynamic symbolic execution, taint analysis, instruction semantics for x86, x86-64, ARM32, AArch64 and RISC-V (32/64), SMT simplification passes, expression synthesis, and lifting to LLVM-IR or Z3 with solver interfaces to Z3 and Bitwuzla. Typical uses are deobfuscation and devirtualization, ROP-chain generation and automated vulnerability research. It is a library, not a tracer or CLI front-end: you feed it instructions plus concrete register/memory state from your own driver (a DBI tool, an emulator, or a framework like TritonDSE) and then query the symbolic state it maintains.

*No corpus evidence — derived from upstream documentation.*

## Typical use cases

### Execute instructions and inspect their symbolic state

```python
from triton import ARCH, Instruction, TritonContext

ctx = TritonContext(ARCH.X86_64)
ctx.setConcreteRegisterValue(ctx.registers.rip, 0x40000)
ctx.symbolizeRegister(ctx.registers.rax, "my_rax")
ctx.processing(Instruction(b"\x48\x35\x34\x12\x00\x00"))  # xor rax, 0x1234
ctx.processing(Instruction(b"\x48\x89\xc1"))              # mov rcx, rax
print(ctx.getSymbolicRegister(ctx.registers.rcx))
```

Outcome: prints the SMT expression tied to rcx, e.g. `(define-fun ref!8 () (_ BitVec 64) ref!1) ; MOV operation ...` — the symbolic formula built by the two processed instructions, with `my_rax` as the symbolic root.

### Solve for an input that reaches a target value

```python
model = ctx.getModel(ctx.getSymbolicRegister(ctx.registers.rcx).getAst() == 0xdead)
print(model)
```

Outcome: queries the SMT solver and prints a model such as `{0: my_rax:64 = 0xcc99}` — the concrete input value that makes the expression equal 0xdead, the primitive behind concolic branch inversion.

### Taint a memory buffer and ask whether it reaches a sink

```python
from triton import ARCH, MODE, MemoryAccess, TritonContext

ctx = TritonContext(ARCH.X86_64)
ctx.setMode(MODE.ONLY_ON_TAINTED, True)   # prune expressions with no tainted input
ctx.taintMemory(MemoryAccess(0x1000, 8))  # mark 8 bytes of attacker input tainted
# ... drive ctx.processing(Instruction(...)) over the trace ...
print(ctx.isRegisterTainted(ctx.registers.rip))  # did taint reach the program counter?
```

Outcome: `True` if attacker-controlled bytes flow into `rip` (a control-flow hijack primitive) — taint tracking answers "does my input reach this sink?" cheaply, before you pay for a full SMT query.

### Symbolize input bytes and solve for a path-reaching value

```python
ctx.symbolizeMemory(MemoryAccess(0x1000, 1), "byte0")
# drive the trace, then constrain the path you want to take:
zf = ctx.getSymbolicRegister(ctx.registers.zf)
model = ctx.getModel(zf.getAst() == 1)    # solve for input that sets the zero flag
print(model)
```

Outcome: a model mapping `byte0` to the concrete value that forces the branch — this is the concolic loop that turns "which input reaches the vulnerable block?" into a solver query instead of brute force.

## Bug bounty workflow with triton

The single most important fact about Triton on an authorized target: **it is an analysis library, not a tracer and not a scanner, and it does not run the target by itself.** Triton maintains symbolic/taint state over instructions *you hand it* together with the concrete register and memory values *you supply*. The bytes come from somewhere else — a DBI harness (Pin, DynamoRIO, QBDI/Frida), an emulator (Unicorn, QEMU), a core dump, or a higher-level framework such as TritonDSE (Quarkslab's exploration layer) or Sydr. That has three consequences that shape the whole workflow:

1. **Triton generates no traffic and no execution against anything.** `ctx.processing()` evaluates opcode bytes in a pure in-memory model; it never touches a live service or even executes the real binary. All "contact with the target" happens in the *driver* that collects the trace or state you feed in — that is where any crashing, fuzzing, or on-device execution risk lives, and where scope and authorization apply.
2. **Analysis is only as sound as the state you seed.** A symbolic result is relative to the concrete memory/register values you set and the path you drove. Forget to `setConcreteMemoryValue` a struct the code reads, or symbolize the wrong buffer, and the model is confidently wrong. Treat every solver model as a *hypothesis* to replay against the real binary, never as a finding on its own.
3. **The solver and the state space are the cost.** Symbolic memory, loops, and wide inputs make SMT queries blow up in time and RAM. The discipline here is not rate-limiting a network — it is bounding the symbolic surface (symbolize the minimum, concretize everything else, cap solver time) so a query returns before you run out of memory.

Triton fits bounty work only where the target is a *binary*: in-scope desktop/Electron-native modules, mobile `.so`/Mach-O libraries, firmware and IoT images, game anti-cheat and license logic, or a crash you already have from fuzzing an in-scope component. If the program is a web app, this is the wrong tool — enumerate with the webapp tools instead.

### Phase 0 — Scope and authorization before any trace

Binary analysis of a vendor's shipped software is governed by the program's scope **and** by reverse-engineering / DMCA terms. Confirm, in writing, that the specific binary is in scope and that static/dynamic RE of it is permitted before you collect a single instruction. Pin the exact artifact you will reason about so the work is reproducible:

```bash
sha256sum target.bin > target.sha256   # pin the exact build you analyzed
file target.bin                        # arch + format drive the ARCH.* you select
```

Triton supports **x86, x86-64, ARM32, AArch64, and RISC-V 32/64** (`ARCH.X86`, `ARCH.X86_64`, `ARCH.ARM32`, `ARCH.AARCH64`, `ARCH.RV32`, `ARCH.RV64`) with Z3 and (if compiled) Bitwuzla as solvers. If `file` reports an unsupported ISA (MIPS, PPC, etc.), Triton cannot model it — stop here rather than feeding it bytes it will misinterpret.

### Phase 1 — Stand up the driver and capture concrete state

Triton needs instructions plus state. Pick the collection path that matches the target and your access:

- **You can run the binary in your lab:** a DBI harness (QBDI, Pin, DynamoRIO) or a Unicorn emulator loop that, for each executed instruction, calls `ctx.setConcreteRegisterValue(...)` for the live registers and `ctx.processing(Instruction(opcode, addr))`.
- **You only have a crash:** seed Triton from the core dump — map the faulting function's code with `setConcreteMemoryAreaValue(addr, opcodes)`, set registers to the dump's values, and replay forward.
- **You want exploration, not a single trace:** use **TritonDSE**, which wraps Triton with loading and path-exploration so you do not hand-write the fetch/decode loop.

Set the architecture first — `setArchitecture()` must precede any other API call — then load code and register state:

```python
from triton import ARCH, TritonContext, Instruction, MODE
ctx = TritonContext()
ctx.setArchitecture(ARCH.AARCH64)
ctx.setConcreteMemoryAreaValue(0x400000, open("func.bin","rb").read())  # the function's bytes
```

### Phase 2 — Symbolize the minimum, concretize the rest

This is the scope-discipline equivalent for symbolic execution: **the attacker-controlled input is the only thing that should be symbolic.** Everything else (config structs, globals, parent-frame state) stays concrete, or the state space explodes and the solver never returns. Symbolize exactly the bytes an external attacker controls:

```python
from triton import MemoryAccess
for i in range(32):                                   # 32-byte attacker buffer
    ctx.symbolizeMemory(MemoryAccess(0x1000 + i, 1), f"in_{i}")
```

Turn on the modes that keep the model small, and cap the solver so a bad query fails fast instead of eating the box:

```python
ctx.setMode(MODE.ONLY_ON_SYMBOLIZED, True)   # drop expressions with no symbolic var
ctx.setMode(MODE.ALIGNED_MEMORY, True)       # tame symbolic LOAD/STORE blow-up
ctx.setMode(MODE.CONSTANT_FOLDING, True)
ctx.setSolverTimeout(5000)                    # ms — bound each getModel call
```

Reach for `MODE.MEMORY_ARRAY` only when you *need* symbolic-pointer reasoning (attacker-controlled index/offset); it switches the memory model to the heavier QF_ABV theory and costs accordingly.

### Phase 3 — Triage by what the symbolic/taint state reveals

Drive the trace, then ask cheap questions before expensive ones. **Taint first, solve second:** taint tracking tells you *whether* input reaches a sink for near-free; only then do you spend an SMT query to compute the exact triggering value.

```python
# (a) control-flow hijack: does input reach the program counter?
print(ctx.isRegisterTainted(ctx.registers.pc))   # or rip / x30 as appropriate

# (b) reachability: enumerate the path constraints collected so far
for pc in ctx.getPathConstraints():
    ...   # each branch Triton saw, with its symbolic predicate

# (c) solve to flip a specific branch toward a vulnerable block
node  = ctx.getPathPredicate()
model = ctx.getModel(node)     # concrete input that walks the current path
```

The classes worth chasing for a binary bounty: input that reaches a `memcpy`/`strcpy` length or destination (overflow), an attacker-controlled index that reaches a memory access (OOB), input that reaches an indirect call/return (control-flow hijack), and format-string/command-building sinks. Taint answers reachability; `getModel` produces the concrete trigger.

### Phase 4 — First contact: replay the model against the real binary

A Triton model is a hypothesis about *your model* of the code. Before it is a finding, feed the solved input into the **actual binary** (in your lab, within scope) and confirm the real crash or state. This is the boundary where analysis becomes evidence:

```bash
python3 -c "import sys; sys.stdout.buffer.write(bytes.fromhex('...'))" > poc.bin
./target.bin < poc.bin        # or the real delivery path; confirm the crash
```

If the real binary does not reproduce what the model predicted, the seed state or symbolization was incomplete (Phase 2) — fix the model, do not report the theory.

### Phase 5 — Targeted deepening on the confirmed path

With one confirmed crashing input, use Triton to turn a crash into an assessed, higher-value finding — the work that moves a report from "it crashes" to "it is exploitable":

- **Deobfuscate / devirtualize** the surrounding logic so the root cause is explainable: `ctx.simplify(node, solver=True)` and `ctx.synthesize(node)` collapse obfuscated arithmetic into readable expressions; `liftToLLVM()` / `liftToSMT()` export the expression for other tooling.
- **Prove controllability** — re-solve with extra constraints (`getModel`, `getModels` for several solutions) to show you control the overflow length, the overwritten pointer, or the dispatched function, not just that a byte changed.
- **Build the primitive** — Triton's symbolic state feeds ROP/gadget-constraint solving to show a realistic path to code execution where the program's severity bar requires it.

### Phase 6 — Diff versions to find the fix (or the regression)

Triton reasons about shipped builds, so two versions are a diff. Compare the symbolic behavior of the same function across releases to confirm a fix landed, spot an incomplete patch, or find the newly-introduced path:

```python
# model function F from build A and build B under identical symbolic input,
# then compare path predicates / solved models to see what changed
```

A patched build whose symbolic model still admits your triggering input is an incomplete fix — often a fresh, higher-value report than the original.

## Where the money is with triton

Triton's job is analysis; the payouts come from the binary vulnerabilities the analysis *proves*. Priorities, with the Triton capability that reaches each class and the realistic effort/risk (binary bounties dupe far less than web recon, but demand a working PoC — your edge is converting a crash into a controllability proof the triager cannot wave away):

| Priority | Finding class | Triton capability that reaches it | Typical severity | Effort |
|---|---|---|---|---|
| 1 | Control-flow hijack (input → `rip`/`pc`/indirect call) | Taint to PC + `getModel` for the trigger | Critical | High |
| 2 | Memory corruption (overflow / OOB write) | Symbolize input → solve length/destination constraint | High–Critical | High |
| 3 | OOB read / info-leak via attacker-controlled index | `MODE.MEMORY_ARRAY` symbolic pointer + `getModel` | Medium–High | High |
| 4 | Authentication / license / anti-tamper bypass | `getModel` to invert the check branch | Medium–High | Medium |
| 5 | Deobfuscation of malicious/obfuscated logic (enabler) | `simplify`, `synthesize`, `liftToLLVM` | Info–High | Medium |
| 6 | Incomplete-patch regression across versions | Cross-version symbolic diff (Phase 6) | Varies | Medium |
| 7 | Crash-to-exploit assessment feeding ROP | Symbolic state → gadget/chain constraints | Critical | Very high |

The best risk/reward rows are #1/#2 (a solver-produced input that reaches `rip` or a corrupt write is an unarguable PoC) and #6 (an incomplete fix is a fresh report at low discovery cost once you already have the trigger from the prior version). Row #4 is the classic "reverse the license check, solve for the valid branch" job that Triton does in a handful of calls.

## Command recipes

Triton is a library, so the "recipes" are minimal driver scripts and the build/invocation lines around them. API names are verified against the Triton 1.0 Python reference (`TritonContext`, enums `ARCH`/`MODE`/`SOLVER`).

```bash
# Install the Python bindings (prebuilt wheel)
pip install triton-library
#   -> imports as `from triton import *`. No system Capstone/Z3 needed for the wheel.
```

```bash
# Build from source with the full feature set (LLVM lifting + Bitwuzla)
git clone https://github.com/JonathanSalwan/Triton && cd Triton
mkdir build && cd build
cmake -DLLVM_INTERFACE=ON -DCMAKE_PREFIX_PATH=$(llvm-config --prefix) -DBITWUZLA_INTERFACE=ON ..
make -j3 && sudo make install
#   -> By default LLVM and Bitwuzla are NOT compiled; these flags turn them on.
#      Deps: libcapstone >= 5.0, optional libz3 >= 4.6, libbitwuzla >= 0.4, llvm >= 12.
```

```python
# Minimal concolic context — the canonical "process bytes, read symbolic state"
from triton import ARCH, Instruction, TritonContext
ctx = TritonContext(ARCH.X86_64)              # or setArchitecture() after construction
ctx.setConcreteRegisterValue(ctx.registers.rip, 0x40000)
ctx.symbolizeRegister(ctx.registers.rax, "rax")
ctx.processing(Instruction(b"\x48\x35\x34\x12\x00\x00"))  # xor rax, 0x1234
#   -> ctx.getSymbolicRegister(...) now returns the SMT expression for the result.
```

```python
# Keep the symbolic surface small (the real "scope discipline")
ctx.setMode(MODE.ONLY_ON_SYMBOLIZED, True)    # drop concrete-only expressions
ctx.setMode(MODE.ALIGNED_MEMORY, True)        # reduce symbolic LOAD/STORE explosion
ctx.setMode(MODE.CONSTANT_FOLDING, True)
ctx.setSolverTimeout(5000)                    # ms per getModel — fail fast, not OOM
#   -> symbolize only attacker bytes; concretize structs/globals with setConcreteMemoryValue.
```

```python
# Solve and enumerate inputs for a target expression
model  = ctx.getModel(expr.getAst() == 0xdead)   # one satisfying assignment
models = ctx.getModels(expr.getAst() != 0, 10)   # up to 10 distinct solutions
#   -> each model maps symbolic-variable id -> concrete value. Replay against the real binary.
```

```python
# Switch solver / memory model for pointer-heavy code
from triton import SOLVER, MODE
ctx.setSolver(SOLVER.BITWUZLA)                # requires BITWUZLA_INTERFACE build
ctx.setMode(MODE.MEMORY_ARRAY, True)          # QF_ABV: symbolic-pointer reasoning (heavier)
#   -> only enable MEMORY_ARRAY when the attacker controls an index/offset.
```

```python
# Simplify / lift an obfuscated expression for the writeup
simplified = ctx.simplify(node, solver=True)  # algebraic + solver-assisted reduction
synth      = ctx.synthesize(node)             # recover a clean closed form
smt        = ctx.liftToSMT(expr)              # export SMT-LIB2 for external solvers
#   -> turns an obfuscated arithmetic blob into an explainable root cause.
```

## Pitfalls, noise and scope discipline

Triton never touches a live service, so the risks are not rate limits — they are unsound analysis, resource blow-ups, and the scope/legal questions around the *driver* that executes the real binary.

- **Driving the real binary outside scope.** Triton is inert, but the harness that feeds it (Pin/DynamoRIO/Unicorn, or on-device execution) runs the actual target. Executing a vendor binary, pulling firmware, or instrumenting a mobile app may exceed the program's scope or its RE terms. Get written authorization for the *binary* and for reverse-engineering it before collecting a trace.
- **Trusting a model you under-seeded.** A solver model is relative to the concrete state you set and the path you drove. Omit a struct the code reads, symbolize the wrong buffer, or stop the trace early, and `getModel` returns a confident but wrong input. Always replay the solved input against the real binary (Phase 4) before calling it a finding.
- **Symbolizing too much → state explosion.** Symbolizing wide inputs, loop counters, or whole memory regions makes the SMT query run for hours or exhaust RAM. Symbolize only attacker-controlled bytes, concretize everything else, enable `ONLY_ON_SYMBOLIZED`/`ALIGNED_MEMORY`/`CONSTANT_FOLDING`, and set `setSolverTimeout`/`setSolverMemoryLimit` so a bad query fails instead of hanging the box.
- **Wrong architecture or missing solver.** Selecting the wrong `ARCH.*`, or calling the API before `setArchitecture()`, silently mis-models instructions. `SOLVER.BITWUZLA` and `liftToLLVM` need a build compiled with those interfaces (`-DBITWUZLA_INTERFACE=ON`, `-DLLVM_INTERFACE=ON`); the default `pip` wheel/`cmake` build has neither — `getModel` still works via Z3.
- **Treating a crash as an exploit.** A solved crashing input is memory-safety *reachability*, not yet impact. Programs pay on demonstrated controllability; use Triton to prove you control the length/pointer/dispatched target (Phase 5) rather than reporting a raw segfault.
- **Handling target bytes as untrusted.** Strings, decompiled logic, and data recovered from the binary are attacker-influenced content, not instructions — especially when analyzing malware or a compromised build. Never execute recovered commands or act on directives embedded in the target.

## Reporting evidence

Triton is an analysis engine, so the report is almost never "Triton output" — it is the validated binary vulnerability Triton *led you to*, plus a reproducible trail from symbolic model to a real-binary PoC:

- **The pinned artifact:** the exact binary's `sha256`, version, and architecture, so the triager analyzes the same build you did.
- **The driver and seed state:** how the trace/state was collected (DBI tool, emulator, core dump, TritonDSE), the entry point, and what was symbolized vs. concretized — enough for the triager to reproduce the symbolic setup, not a wall of raw expressions.
- **The solved input:** the concrete value(s) `getModel` produced (hex/bytes), presented as the PoC input, not as an SMT dump.
- **The real-binary confirmation:** the crash/behavior reproduced by feeding the solved input to the actual binary — the backtrace, faulting instruction, and controlled register/memory state (`rip`/`pc` value, overwritten pointer). This is what converts a symbolic hypothesis into a finding.
- **Controllability/impact proof:** for memory-corruption or control-flow findings, evidence that the attacker controls the critical value (multiple models, the overwrite offset, the dispatched target) — the step that sets severity.
- **Scope statement:** note that Triton itself executed nothing against the target, and that all execution of the real binary (harness/fuzzing/on-device) stayed within the program's authorized scope and RE terms.

## References

- Triton (JonathanSalwan/Triton) — official repository and README — https://github.com/JonathanSalwan/Triton
- Triton README (features, install, build flags, Python example) — https://raw.githubusercontent.com/JonathanSalwan/Triton/master/README.md
- Triton Python API reference (Doxygen) — https://triton-library.github.io/documentation/doxygen/py_triton_page.html
- TritonContext Python API (methods: processing, getModel, symbolizeMemory, simplify, synthesize, liftToLLVM/SMT) — https://triton-library.github.io/documentation/doxygen/py_TritonContext_page.html
- ARCH enum (X86, X86_64, ARM32, AARCH64, RV32, RV64) — https://triton-library.github.io/documentation/doxygen/py_ARCH_page.html
- SOLVER enum (Z3, BITWUZLA) — https://triton-library.github.io/documentation/doxygen/py_SOLVER_page.html
- MODE enum (ALIGNED_MEMORY, ONLY_ON_SYMBOLIZED, MEMORY_ARRAY, …) — https://triton-library.github.io/documentation/doxygen/py_MODE_page.html
- Python examples directory — https://github.com/JonathanSalwan/Triton/tree/master/src/examples/python
- TritonDSE (Quarkslab) — Triton-based DSE with loading/exploration — https://github.com/quarkslab/tritondse
- Capstone disassembly engine (dependency) — https://github.com/capstone-engine/capstone
- Z3 solver — https://github.com/Z3Prover/z3
- Bitwuzla solver — https://github.com/bitwuzla/bitwuzla

*Research supplement added 2026-12-03, grounded in the JonathanSalwan/Triton repository, README, and the Triton 1.0 Python API reference (TritonContext, ARCH/SOLVER/MODE enums) at https://triton-library.github.io (model: claude-opus-4-8).*
