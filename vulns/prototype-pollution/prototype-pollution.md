---
class: prototype-pollution
kind: overview
audience: offensive-security
family: object-handling
aliases: [prototype pollution, proto pollution, class pollution]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (Prototype pollution — client-side and server-side; accessed 2026-12-02), Node.js CLI documentation (--disable-proto; accessed 2026-12-02), MDN (Object.create, Object.freeze, JSON.parse, Map; accessed 2026-12-02), USENIX Security '23 (Scherbakov et al., silent spring / Node gadget research; accessed 2026-12-02), PortSwigger Daily Swig + HackTricks (Python class pollution sibling; accessed 2026-12-02); corpus: 3 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# Prototype pollution

> The bug that edits the blueprint: you do not change one object, you change the shared ancestor every object inherits from — and then wait for unrelated code to read a property it never set.

## What it is

Prototype pollution is a failure to keep attacker-controlled property
*keys* out of a shared ancestor object. A language whose objects inherit
from a common prototype (JavaScript's `Object.prototype`; the analogous
class/attribute hierarchy in Python) resolves a missing property by
walking up that chain. When code recursively copies an untrusted
key path into an object without blocking the keys that *address the
ancestor* — `__proto__`, `constructor`, `prototype` in JavaScript — the
write lands on the ancestor itself. From that moment every object that
does not define the property inherits the attacker's value.

The finding is that structural write: untrusted keys reaching the shared
prototype through an unsanitized recursive property assignment. That is
the policy failure to report, and it is demonstrable on its own — you
set `Object.prototype.foo` and observe that a freshly created `{}` now
has `foo`. What the finding is **not**: the cross-site scripting, the
remote code execution, or the denial of service that may follow.
Prototype pollution is frequently unexploitable as a standalone issue;
the dangerous consequence requires a second, independent thing — a
*gadget* — and each consequence is a separate claim with its own
evidence. Report the pollution as the integrity failure it is, and the
impact as whatever a gadget was shown to reach.

Three components, kept distinct, decide every engagement:

- **Source** — the input that lets you write arbitrary keys onto a
  prototype (a query string, a JSON body, a web message, a merged
  config). This is the vulnerability.
- **Gadget** — a property that some unrelated code reads *expecting it
  to be absent or trusted*, and then uses in a sensitive operation. The
  classic shape is `config.option || default` where `option` was never
  set on `config`, so a polluted `Object.prototype.option` is inherited
  in its place.
- **Sink** — the dangerous operation the gadget feeds: an HTML or script
  write (DOM XSS), a child-process spawn (RCE), a template render, a
  security decision.

A write that sets a legitimate *own* property on one object is not this
class — assigning `user.name` is doing its job. The defining property is
that the write escapes the target object and mutates the ancestor, so
the blast radius is every object in the runtime, not the one in hand.

## The anatomy that matters on an engagement

The class lives in one recurring code shape — a function that walks a
nested key path and assigns into a destination:

    attacker input (query/body/fragment/web-message/merged config)
        -> parser produces a nested key path (__proto__ / constructor / prototype)
        -> recursive merge / clone / set-by-path / deep-extend
        -> assignment that resolves __proto__ to the shared prototype
        -> [pollution established: the ancestor now carries the property]
        ... later, unrelated code ...
        -> gadget reads an inherited property it assumed was unset/trusted
        -> sink turns that value into XSS / RCE / logic change / DoS

Three structural properties produce most findings:

- **The writer and the reader are different code, often different
  requests.** The merge that pollutes and the gadget that reads are
  decoupled: pollution persists, and the payoff arrives in a code path
  the attacker never called directly. Server-side, the pollution
  outlives the request and persists for the lifetime of the process —
  one request poisons the next user's.
- **The keys that matter address the prototype, not a value.** Ordinary
  key-sanitization misses because the dangerous keys look like property
  names. A blocklist that strips `__proto__` once is defeated by
  `constructor.prototype` (the equivalent accessor) or by nesting that
  survives a single strip; dot-notation and bracket-notation parsers
  disagree about which is which.
- **A gadget is a property-read that trusts absence.** Any code reading
  `options.x` where `x` is normally undefined, falling back to a default
  or branching on truthiness, is a candidate gadget — the attacker
  supplies the "default" by polluting the prototype. This is why the
  gadget usually lives in a third-party library, not the merge function,
  and why the same pollution reaches wildly different sinks across apps.

## Where you'll meet it

- **Recursive merge / deep-extend / deep-clone utilities** — the beating
  heart of the class. `merge`, `extend(true, …)`, `defaultsDeep`,
  `mergeWith`, `set`-by-path, any "assign nested config over defaults"
  helper. Custom-coded merges written to combine user settings with
  server defaults are the richest custom surface.
- **Query-string and body parsers that build nested objects** — a
  parser that turns `a[b][c]=1` into `{a:{b:{c:1}}}` turns
  `__proto__[x]=1` into a pollution write. Form bodies, JSON bodies, and
  URL query/fragment all feed this.
- **Configuration and options assembly** — feature flags, render
  options, request options, sanitizer configuration: anywhere a
  user-influenced object is spread or merged into an options bag that
  some library later reads property-by-property.
- **Client-side state from the URL and web messages** — SPA routers and
  analytics that reflect `location.hash`/`search` into an object, and
  `postMessage` handlers that merge the message `data`. These reach DOM
  XSS gadgets without a server round-trip.
- **Object mappers and document stores** — code that hydrates an object
  graph from attacker-supplied JSON (import features, bulk edit, saved
  views) through a recursive assigner.
- **Products whose dependency is the gadget** — when the app ships a
  known-vulnerable version of a merge/extend library, the class arrives
  as a named CVE with a version gate: jQuery's `extend` (CVE-2019-11358,
  fixed 3.4.0) and lodash's `defaultsDeep`/`merge` family
  (CVE-2019-10744, fixed 4.17.12) are the historical archetypes, and
  prototype-pollution-to-RCE in server products (Kibana's Timelion being
  the textbook case) shows the full chain. Fingerprint the dependency
  before testing the class generically — the known-CVE path is faster
  and already report-grade.

## Five framework-mind facts that change testing

- **`JSON.parse` does not pollute by itself.** It keeps `__proto__` as
  an *own* property on the produced object rather than setting the
  prototype — `JSON.parse('{"__proto__":{}}')` gives you an object with
  an own `__proto__` key, pollution does not occur until a *later*
  recursive copy assigns that key through normal property access. The
  vulnerable step is the merge, not the parse.
- **Server-side pollution is persistent and DoS-adjacent.** There is no
  page refresh to reset it; it lives for the whole Node process, and
  polluting a real property (one the framework actually reads) routinely
  breaks the application or takes the server down. This is why black-box
  server-side detection uses *non-destructive* property probes, not
  arbitrary keys.
- **Node ships gadgets in its own standard library.** `child_process`
  argument normalization reads inherited properties, so a polluted
  prototype can inject `NODE_OPTIONS`, `shell`, `execArgv`, `env`, or
  `input` into a spawn the app makes for unrelated reasons — turning
  pollution into code execution with no app-level gadget at all. These
  gadgets are version-fragile; the Node release matters.
- **Null-prototype objects and `Map` are structurally immune.** An
  object made with `Object.create(null)` (or `{__proto__:null}`) has no
  prototype chain to pollute, and a `Map` is documented as safe for
  user-provided keys. Their presence in a merge target tells you that
  path is a dead end; their absence tells you the opposite.
- **The class is not JavaScript-only.** Python has the same shape —
  "class pollution" — where a recursive `setattr` merge reaches
  `__class__`, `__init__`, and `__globals__`, mutating other classes,
  functions, and modules. The mental model transfers; the accessor keys
  and gadget catalog are ecosystem-specific.

## Where to go next

The full hunting method — locating the merge/set surface, confirming
pollution by reflected property, client-side console check, or
non-destructive server-side probe, hunting gadgets toward DOM XSS and
child-process RCE, the key-sanitization bypass classes, and a report
chain that keeps the pollution separate from each gadget-dependent
consequence — is in [[prototype-pollution-bug-bounty|prototype pollution methodology]].
