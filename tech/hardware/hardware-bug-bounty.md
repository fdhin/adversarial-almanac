---
technology: "Hardware attack surface (area)"
kind: bug-bounty-methodology
audience: ai-agent
status: upstream-only
family: hardware
version: "1.1"
provenance: "upstream-only (pentest-book + primary sources); zero corpus evidence by design — owner-approved new-unit wave (PB-INGEST) 2026-11-13; command syntax grounded against upstream tooling during the wave: Proxmark3 command families per the RfidResearchGroup/proxmark3 repo (GPL-3.0 Iceman fork — bleeding-edge tree, expect command drift; the repo's own docs say so), OpenOCD/flashrom/binwalk per their docs, KillerBee per its repo. Enrichment 2026-12-02: expanded toward the methodology standard (additions-first, nothing removed) — added a triage priority table, a fault-injection/glitching phase, VULNERABLE/SECURE config pairs, scope/noise discipline, a verified CVE quick table, a falsifiable-claims closeout, and a References trail. Sources consulted and re-verified at enrichment: RfidResearchGroup/proxmark3 cheatsheet + v4.20142 'Blue Ice' release notes (autopwn static-encrypted-nonce detection); Quarkslab FM11RF08S backdoor research (IACR ePrint 2024/1275); ReFirmLabs binwalk v3 (Rust) docs; flashrom man page / mailing list; KillerBee repo (zbdsniff, zbgoodfind); U-Boot filesystem-parsing advisories (CVE-2024-57254..57259, CVE-2025-70290..70293); ChipWhisperer / SEC Consult / PT Swarm glitching research. Correction on enrichment: Phase 7 Zigbee now names zbdsniff as the key-extraction tool (zbdump only captures)"
source: "six2dez/pentest-book (others/hardware.md, no license — rewritten with attribution), accessed 2026-11-13; primary vendor/upstream sources per References, accessed 2026-12-02"
last-refresh: "2026-12-02"
---

# Hardware bench methodology

Companion overview / router: [[hardware]].

Scope: from a powered-off device on the bench (or a badge in hand) to its firmware image, its root console, or a working clone — the method shared by every device family the router dispatches to. Decision inputs per phase: is the header live, is the dump complete, is the credential real.

**Audience and rules of engagement.** This is a reference for operators working under written authorization — an onsite/internal engagement with physical access agreed in scope, a red-team with a hardware deliverable, or a hardware product assessment. Everything here is single-device, low-volume, and evidence-oriented. The destructive and disruptive moves are called out where they appear (flash writes, HID facility-code brute force, rolling-code work, glitching live safety systems); do not run them unless the rules of engagement name them and someone is watching. Badge and RF work touches physical safety systems — Phase 9 is not optional reading.

## Where the money is (triage priority)

A board on the bench rewards the cheapest interface that is still live. Work this list top-down on a fresh unit: each tier is faster and lower-risk than the one below, and most engagements end at tier 1–3 without ever reaching the radios.

| Priority | Target | Typical bench shape | Why it pays |
|---|---|---|---|
| 1 | UART root/boot console | 3–4 pads, 115200 8N1, U-Boot autoboot interruptible or a login prompt | Fastest root on the whole device; no desoldering |
| 2 | SPI/NAND flash dump | 8-pin SOIC (W25Qxx/MX25Lxx), clip + CH341A | Ground truth — firmware, config, state, keys, certs in one file |
| 3 | Secrets inside the firmware image | `passwd`/`shadow`, private keys, API tokens, default creds | Reusable against the *live* fleet, not just this unit |
| 4 | JTAG/SWD halt-and-dump | TDI/TDO/TMS/TCK, or 2-pin SWD on ARM | Reads memory as the debugger — bypasses the firmware's permission model |
| 5 | LF badge clone | EM4100 / HID Prox → writable T5577 | Physical access for pennies; read-and-clone, no crypto |
| 6 | MIFARE Classic key recovery | `hf mf autopwn` / darkside / nested / hardnested | Door, transit, cafeteria, and hotel tokens |
| 7 | Readout-protection / secure-boot glitch | voltage glitch (ChipWhisperer) when flash is locked | Opens tiers 2–4 on a device that fused its debug ports |
| 8 | Fixed-code sub-GHz replay | SDR capture → verbatim replay | Gates, garages, older doorbells and door RF |
| 9 | Zigbee / Z-Wave key capture | `zbdump` during a join + `zbdsniff` | Smart-home / building-automation mesh takeover |
| 10 | USB implant delivery | Rubber Ducky / LAN Turtle / O.MG Cable | Delivery tradecraft and persistence, not a shell by itself |

Phases 1–4 build the device picture and usually hand you root or the image, with Phase 4b for chips that locked their debug ports; Phase 5 is firmware analysis, where tiers 2–3 actually pay out; Phases 6–7 (badges, RF) are the access-control surfaces; Phases 8–9 (implants, ethics) round out the engagement. The phase numbering is the historical bench order — read it top to bottom on an unknown board.

---

## Phase 1 — Board recon

Precondition: the device is powered **off** and open. Nothing below is powered until the pin map exists.

Photograph both sides before touching anything (you will need the reference later). Then read the board:

- Unpopulated header pads and through-holes in rows of 4-6 (debug headers left by development).
- Chip markings: the 8-pin SOIC near the main SoC is usually SPI NOR flash (W25Qxx, MX25Lxx families); bigger BGA/QFP parts identify the SoC and its reference manual.
- Test points labeled TX/RX/Console/GND — a printed confession.
- Multimeter continuity from pads to a known ground (shield/USB shell) to build the pin map before anything is powered.

**Decision point:** can you name the flash chip and the SoC? The flash part number gives you the capacity and command set for Phase 4 (read the datasheet voltage — most SPI NOR is 3.3 V; a few are 1.8 V and will mis-read or be damaged at 3.3 V). The SoC gives you the debug-port pinout and the likely bootloader for Phases 2–3. If the main non-volatile part is a BGA eMMC/NAND rather than an 8-pin SOIC, Phase 4's clip approach does not apply — you are looking at in-system (ISP) tapping of the eMMC clock/data/cmd lines or a chip-off, both heavier operations.

**Evidence to capture:** both-sides photos at enough resolution to read chip markings; a pin-map table (pad → net → candidate function); the flash and SoC part numbers. The photos are also your restore reference — note the original jumper/strap positions now, because Phase 9 requires returning the unit to its found state.

## Phase 2 — UART hunt

The cheapest win on any board: a boot console that was never disabled.

1. Identify pins with the meter: GND (continuity to ground), VCC (steady 3.3 V or 5 V), TX (fluctuates during boot), RX (idle, drops when the device echoes).
2. Connect a USB-TTL adapter (FTDI/CP2102 class) — device TX to adapter RX, common ground, NEVER backfeed VCC unless powering the board from it. **Match the adapter logic level to the board (set the FTDI jumper to 3.3 V for a 3.3 V board; 5 V on a 3.3 V line can damage the SoC).**
3. Attach at common baud rates — 115200 first, then 9600/19200/38400/57600:

```bash
screen /dev/ttyUSB0 115200
# or: minicom -D /dev/ttyUSB0 -b 115200
# or, to log every byte for the report:
#   picocom -b 115200 /dev/ttyUSB0 | tee uart-$(date +%s).log
```

Expected output of a *live* console: a readable boot banner at the right baud (SoC name, U-Boot version, Linux kernel version, partition map). Expected output at the *wrong* baud: steady garbage (`ÿÿ@~`), which means the line is alive but the rate is off — step through the other rates. A flat, silent line that never changes during a power cycle is either the wrong pin, RX not TX, or a genuinely disabled console.

4. Read the boot log: U-Boot interrupting on a keypress is a bootloader shell (`printenv`/`bootcmd` manipulation, boot args to `init=/bin/sh`); a login prompt on the console is often root or a vendor default that firmware analysis (Phase 5) will confirm. An automated JTAGulator does this hunt for you across unknown headers.

**The two console outcomes, and what to do with each:**

- **U-Boot shell** (you caught the "Hit any key to stop autoboot" window): you own the device before Linux even starts. Read the environment, then rewrite the kernel command line to drop to a root shell:

```text
=> printenv                         # dump bootargs, bootcmd, and any stored creds
=> setenv bootargs ${bootargs} init=/bin/sh
=> boot                             # kernel boots straight into a root shell, no login
# non-destructive read of flash from U-Boot (offsets from `printenv` / `mtdparts`):
=> sf probe && sf read ${loadaddr} 0 ${filesize}
```

- **Linux login prompt**: try vendor defaults and anything Phase 5 recovers from the dump. A root console with no password, or a documented default that still works, is the finding. Do not brute-force at volume over a serial line — it is slow, noisy, and usually unnecessary once you have the image.

### VULNERABLE / SECURE — U-Boot autoboot and console

```text
# VULNERABLE — console wide open, autoboot interruptible, env writable
CONFIG_BOOTDELAY=3                 # 3-second window to drop to the U-Boot shell
# CONFIG_AUTOBOOT_KEYED is not set  # any keypress interrupts
# no CONFIG_AUTOBOOT_STOP_STR password
bootargs = ... console=ttyS0,115200   # console left on, no init lock

# SECURE — autoboot cannot be interrupted, console gated
CONFIG_BOOTDELAY=-2                 # negative + not keyed = uninterruptible autoboot
CONFIG_AUTOBOOT_KEYED=y
CONFIG_AUTOBOOT_STOP_STR="<secret>" # or password-hashed stop (CONFIG_AUTOBOOT_ENCRYPTION)
# production build: console disabled or silenced (CONFIG_SILENT_CONSOLE),
# bootargs sealed in a signed FIT image so init= cannot be appended
```

The secure column is also your remediation paragraph: a device that ships a 3-second interruptible autoboot with a writable environment is giving every operator with a $3 adapter a root shell, and the fix is a build-config change, not a patch.

**Evidence to capture:** the TX/RX/GND pad locations (annotated photo), the baud rate, the full boot log, and the exact command sequence that produced the shell. For a credential, capture the prompt and the successful login verbatim — a hardware finding lives or dies on reproducibility.

## Phase 3 — JTAG / SWD debug

When there is no console, the debug port reads the CPU directly. Pin hunt: TDI/TDO/TMS/TCK (plus optional TRST) via JTAGulator or Bus Pirate; ARM boards increasingly expose 2-pin SWD instead. Tools: FT2232H breakout, J-Link, OpenOCD:

```bash
openocd -f interface/jlink.cfg -f target/stm32f1x.cfg
# then in arm-none-eabi-gdb:
#   target remote :3333
#   monitor reset halt
#   dump_image firmware.bin 0x08000000 0x10000
```

Expected output of a working session: OpenOCD prints the detected TAP / IDCODE and `target halted`; `dump_image` writes a file the size of the region you named. A chain that enumerates but reports `0x00000000`/`0xFFFFFFFF` for every read, or refuses to halt, is the signature of an enabled readout protection — that is the handoff to Phase 4b (glitching), not a dead end.

Halt-and-dump bypasses the firmware's permission model entirely — you are reading memory as the debugger, not as a user. Flash write/unlock takes the same path when in-scope.

**Decision point — is the port actually open?** Three outcomes: (a) the TAP enumerates and memory reads return real code → dump it; (b) the TAP enumerates but reads are blocked → readout protection is on (STM32 RDP level 1/2, eFuse, or SoC equivalent) → Phase 4b; (c) the TAP does not enumerate at all → wrong pins, TRST held, or the port is fused off at manufacture. A JTAGulator BYPASS/IDCODE scan separates (c) from the others.

### VULNERABLE / SECURE — production debug port

```text
# VULNERABLE — debug left fully open on a shipping unit
STM32 RDP Level 0        # SWD/JTAG read+write, flash fully readable
# or: eFuse debug-disable bit never blown; SoC ships in "development" lifecycle state

# SECURE — debug locked for production
STM32 RDP Level 2        # JTAG/SWD permanently disabled, flash readout refused (irreversible)
# or: SoC lifecycle advanced to "secured"/"deployed"; debug authentication required
#     (challenge-response unlock), OTP/eFuse debug-disable blown
```

RDP Level 1 is the common middle ground and the interesting one: it blocks flash readout over the debug port but still allows a debug connection and RAM access, and it is the level most often *downgraded* by glitching (Phase 4b).

**Evidence to capture:** the detected IDCODE/TAP, the OpenOCD config that worked, the dumped region with its base address, and a SHA-256 of the dump. If the port is locked, record the exact failure (reads returning constant values, halt refused) — that negative result is itself a reportable hardening property, and the precondition for a Phase 4b writeup.

## Phase 4 — SPI flash extraction

Skip the CPU entirely and read the chip holding the image. Clip a programmer (CH341A with a SOIC-8 test clip, Bus Pirate, or a Raspberry Pi GPIO header) to the powered-down chip:

```bash
flashrom -p ch341a_spi -r firmware_dump.bin
flashrom -p ch341a_spi -v firmware_dump.bin     # verify before trusting the dump
# Bus Pirate variant:
flashrom -p buspirate_spi:dev=/dev/ttyUSB0 -r firmware.bin
```

Read the chip markings first; a dump that verifies clean is the complete ground truth — firmware AND its config/state.

**Grounding notes (verified against the flashrom man page / mailing list):**

- If probing returns "unknown SPI chip (RDID)" or an ambiguous multi-match, pin the part explicitly and re-read: `flashrom -p ch341a_spi -c "W25Q64.V" -r firmware_dump.bin`. Use `flashrom -VV -p ch341a_spi` to see the raw RDID bytes when detection is flaky.
- **Dump three times and diff.** A clip connection on a populated board is noisy; a dump is trustworthy only when two or three consecutive reads are byte-identical:

```bash
for i in 1 2 3; do flashrom -p ch341a_spi -r dump_$i.bin; done
sha256sum dump_*.bin          # all three hashes equal = good clip contact
```

If the hashes differ, the clip is making intermittent contact (reseat it, or power the board's regulator so the chip sees stable VCC) — do not analyze a dump you have not reproduced.

- **In-circuit read caveat:** with the chip still on the board, the SoC may contend for the bus. If reads are unstable, hold the SoC in reset (tie its RESET pad), or desolder the flash (hot air) for a clean read. Powering the whole board from the clip can brown-out the SoC into contention — prefer reset-hold.

**State-changing gate — writes brick devices.** `flashrom -w` and any erase/unlock is a destructive, out-of-scope action unless the rules of engagement name it. Always keep a verified read-back of the original image before any write, and never write a chip you have not successfully read and hashed first.

**Decision point:** does the dump carry a filesystem (Phase 5 proceeds), or is it an encrypted/opaque blob? High, flat entropy across the whole image (see Phase 5's entropy check) means the image is encrypted or compressed as one unit — the decryption key usually lives in the SoC's OTP/secure storage, which pushes you back to Phase 3/4b (debug or glitch) to recover it.

**Evidence to capture:** the chip part number, the programmer used, the SHA-256 of the verified dump, and the "three identical reads" proof. The dump hash is the anchor every later firmware finding references.

## Phase 4b — Fault injection and glitching (locked chips)

Precondition: Phase 3 showed readout protection on (reads blocked), or Phase 4 showed an encrypted image whose key lives in the SoC. Glitching is how you reach into a chip that refused the debugger.

The technique: a brief, precisely-timed disruption of the power rail (voltage glitch / "crowbar") or clock makes the CPU skip or corrupt a single instruction — typically the check that enforces readout protection or verifies a signature. Tooling is cheap and open: a **ChipWhisperer** (Lite/Pro/Husky) or a sub-$100 FPGA rig, triggering on an observable event such as a UART byte at boot (SEC Consult, Circuit Cellar, and the ChipWhisperer community document the full setup; NCC Group's microcontroller-readback whitepaper and the TCHES literature are the authoritative references).

Worked example, STM32 readout protection (publicly reproduced):

- A glitch at the right moment during boot can **downgrade RDP Level 2 → Level 1**, re-enabling the debug interface and bootloader; a second glitch during the flash-read command bypasses the readout check to reach the data (effectively Level 0). The whole rig has been demonstrated for well under $250.
- STM32F1-series parts have notably weak protection to begin with (readout protection is trivially bypassable on many), while GigaDevice GD32 clones have their own readout-protection bypass (PT Swarm's "GigaVulnerability"). The lesson for triage: the SoC family predicts how hard the lock actually is — identify it in Phase 1.

```text
# Conceptual flow (device- and rig-specific; see ChipWhisperer tutorials for the exact capture loop)
1. Power the target through a glitchable rail (crowbar MOSFET / CW target board).
2. Trigger on a repeatable boot event (e.g. a known UART byte).
3. Sweep glitch offset (ns after trigger) x glitch width until a read that should be
   blocked returns real data, or the device drops into the bootloader.
4. Dump flash the instant the lock is down; hash it like any Phase 4 dump.
```

### VULNERABLE / SECURE — resistance to fault injection

```text
# VULNERABLE
single-point security check (one branch decides "readout allowed?")
no glitch/voltage/clock monitors; debug check runs once, early, over an easy trigger
RDP Level 1 (readout blocked but debug alive) — the downgrade sweet spot

# SECURE
redundant checks (verify twice, compare), randomized timing, voltage/clock/temperature sensors
RDP Level 2 / permanent debug-disable fused at manufacture
secrets in a hardened secure element rather than main-flash OTP
```

**Scope and safety:** glitching can corrupt flash and permanently brick the unit — it is explicitly a lab/teardown-sample activity, never run against a device in production service or a safety system. Budget a sacrificial unit. This is the one phase that routinely destroys the target, so confirm the rules of engagement allow destructive testing and that the unit is expendable before you start.

**Evidence to capture:** the SoC and its protection level (from Phase 1/3), the glitch parameters that worked (offset/width), the before (blocked read) and after (successful read) proof, and the recovered image hash. The parameter set is the reproducibility proof the report needs.

## Phase 5 — Firmware analysis

```bash
binwalk -e firmware_dump.bin          # carve signatures
binwalk -Me firmware_dump.bin         # recursive (nested compressed filesystems)
cd *_firmware_dump.bin.extracted/squashfs-root/ 2>/dev/null

grep -ri "password\|secret\|apikey\|token" . | head -50
cat etc/passwd etc/shadow 2>/dev/null
find . -name "*.conf" -exec grep -l -i "pass" {} \;
find . -name "*.pem" -o -name "*.key" -o -name "*.crt"
strings firmware_dump.bin | grep -iE "admin|root|pass|telnet|ftp"
```

**binwalk version note (verified 2026-12-02):** binwalk has been rewritten in Rust (ReFirmLabs, v3.x; Kali packages it as `binwalk3`). On v3 the extraction flag is `-e`/`--extract` and recursive extraction is `-M`/`--matryoshka`; the v2 combined form `-Me` and v2-only flags like `--dd`/`-B` may not exist on your build. Run `binwalk --help` to confirm which generation you have, and treat the two command forms as equivalent across generations:

```bash
# binwalk v3 equivalents
binwalk -e firmware_dump.bin                     # extract
binwalk -M -e firmware_dump.bin                  # recursive extract
binwalk --entropy firmware_dump.bin              # entropy map: flat high = encrypted/compressed
```

The entropy check is the first decision: a filesystem (SquashFS/JFFS2/UBI/ext) shows mixed entropy with clear signature boundaries; a single flat high-entropy region is encrypted (back to Phase 3/4b for the key).

What this yields, in experience order: hardcoded service credentials (valid against the live protocol surface of the units in the router), private keys and certs (device identity forgery, update-signature bypass), disabled-but-present services (telnetd/ftp busybox applets), and the vendor's build layout (for patch-diff analysis). firmwalker automates the same sweep; Diffing two vendor images is how the "fixed" bug gets found for real.

### VULNERABLE / SECURE — what the image reveals

```text
# VULNERABLE — recovered from the dump
/etc/shadow        root:$1$xxxx....    # crackable (john/hashcat), and reused fleet-wide
/etc/passwd        root:x:0:0 with a shell, telnetd present in /etc/inittab
/etc/*.conf        admin_password=... in cleartext
/*.key, /*.pem     device private key + CA key = identity forgery, update-signing bypass
# single symmetric key used for firmware-update decryption AND signing checks

# SECURE — what a hardened image looks like
no shell accounts; services dropped, not just disabled
secrets provisioned per-device at first boot into OTP/TPM/secure element, not in the image
firmware updates verified by an asymmetric signature whose private half never ships
read-only rootfs (SquashFS) with an overlay for mutable state
```

**Fleet impact is the multiplier.** A credential or key that is baked into the image is identical on every unit of that model — report it as a fleet-wide finding, not a single-device one, and (per Phase 9) never test the recovered credential against devices or networks outside your authorization scope. The patch-diff move: pull the vendor's latest image for the same model, carve both, and diff the filesystems (`diff -r`) — a changed binary with no changelog entry is the silently-fixed bug, and the old image on the bench still has it.

**Evidence to capture:** the file path of each secret inside the image, the dump SHA-256 it came from, the cracked plaintext (for a hash), and — where safe and authorized — a single proof that the credential/key is live (one authenticated request, not a sweep). Redact secret values in the report body; prove validity, do not dump the whole `shadow` file into a ticket.

## Phase 6 — Badge and RFID access control

Identify the technology before choosing the attack — LF (125-134 kHz: EM4100, HID ProxCard II) is read-only cloning country; HF (13.56 MHz: MIFARE Classic, DESFire, iClass, NFC) runs from broken crypto to solid, and the card type decides everything.

Proxmark3 (RRG/Iceman firmware) is the workhorse — a reader, cloner, and emulator in one. Command-tree note: the Iceman repo is explicitly bleeding-edge; run `help` per subsystem and trust the on-device help over any cheat sheet, including this one:

```text
auto                     # identify what is in the field
lf search                # LF card sweep (EM4100/HID/etc.)
hf search                # HF card sweep (MIFARE family, etc.)
hf mf autopwn            # MIFARE Classic key recovery + dump
hf mf dump / hf mf cload # dump a card / load a clone
# LF cloning targets a writable T5577; HID brute forces facility codes
# (lf hid brute family) — lab/research use only, it jams real readers
```

Expected output: `auto`/`lf search`/`hf search` print the detected technology and (for LF) often the raw tag ID right there; `hf mf autopwn` walks the key-recovery attacks and, on success, prints the recovered key table and writes a `.bin`/`.eml` dump you can load onto a magic card.

**The MIFARE Classic attack tree (pick by what the card gives you):**

```text
hf mf autopwn            # first reach: tries the attacks below in order, dumps on success
hf mf chk --1k -f mfc_default_keys   # dictionary of known/default keys (fast, no crypto attack)
hf mf darkside           # no known key at all — recovers one key (slow; needs a weak PRNG card)
hf mf nested   --1k --blk 0 -a -k FFFFFFFFFFFF   # one known key -> recover the rest
hf mf hardnested --blk 0 -a -k <known> --tblk 4 --ta   # "hardened" cards nested can't crack
hf mf staticnested       # cards with a static (non-random) encrypted nonce
```

Decision order: try `hf mf chk`/`autopwn` with a default-key dictionary first (most deployed cards still carry transport defaults); if one key is known or found, `nested` recovers the rest; if `nested` fails the card is hardened → `hardnested`; a truly random nonce (MIFARE Classic **EV1** and compatibles) defeats darkside/nested and pushes you to hardnested or a reader-side attack.

**Current-year technique — the FM11RF08S backdoor (Quarkslab, 2024).** Fudan's FM11RF08S (a very common MIFARE Classic clone, widely deployed in hotels and offices) carries a *hardware backdoor key common to every card of that model*: an attacker who authenticates with the backdoor key can recover the user-defined sector keys of any FM11RF08S in a few minutes of card contact, even when keys are fully diversified — and the same class of backdoor exists on the older FM11RF08, FM11RF32, and FM1208-10 under different common keys (IACR ePrint 2024/1275). Recent Iceman firmware detects static-encrypted-nonce cards during `hf mf autopwn` (the v4.20142 "Blue Ice" release, 2025-03-25, added static-encrypted-nonce detection and a SPI-flash dictionary option). Practical upshot: when fingerprinting flags an FM11RF08S/static-nonce card, the key-recovery timeline collapses from "maybe" to "minutes" — note the chip generation in the finding, because it changes the severity.

Attack shape: read the badge (covert reader, or harvest at a long-range reader lane — HID MaxiProx-class antennas read at meters, concealable in a bag), clone to a writable card, present at the door. MIFARE Classic falls to key-recovery (Crypto-1's history); DESFire and modern iClass escalate to implementation and key-management flaws instead. The Flipper Zero packages the same read/clone/emulate loop plus sub-GHz and infrared in a pocket form factor.

The controller side is the same methodology one layer up: door controllers are embedded boards (Phases 2-5 apply — console on the controller is the whole estate), and the door hardware itself fails electronically: REX (request-to-exit) sensor abuse, mag-lock power cutting, exposed controller wiring. Test the reader-to-controller trust, not just the card.

**Scope discipline (read before transmitting):** `lf hid brute` and any facility-code/card-number brute force actively transmits and *jams a live reader* while it runs — lab/research only, never against a door in service. Cloning a card and presenting it at a door is a state-changing physical action: do it on the agreed test door, announce it, and log the time. Capture-and-clone of a badge you were handed for the test is fine; harvesting an employee's badge in a corridor is a people-facing action that needs explicit authorization.

**Evidence to capture:** the detected technology and chip generation (`hf 14a info` / `lf search` output), the recovered keys or raw ID, the clone target used, and a single successful door open (time-stamped, on the authorized door). For the backdoor/static-nonce case, record the chip ID and the attack time as the severity driver.

## Phase 7 — RF and sub-GHz

Fixed-code RF (garage doors, gates, older doorbells) is capture-and-replay: record at the target frequency with an SDR (RTL-SDR class for receive, HackRF One for wideband, YARD Stick One for sub-GHz transmit), then replay verbatim. Universal Radio Hacker takes the capture to the bitstream to the replay. Rolling-code systems resist plain replay — treat any "rolling code bypass" as a per-protocol research question, not a default move.

**Method, fixed-code:** identify the frequency (common ISM bands 300–450 MHz and 868/915 MHz; the FCC ID on the remote is a free lookup to the exact frequency and modulation), capture while the legitimate remote transmits, confirm the demodulated bitstream is *identical* across presses (that identity is what makes it fixed-code and replayable), then transmit the captured frame back. In URH the flow is record → autodetect modulation (ASK/OOK or FSK) → confirm repeated frames match → replay.

```text
# capture (receive-only) then replay — URH or rfcat/YARD Stick One
# 1. tune to the remote's frequency (from the FCC ID), record a button press
# 2. inspect: do consecutive presses produce the SAME bits? -> fixed code, replayable
# 3. transmit the captured frame on the authorized test rig
```

**Decision point:** consecutive presses identical → fixed code → verbatim replay works. Consecutive presses differ in a structured way → rolling code (KeeLoq-class); plain replay fails, and anything further (code-grabbing, "RollJam"-style capture-and-withhold) is a per-protocol research effort that is **disruptive to real users** and lab-only.

Zigbee (2.4 GHz smart-home meshes): KillerBee suite — `zbstumbler` to map the network, `zbdump -c <channel> -w capture.pcap` to capture, `zbreplay -r capture.pcap` to replay; unencrypted or default-key meshes are the norm, not the exception, in cheap deployments. Z-Wave (908/868 MHz regional) needs a controller-class sniffer (Zniffer); look for unencrypted traffic the same way. 802.11-side work belongs to [[wifi]].

**Zigbee key extraction (correction/addition, verified against the KillerBee repo):** `zbdump` only *captures* — the tool that recovers the network key is **`zbdsniff`**, which scans a capture for the over-the-air key transport and prints any key it finds. The key is recoverable when the Transport-Key is sent unencrypted or protected only by the well-known default link key `ZigBeeAlliance09` — so the high-value capture window is a device **joining** the network, not steady-state traffic. When the key is not sent OTA, `zbgoodfind` searches a memory dump (from a Phase 3/4 extraction of a legitimate node) for the AES key by testing 128-bit windows against an encrypted capture.

```text
zbstumbler                                  # discover networks/channels
zbdump -c 15 -w join.pcap                   # capture on the target channel during a device join
zbdsniff join.pcap                          # recover the NWK key if transported OTA (default link key)
zbgoodfind -f encrypted.pcap -d node_mem.bin  # otherwise: find the key in a node memory dump
```

**Scope discipline:** receive/capture is passive and low-risk; *transmitting* (replay, `zbreplay`) is a state-changing action on someone's mesh or RF system — gate it to the authorized target and the agreed time. Do not jam, and do not sweep-transmit across channels or codes.

**Evidence to capture:** the frequency/channel and modulation (or the FCC ID lookup), the capture file, the demodulated frame, and — for a successful replay — the single actuation it caused (gate opened / bulb toggled) on the authorized target. For Zigbee, the recovered key and the join capture it came from.

## Phase 8 — USB injection and implant hardware

Delivery tradecraft for everything above, and a bench deliverable in its own right.

- **Keystroke injection** (USB Rubber Ducky class, Bash Bunny, Flipper BadUSB): presents as a keyboard and types a payload — to the OS it is a human typing. DuckyScript compiles to an `inject.bin`; every payload is a PowerShell/cmd one-liner at heart, e.g. a reverse TCP client dialing `ATTACKER_IP:4444`, or `netsh wlan export profile key=clear` followed by exfil. Detection cost: raw keystroke injection lights up scripted-input heuristics — see [[edr]] for which sensors those are.
- **Network implants** (LAN Turtle class): a covert Ethernet adapter-shaped Linux box for the drop point — reverse shell autossh, credential capture, DNS spoofing as loadable modules, managed over SSH at its default address (vendor pattern 172.16.x.x — check the doc for the build).
- **Cable implants** (O.MG Cable class): a charging cable with a WiFi-driven payload board — join its default AP, drive the web UI, geofence or self-destruct the payload. Survives "it's just a cable" inspection.

**Scope discipline:** an implant is a persistent, state-changing drop on the client's floor. Inventory every device by serial before and after, place only at agreed drop points, and retrieve every one — a forgotten implant is a real breach you created. Keystroke payloads that establish C2 or exfiltrate are destructive/outward-facing by definition; keep the callback host and credentials inside the engagement's infrastructure and scope.

**Evidence to capture:** the device serial, the drop location and time, the payload text, and proof of execution (the callback connection or the captured artifact) — plus the retrieval confirmation.

## Phase 9 — Ethics, safety, and reporting

Badge cloning and RF work touch physical safety systems: announce the door you will test, never defeat fire-escape hardware, and return devices to their found state (photo the original jumper/header config in Phase 1 for this). Rolling-code brute forcing disrupts real users; dead-drop it in a lab. Report findings with the photo chain: header location, dump hash, and the exact credential/key that the firmware or badge yielded — hardware findings live or die on reproducibility.

**The hardware report structure (impact first, like any good writeup):**

1. **Title — impact and interface.** "Root shell via unauthenticated UART console (115200 8N1, J3 header)" beats "serial port found".
2. **Preconditions.** Physical access, which tools, whether the case must be opened, whether a sacrificial unit was consumed (glitching).
3. **Steps / PoC.** The exact pad map, commands, and the one sequence that produced root / the dump / the clone — copy-pasteable.
4. **Evidence.** Annotated photos (pad locations), dump SHA-256, the recovered secret (redacted value, proven live), the glitch parameters, or the door-open timestamp.
5. **Fleet scope.** State plainly whether the finding is per-device (this unit's state) or fleet-wide (a baked-in credential/key identical on every unit of the model) — that distinction drives severity.
6. **Remediation.** Point at the secure column of the relevant VULNERABLE/SECURE pair above (uninterruptible signed autoboot, RDP Level 2, per-device provisioned secrets, asymmetric update signing).

**What NOT to do at volume (the hardware noise/scope rules, collected):** no flash *writes* without a verified original read-back and explicit authorization (writes brick devices); no HID facility-code or RF code brute force against anything in service (it jams live readers and disrupts real users); no glitching of production or safety hardware (it bricks units — use a sacrificial sample); no cloned-badge or replay actuation outside the agreed test door/target and time window; no testing recovered firmware credentials against devices or networks beyond the authorization scope; and account for every implant you drop. Single device, single action, logged.

## Known-issue quick table (verified)

Hardware findings are mechanism-driven, not version-driven — but a handful of current families define live techniques on the bench (the FM11RF08S backdoor and the U-Boot filesystem-parser bugs most of all), each worth checking by fingerprint. CVEs older than ~1 year get one line of context at most.

| Item | Reference | What it gives you on the bench | Gate / fix |
|---|---|---|---|
| FM11RF08S backdoor key | Quarkslab 2024, IACR ePrint 2024/1275 | A common hardware backdoor key on every FM11RF08S (and, under other keys, FM11RF08/RF32/FM1208-10) recovers diversified user keys in minutes of card contact | Migrate off Crypto-1 (DESFire EV2/EV3, SEOS); detect via `hf mf autopwn` static-nonce detection (Iceman ≥ v4.20142) |
| U-Boot filesystem parsing | CVE-2024-57254 … 57259 (≤ 2024.10) | Crafted ext4/SquashFS structures on the flash you can write → chain-of-trust bypass + code execution in verified boot | Fixed U-Boot v2025.01-rc1 |
| U-Boot filesystem parsing (follow-up) | CVE-2025-70290 … 70293 (≤ v2026.01-rc4) | Integer overflows → heap under-allocation → ACE in the pre-boot environment; several need only U-Boot shell access (which Phase 2 often hands you) | Fixed U-Boot v2026.04-rc1 |
| U-Boot SquashFS directory table | CVE-2026-71973 | SquashFS directory-table integer overflow in the bootloader parser | Fixed U-Boot 2026.10-rc4 |
| STM32 RDP downgrade by glitch | ChipWhisperer / SEC Consult / NCC Group | Voltage glitch downgrades RDP L2→L1 and bypasses the readout check to dump locked flash (< $250 rig) | RDP L2 + FI countermeasures; secure element for secrets |
| GD32 readout-protection bypass | PT Swarm "GigaVulnerability" | Readout-protection bypass on GigaDevice GD32 STM32-clone MCUs | Use parts with hardened RDP; move secrets off-die |

The U-Boot rows are a *technique*, not trivia: once Phase 4 gives you the image and Phase 2 gives you a U-Boot shell, a vulnerable bootloader turns "I can modify the filesystem on the flash" into "I execute code before verified boot runs" — the exact pivot that neutralizes a signed-firmware defense. Fingerprint the U-Boot version from the Phase 2 boot banner and match it here.

## Coverage closeout — falsifiable claims

Know when you are done with a board, and be able to defend it. Frame coverage as claims you actively tried to *disprove*: a claim you attacked and could not break is evidence; a checklist you ticked is not. For each, record the method, the result, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| A debug/serial console hands over a shell | every header is silent, or autoboot is uninterruptible and the login rejects defaults and firmware-recovered creds (Phase 2) |
| The CPU's memory is readable over a debug port | JTAG/SWD does not enumerate, or reads are blocked by RDP and the glitch sweep did not succeed within the authorized effort (Phases 3, 4b) |
| The flash image is readable off the chip | reads are unstable/encrypted and no key was recoverable from debug/OTP (Phase 4) |
| The firmware image carries a reusable secret | no shell accounts, no cleartext keys/creds, secrets provisioned per-device off-image (Phase 5) |
| A badge clones and opens the authorized door | the card is DESFire/modern-iClass with no recoverable key, and the reader-to-controller trust held (Phase 6) |
| A fixed-code RF frame replays an actuation | every captured frame differs (rolling code) and no replay succeeded (Phase 7) |
| A mesh key is recoverable from the air | the network key is never sent OTA and is not in any node dump you obtained (Phase 7) |

The claims you can rarely close from the bench: a glitch that did not land within the authorized time is *not* proof the chip is unglitchable (say so — it is a residual risk, not a clean result), and a fleet-wide credential's real-world blast radius depends on devices outside your scope (name it as a scope boundary, not a tested fact).

## Tool appendix (prose)

Proxmark3 (RFID/NFC research, RRG/Iceman), Flipper Zero (pocket multi-tool: RFID, sub-GHz, IR, BadUSB), JTAGulator (automated debug-header discovery), Bus Pirate (universal bus probe), CH341A + SOIC clip (flash reader), FT2232H/J-Link/OpenOCD (JTAG/SWD), binwalk and firmwalker (firmware analysis), flashrom (SPI), URH (SDR demod/replay), RTL-SDR/HackRF One/YARD Stick One/Ubertooth (radios), KillerBee (Zigbee: zbstumbler/zbdump/zbreplay/zbdsniff/zbgoodfind), ChipWhisperer (fault injection/glitching), USB Rubber Ducky/Bash Bunny/LAN Turtle/O.MG Cable (implants). Reference builds: AttifyOS collects the toolchain.

## References

- six2dez/pentest-book — hardware notes (source, no license; rewritten with attribution) — https://pentestbook.six2dez.com/
- RfidResearchGroup/proxmark3 (Iceman fork, GPL-3.0) cheatsheet — https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/cheatsheet.md
- Proxmark3 v4.20142 "Blue Ice" release notes (autopwn static-encrypted-nonce detection, 2025-03-25) — https://proxmark.com/proxmark-news/proxmark3-v4-20142
- Quarkslab — "MIFARE Classic: exposing the static encrypted nonce variant" / FM11RF08S backdoor (2024) — https://blog.quarkslab.com/mifare-classic-static-encrypted-nonce-and-backdoors.html
- IACR ePrint 2024/1275 (FM11RF08S backdoor paper) — https://eprint.iacr.org/2024/1275.pdf
- ReFirmLabs/binwalk (v3, Rust rewrite) — https://github.com/ReFirmLabs/binwalk
- Kali binwalk3 package — https://www.kali.org/tools/binwalk3/
- flashrom man page (ch341a_spi, buspirate_spi programmers) — https://dyn.manpages.debian.org/testing/flashrom/flashrom.8
- OpenOCD user guide (dump_image, target halt) — https://openocd.org/doc/html/index.html
- riverloopsec/KillerBee (zbstumbler/zbdump/zbreplay/zbdsniff/zbgoodfind) — https://github.com/riverloopsec/killerbee/blob/master/README.md
- U-Boot ext4/SquashFS parsing advisory, CVE-2024-57254…57259 (oss-security, fixed v2025.01-rc1) — https://www.openwall.com/lists/oss-security/2025/02/17/2
- U-Boot filesystem integer-overflow advisory, CVE-2025-70290…70293 (oss-security, fixed v2026.04-rc1) — https://www.openwall.com/lists/oss-security/2026/08/28/4
- SUSE, CVE-2026-71973 (U-Boot SquashFS directory-table overflow) — https://www.suse.com/security/cve/CVE-2026-71973/
- SEC Consult — "SECGlitcher (Part 1): Reproducible Voltage Glitching on STM32" — https://sec-consult.com/blog/detail/secglitcher-part-1-reproducible-voltage-glitching-on-stm32-microcontrollers/
- Circuit Cellar — revisiting code-readout-protection claims (ChipWhisperer-Husky STM32 glitch) — https://circuitcellar.com/research-design-hub/basics-of-design/revisiting-code-readout-protection-claims/
- PT Swarm — "GigaVulnerability: readout-protection bypass on GigaDevice GD32 MCUs" — https://swarm.ptsecurity.com/gigavulnerability-readout-protection-bypass-on-gigadevice-gd32-mcus/
- NCC Group — microcontroller readback-protection whitepaper — https://www.nccgroup.com/media/cvkiugpx/ncc-group-whitepaper-microcontroller-readback-protection.pdf
