---
technology: "ISO 8583 — card-originated financial transaction messaging"
kind: bug-bounty-methodology
audience: ai-agent
family: network-services
version: 1.1 (upstream-only new unit)
source: "rewritten from HackTricks (src/network-services-pentesting/pentesting-iso-8583-payment-sockets.md), CC BY-NC 4.0, accessed 2026-11-13"
status: upstream-only
last-refresh: 2026-12-02
provenance: "upstream-only: zero corpus evidence by design — methodology built from the upstream reference and primary sources. Verified 2026-11-13: message grammar (MTI digit semantics incl. 0100/0200/0400/0800 classes; 8-byte primary bitmap with bit-1 secondary extension; LLVAR/LLLVAR typing) and the data-element dictionary (DE2 n..19 PAN, DE4 n12 amount, DE11 n6 STAN, DE37 an12 RRN, DE39 an2 response code, DE41 ans8 terminal, DE42 ans15 merchant, DE55 ICC/EMV, DE64 b64 MAC) against the ISO 8583 standards summary (Wikipedia) and jPOS bitmap-packing notes as cited by the reference; logcat capture patterns against Android developer docs; APK-reversing, AUTH/JWT bootstrap, replay/dedup-window, cross-merchant RRN, terminal-check-bypass and parser-fuzz technique families carried from the reference's POS-app research writeup (m4kr0, 'ISO 8583 Under Fire') as reported technique, rewritten. No CVEs claimed. Companion overview: [[iso-8583|ISO 8583]]. Enrichment 2026-12-02 (expand to FastAPI standard): added triage-priority framing, a protocol/field tamper-map quick reference, VULNERABLE/SECURE server-handler code pairs, noise/scope discipline, an advisory-landscape table, a falsifiable-claims coverage closeout, and a References verification trail. Sources consulted and cited inline: Wikipedia ISO 8583 (MTI/bitmap/DE table/DE39 codes/DE22 entry modes, 1987 definitions); m4kr0 'ISO 8583 Under Fire' (socket-level findings — the four mechanisms, re-read in full); SRLabs POS-vulns 2015 (Poseidon shared-terminal-key, Terminal-ID account binding); IBM/Mastercard/IFSF PIN-block (ISO-0 = PIN XOR PAN, ISO 9564) and X9.19/ISO 9797-1 retail-MAC docs; CISA/Infoblox FASTCash advisories (ISO 8583 response-forgery threat model) as reported technique; jPOS 3.0.2 release-note security fixes (no CVE named). m4kr0 example framing/values are internally inconsistent and are cited only as technique, never as reference values."
---

# ISO 8583 bug bounty methodology

Target model: an Android POS/payment app whose money path is a raw TLS socket, plus the processor endpoint it talks to. Precondition is usually an account on the app (merchant login) and authorized scope over the processor behaviors tested. End states: unauthenticated frame processing, duplicate-charge replays, cross-merchant void/refund, amount tampering, ghost transactions (processor state with no merchant/audit trail). Frame mutations touch real ledgers — test against sandboxes or explicitly authorized flows only.

**Audience and discipline.** Red teamers and bug hunters under written authorization. Every technique below is single-request, low-volume, and evidence-oriented. Nothing here is a flood: a dedup probe is two or three frames, not a loop; a parser-desync probe is one malformed frame at a time. State-changing frames — any financial (`0200`), reversal/void (`0400`), or refund — move real money the instant the processor approves them, so each is explicitly gated below on a sandbox or a transaction you are authorized to create and will reconcile afterwards. The headline severities on this target (duplicate charge, cross-merchant money movement, ghost transactions) are all irreversible side effects; treat "did the ledger move?" as the finding and the dashboard as your witness.

## Triage table

Work the surfaces top-down: Phase 1–2 (discovery, capture) build your map and cost nothing on the ledger; the Critical rows below are where the payouts are and all require a captured transaction or an authenticated session first; parser desync rounds out coverage.

| Surface | Gate | Pre-auth? | Payoff |
|---|---|---|---|
| Socket endpoint discovery | APK in hand | n/a (static) | host/port, debug toggles, bootstrap grammar — recon |
| Frame capture | device/app access | no | raw request/response hex — recon |
| Pre-auth frame acceptance | socket reachable | yes | unauthenticated ISO processing — Critical |
| Replay (same DE11/DE37) | one captured transaction | after capture | duplicate charge when dedup lapses — Critical |
| Cross-merchant RRN | merchant-B session + merchant-A RRN | authenticated | void/refund of another merchant's transaction — Critical |
| Amount/MTI mutation | one captured request | after capture | altered settlement amounts — Critical |
| Card-identity bypass on reversal | a frame the terminal refused to send | after capture | reversal approved for a card that was never charged — Critical |
| Parser desync | socket reachable | yes | crashes, field shifts, approvals on malformed frames — High |

## The protocol on one screen (tamper map)

Every ISO 8583 message is **MTI + bitmap + data elements**. The MTI is four digits, each position a dimension; the bitmap (8 bytes / 16 hex for DE1–64, bit 1 announces a secondary bitmap for DE65–128) says which fields follow; the fields arrive in strict numeric order with fixed or length-prefixed encodings. This table is the map of what you edit and why — memorise the right-hand column.

**MTI positions** (`0100` = 1987 · authorization · request · acquirer):

| Position | Meaning | Values you will see |
|---|---|---|
| 1 version | spec revision | `0`=1987, `1`=1993, `2`=2003 |
| 2 class | what kind of money message | `1`=authorization, `2`=financial, `4`=reversal, `8`=network mgmt |
| 3 function | request vs response vs advice | `0`=request, `1`=response, `2`=advice, `3`=advice response |
| 4 origin | who sent it | `0`=acquirer, `2`=issuer, `4`=other (with repeat variants `1/3/5`) |

A processor that approves a **financial frame with a confused or version-shifted MTI** (a `0420` reversal advice accepted where only a `0400` request belongs, or a `1xxx` version where the switch speaks `0xxx`) is itself a finding — the verb table is supposed to be enforced, not advisory.

**Field dictionary** (ISO 8583:1987 types; `n`=numeric, `an`=alphanumeric, `ans`=+specials, `b`=binary, `z`=track; `..`=LLVAR 2-digit length, `...`=LLLVAR 3-digit):

| DE | Field | Type | What it is on an engagement |
|---|---|---|---|
| 2 | PAN | n..19 | card identity — must match the original on a reversal |
| 3 | Processing code | n6 | verb *within* the class: `00` sale, `01` cash, `02` void, `20` refund |
| 4 | Amount, transaction | n12 | raise it, zero it, go negative, outrun the original refund |
| 7 | Transmission date/time | n10 | freshness — stale on a replay |
| 11 | STAN | n6 | per-terminal trace counter; one half of replay identity |
| 12 / 13 | Local time / date | n6 / n4 | freshness pair with DE7 |
| 22 | POS entry mode | n3 | `01` manual, `02` magstripe, `05` chip, `07` contactless, `80` fallback — downgrade probe |
| 24 | Function code / NII | n3 | network routing identifier |
| 35 | Track 2 | z..37 | magstripe card data (PAN + expiry + discretionary) |
| 37 | RRN | an12 | the transaction's identity — treat as an IDOR object reference |
| 38 | Auth ID response | an6 | issuer approval code |
| 39 | Response code | an2 | the verdict: `00` approved, `05` do not honor, `51` insufficient, `94` **duplicate**, `30` format error |
| 41 | Terminal ID | ans8 | session-binding test; printed on receipts (see Poseidon note) |
| 42 | Merchant ID | ans15 | tenant scope — the cross-merchant axis |
| 49 | Currency | a/n3 | flip it mid-flow against a fixed DE4 |
| 52 | PIN block | b64 | ISO-0 = PIN XOR PAN (ISO 9564); encrypted — don't expect to forge it, do check if it's enforced |
| 55 | ICC / EMV data | ans...999 | nested TLV (tags `9F26` ARQC, `9F37` unpredictable number…) — the parser-desync target |
| 64 / 128 | MAC | b64 | integrity, **not** authentication; frequently absent or unchecked |

DE39 `94` (duplicate transmission) is the response a *correct* dedup implementation returns on a replay — seeing it once and then an approval on the same frame later is the replay finding in one capture. DE52 and DE64 are cryptographic: their job is to make the fields above un-tamperable, so your first question about each is not "can I forge it?" but "does the processor enforce it at all, or is it decoration?"

## Phase 1 — find the hidden channel (APK)

Precondition: the APK (pull with `adb` or from the store listing) and a decompiler. Payments absent from the proxy does not mean absent. In the decompiled app, hunt for: raw `Socket`/`SSLSocket` usage; hardcoded processor hostnames and ports; debug flags (typically a boolean like a debug-mode switch defaulting off); a REST login flow whose token feeds a separate socket auth; code that logs raw request/response hex. Those five markers together define the payment path and usually hand you the framing grammar.

```bash
# Decompile and grep the five markers in one pass
jadx -d out app.apk 2>/dev/null
grep -rInE 'SSLSocket|createConnection|new Socket|getSocketFactory' out/sources   # raw socket use
grep -rInE 'https?://[a-z0-9.-]+|:[0-9]{3,5}"' out/sources | grep -iE 'socket|proc|host|gateway'  # host:port
grep -rInE 'debug(Mode)?|BuildConfig\.DEBUG|isDebug|verbose' out/sources          # latent debug toggle
grep -rInE 'Log\.[dviwe]\(|android.util.Log' out/sources | grep -iE 'iso|8583|hex|frame|request'  # hex logging
```

Expected: one or two hostnames (a REST host and a *separate* socket host:port), a boolean debug field, and a logging call that stringifies the outbound buffer. Decision point — if you find the socket host but no debug/logging markers, the app ships frames silently; you will capture on the wire (Phase 2 fallback) instead of via logs. Evidence to capture: the exact host:port, the debug field's fully-qualified name, and the login→token→socket-auth call chain (screenshot or quoted decompilation) — this is your "the payment path exists and here is where" exhibit, and it is already a Low/Info recon finding on its own if the host or a debug flag is hardcoded.

## Phase 2 — capture frames without fighting TLS

Precondition: a device (or emulator) you control running the app under an authorized merchant account. Rather than MITM the socket (pinning, custom framing), let the app print the traffic for you: flip the latent debug logging on if present (rebuild, re-sign, reinstall the APK), then harvest logs while running authorized transactions.

```bash
# After flipping the debug flag: apktool d app.apk -> edit smali/bool -> apktool b -> re-sign -> adb install
apktool d app.apk -o apk_src            # decode resources + smali
# edit the debug boolean to true in res/values/bools.xml or the smali const, then:
apktool b apk_src -o app_dbg.apk
apksigner sign --ks debug.keystore app_dbg.apk
adb install -r app_dbg.apk

adb logcat | grep -iE 'iso|8583|auth|socket|tls'
adb logcat "PaymentSocket:D *:S"     # or whatever tag the logging code uses
```

Capture at minimum: one full bootstrap exchange and one complete request/response pair for each message class you intend to attack (authorization, financial, void/refund). Expected output: lines containing the length prefix and raw hex of each frame — e.g. a `0200` request and its `0210` response. Decision point — if the app has no debug logging (silent frames), fall back to a passive capture on a segment you are authorized to observe and dump the socket bytes (`tcpdump`), accepting that TLS will mask payloads unless you can also instrument the app with Frida to hook the write call *before* encryption. Evidence to capture: the raw hex of each full frame with a timestamp, and a decode of each into MTI + present-fields (so DE11/DE37/DE41/DE42 are legible) — keep the bytes, not a paraphrase.

## Phase 3 — stand up your own client

Precondition: the framing grammar from Phase 1 and at least one full captured exchange from Phase 2. Rebuild the framing you captured; the common vendor shape is a 4-ASCII-digit length prefix around both a bootstrap frame and the raw ISO 8583 payload. **Verify the prefix against your own capture** — reported vendor examples of this shape are internally inconsistent (literal marker vs. none, ASCII vs. binary length, request-vs-response prefix width), so trust your bytes, not a template.

```python
import socket, ssl

def login():
    ...  # REST login returns a JWT for the merchant account

jwt = login()
sock = ssl.create_connection(("processor.example.com", 8443))
payload = b"AUTH" + f"{len(jwt):04d}".encode() + jwt.encode()
sock.sendall(f"{len(payload):04d}".encode() + payload)
assert sock.recv(1024).startswith(b"AUTHOK")

sock.sendall(captured_or_mutated_frame)     # 4-digit length + ISO 8583 bytes
print(sock.recv(4096))
```

Decision point: if `AUTHOK` never comes, replay the exact captured bootstrap byte-for-byte first — some stacks check device serial or ordering before accepting the token. If the byte-for-byte bootstrap still fails, diff your framing against the capture one field at a time (prefix width, endianness, literal marker, trailing bytes) before concluding the channel is closed; a valid connection that never authenticates is almost always a framing mismatch, not a server rejection. Evidence to capture: a transcript proving your client reproduces an approved transaction identical to the app's (same fields → same `00` response) — that fidelity is the precondition every later phase relies on, and the first thing a triager will ask you to demonstrate.

## Phase 4 — authentication and state-machine checks

Precondition: a working client (Phase 3) and, for the comparison step, access to the merchant dashboard. Gate: these send real frames — use a sandbox or an authorized test merchant.

- Send a valid ISO 8583 frame **before** any `AUTH`/bootstrap frame — does the processor transact on a bare socket?
- Send malformed or truncated `AUTH` frames and check whether the socket still flips to an authenticated state.
- Take a JWT from merchant A to a fresh socket under merchant B: is the session actually bound to merchant, terminal, and device, or just to whoever holds a token?
- Where unauthenticated frames get processed, compare processor-side state with the merchant dashboard — approvals invisible to the merchant (ghost transactions) are the headline finding.

Expected (secure): a frame sent before `AUTH` returns a protocol/format error or a dropped connection, never DE39 `00`. The finding: DE39 `00` on a bare socket, or an internal counter/ledger that moves while the merchant dashboard shows nothing (the ghost-transaction signature — processor state with no audit trail is the severest form because it defeats reconciliation). Evidence to capture: the full unauthenticated request frame, the `00` response, and a same-timestamp screenshot of the dashboard showing no corresponding record.

### Code pair — session binding

```python
# VULNERABLE — any connected socket can transact; identity is whatever the frame claims
def handle_frame(conn, frame):
    msg = iso8583.decode(frame)
    return authorize(msg)                      # no session, no DE41/DE42 binding check

# SECURE — the socket must be authenticated, and the frame's claimed identity
# must match the session the token established (not trusted from the bytes)
def handle_frame(conn, frame):
    if not conn.session or not conn.session.authenticated:
        return reject("not authenticated")     # bare socket never transacts
    msg = iso8583.decode(frame)
    if msg["41"] != conn.session.terminal_id or msg["42"] != conn.session.merchant_id:
        return reject("identity mismatch")     # terminal/merchant re-derived from session
    return authorize(msg)
```

## Phase 5 — replay and duplicate detection

Precondition: one captured, approved financial request. Gate: each replay is a potential duplicate charge — sandbox or authorized test transaction only, and reconcile afterwards. Replay a captured financial request: immediately; after reconnecting; after the dedup/cache window should have expired. Keep **DE11** (STAN) and **DE37** (RRN) identical to the original. Weak implementations cache duplicates only briefly and later accept the same frame as a fresh charge; robust ones bind merchant, terminal, amount, card, STAN, RRN, and transaction lifecycle together. Report exactly which combination the backend actually keys on.

```bash
# Three frames, not a loop. Observe the response code each time.
# 1) immediate replay  -> expect DE39 94 (duplicate) or the cached 00 response
# 2) replay after reconnect
# 3) replay after the suspected window (e.g. 60-120s) -> the finding is a *fresh* 00 here
```

Expected (secure): every replay of an already-settled frame returns DE39 `94` (duplicate transmission) *permanently*, because a correct implementation keys dedup on a durable idempotency record, not a TTL cache. The finding: the same byte-identical frame approved again (DE39 `00`, new ledger entry) once a short in-memory window lapses — a duplicate charge from a single capture. Decision point — before each later replay, probe what the key actually is by mutating one field at a time (change only STAN, only RRN, only amount) and watching which mutation escapes the duplicate verdict; that tells you (and the report) the exact dedup key. Evidence to capture: the three response codes in order with their timestamps, and the two ledger/dashboard entries proving the charge landed twice.

### Code pair — duplicate detection

```python
# VULNERABLE — dedup is a short-TTL in-memory cache keyed on a narrow tuple;
# after the window evicts the entry, the identical frame is a brand-new charge
seen = TTLCache(maxsize=10000, ttl=90)         # evicts after 90 seconds
def is_duplicate(msg):
    k = (msg["11"], msg["37"])                 # STAN + RRN only
    if k in seen:
        return True
    seen[k] = 1
    return False

# SECURE — durable idempotency record over the full transaction identity,
# enforced for the life of the transaction, not a window
def is_duplicate(msg):
    key = idem_key(msg["42"], msg["41"], msg["2"], msg["4"],
                   msg["11"], msg["37"], mti(msg))   # merchant,terminal,PAN,amount,STAN,RRN,type
    return db.transactions.exists(key)          # persisted; a replay is ALWAYS a duplicate
```

## Phase 6 — cross-merchant and ownership confusion

Precondition: an authenticated session as merchant B and a captured RRN belonging to merchant A (from a transaction you are authorized to reference). Treat **DE37** as an object reference and test it like an IDOR:

- authenticate as merchant B; submit a void/refund referencing merchant A's RRN;
- mutate **DE41** (terminal) and **DE42** (merchant) independently of the authenticated session;
- try forged and non-existent RRNs (zero-filled values, e.g. `000000000000`).

If the backend trusts the frame's RRN/merchant fields over the session, one merchant can move another's money. This is the single most load-bearing server-side check on the target, and the real-world failure mode: a void referencing another merchant's RRN approved with *no field tampering at all* beyond swapping the session. Note the adjacent terminal-estate variant: where many terminals share one authentication key, changing only the Terminal ID (DE41) — a value printed on every receipt — can bind a session to another merchant's account; test DE41/DE42 as identity, not just as labels.

Expected (secure): a void/refund whose referenced RRN belongs to another merchant returns a not-found/forbidden response (the processor re-derives ownership from the session and the RRN's own record, and they disagree). The finding: DE39 `00` on merchant A's RRN from merchant B's session. Evidence to capture: the request frame (showing merchant B's session established and merchant A's RRN in DE37), the `00` response, and the resulting ledger movement on merchant A's account.

### Code pair — RRN ownership

```python
# VULNERABLE — the void looks the original up by RRN alone; whoever names the RRN controls it
def void(msg, session):
    original = db.transactions.get(rrn=msg["37"])
    return reverse(original)

# SECURE — RRN is scoped to the session's merchant; a foreign RRN simply does not resolve
def void(msg, session):
    original = db.transactions.get(rrn=msg["37"], merchant_id=session.merchant_id)
    if original is None:
        return reject("no such transaction")    # cross-merchant void is a 404, not an approval
    return reverse(original)
```

## Phase 7 — terminal-only checks and business logic

Precondition: a captured frame the terminal declined to transmit (recoverable from the debug log) or one captured financial request to mutate. Gate: every mutation here is a real financial frame.

- Recover a frame the terminal refused to send (wrong card inserted, local validation failed) from the logs and send it yourself — backend approval proves the processor validates only the reference/format, not card identity.
- Mutate **DE4**: raise above the original amount, zero it, probe negative/signed encodings the implementation might accept, flip currency mid-flow; confuse the MTI (turn a void into another reversal/advice type). Watch the ISO response **and** the dashboard — divergence is the finding.

The card-identity bypass is the sharp one: pay with card A, begin a void, insert card B; the terminal rejects *locally* and never transmits, but the void frame is already in your log — replay it over your own socket and a backend that validates only DE37 (RRN) and not DE2 (PAN) against the original will approve a reversal for a card that was never charged.

Expected (secure): the processor rejects a reversal whose PAN (DE2) does not match the original transaction's PAN; rejects a refund amount exceeding the captured amount; rejects a currency (DE49) that differs from the original; and treats an MTI outside the endpoint's expected class as a format error. The finding is any `00` on these, especially paired with a dashboard that disagrees. Evidence to capture: the original frame, the mutated frame with the single changed field highlighted, both response codes, and the dashboard delta.

### Code pair — reversal card-identity and amount/MTI validation

```python
# VULNERABLE — reversal trusts the RRN and the frame's amount/MTI; PAN and bounds unchecked
def reverse_txn(msg, session):
    original = db.transactions.get(rrn=msg["37"], merchant_id=session.merchant_id)
    return credit(session.merchant_id, amount=int(msg["4"]))   # any PAN, any amount, any MTI

# SECURE — the reversal must match the original card, not outrun it, and carry the right verb
def reverse_txn(msg, session):
    original = db.transactions.get(rrn=msg["37"], merchant_id=session.merchant_id)
    if original is None:
        return reject("no such transaction")
    if msg["2"] != original.pan:
        return reject("card mismatch")                         # DE2 must match the original
    if mti(msg) not in REVERSAL_MTIS or msg["49"] != original.currency:
        return reject("invalid reversal")                      # verb + currency pinned
    if int(msg["4"]) > original.amount:
        return reject("amount exceeds original")               # refund cannot outrun the charge
    return credit(session.merchant_id, amount=int(msg["4"]))
```

## Phase 8 — parser robustness

Precondition: a reachable socket and a working framing client. Gate: send one malformed frame at a time, never a loop — this is probing a parser, not fuzzing at volume, and a crash is a DoS you should demonstrate with a single request and then stop. Mixed proprietary encodings with LLVAR/LLLVAR and binary TLVs desynchronize easily. High-yield fuzz cases: length indicator larger (and smaller) than the real field data; bitmap bit set with the field bytes omitted; field bytes present with the bitmap bit cleared; mutated TLVs inside **DE55** (e.g. a tag `9F26`/`9F37` whose declared length overruns the element). Expected failure modes: parser crash, field shifts (one field read as another), approvals on malformed requests, inconsistent dashboard state.

```text
Case A  LLVAR length > data   : DE37 declared len 20, 12 bytes present  -> over-read into DE38+
Case B  LLVAR length < data   : DE37 declared len 06, 12 bytes present  -> trailing bytes reparsed as a field
Case C  bitmap says present, bytes absent : DE41 bit set, no DE41 bytes -> next field read as DE41
Case D  bytes present, bitmap bit clear   : DE41 bytes sent, bit 0      -> silent drop or desync
Case E  DE55 TLV overrun     : 9F26 declared 0xFF, 8 bytes present      -> nested-TLV over-read
```

Expected (secure): any of the above returns a clean format error (DE39 `30`) and the connection survives, with no transaction recorded. The finding: a crash/hang (single-request DoS — stop immediately and report), a response where a mutated field was interpreted as a different field (desync), or DE39 `00` on a structurally invalid frame. Evidence to capture: the exact malformed bytes, the response (or the connection reset/timeout), and — for a crash — a single reproduction, not repeated hammering.

### Code pair — length/bitmap handling

```python
# VULNERABLE — trusts the declared LLVAR length and reads it blindly
def read_llvar(buf, pos):
    ln = int(buf[pos:pos+2]); pos += 2
    return buf[pos:pos+ln], pos + ln            # ln may exceed the remaining buffer -> over-read/desync

# SECURE — the declared length is bounded by what remains and by the field's max
def read_llvar(buf, pos, maxlen):
    ln = int(buf[pos:pos+2]); pos += 2
    if ln > maxlen or pos + ln > len(buf):
        raise FormatError("DE30")               # clean reject, field bounds enforced
    return buf[pos:pos+ln], pos + ln
```

## Noise and scope discipline (what NOT to do)

The money path is a real ledger, so volume here is not just noisy — it is fraud-shaped and can trigger the processor's own fraud controls against your authorized merchant.

- **No replay loops.** Prove a duplicate charge with the minimum frames (one capture, two or three replays), then stop. A loop of financial frames is a double-spend attack, not a probe.
- **No parser floods.** One malformed frame at a time; a crash is demonstrated once, with a single reproduction, and reported — never hammered.
- **No real PANs.** Use the sandbox's test cards or the card you are authorized to transact; never submit a cardholder's PAN you captured for a *different* purpose. DE2, DE35, and DE52 are cardholder data under PCI DSS — capture the minimum, store it encrypted, and purge it with the engagement.
- **Reconcile every state change.** Any `0200`/`0400`/refund you send must be matched by a void/settlement reversal you perform or request, and noted in the report. Leaving test charges on a merchant account is harm, not evidence.
- **Don't scan the socket like a web port.** The endpoint speaks one framing; connection floods and protocol-mismatched junk just degrade the processor for the real merchant. Enumerate from the APK, not from the wire.
- **Cardholder-verification and crypto fields stay observational.** You test whether DE52/DE64 are *enforced*; you do not attempt to recover PINs or forge MACs at volume. The PIN-reading HSM timing attacks in the literature are destructive research, out of scope for a bounty probe.

## Advisory and threat landscape (verified)

ISO 8583 is a message standard, not a product, so there is no central CVE feed for "ISO 8583" the way there is for a web framework — the bugs live in each processor's frame handler and rarely get a CVE. Weight your expectations accordingly: the value here is the *technique landscape*, not a CVE checklist.

| Item | Year | What it establishes (technique, not a CVE to match) |
|---|---|---|
| m4kr0, "ISO 8583 Under Fire" | 2026 | The four socket-layer failure modes this methodology operationalises: dedup-window replay, cross-merchant RRN void, unauthenticated/ghost processing, reversal PAN-not-checked. Pre-production mock target, self-reported — reproduce, don't cite as proof |
| SRLabs POS-vulns (Poseidon / ZVT) | 2015 | **Shared terminal key** across a whole estate → changing only the Terminal ID (DE41), a value printed on every receipt, binds to another merchant's account; refunds and SIM top-ups charged to the victim. The DE41/DE42-as-identity test in Phase 6 |
| FASTCash (CISA/US-CERT, Infoblox) | 2018, 2020 | DPRK operators compromised switch hosts and had malware **inject fraudulent ISO 8583 approval responses** (forged DE39 `00`) to authorise ATM cash-out. Threat-model context: the switch that generates DE39 is itself a target, and response integrity (MAC enforcement) is the control |
| jPOS / jPOS-EE 3.0.2 | 2025+ | Release notes cite security fixes; no CVE is assigned. If a JVM target runs jPOS, check the deployed version against the latest release — the fix detail is in the changelog, not the NVD |

No protocol-level CVE is claimed above, because none cleanly applies; the honest report frames each finding as a processor-implementation flaw (CWE classes below), not as a known-CVE match.

## Coverage closeout — falsifiable claims

Frame coverage as claims you tried to *disprove* and could not. For each, record the method, the exact frames, the response codes, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| A bare socket (no AUTH frame) will process a financial frame | every pre-auth frame returns a format error or dropped connection, never DE39 `00` (Phase 4) |
| A captured frame replayed after the dedup window is charged again | every replay of a settled frame returns DE39 `94` permanently (Phase 5) |
| Merchant B can void/refund merchant A's transaction by its RRN | every cross-merchant RRN resolves to not-found/forbidden (Phase 6) |
| A reversal is approved for a PAN that never matched the original | DE2 is checked against the original on every reversal (Phase 7) |
| DE4/DE49/MTI mutations alter settlement beyond the original | amount is bounded, currency and MTI pinned to the original (Phase 7) |
| A malformed length/bitmap frame crashes or desyncs the parser | every malformed frame returns DE39 `30` and the connection survives (Phase 8) |
| The MAC (DE64) is decoration, not enforced | a frame with a wrong/absent MAC is rejected where one is expected |

The claim you can rarely close from outside: whether DE52/DE64 cryptographic enforcement is correct end-to-end — you can show a MAC is *unchecked* (a finding) but not that a checked one is *correctly* keyed. Name that as a review requirement on the processor, not a property you certified.

## Tool mapping (in prose)

A decompiler (jadx-class tooling) for the APK; `apktool` for the debug-flag rebuild/re-sign/reinstall; adb/logcat for frame capture (Frida when frames are logged only post-encryption and you must hook the write pre-TLS); Python with `ssl` plus any ISO 8583 library (jPOS for JVM projects; `pyiso8583` or a hand-rolled packer in Python) to build the client; a mutation harness of your own for the field dictionary; Burp stays relevant only for the REST login leg; Wireshark confirms the socket is opaque TLS but will not decode payloads. Note the reported experience that generic ISO 8583 libraries often *fail* against a vendor's proprietary framing — be ready to parse the captured bytes by hand rather than trust a library's defaults. Bug classes: CWE-306/287 (unauthenticated or unbound socket sessions), CWE-294 (replay past dedup windows), CWE-639 (RRN as guessable/transferable object reference), CWE-840 (business-logic: amount/MTI mutations, missing reversal PAN check), CWE-20 (parser desync on length/bitmap mismatches), CWE-345 (MAC/integrity not enforced).

## Reporting

The report is the product. For each finding: **impact-first title** ("Merchant B can void Merchant A's transactions via DE37 (cross-merchant IDOR on the payment socket)" beats "IDOR"); **preconditions** (one merchant account, one captured RRN); **PoC** as a copy-pasteable client transcript, one frame per step, request and response hex decoded to fields; **evidence** (the frames, the response codes, the dashboard delta proving the ledger moved — redact PANs to first-six/last-four); **remediation** pointing at the exact server-side pattern from the relevant Phase code pair (re-derive identity from the session, durable idempotency key, DE2 match on reversal, bounded LLVAR). Severity: duplicate charge, cross-merchant money movement, ghost transactions, and reversal-for-uncharged-card are Critical; amount/MTI tampering that alters settlement is Critical/High; parser crash (single-request DoS) is High; an unenforced MAC or a hardcoded host/debug flag is Medium/Low. Always reconcile and reverse your test transactions, and say so in the report.

## References

- ISO 8583 (Wikipedia) — MTI four-position semantics, bitmap rules, the DE1–128 table with 1987 type definitions (DE2 n..19, DE3 n6, DE4 n12, DE11 n6, DE37 an12, DE39 an2, DE41 ans8, DE42 ans15, DE52 b64, DE55 ans...999, DE64 b64), DE3 processing codes, DE39 response codes (00/94/…), DE22 entry modes — https://en.wikipedia.org/wiki/ISO_8583
- m4kr0, "ISO 8583 Under Fire: Finding Vulnerabilities in a Payment Socket" — the four socket-layer findings (dedup-window replay on DE11/DE37, cross-merchant void by DE37, unauthenticated/ghost processing, reversal PAN-not-checked); APK socket discovery, apktool debug-flag capture, 4-digit-length + AUTH/JWT bootstrap. Pre-production mock target, self-reported; example framing/values are internally inconsistent and used here only as technique — https://m4kr0.vercel.app/posts/iso-8583-under-fire-finding-vulnerabilities-in-a-payment-socket (mirror: https://m4kr0x.medium.com/iso-8583-under-fire-finding-vulnerabilities-in-a-payment-socket-a7d487602a58)
- SRLabs, "Outdated payment protocols expose customers and merchants" (2015, 32C3) — Poseidon (ISO 8583 dialect) and ZVT shared-terminal-key findings: Terminal-ID-based account binding, refunds and SIM-top-up abuse, per-terminal-key mitigation — https://srlabs.de/blog/pos-vulns
- CISA / US-CERT FASTCash alert TA18-275A and MAR-10257062 (FASTCash 2.0, 2020) — ISO 8583 fraudulent-response injection at the switch as the ATM cash-out technique; threat-model basis for DE39/MAC response-integrity as a control — https://www.cisa.gov/news-events/alerts (FASTCash); Infoblox analysis — https://www.infoblox.com/blog/threat-intelligence/cyber-threat-advisory-hidden-cobra-beagleboyz-and-fastcash-2-0
- PIN block / DE52 — ISO 9564 format-0 construction (PIN block = PIN XOR PAN), Mastercard PIN-encryption tutorial and IBM X9.8/ANSI PIN-notation docs — https://developer.mastercard.com/mastercard-processing-core/documentation/tutorials-and-guides/pin-encryption-process-tutorial/ ; https://www.ibm.com/docs/es/linuxonibm/lxcc/wskc_r_appdpinnot.html
- MAC / DE64 — X9.19 / ISO 9797-1 retail-MAC scheme, IFSF Security Standard Part 3-21 (Field 52 encrypted PIN block, retail MAC appendices) — https://ifsf.org/wp-content/uploads/2018/06/Part-3-21-IFSF-Security-v2.2.pdf
- NIBSS POS interface specification (ISO 8583:1987) — a real-world acquirer field-definition reference for DE49–DE58 incl. DE52/DE55 — https://testdocs.nibss-plc.com.ng/pos/pos-interface-specifications-iso-8583-1987-version/data-element-definition-de49-de58
- jPOS — project and 3.0.x release notes (security fixes, no CVE assigned); `pyiso8583` packer/typing reference used for the framing notes — https://jpos.org ; https://pyiso8583.readthedocs.io/en/stable/specifications.html
- Companion overview: [[iso-8583|ISO 8583 payment sockets]]; related units [[adbd]] (reaching the terminal's logs), [[jwt]] (the REST-issued bootstrap token).
