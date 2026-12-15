---
class: deserialization
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
last-refresh: "2026-12-15"
source: "authored to vault conventions; facts verified against upstream sources 2026-12-02; supplement 1 2026-12-15: XMLDecoder/XStream white-box sinks with the 1.4.18 whitelist gate, phpggc catalog sweep with verified flags, four advisory-verified product CVEs, marshalsec/SuperSerial tool names — rewritten from aw-junaid/bug-bounty methodology (MIT; accessed 2026-12-15; facts verified against primary advisories), additions-only"
provenance: "upstream facts: PortSwigger Web Security Academy (Insecure deserialization, Exploiting insecure deserialization; accessed 2026-12-02), OWASP Deserialization Cheat Sheet (accessed 2026-12-02), Oracle Java Object Serialization Specification §6 (stream magic/version) + Java Serialization Filtering / JEP 290 + JEP 415 (accessed 2026-12-02), PHP manual (magic methods, unserialize, Phar / phar-stream metadata RFC; accessed 2026-12-02), Python pickle documentation (pickle/__reduce__ security notes; accessed 2026-12-02), Microsoft .NET BinaryFormatter removal + migration guide (accessed 2026-12-02), Ruby security documentation + Marshal format spec (Psych 4 default, Marshal 4.8 header; accessed 2026-12-02), node-serialize CVE-2017-5941 (NVD; one-line historical marker; accessed 2026-12-02); corpus: 47 writeup files (marker-gated; internal coverage ledger); rewritten, not imported; supplement 1 2026-12-15: rewritten from aw-junaid/bug-bounty (Deserialization methodology + cheat sheet; MIT; accessed 2026-12-15) — additions-only, deltas verified against NVD/GHSA/vendor advisories and the phpggc README"
---

# Deserialization Methodology

Companion overview: [[deserialization]]. Tools are named in prose; the
tools vault owns their reference pages. Ecosystem-specific pivots —
per-runtime gadget chains, the construction internals of a given chain,
product-protocol sinks, and post-code-execution chains — live in the
corresponding units of the technology vault (the java, php, python,
dotnet, ruby, and product units). This methodology owns the
class-generic path: find the deserializer, confirm it, map what the
reconstruction buys, defeat the filter or signature, and report the
boundary.

## 1. The deserialization model in one page

Caller-controlled bytes reach a deserializer; the stream — not the code
— decides which type is built and what runs during the build. An
application deserializing data is not a vulnerability; it does so
constantly. The finding is the boundary: untrusted input reconstructing
*type or behavior*. The chain to work in order: find the data and the
sink, confirm reconstruction occurs, map the capability (field tamper →
object injection → gadget reach), defeat any filter or signature, then
report the boundary with the demonstrated effect — never the mere decode.

Keep the PortSwigger framing in the record: the vulnerability is the
deserialization of untrusted input, not the presence of a gadget chain.
A chain sets the ceiling; its absence today is not safety.

### Where the money is (triage priority)

| Priority | Position | What it establishes |
|---|---|---|
| 1 | Native-format sink on untrusted input, reachable kick-off method | Code execution potential via a classpath gadget chain |
| 2 | Polymorphic data format with attacker-named type (`$type`, default typing, `!!` tag) | Object injection / instantiation of unexpected classes |
| 3 | Field/type tamper of the expected class (unsigned or forgeable blob) | Privilege and logic effects without any chain |
| 4 | Implicit trigger (phar-style path, cache/queue consumer) | A reachable sink with no visible decode call |
| 5 | Blind native sink, no observable channel | Still reachable out-of-band; chain ceiling unproven, not zero |

### Triage intake — four answers that set the plan

Answer these before Phase 0; they decide which phases matter.

1. **Where is the serialized data, and what format?** Cookie, token,
   hidden field, body, header, upload, cache, or an implicit path.
   Which runtime's format — the format-marker matrix (0.2) identifies it.
2. **Native object graph, or data format with type handling?** Native
   formats carry lifecycle execution by construction; data formats are
   dangerous specifically when polymorphic typing lets the stream name a
   class. This decides whether you hunt a chain or a type.
3. **Is the blob integrity-protected?** Signed-and-verified, signed-not-
   verified, or raw. A verified signature moves the work to Phase 3
   (break or bypass the signature) before any payload matters.
4. **What crosses back?** A reflected object, a behavioral/timing
   difference, an out-of-band interaction, or nothing in-band. This sets
   the confirmation channel (Phase 1) and the honesty of the impact claim.

### Scope discipline (applies to every phase)

- Single-request, low-volume probing; confirm with the most benign canary
  that proves the boundary (an out-of-band DNS lookup, a timing delta)
  before anything with a side effect.
- Prove reconstruction, then stop escalating payload power once the claim
  is supported — a URLDNS-style lookup or a sleep is a complete
  confirmation; a full command execution is not required to establish the
  finding and should be gated on explicit authorization.
- For queue/cache/second-order paths, separate the *write* (who can plant
  the blob) from the *trigger* (what causes the consumer to deserialize it).
- Use test identities and benign markers; never pull production secrets or
  run destructive gadget sinks to "prove a point".

## Phase 0 — Find the serialized data and the sink

### 0.1 Where serialized data hides

Intercept the full session and inventory every opaque, encoded, or
object-shaped value:

    cookies  session tokens  "remember me"  auth/SSO blobs
    hidden form fields  view state  workflow/step tokens
    request/response bodies (JSON, XML, form)  custom headers
    file uploads + their metadata  URL/query parameters
    cache entries  message-queue payloads  RPC/IPC frames

Flag any value that is base64-ish, long, high-entropy, or decodes to a
structured object. A value that round-trips (the server accepts it back
and acts on its contents) is the candidate.

### 0.2 Format-marker recognition matrix

Decode transport layers first (URL-decode, base64-decode, decompress),
then fingerprint the runtime by the leading bytes or structure. These
markers are the single most reliable black-box detector for the class:

| Runtime / format | Native decode API | Raw marker | Base64 lead | Other signal |
|---|---|---|---|---|
| Java serialization | `ObjectInputStream.readObject` | `AC ED 00 05` (hex) | `rO0` | `Content-Type: application/x-java-serialized-object` |
| PHP serialization | `unserialize()` | `O:4:"User":…`, `a:`, `s:`, `b:` | varies | human-readable length/type tags |
| Python pickle | `pickle.loads` | opcode stream ending `.` (STOP) | `gASV` (proto 4 header) | often inside `.pkl`/model files |
| .NET BinaryFormatter | `BinaryFormatter.Deserialize` | `00 01 00 00 00 FF FF FF FF` | `AAEAAAD/////` | legacy .NET only (removed in .NET 9) |
| .NET Json.NET (typed) | `JsonConvert` + `TypeNameHandling` | `"$type":"Ns.Type, Asm"` | — | polymorphic JSON |
| Ruby Marshal | `Marshal.load` | `04 08` (version 4.8) | `BAh…` | — |
| Java/Jackson (typed) | default typing enabled | `["com.x.Type", {…}]` array-wrapper | — | class name as first array element |
| YAML (unsafe loader) | `yaml.load` / Psych `load` | `!!python/object:…`, `!ruby/object:…` | — | type tag in text |
| node-serialize (legacy) | `unserialize()` | `_$$ND_FUNC$$_` | — | one historical npm package (CVE-2017-5941) |

If the value does not match a native marker, check whether it is a data
format (JSON/XML/YAML) that *could* carry type metadata — the risk there
is specifically polymorphic typing, not the parse itself.

### 0.3 White-box sink search

With source access, grep for the decode APIs above plus the lifecycle
methods that become kick-off gadgets: PHP `__wakeup`, `__destruct`,
`__toString`, `__call`; Java `readObject`, `readResolve`,
`readExternal`, `readObjectNoData`; Python `__reduce__`,
`__setstate__`; Ruby `init_with`, `_load`. A decode call is the sink; a
magic method on a class the stream can name is a kick-off. Note which
decode consumes request data directly versus a stored/queued value.

### 0.4 Implicit and second-order triggers

Deserialization without a visible decode call:

- **Stream-wrapper / path triggers.** Historically PHP's `phar://`
  wrapper deserialized archive metadata on ordinary file operations
  (`file_exists`, `file_get_contents`) against an attacker-influenced
  path — a polyglot file that passes as an image is the delivery. PHP
  8.0 stopped the automatic metadata deserialization; explicit Phar APIs
  still deserialize. Treat any file op on a caller-controlled path as a
  potential trigger and confirm the deployed version.
- **Cache / queue / session stores.** A value the attacker can write to
  a shared store is deserialized later by a (possibly higher-privileged)
  consumer. Record the write surface and the trigger separately.

### 0.5 First 15 minutes checklist

- Decode every opaque value and run it through the 0.2 matrix.
- Classify each candidate: native graph / typed data format / tamperable
  plain blob.
- Check for a signature wrapper (Phase 3) before assuming the blob is live.
- Drop a reconstruction canary (Phase 1) into each confirmed native sink.
- Fingerprint the product/runtime for known deserialization CVEs.

## Phase 1 — Confirm reconstruction with a canary

The goal of confirmation is a signal that *only* deserialization-time
reconstruction explains — surviving a reviewer asking "what else could
have produced that?"

### 1.1 Out-of-band reconstruction probe

The safest universal confirmation is a payload whose only effect is an
out-of-band lookup performed *during* reconstruction — no command, no
file write. In Java the canonical detection gadget resolves a DNS name
from a URL object as it is rebuilt (a `URLDNS`-style probe); equivalent
"touch this host" primitives exist per runtime. Point it at an OAST
canary (Burp Collaborator / Interactsh) and inject into every candidate:

    <serialized blob whose reconstruction resolves CANARY.oast.example>

A DNS (and/or HTTP) hit tied to the request confirms the bytes were
deserialized into a live object graph. Because it uses no gadget sink,
it works even where no exploitation chain exists — it proves the
boundary, which is the finding.

### 1.2 Decision table (blind vs observable)

| Observed | Establishes | Does not establish |
|---|---|---|
| OAST interaction during reconstruction | Untrusted input was deserialized into a live object | That an RCE chain exists on the classpath |
| Reflected/altered object or changed app behavior after tamper | The app acted on the reconstructed type/fields | That arbitrary classes are instantiable |
| Distinct error (type/class-not-found, length mismatch) vs generic 500 | The decoder parsed your bytes as a typed stream | The parser's identity or a usable sink |
| Measurable, repeatable delay from a sleep-style gadget | A code path ran during/after reconstruction | The exec identity or the breadth of the chain |
| Nothing in-band, no OAST | Not observed in the window — not a clean bill | That the surface is safe or the egress is open |

### 1.3 Differential and error-based confirmation (no OAST)

When out-of-band is blocked: send a *well-formed* serialized object of
the expected type, then a *corrupted* one (flip a length field, name a
non-existent class). A deserializer produces different, type-specific
errors for the two — class-not-found, invalid-stream, length-mismatch —
distinct from the application's generic validation errors. That
differential confirms a real deserializer is parsing the stream, even
before any gadget is available. Baseline both against a legitimate value.

### 1.4 Evidence discipline for every claim

Record per claim: the exact field and format, the decode API if known,
the canary type, the observation window, the correlation to the request,
and the alternative explanations. Use explicit states — observed,
inferred, not observed, not assessed. Two recurring lessons:

- An out-of-band callback from a feature whose job is fetching (a URL
  preview, a webhook) may be that feature, not your deserialized object —
  pin the callback to reconstruction (a context no fetcher touches, a
  data label only your object carries).
- "No chain fired" is not "no vulnerability": a confirmed
  untrusted-deserialization boundary is the finding; the chain governs
  severity, and a reachable gadget may be one dependency away.

## Phase 2 — Map the capability

Escalate in increasing order of power and risk; stop at the lowest rung
that supports the claim you need.

### 2.1 Rung one — tamper the expected object

Re-serialize (or hand-edit) an object of the class the app already uses
and change its fields. Fix every length and type label or the parse
aborts. Payoffs without any chain:

- **Privilege / state fields** — flip `isAdmin`, `role`, `user_id`,
  `isLoggedIn`; the app trusts the reconstructed value.
- **Type-confusion / loose comparison** — deserialization preserves
  types a request parameter could not. In PHP, loose comparisons that
  behave surprisingly on strings/integers can be driven with exact types
  (the classic `0 == "string"` behavior changed in PHP 8; verify the
  deployed major version).

### 2.2 Rung two — object injection (name a different class)

Where the stream names its type (native formats, or a data format with
polymorphic typing enabled), substitute a *different* class that is
available to the application. Instantiating an unexpected but
app-reachable object can bypass logic, reach an unintended code path, or
set up a kick-off. This is object injection proper, and it does not
require a published chain — only a useful class on the classpath and a
lifecycle method that does something on reconstruction.

### 2.3 Rung three — gadget-chain reach

A kick-off magic method reached by rungs one/two is chained through
intermediate gadgets — code already present in libraries and the
framework — to a sink. The chain reuses existing code in a harmful
order; the attacker supplies only data. The *construction* of a chain
for a specific runtime and library set is ecosystem work and belongs to
the technology vault's language units — this methodology's job is to
establish the reachable kick-off and the available classpath, then
dispatch. Named sinks a chain commonly terminates at:

- OS command / process execution → continues in the command-injection class.
- Server-side fetch during reconstruction → continues in the SSRF class.
- Arbitrary file read/write/include → continues in the path-traversal / LFI unit.
- SQL or expression evaluation → the corresponding injection class.

Classify every claimed sink by what was *demonstrated*, not by what the
chain could reach in principle.

### 2.4 Denial of service as its own outcome

Even without a code sink, reconstruction can be weaponized for resource
exhaustion — deeply nested or self-referential object graphs, or
"billion-laughs"-style expansion in the carrier format. Note it in the
report as a distinct impact; do not exercise it against production.

## Phase 3 — Defeat the filter or the signature

A rejected payload, a WAF block, or a missing callback is not a safe
sink. The durable question is whether untrusted bytes still reach a
reconstructing deserializer after every control.

| Control | The disagreement / gap that defeats it | What to test |
|---|---|---|
| HMAC/signature on the blob | Key is leaked, default, framework-shared, or weak; or an unsigned path is accepted | Recover/guess the key; look for a route that skips verification; test algorithm confusion where the format allows it |
| Signed-but-not-verified | The app signs on write but never checks on read | Strip or alter the signature and observe acceptance |
| Class allowlist / look-ahead (`resolveClass`, `jdk.serialFilter`) | A permitted class is itself a usable gadget; filter not enabled; filter matches names but not nested/array shapes | Enumerate what the allowlist permits; probe whether a gadget's class is on it |
| Denylist of known-bad gadget classes | New or renamed gadget not on the list; different library version | Try alternate chains / class names the denylist misses |
| `TypeNameHandling`/default-typing restriction | Partial setting (`Objects`/`Arrays` only), or a sub-object still typed | Place the typed object where the restriction does not reach |
| WAF on serialized bytes | Decode-hop disagreement — base64/gzip/URL layers the WAF does not peel | Re-wrap the payload (compress, double-encode) so the sink decodes what the WAF did not |
| Length/field validation | Hand-edit broke a length; regenerate instead | Build the object in the real runtime and serialize it, don't byte-patch |
| `__wakeup`/lifecycle guard | Historical engine bugs let `__wakeup` be skipped (e.g. malformed count); property-count or type confusion | Verify the deployed engine version against the known guard-bypass gates |

Combine controls: the filter and the fetcher-of-types only have to
disagree once. Record which control each attempt died against — that map
is the deployment's filter signature and tells you which primitives
survive for escalation.

## Phase 4 — Report

### 4.1 Impact framing

Report the boundary and the demonstrated effect, not the decode. State
what the reconstruction was shown to do: the object injected, the
lifecycle method reached, the out-of-band interaction, the privilege
field the app honored, the command run under which identity. State
impact as a chain, not a severity row:

**caller prerequisites → the deserialization boundary crossed → what the
reconstruction demonstrably did → unverified dependencies.**

Pre-empt two recurring triage discounts in the report text. "No gadget
chain, so it's not exploitable" — answer that the finding is the
untrusted-deserialization boundary; a reachable chain is one dependency
or one version bump away, and object-injection effects (auth/logic) were
already demonstrated without one. "It's only a blind callback" — a
reconstruction-bound out-of-band hit proves untrusted input reaches a
live deserializer, which is the root boundary regardless of in-band
visibility. If the program requests CVSS, record both score and vector,
and separate the impact on the vulnerable system from impact on systems
reached through a chain.

Illustrative chains (format, not a scoring table):

- unauthenticated caller → unsigned native session blob deserialized →
  OAST interaction during reconstruction + `isAdmin` honored after tamper
  → high; RCE dependency (reachable chain) stated as unverified
- authenticated caller → typed JSON body names an app class → unexpected
  object instantiated, logic bypass demonstrated → medium to high
- any caller who can write a queue entry → higher-privileged worker
  deserializes it → write/trigger separated; worker identity unverified

### 4.2 Evidence to capture

The exact field and its decoded structure; the format-marker match; the
canary payload and the correlated out-of-band or differential result;
the request/response (or write + trigger) binding; the runtime/version
fingerprint; and, for any claimed sink, the specific demonstration and
the effective identity at execution. Keep benign controls (a legitimate
serialized value) alongside the payload so a triager can reproduce the
differential.

### 4.3 Remediation (report-grade) — two designs

**Design A — do not deserialize untrusted input with a native
deserializer.** Carry data in a pure data format (JSON/XML) mapped into
fixed, explicitly-typed objects whose construction runs no caller-chosen
code. The stream must never name the type; the application fixes it.
This removes the class, not a symptom.

**Design B — when a native deserializer is unavoidable, constrain it
before type resolution.** Enforce a strict class allowlist at the
deserializer (Java serialization filtering via `jdk.serialFilter` or a
look-ahead `ObjectInputStream.resolveClass`; a custom `SerializationBinder`
and `TypeNameHandling.None` for .NET Json.NET; `yaml.safe_load` / Psych
`safe_load`; never `pickle`/`Marshal`/`BinaryFormatter` on untrusted
input at all), and protect integrity with a verified HMAC over the blob
so untrusted bytes never reach the decoder unauthenticated. Allowlist by
what the type *is*, not by denying known-bad names, and bound resource
use (depth, array size, references). Validation of the object *after*
deserialization is not a control — the code already ran.

### 4.4 Code pairs

```php
// VULNERABLE — caller-controlled cookie fed to a native deserializer;
// any available class with a lifecycle method becomes a kick-off.
$user = unserialize(base64_decode($_COOKIE['session']));
```

```php
// DESIGN A — pure data format, fixed type, no code runs on rebuild.
$data = json_decode(base64_decode($_COOKIE['session'] ?? ''), true);
if (!is_array($data) || !isset($data['uid'])) { abort(400); }
$user = User::fromId((int)$data['uid']);   // app fixes the type
```

```python
# VULNERABLE — pickle reconstructs attacker-chosen callables via __reduce__.
import pickle
state = pickle.loads(base64.b64decode(request.cookies["state"]))
```

```python
# DESIGN A — data format only; never pickle untrusted bytes.
import json
state = json.loads(base64.b64decode(request.cookies.get("state", b"{}")))
# validate shape explicitly; construct your own typed object from fields
```

For Java/.NET where a native path must stay (Design B), the fix is a
transport contract, not a one-liner: enable serialization filtering with
an application-specific allowlist *and* a verified integrity check so no
unauthenticated stream reaches `readObject`; for .NET, prefer a runtime
where `BinaryFormatter` is already removed and move typed JSON to
`TypeNameHandling.None` with a binder allowlist. OWASP's Deserialization
Cheat Sheet is the control-side reference.

## Appendix — tool mapping (tools vault owns the pages)

- **ysoserial** — generates Java serialized payloads for published gadget
  chains; its `URLDNS` and `JRMPClient` chains are the standard
  library-agnostic *detection* probes (DNS lookup / outbound TCP) before
  any exploitation chain.
- **ysoserial.net** — the .NET analogue for `BinaryFormatter`/typed-JSON
  and other .NET formatters.
- **phpggc (PHP Generic Gadget Chains)** — generates PHP `unserialize`
  and phar payloads for framework gadget chains.
- **GadgetProbe** — fingerprints classes present on a remote Java
  classpath through the deserialization channel, to find which chains are
  reachable.
- **Java Deserialization Scanner / Burp extensions** — detect and probe
  serialized objects in traffic (active and passive).
- **Hackvertor** — re-encodes and fixes length fields when hand-editing
  serialized blobs inside Burp.
- **SerializationDumper** — renders a Java serialized stream into readable
  structure for inspection and tampering.
- **Burp Collaborator / Interactsh** — out-of-band confirmation of
  reconstruction (DNS/HTTP) for blind sinks.

## References

- PortSwigger Web Security Academy — Insecure deserialization, and
  Exploiting insecure deserialization (format markers, magic methods,
  gadget chains, URLDNS/JRMPClient, PHPGGC) — accessed 2026-12-02.
- OWASP Deserialization Cheat Sheet (language-specific dangerous APIs,
  allowlist / look-ahead, signed-data-only, safe-library matrix) —
  accessed 2026-12-02.
- Oracle Java Object Serialization Specification §6 (stream magic
  `0xACED`, version), Java Serialization Filtering docs, OpenJDK JEP 290
  (filter incoming serialization data) and JEP 415 (context-specific
  filters) — accessed 2026-12-02.
- PHP manual — magic methods (`__wakeup`, `__destruct`, `__unserialize`),
  `unserialize`, Phar, and the phar-stream metadata RFC (automatic
  deserialization removed in PHP 8.0) — accessed 2026-12-02.
- Python documentation — `pickle` module security note (`__reduce__`,
  "never unpickle untrusted data"), PyYAML loader guidance — accessed
  2026-12-02.
- Microsoft .NET documentation — BinaryFormatter removal in .NET 9 and
  migration guide (CWE-502), Json.NET `TypeNameHandling` / binder
  guidance — accessed 2026-12-02.
- Ruby documentation — security guide (Marshal/YAML on untrusted data)
  and Marshal format (version 4.8 header, `\x04\x08`); Psych 4 safe-load
  default — accessed 2026-12-02.
- node-serialize CVE-2017-5941 (NVD) — `_$$ND_FUNC$$_` IIFE marker, one
  line of historical context — accessed 2026-12-02.

## Supplement (2026-12-15) — additions from a third-party deserialization methodology

Source: aw-junaid/bug-bounty (Deserialization methodology plus cheat
sheet; MIT; accessed 2026-12-15), rewritten to vault conventions. Diff
verdict: format markers and the recognition matrix, OAST/URLDNS-style
confirmation, error differentials, phar implicit triggers, the
filter/signature phase, ysoserial/ysoserial.net/phpggc/GadgetProbe, and
both remediation designs are already covered in Phases 0–4; only the
deltas below survive. The sources' Commons Collections history and
SharePoint campaign chains belong with the technology vault's units;
their `ysoserial-fd` fork and the `--jvarcs` flag could not be verified
against the tool's repository and were refused, as was the phpggc `-a`
flag. phpggc flags verified against the phpggc README; CVE facts
against NVD/GHSA/vendor advisories (2026-12-15).

### XML unmarshaller sinks — white-box additions to 0.3

The Java row of the 0.2 matrix centers on `ObjectInputStream`; two
further decode APIs let the stream name the type:

- **`java.beans.XMLDecoder`** — the XML itself names the classes and
  methods to construct and invoke; any decode of request-shaped XML
  through it is a live sink with no gadget hunting required.
- **XStream `fromXML`** — instantiates types named by the XML. Through
  1.4.17 the shipped default was a denylist of known-bad classes
  (repeatedly bypassed — the 2021 CVE-2021-391xx family); since 1.4.18
  the default is a whitelist of framework types that must be explicitly
  relaxed. A deployment at or below 1.4.17, or one registering an
  any-type permission, restores the object-injection ceiling —
  version-gate the claim before making it.

### Black-box PHP — sweep the public chain catalog

With a confirmed PHP native sink and no source, sweep instead of
hand-picking. The phpggc catalog (`phpggc -l`) lists every public chain
with framework, version gate, effect (RCE / file write / file read /
include), and triggering lifecycle method; `-i` prints one chain's
argument shape. Generate each RCE chain with its expected arguments
(command string, PHP code, or function-plus-argument), encode for the
endpoint's transport (`-b` base64, `-u` URL-encoding; encoders chain
and their order matters), and add `--fast-destruct` (`-f`) for
`__destruct`-vector chains — it forces destruction immediately after
`unserialize()` rather than at end-of-script, which decides whether an
exception path kills the chain. A canary hit during the sweep
establishes the boundary and a viable gadget in the same pass.

### Class instances in product history (advisory-verified 2026-12-15)

- **Microsoft Exchange, CVE-2020-0688** — every installation generated
  the same static `validationKey`/`decryptionKey` in web.config, so the
  HMAC row of Phase 3 fell to a framework-shared key: an authenticated
  mailbox user could forge signed ViewState and reach deserialization
  code execution as SYSTEM.
- **Gladinet CentreStack, CVE-2025-30406** (through 16.1.10296.56315,
  fixed 16.4.10315.56368) — hardcoded machineKey values in the IIS
  web.config; the same forged-ViewState chain, exploited in the wild
  (CISA KEV). Pairs with the traversal CVE-2025-11371 documented in
  the lfi-path-traversal playbook's supplement.
- **Magento CE/EE before 2.0.6, CVE-2016-4010** — guest-cart payment
  data reached `unserialize()` without class restriction:
  unauthenticated object injection executing arbitrary PHP from
  crafted serialized cart data. A request-body source of the plainest
  kind.
- **Craft Commerce, CVE-2026-32271** (4.0.0 through 4.10.2 and 5.x
  lines per the advisory) — a TotalRevenue-widget SQL injection whose
  injected payload reaches an unserialize consumer: the
  deserialization boundary delivered through another injection class —
  the second-order shape of 0.4 by way of SQL rather than a queue.

### Appendix additions

- **marshalsec** — gadget generation aimed at Java unmarshallers beyond
  native serialization (XStream and other XML/JSON binding stacks): the
  companion to ysoserial when the sink is an unmarshaller rather than
  `ObjectInputStream`.
- **SuperSerial** — a passive Burp extension flagging
  `AC ED 00 05`-shaped bodies in captured traffic: a cheap way to
  surface candidate endpoints from proxy history before any active
  probe.
