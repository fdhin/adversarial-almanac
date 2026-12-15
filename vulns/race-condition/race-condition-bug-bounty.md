---
class: race-condition
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
last-refresh: "2026-12-15"
source: "authored to vault conventions; facts verified against upstream sources 2026-12-02; supplement 1 2026-12-15: First Sequence Sync scale-out, WebSocket race surface, non-Burp burst tools, verified CVE anchors, RacerD — rewritten from aw-junaid/bug-bounty methodology (MIT; accessed 2026-12-15; facts verified against primary advisories), additions-only"
provenance: "upstream facts: PortSwigger Web Security Academy (Race conditions — taxonomy, predict/probe/prove methodology, Turbo Intruder gate API, connection warming; accessed 2026-12-02), PortSwigger Research 'Smashing the state machine' and 'The single-packet attack' (James Kettle, 2023 — single-packet mechanism, last-byte sync, sub-state model, 20–30 request scale, server-side jitter; accessed 2026-12-02), PortSwigger blog 'New techniques and tools for web race conditions' (Burp 2023.9 'Send group in parallel'; accessed 2026-12-02), Van Goethem et al. timeless timing attacks (USENIX Security 2020), RFC 7230 §6.3.2 (HTTP/1.1 pipelining / in-order responses), RFC 9113 (HTTP/2 multiplexing); corpus: 10 writeup files (marker-gated; internal coverage ledger); rewritten, not imported; supplement 1 2026-12-15: aw-junaid/bug-bounty race-condition methodology + cheatsheet, diff-first (core single-packet/last-byte/burst material duplicates Phases 1-3; deltas: First Sequence Sync, WebSocket races, tool fallbacks, CVE anchors, RacerD, atomic idioms) — rewritten from aw-junaid/bug-bounty methodology (MIT; accessed 2026-12-15; facts verified against primary advisories), additions-only"
---

# Race Condition Methodology

Companion overview: [[race-condition]]. Tools are named in prose; the
tools vault owns their reference pages. Ecosystem-specific concurrency
detail (a given database's isolation levels and row-locking semantics,
a framework's session-locking internals) lives in the technology
vault's datastore and framework units — this page owns the
class-generic operator path.

A note on discipline this class forces: a race test is not a single
request, and it cannot be. The reliable technique is a **tight burst**
of 20–30 near-simultaneous requests, and every one of them exercises a
real state-changing operation — a redemption, a transfer, an email
change, a privilege transition. That is low-volume (tens of requests,
not a flood) and targeted, but it **commits real side effects**. Run
every race test against test accounts and disposable objects you are
authorized to mutate, treat each confirmation as a state-changing
action that must be pre-agreed in scope, and never burst a production
money or identity record to "see if it works". Benchmark and burst the
same disposable object; do not repeat the burst more than confirmation
requires.

## 1. The race-condition model in one page

The task: determine whether a security-relevant check and the action it
guards are a single atomic unit over shared state, or two operations a
concurrent request can interleave between. Represent the chain as
separate facts:

```
shared object (same key) -> check (time-of-check) -> race window (sub-state)
                         -> use (time-of-use) -> committed effect
                         -> who can collide, and what crosses back
```

The first demonstrated collision that crosses an invariant is the root
cause; later effects (a drained balance, a bypassed MFA gate) are its
consequences. Classify the window before the impact.

### Where the money is (triage priority)

| Evidence pattern | What it establishes | What it does not establish |
|---|---|---|
| Limit overrun on a money/credit object (balance, voucher, points) committed past its limit under a burst | A crossed numeric invariant with direct financial effect, if tied to the burst and the specific object | That the ceiling generalizes, or that a single-request path exists |
| Sub-state that drops an auth/privilege gate (MFA, step-up, role) | A security-control bypass if the resulting access is demonstrated | Account takeover without showing the authenticated action succeeded |
| Multi-endpoint collision minting a token/grant against the wrong record | Cross-record leakage of a credential or grant | Usability of the leaked grant if it remains bound to the original record |
| Partial-construction read of a half-built object (null secret, empty key) | Access to a field the finished object would protect | Impact beyond that field, or that the window is reachable in production |
| Processing-time delta or a single duplicated side effect, burst only | An observation to reconcile with the end-state | A crossed invariant on its own — benchmark and read the committed state |

### Triage intake

- **Object:** which record is shared, and what security or business
  invariant does a guard assert over it?
- **Collision key:** what exact key is the operation keyed on (user ID,
  session ID, object ID, token)? Two requests collide only if they
  share it.
- **State storage:** persistent server-side (raceable) or carried by the
  client (an emailed token keyed on nothing server-side — skip)?
- **Edit vs append:** does the operation change an existing value
  (collision potential) or add a new one (usually only limit overrun)?
- **Transport:** does the server negotiate HTTP/2 (single-packet
  attack) or only HTTP/1.1 (last-byte sync fallback)? Does a front-end
  change protocol before the origin?
- **Observability:** does the collision deviate the in-band response, or
  only surface as an out-of-band side effect (email, webhook, queued
  job, downstream state)?
- **Writer vs trigger:** who can reach the endpoint, and who can reach
  it concurrently? For multi-endpoint races, the two endpoints may need
  two principals.

Confidence labels: `confirmed-runtime` (benchmark-versus-burst
differential plus a committed end-state that the single-threaded code
forbids), `confirmed-in-code` (inspected source shows check and use are
non-atomic over shared state; deployment reachability not implied),
`suspected` (a burst produced a clue consistent with a collision,
alternatives open), `not-observed` (the burst produced nothing under
recorded conditions — not a class-wide negative; session locking or
jitter may have masked it), `not-applicable` (the design shows the
check and use are atomic, or the operations never share a key).

## Phase 0 — Find the collision surface

Field and feature names are reading cues, not findings. A `redeem`
endpoint may decrement atomically; a plain profile `update` may hide a
two-read email change. Prefer route definitions, the data model, and
the transaction boundaries over name-based guesses.

| Vocabulary / feature | How to read it |
|---|---|
| redeem, apply, claim, voucher, coupon, giftcard | Is "already used" checked and the counter incremented in one atomic step or two? |
| withdraw, transfer, debit, convert, cashout | Balance guard and debit in one transaction, or check-then-subtract? |
| verify, confirm, activate, otp, mfa, token | Is a logged-in / verified sub-state set before the gate that should guard it? |
| reset, change-email, change-password | Where is the pending state stored, and what key is it keyed on? |
| vote, rate, like, follow, invite, refer | One-per-user enforced by read-then-write (raceable) or a uniqueness constraint (not)? |
| register, provision, create + set-secret | Is the object readable between creation and the step that sets its secret field? |
| checkout, reserve, seat, stock, quantity | Inventory validated then committed in separate steps? Can two baskets claim one unit? |

**Predict collisions (do this before bursting anything).** For each
security-critical object, list the endpoints that write it or read it
and act on the result, then rule endpoints out with three questions:
(1) *How is the state stored?* Persistent server-side state is the
target; purely client-side state is not raceable. (2) *Editing or
appending?* Editing a shared value has collision potential; appending a
new row is usually only limit overrun. (3) *What is the operation keyed
on?* Two operations must share a key to collide — a reset keyed on user
ID in the database does not collide with itself across users; a reset
whose pending state lives in the session, keyed on session ID, does.

Record how the operation is built: a single atomic statement
(`UPDATE ... WHERE balance >= :amt`) is likely safe; a read, a
language-level comparison, and a later write are the classic
check-then-act split — capture both statements and whether they share a
transaction and lock.

## Phase 1 — Confirm: benchmark, then burst

A confirmation must survive a reviewer asking "what else could have
produced that observation?" The method is three steps — predict (Phase
0), probe, prove.

### 1.1 Benchmark the normal behavior

Send the group of requests **in sequence, on separate connections**,
with a few seconds between them, and record the baseline: response
codes, bodies, timings, and every side effect (emails received, counter
values, resulting record state). You are establishing what "no
collision" looks like before you perturb it.

### 1.2 Burst in parallel

Send the same group **in parallel** as close to simultaneously as the
transport allows, then diff against the benchmark. Choose the technique
by negotiated HTTP version:

- **HTTP/2 available → single-packet attack.** Complete 20–30 requests
  from one TCP packet: the client sends all of each request except a
  final frame, waits, then releases the withheld frames together so the
  server receives them within roughly a 1 ms window, neutralizing
  network jitter. Burp Repeater's **Send group in parallel** (Burp
  2023.9+) selects this automatically against an HTTP/2 server; Turbo
  Intruder uses the `race-single-packet-attack.py` template.
- **HTTP/1.1 only → last-byte synchronization.** Open a parallel
  connection per request, send all but the final byte of each, then
  release the final bytes together. Several times less precise than the
  single-packet attack (in-order response delivery under RFC 7230
  §6.3.2 forbids the HTTP/2 trick) — compensate with more requests and
  retries. Burp selects last-byte sync automatically against an HTTP/1
  server.

Start with a large, varied group to maximize visible side effects; "two
requests is enough" is true only once you know where the window is.

### 1.3 Observability decision table

Race conditions have a "blind" axis too — the collision may not touch
the in-band response at all. Interpret the burst by where the signal
appears:

| What the burst produced | Establishes | Next move |
|---|---|---|
| In-band deviation from benchmark (extra `200`s, "already taken"/conflict errors, a changed end-value) | A collision occurred on the shared object | Read the committed state; trim to the minimum request set (1.4) |
| In-band response unchanged, but an out-of-band side effect duplicated or mis-targeted (two emails, two jobs, a webhook to the wrong address) | The window fired; the effect, not the response, is the oracle | Capture the side effect as the artifact; correlate it to the burst |
| Only a processing-time delta (shorter than benchmark → work handed to a background thread; longer → locking or resource limits) | A clue about internal handling, not a crossed invariant | Reconcile against the end-state before claiming anything |
| Nothing deviates | Not observed under these conditions | Check the reliability obstacles (Phase 3) — session locking and jitter mask real races — before concluding `not-applicable` |

Interpretation discipline: a single duplicated side effect can be a
retry or an at-least-once queue, not a race; a timing delta can be CPU
contention; an "already taken" error can be ordinary validation. The
finding is the **committed end-state the single-threaded code forbids**
(a balance below zero, two accepted votes, a token valid for an address
it was never minted for), correlated to the parallel burst and absent
from the sequential benchmark. An absent signal is never a clean bill
of health for the surface.

### 1.4 Prove — trim to the minimum

Reduce the group to the fewest requests that still reproduce the effect
(two is enough for most races; later requests in a large burst can
overwrite the vulnerable end-state and hide it). Two-request attacks are
more timing-sensitive, so automate retries. Keep per claim: the
object and its key, benchmark versus burst runs with request/response
IDs, the committed end-state, the execution context, and the
alternative explanations ruled out.

## Phase 2 — Map the capability

The race sub-classes are a capability map: which one you have decides
what the position buys and how you report it.

- **Limit overrun** — the counter/limit is checked then updated
  non-atomically; the burst drives the value past its ceiling. Buys:
  over-redemption, over-withdrawal, rate-limit and anti-brute-force
  bypass, CAPTCHA/OTP reuse, multiple votes. A time-of-check-to-time-of-use
  subtype; the direct-impact workhorse.
- **Hidden multi-step sequence (sub-state)** — one request internally
  transitions through a privileged intermediate state and exits it
  before completing. A second request landing in that window inherits
  the state. Buys: MFA/step-up bypass, momentary privilege, any guard
  that is satisfied a few instructions after the state it guards is set.
- **Multi-endpoint race** — two endpoints write the same record; one
  endpoint's sub-state is reached by a concurrent call to the other.
  Buys: tokens or grants minted against the wrong record, confirmation
  steps that confirm the wrong value. Alignment is the hard part (Phase
  3).
- **Single-endpoint race** — one handler reads the same record more than
  once during its processing, and two concurrent calls with different
  values interleave the reads. Buys: a response or notification built
  from one value while the committed state holds another — the pattern
  behind several auth-library email-change CVEs.
- **Partial-construction race** — an object is created in steps and is
  readable before a later step sets its secret/critical field; a
  concurrent read catches it uninitialized. Buys: access keyed on a null
  or empty value (an empty array or null often matches an
  uninitialized field). Target the window between create and
  initialize.
- **Time-sensitive collision** — a value assumed unique is derived from
  a coarse clock; two requests timed together produce the same value.
  Buys: predictable/duplicated tokens where a high-resolution timestamp
  was the only entropy. Not a collision over shared state — a
  separate oracle that the burst happens to exercise.

Identity and reach still bound every claim: a sub-state that grants a
role is only worth the actions that role can perform, and a partial-read
of a secret is only worth what the secret unlocks — establish the
onward effect, do not assume it.

## Phase 3 — Reliability obstacles and the technique that defeats each

A race that will not fire under your burst is not a safe sink. Most
"it's patched" conclusions are really the burst never landing in the
window. Each obstacle below has a specific defeat; record which ones you
applied — that map is part of the evidence.

| Obstacle | Why the race misses | Technique that defeats it |
|---|---|---|
| Per-session request serialization | The framework locks one request per session ID (e.g. PHP's native handler), so a shared-cookie burst is serialized | Give each request a distinct session token (or none), unless the session is itself the shared object |
| Network jitter | Requests arrive spread out; the window closes between them | Single-packet attack (HTTP/2) or last-byte sync (HTTP/1.1) to collapse arrival spread |
| Server-side jitter | Processing time varies with CPU/scheduling; two requests miss the ~1 ms window | Send 20–30 requests, not 2, for many chances to land inside it |
| Front-end connection reuse | Some requests ride a warm back-end connection, others a cold one — inconsistent latency misaligns the burst | Connection warming: send a few inconsequential requests down the connection first (Burp "Send group in sequence (single connection)"; Turbo Intruder warming requests) |
| Endpoint latency mismatch (multi-endpoint) | One endpoint is tens of ms slower, so its window never overlaps the other | A client-side delay to align windows — but that **splits the burst across packets and breaks the single-packet attack**; instead induce a *server-side* delay by abusing a leaky-bucket rate/resource limit (flood dummy requests to slow the fast endpoint) |
| Background-thread side effects | The effect fires after the response, so the response looks unchanged | Read the out-of-band effect and the committed end-state, not the response body |
| Over-large burst overwrites the end-state | Later requests in the group clobber the vulnerable intermediate result | Trim to two requests and automate retries (1.4) |

Order of attack: confirm HTTP/2 and distinct sessions first, warm the
connection, burst 20–30, then — only if a specific endpoint misaligns —
reach for induced server-side delay. Each obstacle you clear that
changes the result tells you something about the implementation; record
it.

## Phase 4 — Report

Write the impact as a chain, keeping the demonstrated collision separate
from claimed consequences:

```
caller prerequisites -> shared object and crossed invariant
                     -> demonstrated committed end-state
                     -> unverified dependencies
```

Example narrative: an authenticated user with a test wallet issues a
20-request single-packet burst against the withdrawal endpoint; the
sequential benchmark debits once and rejects the rest for insufficient
funds, while the parallel burst commits six debits and drives the
balance negative; code review shows the balance is read, compared in
application code, and debited in a separate statement outside any
locking transaction; the deployed transaction isolation and any
compensating reconciliation job were not verified, so downstream
settlement effects are not claimed. Where only an out-of-band effect
fired, make that effect the artifact (two confirmation emails to one
address, a grant token valid for a record it was never minted for) and
correlate it to the burst.

**Evidence to capture:** the benchmark run (sequence) and the burst run
(parallel) side by side with request/response IDs and timestamps; the
committed end-state before and after (balance, counter, record field,
token validity); the HTTP version negotiated and the technique used; the
object's collision key; and, for second-order effects, the out-of-band
artifact. The reproducible pair — benchmark shows the invariant held,
burst shows it crossed — is the finding.

Severity anchors:

| Anchor | What materially changes severity |
|---|---|
| Limit overrun on a money/credit object | The actual financial delta achievable and whether any reconciliation reverses it; authentication and per-object limits matter |
| Sub-state bypasses an auth/privilege gate | Whether the resulting privileged action was demonstrated, not merely the bypassed check |
| Cross-record token/grant leakage | Whether the leaked grant is usable against the attacker's target or stays bound to the original record |
| Partial-construction read | What the exposed field unlocks, and whether the window is reachable without insider timing |
| Burst clue without a crossed end-state | Report as suspected / source-review finding; do not claim impact from a timing delta or a lone duplicated side effect |

Do not count one underlying non-atomic path as multiple findings
without evidence of independent root causes, and do not inflate a
limit-overrun of a trivial counter into account takeover.

### Remediation (report-grade)

The fix is to make the check and the use **one atomic operation over the
shared state**, so no concurrent operation can interleave between them.

```python
# VULNERABLE — check-then-act across two statements, no lock/transaction
def withdraw(user_id, amount):
    balance = db.execute(
        "SELECT balance FROM wallets WHERE user_id = ?", [user_id]
    ).fetchone()[0]
    if balance >= amount:                 # time-of-check
        db.execute(                       # time-of-use — window in between
            "UPDATE wallets SET balance = balance - ? WHERE user_id = ?",
            [amount, user_id],
        )
        return True
    return False
```

```python
# SECURE — the guard lives in one atomic, conditional write
def withdraw(user_id, amount):
    with db.transaction():                # one unit; the DB enforces atomicity
        updated = db.execute(
            "UPDATE wallets SET balance = balance - ? "
            "WHERE user_id = ? AND balance >= ?",   # check and use are one op
            [amount, user_id, amount],
        ).rowcount
    return updated == 1                   # 0 rows = the invariant failed
```

Design rules behind the pair, and the acceptance criteria to verify a
patch: make sensitive state changes atomic using the datastore's own
concurrency features — a single transaction with an isolation level or
explicit row lock (`SELECT ... FOR UPDATE`) that covers the check and
the write, or a conditional atomic statement as above; back it with a
**uniqueness constraint** as defence in depth (one vote, one
redemption, one email per account enforced by the schema, not by
application code). Do not use one storage layer to secure another —
sessions are unsuitable for preventing limit overruns on a database.
Keep multi-field session/state updates internally consistent rather than
writing variables one at a time, and know your ORM's transaction
boundaries (an implicit per-statement transaction does not make your
check-then-act atomic). Eliminate exposed sub-states on sensitive
endpoints: do not set a logged-in or privileged flag before the control
that guards it has run. Fix acceptance: the patched path commits the
same end-state under a 30-request parallel burst as under the
sequential benchmark; the burst against distinct sessions still
serializes at the data layer, not merely the session layer; and the
patched transaction boundary, isolation, and any uniqueness constraint
are documented. Race-condition patches deserve re-testing specifically —
incomplete fixes that narrow the window without closing it are common.

## Appendix: tool mapping in prose

**Burp Repeater** groups requests and sends them with **Send group in
parallel** (Burp 2023.9+), which performs the single-packet attack
against HTTP/2 servers and last-byte synchronization against HTTP/1 —
the fastest way to confirm; **Send group in sequence (separate
connections)** produces the benchmark, and **(single connection)** warms
the connection. Burp Suite Professional adds a "Trigger race conditions"
custom action (bambda) for one-click parallel sends. **Turbo Intruder**
handles the complex cases — many retries, staggered timing, very large
groups: set `engine = Engine.BURP2` with `concurrentConnections = 1`,
queue requests into a named gate via the `gate` argument of
`engine.queue()`, and release them together with
`engine.openGate()`; the `race-single-packet-attack.py` template in its
examples directory is the starting point. Both tools require the target
to negotiate HTTP/2 for the single-packet technique; confirm the version
first. An automated burst that produces a deviation is a lead, not a
finding — the committed end-state and its correlation to the burst are
what you report.

## Silent failure modes

| What goes quiet | Why the conclusion can be wrong | What to inspect instead |
|---|---|---|
| Shared session serialization | A one-cookie burst is processed one at a time and every race looks patched | Re-run with a distinct session token per request |
| HTTP/1.1 fallback assumed precise | Last-byte sync spreads arrivals several ms; the window is missed | Confirm HTTP/2 negotiation; add requests and retries on HTTP/1 |
| Response body unchanged | The collision only fired a background-thread side effect | Out-of-band artifacts (emails, jobs, webhooks) and the committed record |
| Two requests, no hit | Server-side jitter missed the ~1 ms window | Scale to 20–30 requests before concluding negative |
| Cold-connection latency | Front-end connection reuse misaligned the burst | Warm the connection, then re-burst |
| Over-large burst, clean end-state | Later requests overwrote the vulnerable intermediate result | Trim to two requests with retries |
| Timing delta read as the finding | A delay can be CPU contention, locking, or a background thread | The end-state the single-threaded code forbids, correlated to the burst |
| "Atomic because it's in a transaction" | The transaction's isolation/lock does not actually block the interleaving | The exact isolation level, lock scope, and whether check and use share the unit |

## References

- PortSwigger Web Security Academy, Race conditions (taxonomy:
  limit-overrun, hidden multi-step/sub-state, multi-endpoint,
  single-endpoint, session-based locking, partial-construction,
  time-sensitive; predict/probe/prove methodology; Turbo Intruder gate
  API; connection warming) — accessed 2026-12-02.
- PortSwigger Research, James Kettle, "Smashing the state machine: the
  true potential of web race conditions" (2023) — sub-state model,
  single-packet mechanism, server-side jitter, 20–30 request scale,
  benchmark figures — accessed 2026-12-02.
- PortSwigger Research, "The single-packet attack: making remote
  race-conditions 'local'" (2023) — HTTP/2 framing withhold/release
  mechanism, last-byte sync comparison, HTTP/1.1 in-order limits —
  accessed 2026-12-02.
- PortSwigger blog, "New techniques and tools for web race conditions"
  (Burp 2023.9 "Send group in parallel") — accessed 2026-12-02.
- Van Goethem, Pöpper, Joosen, Vanhoef, "Timeless Timing Attacks"
  (USENIX Security 2020) — the concurrency-comparison technique the
  single-packet attack builds on — referenced.
- RFC 7230 §6.3.2 (HTTP/1.1 pipelining, in-order response delivery) and
  RFC 9113 (HTTP/2 stream multiplexing) — accessed 2026-12-02.

## Supplement (2026-12-15) — scale-out, sockets, source review, field anchors

Source: aw-junaid/bug-bounty, race-condition methodology + cheatsheet
(MIT; accessed 2026-12-15), mined diff-first. Diff verdict: the sources'
core — TOCTOU framing, the vulnerable-operation table, single-packet
attack, last-byte sync, burst reliability, atomic remediation — is
covered by Section 1 and Phases 0-3; the surviving deltas are collected
here, each verified against a primary source. The source's
kernel/filesystem items (a kernel exec TOCTOU, a ksmbd RPC-handle
race, a Rust crate TOCTOU) are off-scope for this web playbook and were
not written.

**First Sequence Sync — when 20-30 synchronized requests are not
enough.** The single-packet attack caps at roughly 20-30 requests
because one TCP packet soft-limits near 1,500 bytes; limit overruns
that need thousands of near-simultaneous attempts (one-time-token
authentication whose attempt cap the race itself must outrun) exceed
it. First Sequence Sync (RyotaK, GMO Flatt Security, 2024) removes the
cap by combining two transport behaviors:

- **IP fragmentation (RFC 791)** — a large TCP packet split into IP
  fragments is not passed to the target's TCP layer until every
  fragment arrives, so a synchronized logical send can carry a TCP
  payload up to 65,535 bytes.
- **TCP sequence-number reordering (RFC 9293)** — TCP delivers
  segments in sequence order; withhold the segment carrying the FIRST
  sequence number, send every other (fragmented) segment, and the
  server buffers the out-of-order data and processes nothing until the
  held-back segment lands — at which point every request completes at
  once.

Mechanics: open the HTTP/2 streams, pre-send each request minus its
final byte, pack the final bytes into large fragmented TCP packets, and
release the first-sequence-number packet last. Everything rides ONE TCP
connection, so the per-connection `SETTINGS_MAX_CONCURRENT_STREAMS` is
the hard ceiling — read it before betting on the technique (defaults:
Apache httpd 100, nginx 128, Go 250, nghttp2 and Node.js effectively
unlimited; RFC 9113's initial value is unlimited). Public PoCs drive
plaintext HTTP/2 (h2c); TLS support is not implemented, which excludes
servers that will not speak prior-knowledge h2c. Treat it as the
escalation path for wide-window limit overruns, not the default —
Phase 1.2 remains the first move.

**WebSocket races.** The WebSocket Turbo Intruder extension (BApp)
brings Turbo Intruder-style scripting to WS endpoints; its default
engine batches messages over a single connection (throughput, not
concurrency) and is useless for races. The THREADED engine opens one
worker thread per WebSocket connection and fires messages in parallel —
the shape to use against message handlers that share server-side state
(token reuse, double-spend, state desync). Start from the extension's
race-condition example template and set concurrency in `config()`.

**Burst tooling outside Burp.** When the loop cannot run through Burp:
race-the-web (config-file targets, per-target request counts, REST/CI
integration); racepwn (librace C core with a Go front-end over a JSON
config — parallel mode with a delayed final chunk, pipeline mode);
plain asyncio with an HTTP/2-capable client (httpx) or aiohttp; GNU
parallel / xargs -P / curl background loops for quick triage. Flooding
is the least precise burst class — per-connection latency and jitter
spread the arrivals — so reserve it for wide windows (queue-backed or
batch check-then-act) and re-confirm anything it surfaces with a
synchronized technique.

**Field anchors (advisory-verified).**

- **CVE-2024-58248** — nopCommerce takes no lock during order
  placement, so single-use gift cards redeem multiple times. Operator
  shape: two sessions, same gift-card code, both carts driven to the
  confirm step, then parallel confirmations against
  `/checkout/OpcConfirmOrder/` — each request reads the card balance
  before either write lands, and the balance overdraws.
- **CVE-2024-53476** — SimplCommerce checkout race: concurrent
  checkouts oversell limited stock. The advisory gates the flaw to a
  specific source commit — a research finding about the codebase, not a
  deployed-version gate.
- **CVE-2025-54550** — Apache Airflow: the documentation's
  `example_xcom` example implemented an unsafe XCom-read pattern that a
  UI user with XCom-edit rights could race into arbitrary code
  execution on workers. Shipped releases were unaffected — deployments
  that copied the documented pattern were; the 3.2.0 documentation
  ships the hardened example, and the vendor rates the issue Low (UI
  users are already trusted). Transferable lesson: documentation
  examples become production code — audit the copied pattern, not just
  the release.

**Source-review aid (the `confirmed-in-code` path).** RacerD (Facebook
Infer, `infer --racerd-only`) statically flags data races in Java, C++
and Objective-C: unprotected writes (write-write), read/write races,
and interface-not-thread-safe (calls to un-annotated interfaces from
thread-safe contexts). Its annotations encode what the developers
believed — `@ThreadSafe` (check this class and its subclasses),
`@ThreadConfined` (single-thread assumption), `@Functional` (benign
race, same return value), `@ReturnsOwnership` (freshly owned object).
A class annotated `@ThreadSafe` whose guard reads a field, compares
it, and writes it in separate statements is exactly the shape Phase 0
predicts.

**Remediation addendum — datastore-native atomic idioms.** The
conditional UPDATE in the Phase 4 code pair has per-datastore
equivalents worth naming in a report: Redis `DECRBY` returns the
post-decrement value (judge sufficiency from the return, never from a
prior read), and MongoDB `updateOne` with a `$gte` filter plus `$inc`
makes the guard and the mutation one operation. In ORM terms, prefer
the framework's atomic increment / conditional-update API over
read-modify-write on a fetched model.

**Surface note.** The partial-construction class (Phase 2) also fires
on uploads: a file can be served from the uploads path between the
write and the validation pass that deletes it — poll the served URL in
a tight loop while the upload is in flight.

Verified against: NVD CVE-2024-58248 and CVE-2024-53476 records;
Apache Airflow vendor advisory for CVE-2025-54550; RyotaK, "Beyond the
Limit: Expanding single-packet race condition with a first sequence
sync" (GMO Flatt Security, 2024); PortSwigger's WebSocket Turbo
Intruder research post and the extension's documentation;
racepwn/racepwn and TheHackerDev/race-the-web READMEs; fbinfer's
RacerD documentation. All accessed 2026-12-15.
