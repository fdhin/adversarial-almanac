---
class: deserialization
kind: overview
audience: offensive-security
family: object-handling
aliases: [insecure deserialization, object injection, untrusted deserialization]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (Insecure deserialization, Exploiting; accessed 2026-12-02), OWASP Deserialization Cheat Sheet (accessed 2026-12-02), Oracle Java Object Serialization Specification + Serialization Filtering / JEP 290 (accessed 2026-12-02), PHP manual (magic methods, unserialize, Phar; accessed 2026-12-02), Python pickle documentation (accessed 2026-12-02), Microsoft .NET BinaryFormatter removal/migration guidance (accessed 2026-12-02), Ruby security + Marshal format documentation (accessed 2026-12-02); corpus: 47 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# Deserialization

> The bug that lets your bytes pick which objects the server builds: the application meant to restore its own state, and you handed it a blueprint for something else.

## What it is

Insecure deserialization is a server reconstructing live objects from
data the caller controls, where the byte stream — not the application
code — decides which type is instantiated and what runs while it is
built. Serialization flattens an object's state into a transportable
stream; deserialization restores that stream into a working object.
The finding is the boundary: untrusted input reaching a deserializer
that rebuilds *type or behavior* rather than pure data. The precise
framing is worth keeping: the vulnerability is the deserialization of
untrusted input, not the presence of a gadget chain. A chain is what
sets the ceiling; its absence on the classpath today does not make the
boundary safe, because adding one library can add a chain tomorrow.

What is **not** the finding, on its own evidence: parsing a pure data
format into generic containers — `json_decode` to an array, a JSON body
mapped to a fixed DTO — where the stream carries no type information and
no lifecycle callback fires. Deserializing trusted, integrity-checked
data is also not the finding until the integrity control is shown to
fail. And the downstream consequences — remote code execution, auth
bypass, arbitrary file access, denial of service — are each separate
claims to evidence, not restatements of the boundary. An application
deserializes constantly and legitimately; the triage question is not
"is data being deserialized?" but **"does caller-controlled input reach
a deserializer that reconstructs type or behavior, and does the
reconstruction itself — or a consumer downstream of it — do work the
caller influenced?"**

The class comes in shapes that change the whole exploitation plan, and
they are independent axes. **Object injection without a chain**: you
tamper the fields of the expected class, or make the stream name a
*different* class the runtime can build, and the application's own
type-dependent logic does the rest — privilege fields flipped,
type-juggling comparisons subverted, an unexpected object substituted.
**Gadget-chain reach**: the reconstruction triggers a lifecycle method
that kicks off a sequence of calls through code already present in the
application, ending at a dangerous sink — classically remote code
execution. **Triggerless / implicit deserialization**: there is no
visible decode call at all — a file operation on an attacker-influenced
path, a stream wrapper, a cache or queue read quietly deserializes.
Cross-cutting all three is observability: the effect may return in-band,
or be entirely blind with the proof arriving out-of-band or not at all.

The operator takeaway: deserialization converts "the attacker can send
bytes" into "the attacker chooses which objects the server constructs
and which of its own code runs during construction". Judge each finding
by what the reconstruction was evidenced to do — the object instantiated,
the method reached, the command run — not by the mere fact that a decode
occurred.

## The anatomy that matters on an engagement

Every deserialization finding runs through the same chain, and each link
is a place where misbehavior — and defense — lives:

    untrusted bytes (cookie, token, body, upload, cache, queue, file path)
        -> transport decode        (base64 / URL / compression wrapper)
        -> deserializer             (native object graph? or data format?)
        -> type resolution          (does the STREAM name the class?)
        -> lifecycle callback       (magic method runs DURING rebuild)
        -> gadget chain             (code already in the app, not the payload)
        -> sink                     (exec, file op, SQL, SSRF, logic effect)

Four structural properties drive most findings:

- **The stream names the type.** Native serializers (Java
  `ObjectInputStream`, PHP `unserialize`, Python `pickle`, Ruby
  `Marshal`, .NET `BinaryFormatter`) encode the class to rebuild inside
  the data. Polymorphic data formats do the same when type handling is
  enabled — Json.NET `TypeNameHandling`, Jackson default typing, a
  `$type` or `!!python/object` tag. Whoever controls the stream controls
  the class, and that alone — before any chain — is object injection.
- **Reconstruction runs code before you can validate it.** Lifecycle
  and "magic" methods fire automatically as the object is rebuilt:
  PHP `__wakeup`/`__destruct`, Java `readObject`/`readResolve`, Python
  `__reduce__`, a Ruby `init_with`. This is why many attacks complete
  *before deserialization finishes* and the rebuilt object is never used
  by the application. Checking the object after the call is too late.
- **Gadgets come from the classpath, not the payload.** The attacker
  ships data; the dangerous code is library or framework code already
  loaded. A chain reuses existing application code in a harmful order —
  which means a "safe" app becomes exploitable when a dependency adds a
  reachable chain, with no change to the vulnerable code.
- **The format is self-describing and tamper-sensitive.** Length
  prefixes and type tags (`s:6:"carlos"`, Java block-data lengths) make
  serialized data recognizable on the wire — and mean a hand-edited
  byte must have its length and type labels fixed or the parse aborts.
  This both aids detection and constrains naive tampering.

## Where you'll meet it

- **Session state carried client-side** — a serialized user object in a
  cookie, a "remember me" token, a signed-or-not session blob. The
  highest-frequency custom-coded home: the app round-trips its own
  object through the client, trusting it on the way back.
- **Hidden fields, tokens, and view state** — form state, workflow
  tokens, and framework view-state blobs that embed a reconstructed
  object graph.
- **API request bodies with type metadata** — JSON/XML endpoints where
  polymorphic typing is enabled and the body may name its own class.
- **Caches, message queues, and inter-service RPC** — values written by
  one component and deserialized by another; reaching the producer side
  (or the store directly) plants input for a higher-privilege consumer.
- **File-upload and file-processing paths** — upload metadata parsed
  into objects, and the implicit trigger: in PHP a file operation on a
  `phar://` path deserialized archive metadata (the automatic path was
  closed in PHP 8.0; explicit Phar APIs still deserialize), so a
  polyglot "image" upload becomes a deserialization sink with no
  `unserialize` call in sight.
- **Data-science and model pipelines** — Python `pickle` is the native
  wire and on-disk format for many model and cache artifacts; loading an
  untrusted `.pkl`/model file is `__reduce__` execution by construction.
- **Products whose protocols serialize by design** — application
  servers, message brokers, and management agents that accept native
  serialized objects on a port or endpoint arrive as named CVEs with
  version gates; fingerprint the product and check its advisory history
  before testing the class generically.

## Framework-mind facts that change testing

- **Validation-after-decode is structurally too late.** With native
  formats the dangerous work happens during reconstruction, so "we check
  the object's fields before using it" is not a control. The only
  reliable defenses act *before or during* type resolution — class
  allowlists / look-ahead deserialization, or not deserializing untrusted
  input at all.
- **Signing is the common control, and its gaps are the common bypass.**
  Many frameworks HMAC-sign serialized session blobs. The finding then
  depends on the signature failing: a leaked or default key, an
  unsigned-fallback path, or an algorithm the app forgot to pin. Confirm
  whether the blob is signed *and verified* before assuming it is inert.
- **`BinaryFormatter` is being removed, not just deprecated.** Microsoft
  judged it unsecurable; in .NET 9 the in-box implementation throws on
  use even with the legacy opt-in, while .NET Framework still ships it.
  A target's runtime version tells you whether the classic .NET sink is
  even reachable.
- **Language runtimes shipped allowlist hooks — usually off by default.**
  Java's serialization filtering (JEP 290, back to 8u121) is configured
  through `jdk.serialFilter` and is not enabled by default; PyYAML and
  Ruby/Psych moved their *default* loaders to safe variants only in
  recent major versions. Whether the hardening is present is a
  per-deployment fact, not a given.
- **The kick-off and the sink can be in different code.** The method
  that runs on deserialization (the kick-off magic method) only has to
  reach a sink through intermediate gadgets — so grepping for a
  dangerous call near `unserialize` misses chains whose sink lives three
  libraries away. Object-injection impact is bounded by what the
  reachable classes can be made to do, not by what sits next to the
  decode.

These ecosystem specifics — the gadget chains for a given runtime, the
per-product protocol sinks, the post-exploitation pivots once code runs
— belong to the technology vault's language and product units; this
class entry owns the stack-generic path to them. A shell-backed sink
reached through a chain continues in the command-injection class; a
server-side fetch triggered during reconstruction continues in the SSRF
class; a file read outside the intended boundary continues in the
path-traversal / LFI unit.

## Where to go next

The full hunting method — surface and format discovery, canary
confirmation across blind and observable channels, the escalation ladder
from field-tamper to object injection to gadget-chain reach, the
filter-and-signing bypass classes, and the report chain that keeps
demonstrated consequences separate from plausible impact — is in
[[deserialization-bug-bounty]].
