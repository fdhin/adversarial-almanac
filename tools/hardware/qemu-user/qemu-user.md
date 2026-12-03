---
name: "qemu-user"
categories:
  - hardware
version: "11.1.3-1"
homepage: "https://www.qemu.org/"
origin: "arch"
arch-repo: "extra"
packaged-by: [arch, kali, nixpkgs]
arch-builddate: "2026-10-29"
build-system: other
license: GPL-2.0-only WITH Linux-syscall-note, GPL-2.0-only WITH Linux-syscall-note OR BSD-2-Clause, GPL-2.0-only WITH Linux-syscall-note OR BSD-3-Clause, GPL-2.0-or-later OR BSD-3-Clause, GPL-2.0-or-later WITH Linux-syscall-note, LGPL-2.1-only OR BSD-3-Clause
meta-checked: "2026-11-09"
github-repo: "qemu/qemu"
github-stars: 14002
github-pushed: "2026-11-09"
github-archived: false
github-issues: 0
github-match: "search"
gh-checked: "2026-11-09"
worth: 8.9
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 10095
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# qemu-user

> QEMU user-mode emulation — runs a single foreign-architecture Linux binary on your host by translating its machine code and syscalling natively, no guest OS required.

## What it's for

Executing one ARM/AArch64/MIPS/PowerPC/RISC-V/... ELF on an x86_64 Linux host (or any other pairing) without booting a whole virtual machine: QEMU translates the binary's instructions on the fly and forwards its system calls to the host kernel. That is the cheap way to run cross-compiled tools, reproduce an architecture-specific crash under your own gdb/strace, or quickly triage a foreign binary before committing to full emulation — the dynamic-analysis counterpart to static disassembly. The catch is the dynamic loader and libraries: the binary expects its own architecture's `/lib/ld-linux-...`, so you point QEMU at a root filesystem of the target architecture with `-L` (this package ships static emulator binaries, so the emulator itself runs anywhere). It emulates Linux user space only — syscalls, one process at a time; for kernels, boot chains and devices you need the system-mode emulators from the same upstream, packaged as `qemu-system-x86` and its siblings (`qemu-system-*`). Both packages are built from the single QEMU source tree at qemu.org; there is no separate qemu-user upstream project.

GitHub: qemu/qemu is the official read-only mirror of the canonical repository at gitlab.com/qemu-project/qemu.

## Typical use cases

### Run a foreign-architecture binary with its own libraries

```
qemu-arm -L /usr/arm-linux-gnueabihf ./target_binary
```

Outcome: the ARM ELF executes under translation; `-L` sets the ELF interpreter prefix so the binary loads the ARM dynamic loader and libraries from the given sysroot instead of failing with "no such file or directory". Any output it prints appears on your terminal as if it were native.

### Run a static binary with no sysroot at all

```
qemu-aarch64 ./static_backdoor_analysis_binary
```

Outcome: because a statically linked binary embeds its libc, no `-L` root is needed — the binary just runs. This is the quickest "what does it actually do" step for a foreign-architecture sample: observe files, sockets and output on your own host, ideally inside a sandbox.

### Debug a foreign binary with your native gdb

```
qemu-aarch64 -g 1234 ./target_binary
```

Outcome: QEMU starts the binary but holds it until a GDB remote connection arrives on port 1234; from another terminal run `gdb-multiarch -ex "target remote :1234"` (with the matching architecture set) and single-step the translated code — cross-architecture crash triage without a full system emulation setup.

### Emulate a big-endian target the same way

```
qemu-ppc64 -L /usr/ppc64-linux-gnu ./setup_tool
```

Outcome: same pattern as the ARM case but for big-endian PowerPC — the interpreter prefix (`-L`, or the `QEMU_LD_PREFIX` environment variable for the same effect) is the one option that matters whenever the target is dynamically linked.

*No corpus evidence — derived from upstream documentation.*

## Bug bounty workflow with qemu-user

The single most important fact about qemu-user on an authorized engagement is the mirror image of gau's: **it is not passive, and the thing it is dangerous to is _you_.** QEMU user-mode translates the guest binary's instructions but forwards every system call straight to *your host kernel*. A firmware daemon you emulate opens real sockets to real hosts, reads and writes real files on your disk, and runs with your uid. There is no guest OS boundary. That inverts the discipline of a web-recon tool:

1. **The "scope" you must protect is your own host and the network.** A malicious or merely buggy IoT binary run under `qemu-arm` can `connect()` to a hard-coded C2, `unlink()` your files, or phone a vendor update server — all as native host syscalls. "Out of scope" here means *anything your analysis box can reach*. Sandbox first (network namespace, no outbound, throwaway chroot), emulate second.
2. **Reaching the target at all is a filesystem problem, not a traffic problem.** Dynamically-linked firmware binaries need their own architecture's `/lib/ld-*.so` and libraries. The whole early workflow is assembling a correct sysroot (`-L` / `QEMU_LD_PREFIX`) so the binary even starts — the analog of gau's Phase 0/1 is "make it run in a box," not "collect URLs."
3. **Emulation gaps are findings-killers, not findings.** An unimplemented syscall, a missing `/proc` or NVRAM interface, or an ioctl QEMU does not model makes the binary bail in ways the real device never would. A crash under QEMU is a *lead* that must be reproduced on, or reasoned back to, the real target before it is a bug. Treat "crashed under qemu-user" like gau treats "archived URL": provenance, not proof.

### Phase 0 — Scope the run and build the sandbox before the binary executes

You are about to run attacker-controlled foreign code with your kernel underneath it. Decide the blast radius first. Confirm the firmware/APK/binary is in scope and that dynamic execution (not just static disassembly) is authorized — some programs forbid running vendor binaries off-device. Then isolate:

```bash
# throwaway analysis dir; extracted firmware is UNTRUSTED input — keep it isolated
mkdir -p /tmp/fw-analysis && cd /tmp/fw-analysis

# deny the emulated binary any network: run it in a private net namespace with no uplink
unshare --net --map-root-user --mount \
  qemu-arm -L ./squashfs-root ./squashfs-root/usr/sbin/httpd   # no route out = no C2, no beacon
```

Static triage decides *which* emulator and sysroot you need — read it before you run anything:

```bash
file ./squashfs-root/usr/sbin/httpd
#   -> ELF 32-bit LSB executable, ARM, EABI5, dynamically linked,
#      interpreter /lib/ld-uClibc.so.0  -> you need qemu-arm + a uClibc ARM sysroot

readelf -d ./squashfs-root/usr/sbin/httpd | grep NEEDED   # which .so files must be present
```

The interpreter line tells you the emulator binary (`qemu-arm`, `qemu-aarch64`, `qemu-mips`, `qemu-mipsel`, `qemu-ppc`, …) and whether the binary is static (runs with no `-L`) or dynamic (needs the sysroot). Endianness matters: `mips` vs `mipsel` is the difference between "runs" and "illegal instruction."

### Phase 1 — Get it running: assemble the sysroot

The dynamic loader and libraries must be the *target's own*, not your host's. For extracted firmware, the root filesystem you unpacked already contains them — point `-L` at it:

```bash
# use the firmware's OWN rootfs as the prefix so uClibc/musl/glibc versions match
qemu-arm -L ./squashfs-root ./squashfs-root/usr/sbin/httpd --help
QEMU_LD_PREFIX=./squashfs-root qemu-arm ./squashfs-root/bin/busybox   # env form, identical effect
```

For a one-off cross-compiled binary with no firmware tree, a distro multiarch sysroot works (`-L /usr/arm-linux-gnueabihf`). When the emulator complains it cannot find the interpreter, the `-L` prefix is wrong or incomplete — that is the single most common first-run failure, not a QEMU bug. `qemu-user-static` plus a `binfmt_misc` handler lets you `chroot` into the firmware root and run its binaries transparently; note the binfmt `P`/`F` flag interplay that trips chroot setups (the handler must be resolvable inside the chroot, or registered with the fix-binary `F` flag).

### Phase 2 — Watch what it actually does: syscall trace at low volume

The first real observation is a syscall trace — qemu-user's built-in `strace` equivalent (the real `strace` cannot attach; QEMU does not implement `ptrace` for the guest). This is where you see the binary reach for files, config, NVRAM and — critically — the network:

```bash
# -strace prints each guest syscall + args; keep it boxed with no network (Phase 0)
qemu-arm -L ./squashfs-root -strace ./squashfs-root/usr/sbin/httpd 2> httpd.strace
QEMU_STRACE=1 QEMU_LD_PREFIX=./squashfs-root qemu-arm ./squashfs-root/bin/telnetd   # env form

grep -E 'open|openat|connect|bind|exec|read.*nvram|/dev/' httpd.strace
#   -> every file it opens, every socket it tries, every helper it exec()s.
#      A connect() to a real IP here is exactly what the net namespace blocked.
```

Read the trace the way you read a scope-filtered URL list: it tells you the attack surface (which parser reads which untrusted input) *before* you send a single crafted byte.

### Phase 3 — Triage by value (which binaries are worth the effort)

Across an extracted firmware, rank the emulable binaries by the input they trust and the privilege they hold — the dynamic-analysis analog of gau's parameter mining:

```bash
# network-facing daemons: the highest-value emulation targets
grep -rlE 'socket|bind|listen|recvfrom|AF_INET' ./squashfs-root/{usr/,}sbin 2>/dev/null

# command-injection smell: binaries that shell out with attacker-reachable input
grep -rlE 'system|popen|execve|/bin/sh' ./squashfs-root/{usr/,}sbin 2>/dev/null

# setuid / privileged helpers
find ./squashfs-root -perm -4000 -type f 2>/dev/null
```

Priorities: network daemons that parse untrusted packets (httpd, upnpd, telnetd, miniupnp, custom CGI), setuid helpers, and anything that builds a shell command from a request field. These are what you actually spin up under QEMU; the rest stays static.

### Phase 4 — First contact: feed it crafted input under instrumentation

Now you send input — but to the *emulated* process in the box, not to a live device. Start the daemon under QEMU in the net namespace, hold it in the gdb stub, and interact from the same namespace:

```bash
# hold the binary at entry for gdb; no ,suspend=n means it WAITS for the debugger
qemu-arm -L ./squashfs-root -g 1234 ./squashfs-root/usr/sbin/httpd
# second terminal (same net namespace):
gdb-multiarch ./squashfs-root/usr/sbin/httpd -ex 'target remote :1234'
#   set the arch to match; break on the request parser, then send one crafted request
```

Keep it to one request at a time while you learn the parser — the equivalent of gau's "confirm liveness at low rate." Combine `-strace` with `-d` CPU logging only when you need instruction-level detail, because that log is enormous:

```bash
qemu-arm -L ./squashfs-root -d in_asm,strace -D httpd.qemu.log \
  ./squashfs-root/usr/sbin/httpd            # -D sends the -d log to a file, not stderr
qemu-arm -L ./squashfs-root -one-insn-per-tb -d in_asm -D trace.log ./crash_poc
#   -> -one-insn-per-tb (old name: -singlestep) puts one guest insn per translation
#      block so the -d trace lines up instruction-by-instruction. Very slow; use on the
#      crashing path only.
```

### Phase 5 — Targeted active testing: fuzz and trigger the bug on the scoped binary

With the parser understood, drive crafted input at volume — still only at the emulated target, still boxed. qemu-user is the execution backend for coverage-guided fuzzers (AFL++ `qemu_mode` wraps this same translation) and for scripted PoC delivery. Reproduce the crash deterministically and capture the register/stack state via the gdb stub:

```bash
# scripted crash repro under the debugger, in the namespace, no network
unshare --net qemu-arm -L ./squashfs-root -g 1234 ./squashfs-root/usr/sbin/httpd &
gdb-multiarch ./squashfs-root/usr/sbin/httpd \
  -ex 'target remote :1234' -ex 'continue' \
  -ex 'bt' -ex 'info registers' -ex 'x/16xw $sp'
```

A controlled guest base / reserved address space (`-B offset`, `-R size`) can stabilise addresses across runs when you need repeatable crash offsets; `-cpu <model>` pins the emulated core when a binary uses features a default model lacks.

### Phase 6 — Diff behaviour across firmware versions

Firmware is a time series too. Emulate the same daemon from two firmware releases under identical `-strace` conditions and diff the syscall/behaviour trace — new code paths (freshly shipped, least-reviewed) and changed parsers surface the same way gau's snapshot diff surfaces new endpoints:

```bash
qemu-arm -L ./fw-v1 -strace ./fw-v1/usr/sbin/httpd < same-request 2> v1.strace
qemu-arm -L ./fw-v2 -strace ./fw-v2/usr/sbin/httpd < same-request 2> v2.strace
diff <(cut -d'(' -f1 v1.strace) <(cut -d'(' -f1 v2.strace)   # new syscalls / dropped checks
```

A patched version that *stops* calling a bounds check, or a new one that adds a parser, is a cheap tip toward where the vendor changed attack surface.

## Where the money is with qemu-user

qemu-user is an execution harness; the payouts come from the memory-safety and logic bugs that only surface when the foreign binary actually *runs*. Priorities, with the qemu-user capability that reaches each class:

| Priority | Finding class | qemu-user capability that reaches it | Typical severity |
|---|---|---|---|
| 1 | Memory corruption in network daemons (stack/heap overflow, UAF) | `-g` gdb stub + crafted input, crash-state capture | High–Critical |
| 2 | Command injection in request handlers / CGI | `-strace` catching `execve("/bin/sh", ...)` with tainted args | High–Critical |
| 3 | Authentication bypass / hard-coded creds in binaries | run the auth path, trace the comparison, dump the embedded secret | High–Critical |
| 4 | Pre-auth parser bugs (UPnP, HTTP, custom protocols) | emulate the daemon, fuzz the parser via QEMU backend | High |
| 5 | Path traversal / arbitrary file read in file-serving daemons | `-strace` showing `open()` of attacker-controlled paths | Medium–High |
| 6 | Logic flaws only visible at runtime (state machines, nonce reuse) | single-step (`-one-insn-per-tb` + `-d`) through the logic | Medium–High |
| 7 | Crashes that need real-device confirmation | QEMU repro → reason back to hardware; document the gap | Varies |

The best risk/reward is #1 and #2 on **network-facing, pre-authentication** code: a buffer overflow or command injection reachable before login on an internet-exposed IoT daemon is the archetypal high/critical firmware bounty, and qemu-user is the cheapest way to reach the crash without a rack of physical devices. #3 pays because hard-coded credentials and backdoor accounts are often trivially confirmed once you can actually execute the auth routine and watch the comparison.

## Command recipes

Each block pairs a command with what you should see and the sandbox posture that keeps the *analysis host* safe. Flags verified against the QEMU user-mode manual (v11.1).

```bash
# Run a dynamic foreign binary with the firmware's own libraries
qemu-arm -L ./squashfs-root ./squashfs-root/usr/sbin/httpd
#   -> executes under translation; -L sets the ELF interpreter prefix (QEMU_LD_PREFIX
#      is the env equivalent). Wrong/missing prefix = "no such file or directory" on
#      the interpreter, NOT a QEMU bug.
```

```bash
# Static binary: no sysroot needed
qemu-aarch64 ./busybox
#   -> statically linked => libc is embedded => runs with no -L. Quickest "what does
#      it do" step for a sample. Still box it — syscalls hit YOUR kernel.
```

```bash
# Syscall trace — the primary observation (built-in; real strace can't attach)
qemu-arm -L ./squashfs-root -strace ./squashfs-root/usr/sbin/httpd 2> trace.txt
#   -> each guest syscall with decoded args to stderr. QEMU_STRACE=1 is the env form.
#      ptrace is not implemented for the guest, so external strace/ltrace won't work.
```

```bash
# Hold for gdb (cross-architecture debugging)
qemu-arm -L ./squashfs-root -g 1234 ./target
#   -> waits for a gdb remote on TCP 1234 (a /path works for a unix socket; %d -> PID).
#      Append ,suspend=n to START running instead of waiting. Connect with
#      gdb-multiarch -ex 'target remote :1234', arch set to match.
```

```bash
# Instruction-accurate trace of a crash path
qemu-arm -L ./squashfs-root -one-insn-per-tb -d in_asm,strace -D run.log ./crash_poc
#   -> -d selects log items (in_asm, strace, page, ...; -d help lists them); -D writes
#      the log to a file. -one-insn-per-tb (deprecated alias: -singlestep) = one guest
#      insn per translation block so the trace lines up. Very slow; crash path only.
```

```bash
# Environment & CPU control
qemu-arm -L ./squashfs-root -E HOME=/tmp -U LD_PRELOAD -cpu cortex-a15 ./target
#   -> -E sets a guest env var (QEMU_SET_ENV), -U removes one (QEMU_UNSET_ENV);
#      -cpu pins the emulated core (-cpu help lists models) when a binary needs
#      features the default model lacks.
```

```bash
# Stabilise the address space for repeatable crash offsets
qemu-arm -L ./squashfs-root -R 0x40000000 -B 0x1000 ./target
#   -> -R pre-reserves that much guest virtual address space (G/M/k suffixes ok);
#      -B offsets the guest base. Useful when you need the same layout every run.
```

```bash
# Register binfmt_misc so firmware binaries run transparently in a chroot
# (qemu-user-static ships the static emulators; plain qemu-user does not auto-register)
sudo chroot ./squashfs-root /usr/sbin/httpd
#   -> with a registered handler + a static qemu-arm copied into the root (or the
#      fix-binary 'F' flag), the kernel invokes QEMU automatically on the ARM ELF.
#      Chroot does NOT contain syscalls — still sandbox the network/filesystem.
```

## Pitfalls, noise and scope discipline

qemu-user's danger is unique among recon tooling: **it executes attacker-controlled code with your kernel underneath.** The failure modes are about protecting the analysis host and not fooling yourself with emulation artifacts.

- **Running firmware binaries with live network and host filesystem access.** The default is the worst case: the emulated daemon's `connect()`, `open()`, `unlink()` and `execve()` all hit your real kernel. A malicious binary beacons out, exfiltrates, or trashes files as *you*. Always emulate inside a network namespace with no uplink (`unshare --net`) and, where possible, a throwaway chroot/container. The "scope" you must never let the binary touch is your own host and any real network — vendor servers included.
- **Treating a QEMU crash as a device bug.** Unimplemented syscalls, missing `/proc`/NVRAM/ioctl interfaces, and modelling gaps make binaries crash or bail in ways the real hardware never would. A segfault under qemu-user is a *lead*; confirm it reflects a real bug (reproduce on-device, or trace it to attacker-controlled memory, not an emulation stub) before reporting. The strace will often show the artifact: an `ioctl` returning `-ENOSYS` right before the "crash."
- **Wrong architecture or endianness.** `qemu-mips` vs `qemu-mipsel`, ARM vs AArch64, big- vs little-endian PPC — pick wrong and you get "illegal instruction" immediately. Read `file` output first; the interpreter and machine fields decide the emulator.
- **Incomplete sysroot.** A `-L` prefix missing one `NEEDED` library fails at load with a confusing interpreter error. Use the firmware's *own* extracted rootfs as the prefix so libc (uClibc/musl/glibc) versions match; a host multiarch sysroot often has the wrong libc for embedded targets.
- **Static-vs-dynamic qemu-user confusion.** `qemu-user-static` self-registers binfmt handlers and runs in chroots; plain `qemu-user` does not and needs the loader copied in or a manual handler. Mixing them (or having both installed) breaks binfmt dispatch — a frequent "it runs standalone but not in chroot" cause.
- **argv shifting in chroot/binfmt setups.** Some packaged static builds have historically dropped or shifted `argv[0]` when invoked via binfmt; if a binary misbehaves only under chroot, test it directly with explicit `qemu-arm ... ./binary args` to rule the wrapper out.
- **Huge `-d` logs.** `-d in_asm` over a whole daemon produces gigabytes and buries the signal. Scope it to the crashing path, pair with `-one-insn-per-tb` only when you need instruction alignment, and send it to a file with `-D`.

## Reporting evidence

qemu-user is an analysis harness, so the report is the runtime-confirmed vulnerability it let you trigger, plus a trail a triager can reproduce:

- **The exact invocation** — emulator binary, `-L` prefix (and firmware name/version the rootfs came from), and any `-strace`/`-g`/`-cpu` flags — so the finding can be reproduced from the same firmware image. Note the QEMU version, since syscall coverage changes between releases.
- **The syscall trace excerpt** (`-strace` output) that shows the dangerous operation: the `execve("/bin/sh", ...)` with an injected field, the `open()` of a traversed path, the `connect()` to attacker input. This is the runtime proof of reachability.
- **The crash state** from the gdb stub for memory-corruption bugs: faulting instruction, registers, stack snapshot, and the offset of attacker control (`bt`, `info registers`, `x/16xw $sp`) — standard PoC discipline, captured cross-architecture.
- **The real-device bridge.** State explicitly how the emulated result maps to the actual target: confirmed on-device, or reasoned from the binary + emulation with the gap named. Pre-empt the "that's just a QEMU artifact" rejection by showing the crash is in attacker-controlled data, not an unimplemented stub.
- **Sandbox statement.** Note that emulation ran in an isolated network namespace with no access to the device or external hosts — the qemu-user analog of "no unauthorised traffic left my box."
- **For hard-coded-secret findings:** where in the binary the credential/backdoor lives, and the traced auth path showing it is actually used, with the secret redacted in the report body.

## References

- QEMU User space emulator — official manual (options, `-L`, `-g`, `-strace`, `-d`, `-one-insn-per-tb`, `QEMU_STRACE`) — https://www.qemu.org/docs/master/user/main.html
- QEMU documentation index (user-mode, plugins, logging) — https://www.qemu.org/docs/master/
- QEMU canonical source (GitLab; GitHub `qemu/qemu` is the read-only mirror) — https://gitlab.com/qemu-project/qemu
- `-one-insn-per-tb` / `-singlestep` rationale (linux-user patch series) — https://listman.redhat.com/archives/libvir-list/2023-April/239427.html
- QEMU user-mode option ↔ environment-variable mapping (`-L`/`QEMU_LD_PREFIX`, `-strace`/`QEMU_STRACE`, `-D`/`QEMU_LOGFILE`, `-E`/`QEMU_SET_ENV`) — https://lists.nongnu.org/archive/html/qemu-devel/2011-07/msg03519.html
- Gentoo Embedded Handbook — QEMU user chroot + binfmt_misc registration — https://wiki.gentoo.org/wiki/Embedded_Handbook/General/Compiling_with_QEMU_user_chroot
- multiarch/qemu-user-static — static emulators, binfmt handler, `P`/`F` flag notes — https://github.com/multiarch/qemu-user-static
- pwntools `pwnlib.qemu` — `QEMU_LD_PREFIX` sysroot resolution, static-variant selection — https://github.com/Gallopsled/pwntools/blob/stable/pwnlib/qemu.py

*Research supplement added 2026-12-03, grounded in the QEMU user-mode manual and option/environment documentation at https://www.qemu.org/docs/master/user/main.html (frontmatter version 11.1.3; model: claude-opus-4-8).*
