---
class: race-condition
kind: overview
audience: offensive-security
family: logic
aliases: [race condition, TOCTOU, time-of-check to time-of-use, limit overrun]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (Race conditions; accessed 2026-12-02), PortSwigger Research — 'Smashing the state machine' and 'The single-packet attack' (James Kettle, 2023; accessed 2026-12-02), PortSwigger blog 'New techniques and tools for web race conditions' (accessed 2026-12-02), Van Goethem et al. timeless timing attacks (USENIX Security 2020, referenced), RFC 7230 §6.3.2 (HTTP/1.1 pipelining), RFC 9113 (HTTP/2 multiplexing); corpus: 10 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# Race condition

> The bug that lives in the gap between the check and the use: the application proved an invariant true, and a second request falsified it before the first request got around to acting on it.

## What it is

A race condition is a security decision made across a shared piece of
state that the application reads, judges, and acts on as if those were
one indivisible step — when they are not. Between the moment the code
checks the state (time-of-check) and the moment it commits an action
based on that check (time-of-use), a second concurrent operation slips
in and changes the state the check vouched for. The invariant the check
established — "this gift card is unredeemed", "this balance covers the
withdrawal", "MFA has not yet been satisfied" — is already false by the
time the first request relies on it.

The finding is the **non-atomic handling of shared state across a
security-relevant boundary**, demonstrated by a collision that crosses a
business or security invariant. It is not any of the following, which
are routinely mistaken for it: concurrency itself (applications serve
parallel requests by design); two requests observed executing at once
(that is the precondition, not the bug); a timing difference in
responses (an observation to reconcile, not a finding). The defining
property is that two or more operations touch the **same record** inside
a window where the application assumed only one would, and the overlap
produces a state the single-threaded reading of the code forbids.

The triage question is not "can requests run in parallel?" — they are
meant to. The question is "what invariant did the code assume held
between its check and its use, and can a concurrent operation falsify it
inside that window?"

| What the collision crosses | The shared object | Triage label |
|---|---|---|
| A numeric limit enforced by check-then-decrement | Balance, voucher count, redemption counter, rate-limit tally | Limit overrun (a time-of-check-to-time-of-use subtype) |
| A short-lived intermediate state inside one request | Session/privilege flags set and cleared mid-request | Sub-state / hidden multi-step exposure |
| One endpoint's mid-operation state, reached by another | A record two endpoints both write | Multi-endpoint race |
| One endpoint's own multi-read processing of one record | A record read twice inside one handler | Single-endpoint race |
| A field left uninitialized between creation steps | A half-built user/object/API key | Partial-construction race |
| A value derived from a coarse clock, assumed unique | A token or nonce keyed on a timestamp | Time-sensitive collision |
| Nothing — requests touch different records | Distinct rows, distinct keys | No collision potential on this evidence |

These labels describe the collision's shape, not its severity. A limit
overrun on a discount code and a sub-state that drops MFA are the same
class with very different impact; conversely, proving two requests ran
in parallel establishes neither a crossed invariant nor any effect.

## The anatomy that matters on an engagement

Every exploitable race has the same five-link shape, and the window is
the whole game:

```
shared object (same record, same key)
  -> time-of-check   (the guard reads and judges the state)
  -> race window     (a short-lived sub-state — often ~1 ms — nobody
                      outside the process can see)
  -> time-of-use     (the handler acts on what the check vouched for)
  -> committed effect (the state change that outlives the request)
```

Three structural properties decide whether a surface is raceable:

- **The check and the use are separate operations on unlocked shared
  state.** If the guard and the action are not inside one atomic unit —
  a single transaction with the right isolation or row lock, an atomic
  datastore operation, a uniqueness constraint — then a second operation
  can interleave between them. "Check the balance, then subtract" in two
  statements is the canonical defect; "subtract where balance >= amount"
  as one atomic statement is not.

- **The race window is a sub-state: real, brief, and invisible from
  outside.** The application transitions through a state it enters and
  exits before the request completes — a user who exists but whose
  password column is still null, a session marked logged-in a few
  instructions before MFA is enforced. You cannot see the sub-state in a
  normal response; you detect it only by landing a second request inside
  it. Because it is invisible, it is also easy for developers to miss,
  which is why these defects survive review.

- **Two operations collide only when they are keyed on the same
  object.** Resetting passwords for two different users touches two
  different rows and will not collide; two resets that both stash their
  token in one shared session, keyed on the session ID, will. Before
  investing, establish three facts about the target endpoint: where the
  state lives (persistent server-side state is raceable; state the
  client carries — an emailed JWT keyed on nothing server-side — is
  not), whether the operation **edits** an existing value (collision
  potential) or merely **appends** a new one (usually only limit
  overrun), and the exact key the operation is keyed on. Two requests
  must share that key to race.

## Where you'll meet it

| Custom application surface | The invariant worth racing |
|---|---|
| Gift cards, vouchers, discount and referral codes | "Already redeemed" checked, then a usage counter incremented in a second step |
| Wallet, balance, points, store credit | "Funds cover this" checked, then debited — withdraw/transfer the balance more than once |
| Anti-brute-force and rate limiting | A per-identifier counter read and incremented non-atomically — the Nth attempt slips the gate |
| CAPTCHA, OTP, and one-time-token consumption | "Not yet used" checked, then marked used — solve once, spend many |
| MFA / step-up enforcement | A login request sets a logged-in sub-state before the MFA gate runs |
| Email-change plus email-verify flows | Two endpoints write one account record; a token minted for one address lands against another |
| Password reset keyed on shared session state | Reset state stored in the session, not keyed per-user, so parallel resets cross |
| Account provisioning and API-key initialization | An object is readable after creation but before its secret field is set |
| Voting, rating, polls, one-per-user actions | "Has this user acted?" checked, then recorded — act many times as one |
| Inventory, seat/ticket, coupon-stacking checkout | Stock or eligibility validated, then committed in a separate confirmation step |

A small, unglamorous endpoint can be the most valuable one on the
target when it edits a money-adjacent or privilege-adjacent record that
another endpoint also writes; the architecture alone never establishes
impact. Authentication and account-recovery libraries are a recurring
product-CVE home — their email-change and token-resend paths read a
destination address and build the notification body from separate
reads, and the window between those reads has produced assigned CVEs in
widely used stacks. Treat any such library's reset/change flow as a
first-class target and consult its advisory history before testing the
class generically.

## Framework-mind facts that change testing

- **Per-session request serialization hides races from the careless
  tester.** Some frameworks lock on the session while a request runs —
  PHP's native session handler processes one request per session ID at a
  time — so a burst that shares one session cookie is silently
  serialized and every race looks patched. Give each request in the
  burst a distinct session token (or no session) unless the session
  itself is the shared object you are racing.

- **The single-packet attack needs HTTP/2; many edges still speak
  HTTP/1.1.** The technique that makes remote races reliable completes
  20–30 requests from one TCP packet over HTTP/2 multiplexing (RFC
  9113), neutralizing network jitter. Over HTTP/1.1, pipelined responses
  must return in request order (RFC 7230 §6.3.2) — head-of-line blocking
  — so the fallback is last-byte synchronization across parallel
  connections, several times less precise. A front-end may also speak a
  different protocol to the client than to the origin; confirm which the
  server actually negotiates.

- **Side effects often fire on a background thread after the response.**
  Emails, webhooks, and queued jobs are frequently dispatched after the
  HTTP response is sent, so the in-band response can look identical
  whether or not the race fired; the real oracle is the out-of-band
  effect — a second confirmation email, a duplicated job, a downstream
  state change — not the response body.

- **ORMs and "transactions" do not imply atomicity of your check.** An
  ORM may wrap each statement in its own implicit transaction while the
  application still does check-then-act across two of them; the guard
  and the action are atomic only if they share one transaction with an
  isolation level or row lock that actually blocks the interleaving. The
  presence of a database transaction says nothing until you know its
  boundary and isolation.

- **Server-side jitter, not network jitter, is why two requests are not
  enough.** Even with network timing solved, request-processing time
  varies with CPU contention and scheduling, so a two-request race
  frequently misses the ~1 ms window; sending 20–30 near-simultaneous
  requests buys many chances to land inside it. Front-end connection
  reuse adds its own per-request latency variance, which connection
  warming (a few inconsequential requests down the connection first)
  removes before the real burst.

## Where to go next

The full hunting method — predicting which endpoints can collide,
benchmarking then bursting to confirm, the capability map across the
race sub-classes, the reliability obstacles and the techniques that
defeat each, and the report chain that keeps a demonstrated collision
separate from claimed impact — is in
[[race-condition-bug-bounty|race-condition methodology]].
