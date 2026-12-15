---
class: cookie-padding
kind: overview
audience: offensive-security
family: object-handling
aliases: [padding oracle, CBC padding oracle, encrypted cookie tampering, bit-flipping]
version: 1.0
source: "authored to vault conventions; rewritten, not imported, from aw-junaid/bug-bounty cookies-padding methodology + Cookie Padding cheatsheet (MIT; local clone accessed 2026-12-15) — the source pair is padding-oracle-centric; class scope set honestly to the encrypted-state-cookie family (padding oracle + bit-flip) accordingly"
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT; accessed 2026-12-15) + Fortinet PSIRT FG-IR-21-126 'Padding oracle in cookie encryption' (CVE-2021-43074; FortiOS fixed 7.0.4/6.4.9) + Mbed TLS security advisory 2025-10 (CVE-2025-59438; fixed 3.6.5) + GitHub advisory GHSA-626r-77w5-mmmj / CVE-2025-34091 (Chrome AppBound cookie encryption; community-unreviewed record citing the CyberArk C4 Bomb research; AppBound shipped in Chrome 127 per the Google Security Blog) — all fetched and verified at write time; zero corpus evidence by design; rewritten, not imported"
---

# Cookie Padding

> An encrypted cookie without a MAC is not a secret — it is a form the server hands you to fill in: CBC hides nothing about structure, tampering needs no key, and the padding check answers one-bit questions for free.

## What it is

When an application pushes session state into a cookie, URL parameter, or hidden field instead of a server-side store, it has to make the blob untrusted-but-usable — usually by encrypting it with a block cipher in CBC mode and PKCS#7 padding. Two properties of that construction are the class. First, **malleability**: CBC decryption is `Plaintext = Decrypt(Ciphertext) XOR PreviousCiphertext` (the first block XORs the IV), so flipping byte *j* of one ciphertext block deterministically flips byte *j* of the next plaintext block — an edit primitive that needs no key at all, paid for by garbling the block you flipped. Second, the **padding oracle**: a server that reacts differently to valid versus invalid padding in a submitted token becomes an oracle that answers one-bit questions, and enough answers reconstruct the entire plaintext and mint valid ciphertexts for plaintext you choose — key recovery never enters the picture.

The family runs a spectrum, and honesty about where a target sits saves wasted effort. Encoded-but-not-encrypted state (plain base64) is trivially readable and editable — the same surface, no cryptography to defeat. Unauthenticated-CBC state is bit-flippable immediately. The full padding oracle — decryption and forgery capability — lives in the observable discrepancy, and the discrepancy is often not an error message: distinct wording or status codes, yes, but also timing (a slow path versus a fast one, a non-constant-time error translation), or an out-of-band channel such as an event log a local attacker can read. The precondition for the whole family is missing integrity: no MAC, no authenticated mode, nothing that makes tampering fail before decryption matters.

Scope honesty: the ecosystem homes of this math are named in tech units, not here — ASP.NET's viewstate oracle history and the machineKey pipelines live in the iis unit, framework remember-me tokens in the java-deserialization unit, TLS-record CBC oracles (the same padding math in a different protocol) in the ssl-tls unit. This class owns the generic method for custom-coded applications: the encrypted-state-cookie surface, the tamper differential that classifies the target, and the two attack shapes that follow.

## The anatomy that matters on an engagement

Every token in this class flows through the same chain, and each link is where misbehavior — and defense — lives:

    client-held token (cookie | URL parameter | hidden field | local store)
        -> encoding layer   (base64 / hex / URL-safe forms — decoded length leaks the block size)
        -> decryption       (CBC-PKCS7: P_i = D(C_i) XOR C_{i-1} — malleable by construction)
        -> integrity gate   (MAC / authenticated mode — usually absent: the precondition)
        -> state use        (roles, flags, user ids, sometimes serialized objects)

Three structural properties drive most findings:

- **CBC without authentication is an editing primitive.** Bit-flip targets one plaintext byte through one ciphertext byte, at the cost of garbling the preceding block; when the application tolerates a garbled field (logs-and-continues, ignores a corrupted checksum of its own) the edit lands. The IV doubles the reach: it decrypts the first block, so flipping IV bytes edits the first plaintext block with no collateral damage — which is exactly where `user=`-style fields sit.
- **The oracle is any repeatable observable that separates padding-valid from padding-invalid.** Distinct error text, a 500 versus a 200, a timing difference, an event-log entry — each one-bit answer, up to 256 candidate probes per byte position, reconstructs a token's plaintext. Oracles survive in places developers do not audit: the error-code translation between API layers, not the padding check itself.
- **Plaintext structure is guessable, and it steers the attack.** State blobs are `key=value` pairs or JSON flags, not random strings — the bit-flipper needs to know which byte carries the role, the oracle-decryptor needs structure to make the recovered bytes useful, and the forger needs it to build the privileged token. Where the plaintext is a serialized object, forging one reaches the deserialization class's gadget territory.

## Where you'll meet it

- **Stateless session and remember-me cookies in custom-coded apps** — the "the session is in the cookie" design; the default home of both attack shapes.
- **Action tokens in URLs and hidden fields** — password-reset confirmations, one-time links, anti-CSRF double-submit values riding encrypted state.
- **Appliance and product admin cookies** — network equipment session cookies decrypted through padding oracles; the FortiOS advisory (CVE-2021-43074, FG-IR-21-126: "Padding oracle in cookie encryption") is the named instance, fixed 7.0.4/6.4.9.
- **Framework state pipelines** — ASP.NET viewstate and WebResource-style oracles (the iis unit owns the ecosystem detail, including the MS10-070 history), Java remember-me tokens (java-deserialization unit).
- **Crypto libraries where the oracle lives in the library** — error paths and timing in CBC-PKCS7 implementations; Mbed TLS CVE-2025-59438 is the named instance (PSA-API error translation, not constant-time; fixed 3.6.5).
- **Local-attacker oracles** — client-side encrypted stores whose decryption failure behavior is observable: Chrome's AppBound cookie encryption (CVE-2025-34091, the C4 Bomb research) reads the oracle out of Windows event logs; a different threat model than a remote bounty surface, and the report must say so.
- **Anything encrypted-CBC and client-held** — API state tokens, license blobs, "signed" (but unauthenticated) preference payloads.

## Reading the app's mind

Five facts predict how an encrypted-state target behaves — each expands into a full probe family in [[cookie-padding-bug-bounty|the playbook]]:

1. **Decoded length leaks the cipher.** A blob whose decoded length is a multiple of 16 says AES-family; multiples of 8 say DES-family; one extra block at the front is a candidate IV.
2. **Uniform rejection on any tamper says a MAC is present** — every edit lands on the same "invalid session" path — and the family is probably closed at that layer; the hunt shifts to key leakage.
3. **A differential says oracle.** Some tampered values produce a distinct error, status, or timing, others do not — that one-bit gap is the padding oracle, whatever the developer intended it to mean.
4. **The bit-flip price is the neighbor block, and apps pay it for you.** State parsers that ignore one garbled field while trusting the next convert CBC's collateral damage into a free targeted edit.
5. **Authenticated encryption closes the class.** AES-GCM or encrypt-then-MAC makes tampering fail integrity before decryption matters — the absence of that gate, not a weak key, is the finding.

## Where to go next

[[cookie-padding-bug-bounty|Cookie Padding playbook]] — surface discovery (token and encoding lexicons), the tamper differential that classifies the target, capability mapping (block size, IV, oracle channel), the technique table with what each defeats, the escalation branches (bit-flip authorization edits, oracle decrypt-and-forge, serialized-plaintext dispatch), verified CVE anchors with prerequisites, and report-grade remediation code pairs.
