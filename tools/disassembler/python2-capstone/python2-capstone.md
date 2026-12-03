---
name: "python2-capstone"
categories:
  - blackarch-disassembler
version: "4.0.1"
homepage: "https://www.capstone-engine.org"
packaged-by: [blackarch, arch, kali, nixpkgs]
blackarch-builddate: "2020-01-18"
arch-builddate: "2026-06-05"
build-system: make
license: BSD
meta-checked: "2026-11-09"
github-repo: "capstone-engine/capstone"
github-stars: 9177
github-pushed: "2026-11-09"
github-archived: false
github-issues: 350
github-match: "exact"
gh-checked: "2026-11-09"
worth: 8.9
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 195
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# python2-capstone

> Python 2 bindings for the Capstone disassembly framework — turn raw bytes into instructions with operands, implicit registers, and semantic groups from one architecture-neutral API.

## What it's for

Capstone is a lightweight multi-architecture disassembly engine (x86/x86-64, ARM/Thumb, ARM64, MIPS, PowerPC, SPARC, SystemZ, XCore, M68K, M680X, TMS320C64x); this package is its Python 2 binding, built from the Capstone 4.0.1 source (the project now lives at the capstone-engine GitHub organization). It is a library, not a CLI: you write short Python 2 scripts that hand bytes to a `Cs` object and iterate over the returned instructions, optionally requesting full instruction detail (operands, implicit register reads/writes, instruction groups). Reach for it when disassembling buffers inside a legacy Python 2 toolchain — emulators, unpackers, or analysis pipelines that still run on Python 2. It does not load executables or follow control flow: it linearly disassembles the bytes you give it, from a start address you choose.

## Typical use cases

### Linearly disassemble a buffer

Decode raw x86-64 bytes at a chosen base address.

```
python2 -c "
from capstone import *
code = b'\x55\x48\x8b\x05\xb8\x13\x00\x00'
md = Cs(CS_ARCH_X86, CS_MODE_64)
for insn in md.disasm(code, 0x1000):
    print('0x%x:\t%s\t%s' % (insn.address, insn.mnemonic, insn.op_str))
"
```

Outcome: prints one line per instruction — `0x1000: push rbp`, then the `mov` — with mnemonic and operand string already split into separate fields, ready for further processing. Change the arch/mode constants to decode any supported architecture.

### One-shot disassembly

Skip object setup for a quick look at bytes.

```
python2 -c "
from capstone import *
for insn in cs_disasm_quick(CS_ARCH_X86, CS_MODE_32, b'\xba\xcd\xab\x00\x00\x8d\x4c\x32\x08', 0x1000):
    print('0x%x:\t%s\t%s' % (insn.address, insn.mnemonic, insn.op_str))
"
```

Outcome: the `cs_disasm_quick` helper creates a temporary Cs instance and prints the same address/mnemonic/operand lines with no persistent state — convenient inside one-liners.

### Disassemble with full instruction detail

Request semantic metadata per instruction.

```
python2 -c "
from capstone import *
code = b'\x55\x48\x8b\x05\xb8\x13\x00\x00'
md = Cs(CS_ARCH_X86, CS_MODE_64)
md.detail = True
for insn in md.disasm(code, 0x1000):
    print(insn.id, insn.insn_name(), insn.mnemonic, insn.op_str)
    print([insn.reg_name(r) for r in insn.regs_read])
    print([insn.reg_name(r) for r in insn.regs_write])
    print(insn.groups)
"
```

Outcome: because `detail = True`, each instruction also exposes its numeric instruction ID, its name, the implicit registers read and written (as names, via `reg_name`), and its group IDs — empty for instructions that define none. Without detail mode these fields are not populated.

### Switch x86 output to AT&T syntax

Match objdump/gdb operand style.

```
python2 -c "
from capstone import *
md = Cs(CS_ARCH_X86, CS_MODE_32)
md.syntax = CS_OPT_SYNTAX_ATT
for insn in md.disasm(b'\xba\xcd\xab\x00\x00', 0x1000):
    print(insn.mnemonic, insn.op_str)
"
```

Outcome: operands print in AT&T order (`mov $0xabcd, %edx`) instead of Intel syntax, so output can be diffed directly against objdump or gdb listings.

*No corpus evidence — derived from upstream documentation.*

## Bug bounty workflow with capstone

The single most important fact about Capstone on an authorized program: **it is a passive, offline library.** It decodes bytes you already hold; it never connects to anything, never loads the binary into a process, and never follows control flow on a live target. That reframes the whole workflow — the risk is not traffic, it is **provenance and permission**:

1. **Capstone generates zero network traffic.** Disassembling an in-scope binary cannot trip a WAF, cannot DoS a service, cannot violate a rate limit. The only requests you ever send are the ones *you* make later, by hand or with a debugger/fuzzer, after the static analysis tells you where to look.
2. **The legal/scope risk lives in the artifact, not the engine.** Many bug-bounty programs forbid reverse-engineering, or scope it to specific binaries (a mobile app APK, a firmware image, a downloadable client, a smart-contract bytecode blob). Decompiling a binary you were not authorized to analyze is the scope violation here — even though Capstone itself touched no server. Confirm RE is in scope and that you obtained the artifact legitimately *before* you decode a byte.
3. **Capstone decodes; it does not understand.** It is a *linear* disassembler — it decodes the bytes you give it from the start address you choose, with no loader, no section parsing, no symbol resolution, and no control-flow graph. Everything beyond "these bytes are these instructions" — reachability, data-vs-code boundaries, which function this is — is work *you* layer on top. Treat its output as ground-truth decoding, not as analysis.

### Phase 0 — Scope the artifact and pick the decode parameters

Confirm RE is permitted and the binary is in scope, then record what you are analyzing so a finding is reproducible. Extract the executable bytes and their virtual base yourself (Capstone will not parse the container — use `pyelftools`, `lief`, a Mach-O/PE parser, or an `objcopy` of the `.text` section). Pick the architecture and mode to match the target, and verify the binding is wired to the core before you trust a single decode:

```python2
python2 -c "
import capstone
print('binding', capstone.version_bind())   # (4, 0, ...) API the binding was built for
print('core   ', capstone.cs_version())      # (major, minor, combined) of libcapstone.so
"
```

A `CS_ERR_VERSION` from `Cs()` means the Python binding and `libcapstone.so` disagree on major/minor — fix that first; a stale core silently changes which instructions decode.

### Phase 1 — Broad linear sweep of the code

Decode the whole code region in one pass. Because linear disassembly desynchronises the moment it hits embedded data (jump tables, literal pools, padding), turn on **skipdata** so a bad byte emits a `.byte` pseudo-instruction and the stream keeps going instead of silently stopping:

```python2
python2 -c "
from capstone import *
code = open('text.bin','rb').read()          # raw .text you extracted, not the container
md = Cs(CS_ARCH_X86, CS_MODE_64)
md.skipdata = True                            # survive data bytes; undecodable -> .byte
for insn in md.disasm(code, 0x401000):        # 0x401000 = the section's virtual address
    print('0x%x:\t%s\t%s' % (insn.address, insn.mnemonic, insn.op_str))
"
```

`md.disasm()` is a generator — it yields `CsInsn` objects lazily, so a multi-megabyte `.text` streams without buffering the whole listing. When you only need the text and not the rich object, `md.disasm_lite()` yields bare `(address, size, mnemonic, op_str)` tuples and is markedly faster (it skips building the Python instruction object); it raises `CS_ERR_DIET` on a diet-compiled core.

### Phase 2 — Normalize: skip data, dedupe, bound the region

The raw linear stream is noisy — padding, data islands, and the same gadget decoded at a dozen aligned offsets. Make it usable without changing what was decoded:

- **Skipdata with a custom marker.** `md.skipdata_setup = (".db", None, None)` renames the pseudo-instruction so you can `grep -v` it out, or supply a callback to control how many bytes get skipped. `md.skipdata_mnem` reads back the current marker.
- **Bound the sweep.** `md.disasm(code, base, count=N)` stops after `N` instructions — decode one function at a time by slicing `code[start:end]` rather than the whole section, which keeps the output scoped to the routine you are triaging.
- **Dedupe for gadget hunting.** Collapse identical gadget tails (`sort -u` on the mnemonic+op_str sequence) so a thousand `pop rax ; ret` copies become one entry pointing at the cheapest address.

### Phase 3 — Triage by value (still fully offline)

This is where Capstone earns its place. Turn on **detail mode** (`md.detail = True`) so each instruction exposes operands, implicit register reads/writes, and generic groups, then mine the stream for the handful of patterns that lead to bugs. Detail is off by default and costs CPU, so enable it only for the triage pass, not the broad sweep:

```python2
python2 -c "
from capstone import *
code = open('text.bin','rb').read()
md = Cs(CS_ARCH_X86, CS_MODE_64)
md.detail = True
md.skipdata = True
for insn in md.disasm(code, 0x401000):
    g = insn.groups                           # generic + arch groups, numeric ids
    if insn.group(CS_GRP_CALL) or insn.group(CS_GRP_JUMP):
        # indirect control transfer? (register/memory target, not a direct label)
        if insn.op_str.startswith(('rax','rbx','rcx','rdx','rsi','rdi','r','[','qword','*')):
            print('0x%x INDIRECT %s %s' % (insn.address, insn.mnemonic, insn.op_str))
    if insn.group(CS_GRP_INT):                 # int / syscall boundary
        print('0x%x SYSCALL/INT %s %s' % (insn.address, insn.mnemonic, insn.op_str))
    rr, rw = insn.regs_access()                # explicit+implicit regs read / written
    # rr, rw are lists of reg ids; map with insn.reg_name(r)
"
```

What to grep the decoded stream for, highest-value first:

- **Indirect calls/jumps** (`call rax`, `jmp qword [rcx]`): the control-flow-hijack and ROP/JOP pivot points. `insn.group(CS_GRP_CALL)`/`CS_GRP_JUMP` plus a register/memory operand finds them.
- **`ret`-terminated sequences** (`insn.group(CS_GRP_RET)`): the terminators for ROP gadgets — scan backwards from each `ret` to enumerate gadgets (Phase 5).
- **Dangerous-call argument setup**: `mov`/`lea` into the argument registers immediately before a `call` into `memcpy`/`strcpy`/`sprintf`/`system`/`exec*` — unbounded copies and command sinks. Capstone gives you the instructions; you reconstruct the argument marshalling.
- **Hardcoded immediates**: crypto constants, magic numbers, and embedded keys appear as immediate operands (`insn.operands` → `op.imm` in detail mode) — the offline way to spot a baked-in secret or a weak PRNG seed.
- **Missing-hardening tells**: absence of a stack-canary prologue (`mov rax, fs:[0x28]`) across functions, or `rwx` shellcode-friendly stubs, flagged by pattern over the decoded stream.

### Phase 4 — First contact: confirm reachability dynamically

Static decoding tells you a sink *exists*; it does not prove you can *reach* it with attacker input. Only now do you touch something that runs — and only if dynamic testing is in scope. Feed the candidate addresses to a debugger or a coverage-guided fuzzer, set breakpoints on the sinks Phase 3 surfaced, and confirm attacker-controlled data flows into them. Keep this inside the program's stated scope and rate; a crashing input against a production endpoint is real traffic and real impact.

### Phase 5 — Targeted analysis: build the primitive

Convert a reached sink into a concrete primitive. For a memory-corruption bug, that is the overflow PoC and the taint path; for an exploit chain, it is the gadget set. A minimal ROP-gadget scanner is a few lines on top of Capstone — walk a window of bytes before each `ret` and decode each starting offset:

```python2
python2 -c "
from capstone import *
code = open('text.bin','rb').read(); base = 0x401000
md = Cs(CS_ARCH_X86, CS_MODE_64)
seen = set()
for i in range(len(code)):
    if code[i] != 0xc3:          # 0xc3 = near ret; the gadget terminator
        continue
    for back in range(1, 12):    # decode up to ~11 bytes of lead-in
        start = i - back
        if start < 0: break
        gad = []
        for insn in md.disasm(code[start:i+1], base + start):
            gad.append('%s %s' % (insn.mnemonic, insn.op_str))
        g = ' ; '.join(gad)
        if g.endswith('ret') and g not in seen:
            seen.add(g)
            print('0x%x: %s' % (base + start, g))
"
```

Capstone does the decoding; the gadget logic, the chain construction, and the exploit are yours. (For production work, a dedicated finder like ROPgadget/ropper — both built on Capstone — is faster, but the primitive above shows exactly what they do.)

### Phase 6 — Patch diffing for n-days

The richest, least-crowded use: disassemble the same function from two versions of an in-scope binary and diff the instruction streams to find a *silently* patched bug — a fix that shipped without a CVE or changelog entry. Use `disasm_lite` for speed and normalize away addresses so only the logic diffs:

```python2
python2 -c "
from capstone import *
def norm(path, base):
    md = Cs(CS_ARCH_X86, CS_MODE_64); md.skipdata = True
    out = []
    for addr, size, mn, ops in md.disasm_lite(open(path,'rb').read(), base):
        out.append('%s %s' % (mn, ops))   # drop addresses: compare logic, not offsets
    return out
open('v1.txt','w').write('\n'.join(norm('old.bin', 0x401000)))
open('v2.txt','w').write('\n'.join(norm('new.bin', 0x401000)))
"
diff v1.txt v2.txt    # added bounds check / new length compare = the silently-patched bug
```

A new comparison, a clamped length, or an added validation branch in the newer build is the patched vulnerability — reconstruct what it fixed and test the *older* in-scope deployment for the pre-patch behaviour.

## Where the money is with capstone

Capstone is an enabler: it decodes bytes so you can find the bug; the payout comes from the vulnerability the decoding reveals. Priorities, with the Capstone feature that reaches each class and the realistic dupe risk (binary RE is far less automated than web recon, so the long-tail classes dupe slowly — your edge is reading what the decoded stream actually does):

| Priority | Finding class | Capstone feature that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Silently-patched n-day (version diff) | `disasm_lite` + normalize + `diff` (Phase 6) | High–Critical | Low — few hunters patch-diff |
| 2 | Memory-corruption sink (unbounded copy, cmd exec) | detail-mode arg-setup + call grouping (Phase 3) | High–Critical | Medium |
| 3 | Control-flow hijack / indirect-call pivots | `CS_GRP_CALL`/`CS_GRP_JUMP` + register operand | High | Medium |
| 4 | Hardcoded secrets / crypto keys / weak constants | immediate operands in detail mode | Medium–High | Medium |
| 5 | ROP/JOP gadget set for an exploit chain | `ret`/`jmp` scan over code (Phase 5) | Enabler for Critical | Low — chain is target-specific |
| 6 | Missing exploit mitigations (no canary, RWX stub) | prologue/pattern scan over decoded stream | Medium | Medium |
| 7 | Logic/auth-bypass in decoded routine | manual read of mnemonic+operand stream | Varies | Low |
| 8 | Instruction-level decoding for a bespoke tool | `disasm`/`disasm_lite` as a library primitive | Info (enabler) | — |

The two best risk/reward rows are #1 and #5: patch-diffing because almost nobody does it on binaries (the fix is right there in the diff once you decode both versions), and gadget sets because they are intrinsically target-specific — the automation that floods web programs has no equivalent here. Capstone is the decoding substrate under both.

## Command recipes

Each block is a self-contained Python 2 one-liner (or short script) with what you should see. Method names, properties, option constants, and their values are verified against the Capstone 4.0 Python binding (`bindings/python/capstone/__init__.py`).

```python2
# Baseline linear sweep with data survival — zero target traffic, fully offline
python2 -c "
from capstone import *
md = Cs(CS_ARCH_X86, CS_MODE_64)
md.skipdata = True
for insn in md.disasm(open('text.bin','rb').read(), 0x401000):
    print('0x%x:\t%s\t%s' % (insn.address, insn.mnemonic, insn.op_str))
"
#   -> one line per instruction; undecodable bytes appear as the skipdata marker
#      (default '.byte') instead of ending the stream. Pick arch/mode to match target.
```

```python2
# Fast text-only decode for big sections or diffing — disasm_lite yields tuples
python2 -c "
from capstone import *
md = Cs(CS_ARCH_ARM64, CS_MODE_ARM)
for addr, size, mn, ops in md.disasm_lite(open('text.bin','rb').read(), 0x0):
    print('0x%x  %s  %s' % (addr, mn, ops))
"
#   -> (address, size, mnemonic, op_str) tuples, no CsInsn object built. Faster than
#      disasm(); raises CsError(CS_ERR_DIET) on a diet-compiled libcapstone.
```

```python2
# Detail mode — operands, implicit regs, and groups per instruction
python2 -c "
from capstone import *
md = Cs(CS_ARCH_X86, CS_MODE_64); md.detail = True
for insn in md.disasm(b'\x48\x01\xd8', 0x1000):      # add rax, rbx
    print(insn.mnemonic, insn.op_str)
    print('read :', [insn.reg_name(r) for r in insn.regs_read])
    print('write:', [insn.reg_name(r) for r in insn.regs_write])
    print('groups:', insn.groups)
"
#   -> regs_read/regs_write/groups are populated ONLY with detail=True; reading them
#      with detail off raises CsError(CS_ERR_DETAIL). reg_name maps ids to names.
```

```python2
# Group-based control-flow triage (generic, cross-architecture group ids)
python2 -c "
from capstone import *
md = Cs(CS_ARCH_X86, CS_MODE_64); md.detail = True
for insn in md.disasm(open('text.bin','rb').read(), 0x401000):
    if insn.group(CS_GRP_RET):  print('0x%x RET' % insn.address)
    if insn.group(CS_GRP_CALL): print('0x%x CALL %s' % (insn.address, insn.op_str))
    if insn.group(CS_GRP_INT):  print('0x%x INT/SYSCALL %s' % (insn.address, insn.mnemonic))
"
#   -> insn.group(id) tests membership in a generic group (CALL/JUMP/RET/INT),
#      so the same triage runs unchanged across architectures.
```

```python2
# Custom skipdata marker so data islands are easy to filter out
python2 -c "
from capstone import *
md = Cs(CS_ARCH_X86, CS_MODE_64)
md.skipdata = True
md.skipdata_setup = ('.db', None, None)       # (mnemonic, callback, userdata)
for insn in md.disasm(open('text.bin','rb').read(), 0x401000):
    print(insn.mnemonic, insn.op_str)
" | grep -v '^\.db'
#   -> renames skipped-data pseudo-instructions to '.db' (read back via md.skipdata_mnem),
#      so a single grep -v drops every data byte from the listing.
```

```python2
# AT&T syntax to diff directly against objdump/gdb
python2 -c "
from capstone import *
md = Cs(CS_ARCH_X86, CS_MODE_32)
md.syntax = CS_OPT_SYNTAX_ATT        # vs CS_OPT_SYNTAX_INTEL (default), _NOREGNAME, _MASM
for insn in md.disasm(b'\xba\xcd\xab\x00\x00', 0x1000):
    print(insn.mnemonic, insn.op_str)
"
#   -> operands in AT&T order (mov $0xabcd, %edx) for line-up against objdump -d output.
```

```python2
# Version / capability check before trusting any decode
python2 -c "
from capstone import *
print('bound to API', version_bind())
print('core version', cs_version())
print('x86 supported:', cs_support(CS_ARCH_X86))
print('diet build:   ', cs_support(CS_SUPPORT_DIET))
"
#   -> a diet core has no mnemonics/op_str/detail; a core/binding major-minor mismatch
#      makes Cs() raise CsError(CS_ERR_VERSION). Check both before a long analysis.
```

## Pitfalls, noise and scope discipline

Capstone cannot get a hunter banned — it sends nothing — but misreading its output, or decoding something you were not cleared to, is where the trouble is:

- **Reverse-engineering may be out of scope.** The biggest discipline issue is not technical: many programs prohibit RE outright or limit it to named artifacts. Decode only binaries you are authorized to analyze, obtained legitimately from the in-scope target. Record the artifact's SHA-256 and where it came from — "I decoded the shipped client" must be defensible.
- **Linear disassembly desynchronises on data.** Capstone decodes bytes in a straight line with no CFG. Jump tables, literal pools, and inline data get decoded as bogus instructions, and a multi-byte instruction straddling a data boundary throws the stream off for several lines. Always run with `md.skipdata = True`, and do not trust a listing across a data island — verify suspicious regions against a recursive-descent tool (Ghidra, objdump -d, radare2).
- **Detail mode is off by default and is not free.** `regs_read`, `regs_write`, `groups`, and `operands` are empty/raise `CS_ERR_DETAIL` until you set `md.detail = True`, and it roughly doubles decode cost. Enable it for the triage pass, not the whole-section sweep.
- **Diet builds silently drop fields.** A `libcapstone.so` compiled with diet mode has no `mnemonic`, `op_str`, or detail data — accessing them raises `CS_ERR_DIET`, and `disasm_lite` fails outright. If distro packages behave oddly, check `cs_support(CS_SUPPORT_DIET)` before blaming your script.
- **Capstone does not confirm reachability or exploitability.** A decoded `call strcpy` is not a finding; it is a lead. Reporting "the binary contains strcpy" with no reached, controllable path gets closed as theoretical. Pair every static sink with a dynamic PoC (Phase 4) before it is a report.
- **Python 2 is end-of-life.** This binding targets Python 2 (it aliases `range = xrange` under `_python2`); upstream Capstone is now at 5.x and the ecosystem has moved to Python 3. Use this package only for a legacy toolchain that is pinned to Python 2 — for new work, prefer the Python 3 `capstone` binding so you get current architectures and fixes. Decode results and option semantics are the same; only the host runtime differs.
- **Base address matters for cross-references.** The `offset` you pass to `disasm` is the virtual address the first byte maps to. Get it wrong and every branch target and PC-relative operand in the listing is off by the delta — which quietly breaks gadget addresses and patch-diff alignment. Pull the real section VA from the container, do not assume `0`.

## Reporting evidence

Capstone is an analysis enabler, so the report is the vulnerability it led you to — never "Capstone output" on its own — plus a reproducible trail from bytes to proof:

- **The artifact identity:** the exact binary (filename, version, SHA-256) and how you obtained it from the in-scope target, so the triager analyzes the same bytes. Note explicitly that analysis was static and offline — no traffic was sent to any service.
- **The decode parameters:** architecture, mode, the section's virtual base address, and whether skipdata/detail were on — enough that the triager reproduces your exact listing. A wrong base address makes every address in your report unverifiable.
- **The specific instructions:** the address range and the decoded mnemonic+operand sequence that constitutes the finding (the overflow site, the indirect call, the patched-vs-unpatched diff), quoted from the Capstone listing. For a patch-diff finding, include both versions' normalized streams and the diff.
- **The dynamic confirmation:** for a memory-corruption or control-flow bug, the debugger/fuzzer evidence that attacker input reaches the sink — the crash, the controlled register, the backtrace — captured within the program's scope and rate. This converts a static lead into a valid finding.
- **For secret/key findings:** the immediate operand or data reference where the constant lives, the address, and proof it is used as a credential/key — with the secret redacted in the report body.
- **Scope statement:** confirm RE was authorized for this artifact and that all dynamic testing stayed within the program's stated scope — pre-empts the "were you allowed to decompile this" question.

## References

- Capstone — official site (docs, downloads, supported architectures) — https://www.capstone-engine.org
- Capstone — source repository (capstone-engine org) — https://github.com/capstone-engine/capstone
- Capstone Python binding source (`bindings/python/capstone/__init__.py`, tag 4.0.2 — verifies `disasm`/`disasm_lite` signatures, `detail`/`syntax`/`skipdata` setters, `CS_OPT_*` values, `CsError` conditions, Python 2 `range`/`xrange` alias) — https://raw.githubusercontent.com/capstone-engine/capstone/4.0.2/bindings/python/capstone/__init__.py
- Capstone Python detail test (`regs_read`/`regs_write`/`groups`, group names) — https://sources.debian.org/src/capstone/5.0.6-1/bindings/python/tests/test_detail.py
- Capstone Python skipdata test (`skipdata`/`skipdata_setup` usage) — https://fuchsia.googlesource.com/third_party/capstone/+/refs/heads/main/bindings/python/test_skipdata.py
- ROPgadget — Capstone-based ROP gadget finder — https://github.com/JonathanSalwan/ROPgadget
- ropper — Capstone-based gadget finder / chain builder — https://github.com/sashs/ropper
- pyelftools — ELF parsing to extract the `.text` bytes and section VA Capstone decodes — https://github.com/eliben/pyelftools

*Research supplement added 2026-12-03, grounded in the Capstone engine site and the verified 4.0.2 Python binding source (`bindings/python/capstone/__init__.py`) at https://github.com/capstone-engine/capstone (model: claude-opus-4-8).*
