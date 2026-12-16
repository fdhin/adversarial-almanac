---
class: cookie-padding
kind: bug-bounty-methodology
audience: ai-agent
family: object-handling
version: 1.0
source: "authored to vault conventions; rewritten, not imported, from aw-junaid/bug-bounty cookies-padding methodology + Cookie Padding cheatsheet (MIT; local clone accessed 2026-12-15); every CVE anchor verified against its primary advisory at write time (Fortinet PSIRT FG-IR-21-126, Mbed TLS advisory 2025-10, GitHub advisory records)"
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT; accessed 2026-12-15) as the seed source + Fortinet PSIRT FG-IR-21-126 (CVE-2021-43074, FortiOS/FortiWeb/FortiProxy/FortiSwitch admin-cookie padding oracle; FortiOS fixed 7.0.4/6.4.9) + Mbed TLS security advisory 2025-10 (CVE-2025-59438, PSA CBC-PKCS7 error-translation timing, fixed 3.6.5) + GitHub advisory GHSA-626r-77w5-mmmj / CVE-2025-34091 (Chrome AppBound, community-unreviewed, citing the CyberArk C4 Bomb research; AppBound shipped in Chrome 127 per the Google Security Blog); the source's CTF scenario and infostealer family names dropped per vault hygiene; zero corpus evidence by design; rewritten, not imported"
---

# Cookie Padding Methodology

Companion overview: [[cookie-padding]]. Tools are named in prose; the
tools vault owns their reference pages (PadBuster, padre, RustPad and
sibling oracle tools have pages there). Ecosystem homes of the same
math stay in the tech vault — the asp-net unit for viewstate and
WebResource-family oracles, the java-deserialization unit for
remember-me tokens, the ssl-tls unit for TLS-record CBC oracles; this
playbook owns the class-generic method on custom-coded targets and
dispatches to them in prose.

**Audience and rules:** an agent executing an authorized engagement.
Tamper probes are single-digit request counts. Oracle exploitation is
not: a full decrypt costs up to 256 probes per byte position, so a
token of a few blocks means thousands of requests — pre-agree that
volume with the program before running it, and prefer the minimal
demonstration (one decrypted block, one forged flag on your own
account) over wholesale token recovery. Never run other users' tokens
through the attack; forge and test only against your own test
identity.

**Goal invariant:** read or modify the encrypted state without the
key. Decryption (plaintext recovery), forgery (a valid ciphertext for
plaintext you chose), and targeted edits (bit-flips) are the three
currencies; everything else is how you earn them.

## 1. The model in one page

Client-held encrypted state, CBC + PKCS#7, no integrity gate. The
attacker submits modified ciphertext and watches what comes back.
`P_i = D(C_i) XOR C_{i-1}` makes the token editable; a repeatable
observable that separates valid from invalid padding makes it
readable and forgeable. Work it in order: find the token, classify
the tamper behavior, map the capability (block size, IV, oracle
channel), then spend the capability — an authorization edit, a
decrypted structure, a forged privileged token.

### Where the money is (triage priority)

1. MAC-less CBC state cookies with guessable structure — immediate
   bit-flip authorization escalation, no oracle needed.
2. A live padding oracle on a state token — decrypt the structure,
   then forge the privileged version.
3. Encoded-but-not-encrypted state — plain decode-and-edit, the
   weakest form of the same surface.
4. A MAC that gates before decryption — the class is closed at this
   layer; pivot to key leakage (the jwt and viewstate pipelines own
   those hunts).

### Triage intake — four answers that set the plan

1. **Where is the token?** Cookie, URL parameter, hidden field, local
   store — decides the delivery channel and who else can observe it.
2. **What is the decoded length?** Multiple of 16 (AES-family) or 8
   (DES-family); first block is an IV candidate.
3. **What does tampering produce?** Uniform rejection (MAC/strict),
   a differential (oracle), or acceptance with shifted behavior
   (malleable) — Phase 1 exists to answer exactly this.
4. **What is the plaintext likely to be?** `key=value` pairs, JSON
   flags, serialized objects — the attack's target selection and the
   forge's building material.

## Phase 0 — Find the state token

### 0.1 Token lexicon

Flag these names and shapes in cookie inventories, parameter
inventories, and form bodies:

    session sess SESS sid uid pid auth identity id token
    remember rememberme remember_me autologin persistent
    user userid user_id login member account profile
    state data ticket key t secret code hash
    (product-specific short names on appliances and frameworks)

The shape matters more than the name: a value that is opaque,
stable across requests, and changes when your session state changes
is a state token regardless of what it is called.

### 0.2 Encoding markers

- Base64 (charset, `=` padding) — decoded length says the cipher
  family; URL-safe variants swap `-_`.
- Even-length lowercase or uppercase hex — same length arithmetic.
- .NET UrlToken forms — non-standard alphabet and a trailing length
  digit instead of `=`; the signature of a .NET pipeline (the iis
  unit owns that ecosystem).
- A leading block that differs between two tokens captured at the
  same session state — an IV prefix, randomized per issuance: the
  bit-flip handle for the first plaintext block.

### 0.3 Behavior triggers

Log in, log out, change a preference, elevate a role on your own
test account: which tokens rotate, which persist. A token that only
rotates on privilege change is carrying the privilege.

## Phase 1 — The tamper differential (canary confirmation)

Three single-request probes against the token, then compare:

1. **Padding boundary:** flip the last byte of the final ciphertext
   block (decoded, re-encoded, submitted).
2. **Mid-block byte:** flip one byte in the middle of a middle block.
3. **Truncation:** drop the final block entirely.

Read the outcomes:

| Observation | Verdict | Next |
|---|---|---|
| Every tampered form lands on one identical invalid-session response (status, body, timing) | MAC or strict gate present | class closed at this layer — pivot to key-leakage surfaces |
| Some tampered forms produce a different error, status, or timing than others | padding oracle | Phase 2 oracle mapping, then Phase 4.2 |
| Some tampered forms are accepted, with behavior shifted | malleable, no MAC | Phase 4.1 bit-flip |
| Truncation accepted but boundary flip rejected | block-boundary validation only | the app checks length, not content — malleability with structure constraints |

Differential discipline: repeat each probe several times before
calling a timing gap signal — run-to-run noise and caching produce
fake oracles, and a timing oracle (a slow path versus a fast one) is
only real if the separation survives repetition. The oracle does not
have to be an error message: any repeatable, attributable one-bit
distinction qualifies (wording, status, timing, an out-of-band log).

### 1.1 The MAC-order check

A MAC that is verified *after* decryption still leaks the padding
oracle — the padding check runs first, so the differential survives
the integrity gate. Probe both: if the differential exists but every
forged token still fails an integrity check, decrypt is live, forge
is not. EtM ordering (MAC verified before any decryption) is the
only ordering that closes the whole family.

## Phase 2 — Capability mapping

| Probe | What it establishes |
|---|---|
| Decoded length modulo 8/16 | block size — DES-family versus AES-family, and the probe arithmetic |
| Flip a byte of the first (IV-candidate) block | first-block plaintext control with no collateral — the `user=`-field handle |
| Flip byte *j* of block *i-1* | targeted byte *j* of plaintext block *i*, block *i-1* garbled — the tolerance map for garbled fields |
| Padding-boundary tamper variants | the oracle's decision channel — which responses encode "padding invalid" |
| Repeated identical probes | noise floor for timing-based oracles |
| Two tokens from identical session state | IV randomization — whether first-block edits are per-token |

Record per candidate: block size, IV presence, oracle channel
(message / status / timing / out-of-band), MAC ordering, and the
plaintext structure hypothesis.

## Phase 3 — Technique table

Each row is an attack shape, what it requires, and the control it
defeats:

| Technique | Requires | Defeats |
|---|---|---|
| IV byte-flip on the first block | no MAC; IV carried as the first ciphertext block | "the cookie is opaque" — edits the first plaintext block exactly, no collateral corruption |
| C_{i-1} byte-flip (`XOR` mask = known byte ⊕ wanted byte) | no MAC; app tolerates the garbled neighbor block | role/flag checks that trust one field while ignoring a corrupted neighbor |
| Single-byte boolean flips (`f`↔`t`, `0`↔`1` in JSON/`key=value` state) | known or guessed byte position and value | `false`→`true`, `user`→`admin`-style privilege fields, same-length value swaps |
| Padding-oracle decrypt | a live oracle (any channel) | key secrecy — recovers the full plaintext without the key, at up to 256 probes per byte position |
| Padding-oracle encrypt (forge) | oracle plus known plaintext structure | issuance authority — mints a valid token for plaintext you chose |
| Block truncation / reordering | malleability, structure knowledge | length and position assumptions in the state parser |

Escalation note on the forge: a forged token whose plaintext is a
serialized object is a deserialization surface — the
deserialization class owns the gadget chains from there.

## Phase 4 — Escalation branches

### 4.1 Bit-flip → authorization edit

1. Decrypt-free targeting: identify the plaintext byte that carries
   the privilege (`role=user`'s `u`-family byte, a JSON boolean, a
   numeric flag) by correlating token changes with role changes on
   your own account.
2. Compute the mask: `mask = observed_byte XOR desired_byte`; XOR it
   into the corresponding ciphertext byte (block *i-1* for block *i*,
   the IV for block 0).
3. Submit. The neighbor block garbles — if the session still
   authenticates, the parser tolerates the corrupted field and your
   edit is live. If it fails, walk the structure: target a byte whose
   collateral lands in a field the app demonstrably ignores.

The report claim is the privilege change on your own account: same
token, one flipped byte, elevated session.

### 4.2 Oracle → decrypt, then forge

With the differential confirmed, the oracle arithmetic runs block by
block, byte position by byte position (from the last byte backward):
manipulate the previous block, watch the padding verdict, derive the
intermediate state, XOR out the plaintext. Automated tools (appendix)
run it for you and, given the structure, run the inverse — encrypt
arbitrary plaintext into a valid token. The minimal demonstration:
recover the plaintext of one block, then forge your own account's
token with a single elevated field. Volume is the scope cost —
pre-agree it, and stop at the minimal proof.

### 4.3 Serialized plaintext → gadget dispatch

Oracle-recovered plaintexts that turn out to be serialized objects
(PHP serialization, Java streams, .NET viewstate-family) turn the
forge into object-graph construction. The deserialization class and
the tech vault's java-deserialization and iis units own the chains;
this class's contribution ends at the valid ciphertext for chosen
plaintext.

### 4.4 Verified CVE anchors (version-matched targets are report-grade)

| CVE / advisory | Product | Shape | Affected → Fix |
|---|---|---|---|
| CVE-2021-43074 / Fortinet PSIRT FG-IR-21-126 | FortiOS (also FortiWeb, FortiProxy, FortiSwitch) | admin session-cookie encryption padding oracle ("Padding oracle in cookie encryption"); attacker must be able to **intercept** the cookie — a network-position prerequisite | FortiOS 7.0.3/6.4.8 and below → 7.0.4/6.4.9 |
| CVE-2025-59438 / Mbed TLS advisory 2025-10 | Mbed TLS | PSA-API CBC-PKCS7: the padding check itself is constant-time, but the error-code translation is not — a **local** attacker times shared CPU resources (code cache, branch predictor) to separate padding errors | ≤ 3.6.4 → 3.6.5 |
| CVE-2025-34091 / GHSA-626r-77w5-mmmj | Chrome AppBound cookie encryption | SYSTEM-DPAPI layer submitted to a padding oracle with Windows event logs as the observation channel (the C4 Bomb research); **local** attacker, defeats the infostealer defense; advisory record is community-unreviewed | Chrome with AppBound Encryption enabled (feature shipped in Chrome 127) |

Prerequisite honesty is the report differentiator: the FortiOS shape
needs an interception position, the Mbed TLS and Chrome shapes are
local-attacker findings, not remote bounty surface. A web program
will triage them accordingly; an internal or product-security
context will not.

### 4.5 Tech-unit dispatch

When the target is an ecosystem rather than custom code: ASP.NET
viewstate/WebResource oracles and machineKey leakage — the asp-net unit;
framework remember-me tokens that degrade to key hunts — the
java-deserialization unit; TLS-record CBC oracles (the same padding
math, different protocol) — the ssl-tls unit. The generic method
above still finds and classifies the oracle; the units own the
product-specific exploitation.

## Phase 5 — Report and remediation

**Impact framing for the title:** "Unauthorized state edit in
encrypted session cookie — one-byte privilege escalation without the
key" (the authz edit, High). "Padding oracle in token decryption —
full plaintext recovery and token forgery" (the oracle, High if the
token carries authority). "Observable timing discrepancy in CBC
decryption error handling" (library findings, Medium, prerequisite
stated). Title the capability and its prerequisite, not the error
message.

**Evidence pair:** the tamper differential (the original token, the
tampered token, and the two distinct responses that encode
padding-valid versus padding-invalid) and the consequence (the
elevated session on your own test account, or the recovered plaintext
of one block). One differential, one consequence, no other users'
tokens in the transcript.

**Code pairs** — the vulnerable shape and the fix:

```python
# VULNERABLE — CBC with no integrity: the cookie is an editable form
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.padding import PKCS7
import base64, json, os

def issue(session):
    iv = os.urandom(16)
    enc = Cipher(algorithms.AES(key), modes.CBC(iv)).encryptor()
    ct = enc.update(PKCS7(128).padder().update(json.dumps(session).encode())) \
         + enc.finalize()
    return base64.b64encode(iv + ct).decode()
    # padding errors surface distinctly at verify time; tampering is
    # free until the app happens to notice structure it never checked
```

```python
# SECURE — AEAD: tampering fails authentication before decryption
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import base64, json, os

def issue(session):
    nonce = os.urandom(12)
    ct = AESGCM(key).encrypt(nonce, json.dumps(session).encode(), None)
    return base64.b64encode(nonce + ct).decode()

# or Encrypt-then-MAC: HMAC over (nonce + ciphertext), verified
# BEFORE any decryption attempt — the only MAC ordering that closes
# the oracle as well as the edit
```

**Remediation notes:** authenticated encryption (AES-GCM,
ChaCha20-Poly1305) or encrypt-then-MAC with verification before
decryption; one generic failure response for every malformed token —
no distinct wording, no distinct status, no timing gap; constant-time
handling on the decryption path including error translation between
API layers (the Mbed TLS lesson: the check was constant-time, the
error mapping was not); rate-limit token-bearing endpoints so
per-byte probing is expensive; server-side session state removes the
surface entirely where scale allows.

## Falsifiable closeout claims

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The token can be edited to a useful state | every tampered form lands on the identical invalid-session path |
| A padding oracle exists | tampered pairs are indistinguishable across repeated runs, in wording, status, and timing |
| The edit escalates | the flipped-byte token authenticates but carries the original privilege |
| The oracle decrypts | recovered bytes are structureless noise across blocks |
| The forge mints authority | the forged token behaves exactly as the originally-issued one |
| First-block (IV) control is live | first-block edits corrupt authentication every time |

## Appendix — tooling in prose

- **PadBuster** (Perl, AonCyberLabs) — the classic oracle driver:
  given an endpoint, the encrypted sample, the block size (8 or 16),
  the token's carrier parameter or cookie, and the padding-failure
  signature, it decrypts the sample and, given chosen plaintext,
  forges a valid ciphertext. The tools vault's page carries the
  verified usage.
- **padre** (Go) — the modern concurrent driver: fingerprints the
  responses to confirm the oracle, auto-detects the block length,
  decrypts and encrypts through the oracle, marks the token's
  position with `$`, speaks base64 and hex with per-encoding rules,
  and proxies through Burp for visibility. The tools vault page
  carries verified flag-level usage.
- **RustPad / pax-oracle / padoracle** — sibling implementations of
  the same arithmetic; tools vault pages exist.
- **Padding Oracle Hunter** (Burp BApp) — semi-automatic oracle
  confirmation and decrypt/forge from the Burp UI; needs the Jython
  environment configured.
- **crypto-attacks** (library) — padding-oracle and bit-flipping
  implementations among its crypto attack modules, for custom
  automation when the token channel is not plain HTTP.
- **Your own client** — the tamper differential (Phase 1) is three
  requests by hand; no tool replaces the classification step, and
  minimal-proof discipline (Phase 4.2) is a manual decision.

All oracle exploitation against authorized scope and pre-agreed
volume; the tamper differential plus the demonstrated consequence
(Phase 5) is the reportable evidence.
