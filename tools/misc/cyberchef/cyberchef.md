---
name: "cyberchef"
categories:
  - misc
version: "10.4.0-0parrot1"
homepage: "https://github.com/gchq/CyberChef"
origin: "parrot"
recipe: "parrot-repo"
packaged-by: [parrot, nixpkgs]
build-system: scripts
meta-checked: "2026-11-09"
github-repo: "gchq/CyberChef"
github-stars: 36337
github-pushed: "2026-11-07"
github-archived: false
github-issues: 591
github-match: "exact"
gh-checked: "2026-11-07"
worth: 9.0
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 361
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# cyberchef

> Browser-based "cyber swiss army knife": chain encode/decode, encrypt, hash, compress and parse operations on any data without writing code.

## What it's for

CyberChef (GCHQ) is a web application for analysing and transforming data: drag
operations — simple encodings like Base64, hex and URL encoding, encryption like
XOR/AES/DES, hashing, compression, hexdumps, IPv6 and X.509 parsing — into a
recipe, paste input, and read the output. Recipes run entirely in the browser,
stack arbitrarily, and every intermediate result is visible, which makes it the
standard scratchpad for decoding blobs found in cookies, tokens, configs and
traffic captures. It also runs locally so no data ever leaves the host, and a
recipe can be packed into a URL that reproduces the whole setup when shared. It
performs no scanning and talks to no services — it operates only on the data you
give it.

## Typical use cases

### Run a private local instance

Keep sensitive data off the public hosted instance.

```
docker run -it -p 8080:8080 ghcr.io/gchq/cyberchef:latest
```

Outcome: serves CyberChef on http://localhost:8080 for use in a browser; all
parsing and transformation still happen client-side, so payloads never leave the
host.

### Decode a base64 blob and keep chaining

Peel layered encodings with stacked operations.

```
https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B%2F%3D',true,false)&input=aGVsbG8gd29ybGQ
```

Outcome: opens the app with From Base64 loaded and the input decoded in the
Output pane; click further operations (to hexdump, gunzip, decode again) onto the
recipe to strip additional layers, watching each step's output.

### Decrypt data with a known XOR key

Combine base64 decoding with XOR using a key recovered from source or config.

```
https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B%2F%3D',true,false)XOR('secret','UTF8',false)
```

Outcome: the Output pane shows the payload XOR-decrypted with the key
`secret` (interpreted as UTF-8); readable text confirms the key, garbled output
means the key or scheme is wrong.

### Recover an unknown XOR key by brute force

Try every single-byte key when the key itself is unknown.

```
https://gchq.github.io/CyberChef/#recipe=XOR_Brute_Force(1,100,0,'Standard',false,true)
```

Outcome: lists each candidate key (key length 1, sampled against the first 100
bytes) beside its decoded output; the row containing readable plaintext or a
known magic header identifies the key.

### Encode a payload for injection

Prepare shellcode, URLs or headers with proper escaping.

```
https://gchq.github.io/CyberChef/#recipe=URL_Encode(true)
```

Outcome: output is the input URL-encoded with all special characters escaped
(set the argument false to encode only reserved characters) — ready to paste into
a query string or header where raw metacharacters would break the request.

### Share or reproduce a transformation as a link

Hand an exact recipe to a colleague or your future self.

```
https://gchq.github.io/CyberChef/#recipe=To_Base64('A-Za-z0-9%2B%2F%3D')&input=dXNlci5leGFtcGxl
```

Outcome: the URL fragment carries the recipe and (Base64-encoded) input; anyone
opening it lands in CyberChef with the same operations, arguments and input
loaded — the built-in link buttons generate these URLs for you.

## Bug bounty workflow with CyberChef

CyberChef is not a scanner, a crawler, or a collector — it never touches the
target and sends no network traffic. It is the **analysis bench** that sits in
the middle of a hunt: the place where an opaque blob your other tools surfaced
(a cookie, a token, a signed parameter, an encrypted response body, a firmware
string) gets turned into something you can read, understand and then *weaponise*
into a crafted request. Its value in a program is entirely downstream of other
recon; it earns money by (1) revealing what a value *is* so you know what to
attack, and (2) producing precisely-encoded payloads so your probe actually
lands. Two facts shape every use:

1. **Processing is client-side.** A local Docker/npm instance (or the hosted
   app once loaded) does all transformation in the browser — no data leaves the
   host. That is exactly why CyberChef is safe for program data *when run
   locally*. The one exception is the share-link: a `#recipe=…&input=…` URL
   embeds your input, so sharing or pasting that link elsewhere discloses it.
2. **It transforms, it does not validate.** CyberChef will happily decode a JWT
   or decrypt a blob, but "it decoded" is not a finding. The finding is what you
   *do* with the decoded structure against the in-scope target — forging a token,
   replaying a signed parameter, injecting a re-encoded payload — and that step
   is where all rate and scope discipline applies.

### Phase 0 — Decide where it runs, before you paste anything

The first decision is the data-handling one. For anything program-sensitive —
session cookies, auth tokens, response bodies, anything that could contain PII or
secrets — do **not** use the public `gchq.github.io` instance or any third-party
mirror. Stand up a local instance so the data never leaves your box:

```bash
docker run -it -p 8080:8080 ghcr.io/gchq/cyberchef:latest   # then browse http://localhost:8080
```

Pin a tag (`:v11.5.0`) rather than `:latest` for a reproducible bench. Public
hosted CyberChef is fine for throwaway, non-sensitive scratch work (decoding a
sample from a blog) — never for the target's actual secrets.

### Phase 1 — Collect the opaque values from your other tooling

CyberChef consumes what the rest of the kit produces. The inputs worth bringing
to the bench, in rough order of payout density:

- **Tokens and cookies** from Burp/httpx — session IDs, CSRF tokens, `state`
  params, anything base64/hex/url-shaped.
- **Signed or encrypted parameters** — `?data=`, `?sig=`, `?token=` values that
  look structured, especially ones gau/katana pulled from archives.
- **Blobs from responses** — error dumps, debug output, embedded base64, gzipped
  payloads, serialized objects.
- **Strings from binaries/firmware** — output of `strings`/REA that looks encoded
  or XOR'd.

### Phase 2 — Identify the encoding with Magic (don't guess)

Before hand-building a recipe, let CyberChef's **Magic** operation
("Automated encoding detection") tell you what the blob is. Magic walks a tree of
candidate operations and reports which chains produce plausible output, flagging
entropy and known patterns:

```
https://gchq.github.io/CyberChef/#recipe=Magic(3,false,false)&input=<base64-of-your-blob>
```

`Magic(3,…)` searches to depth 3. A readable row, a known magic header, or a
"Base64 → Gunzip" suggestion tells you the layering; low-entropy hints point at
XOR; high entropy that resists everything suggests real encryption (you now know
to go hunt the key). The 'magic' wand icon in the Output pane offers the same
one-click detection after any operation.

### Phase 3 — Triage by what the value turns out to be

Match the decoded structure to its attack class — all still offline:

- **JWT** (`eyJ…`): drop in **JWT Decode** to read header/claims. A `"alg":"none"`
  header, a weak `HS256` secret, or a `kid` path are the classic forgeries —
  CyberChef's **JWT Sign**/**JWT Verify** ops let you re-sign a tampered token
  with a guessed/weak secret for the actual test.
- **Serialized / structured** (Java `rO0`, PHP, protobuf, MessagePack): decode to
  confirm the format, which tells you whether deserialization abuse is on the
  table.
- **Encrypted with a recoverable key** (XOR, AES/DES where the key leaked into
  JS/config): decrypt to prove the scheme, then target the key-management flaw.
- **Just obfuscation** (base64/hex/url layered to look scary): peel it; often
  hides an IDOR-able raw object id or an SSRF-able internal URL.

### Phase 4 — Weaponise: build the crafted payload

This is CyberChef's second job — producing a value the target will accept. Encode
an injection payload to survive the transport (URL-encode metacharacters, base64
a parameter the app base64-decodes, re-gzip a body, re-sign a JWT). The recipe
you built to *decode* usually reverses to *encode*: swap `From Base64` → `To
Base64`, `JWT Decode` → `JWT Sign`. The output is what you paste into the live
request.

### Phase 5 — Send it (this is where discipline starts)

CyberChef's output goes into a single, deliberate request against the in-scope
target — curl, Burp Repeater, or a rate-limited httpx one-shot. CyberChef created
zero traffic; the probe you built with it is the only thing that touches the
program, so keep it to the stated scope and rate, and change one variable at a
time so the before/after is clean evidence.

### Phase 6 — Reuse recipes; diff two values

CyberChef has no snapshot/history feature, but two reuse patterns stand in:

- **Saved recipes** — the exact operation chain exports as JSON (`Save Recipe`)
  or as a share-link, so a working decode is repeatable across targets and
  pasteable into a report. The Node API (below) consumes the same recipe JSON for
  batch work.
- **The Diff operation** — paste two decoded values (two tokens, two config
  dumps, a before/after response) and CyberChef highlights exactly what changed.
  This is how you spot which byte of a signed cookie carries the user id, or what
  a server rotated between two sessions.

## Where the money is with CyberChef

CyberChef is an enabler; payouts come from the flaw the decode *exposes*. Ranked
by realistic reward, with the operation that reaches each class:

| Priority | Finding class | CyberChef feature that reaches it | Typical severity |
|---|---|---|---|
| 1 | JWT forgery (`alg:none`, weak HS256 secret, `kid` abuse) | JWT Decode → JWT Sign/Verify | High–Critical |
| 2 | Secrets recovered from encrypted/encoded blobs (keys, creds in configs/JS) | Magic, XOR, AES/DES Decrypt, From Base64/Hex | High–Critical |
| 3 | IDOR via decoded opaque object ids (base64/hex-wrapped primary keys) | From Base64/Hex, Magic, Diff | Medium–High |
| 4 | Injection that needed correct encoding to land (XSS/SQLi/SSRF through a decode layer) | URL/Base64/Unicode encode ops, re-encode on the way out | Medium–High |
| 5 | Deserialization / tampering of serialized parameters | format decode → re-encode | High |
| 6 | Signed-parameter tampering (price, role, redirect in a signed blob) | Magic → Diff → re-sign/re-encode | Medium–High |
| 7 | Data exposed in client-side obfuscation mistaken for encryption | From Base64, Magic | Low–Medium |

The best risk/reward is #1 and #6: JWT and signed-parameter work, because the
decode is trivial but most hunters stop at "here is the decoded token" — the
money is in the forge-and-replay that CyberChef's Sign/Verify/encode ops let you
actually demonstrate.

## Command recipes

CyberChef is primarily GUI/URL-driven; it also ships a Node.js library and a
REPL for scripting the same operations. All forms below are verified against the
upstream README and the Node-API wiki.

```bash
# Local, private instance — program data never leaves the host
docker run -it -p 8080:8080 ghcr.io/gchq/cyberchef:latest
#   -> serves the app at http://localhost:8080; all baking is client-side.
#      Pin a tag (ghcr.io/gchq/cyberchef:v11.5.0) for a reproducible bench.
```

```bash
# Build an instance from source (prerequisite: Node.js v24)
git clone https://github.com/gchq/CyberChef.git && cd CyberChef
npm install
npm start        # dev server with live reload at http://localhost:8080
```

```
# URL-fragment recipe: detect layered encoding automatically
https://gchq.github.io/CyberChef/#recipe=Magic(3,false,false)&input=<base64-input>
#   -> loads Magic (search depth 3). Supported fragment args: recipe, input
#      (Base64-encoded), theme. Use a LOCAL instance URL for sensitive data.
```

```
# URL-fragment recipe: peel Base64 then XOR-decrypt with a recovered key
https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B%2F%3D',true,false)XOR(%7B'option':'UTF8','string':'secret'%7D,'Standard',false)
#   -> From Base64 then XOR with UTF-8 key 'secret'. Readable output = right key.
```

```javascript
// Node.js library: scripted/batch baking (install: npm install --save cyberchef)
import chef from "cyberchef";

// bake() is async — always await it
const out = await chef.bake("I'll have the cod.", chef.toBase64);
console.log(out.toString());        // -> SSdsbCBoYXZlIHRoZSBjb2Qu

// chain operations as an array (ops by reference or by name)
await chef.bake("I'll have the cod", [chef.toBase64, "sha1"]);

// operations with arguments: {op, args} objects (args named or positional)
await chef.bake("data", [{ op: chef.toBase64, args: { alphabet: "A-Z" } }]);

// .value gives the raw result (e.g. ArrayBuffer); toString() the string form
```

```bash
# Interactive REPL for ad-hoc scripting of the same ops
npm run repl
#   -> a Node REPL with chef preloaded; useful for one-off decode/encode work
#      over a local checkout without the browser.
```

## Pitfalls, noise and scope discipline

CyberChef never touches the target, so it won't get you banned — but it handles
the program's most sensitive data and feeds the request that *can*. The failure
modes:

- **Pasting target secrets into the public hosted instance.** `gchq.github.io`
  (and every third-party mirror) is someone else's server loading someone else's
  JavaScript. Processing is client-side, but you are trusting that page not to be
  tampered with, and the share-link embeds your input. For real session tokens,
  cookies or response bodies, run a **local** instance (Phase 0) — never the
  public one.
- **Leaking input through a share-link.** The convenient `#recipe=…&input=…` URL
  carries your (Base64-encoded, not encrypted) input in the link. Dropping that
  URL into a ticket, chat or report discloses the payload. Share the *recipe*
  (operations only) when you want to hand over the method, not the data.
- **Treating "it decoded" as the finding.** Decoding a JWT or an opaque id is not
  a vulnerability — it is the setup. Reports that stop at "this token base64-
  decodes to…" get closed. The finding is the forge/replay/inject you then prove
  against the live, in-scope target.
- **Mishandling recovered credentials.** A key you decrypt out of a config or JS
  bundle is real. Do not test it through third-party "is this key valid" sites or
  online decoders — validate it only against the in-scope target, minimally, and
  redact it in the report.
- **Over-trusting Magic.** Automated detection is a hint, not ground truth. High-
  entropy data that Magic can't crack is usually genuinely encrypted, not a
  missing operation — chasing phantom layers wastes time. Low-confidence rows are
  guesses; confirm by eye (magic headers, readable structure).
- **Version/op drift.** The packaged distro build may lag upstream; an operation
  or argument shown in a blog may differ from your instance. Check the in-app
  operation list and argument tooltips rather than assuming a recipe string ports
  verbatim across versions.

## Reporting evidence

CyberChef is a method, so the report carries the *transformation chain* plus the
live proof it enabled — never a screenshot of the app as the finding:

- **The recipe, reproducibly.** Export the operation chain (Save Recipe JSON) or
  a recipe-only share-link so the triager can replay the exact decode/encode. Do
  **not** paste a share-link that embeds the sensitive input — give the recipe and
  describe the input separately.
- **The decoded structure**, redacted — e.g. the JWT header/claims showing
  `"alg":"none"` or the weak secret used, with the signing secret and any PII
  masked.
- **The crafted payload** CyberChef produced and the **live request/response**
  where it landed against the in-scope target — status, relevant headers, and the
  before/after that proves impact (the forged token accepted, the tampered signed
  param honoured, the injected value executed).
- **A Diff** where it clarifies the finding — the highlighted delta between the
  original and tampered value makes "I changed only the role claim" self-evident.
- **Scope/data-handling note:** state that CyberChef ran on a local instance,
  generated no target traffic, and that recovered secrets were validated only
  against the program's own scope — pre-empts both the traffic question and the
  data-handling one.

## References

- CyberChef (gchq/CyberChef) — official repository and README — https://github.com/gchq/CyberChef
- CyberChef README (raw) — features, Docker, URL fragment args, build — https://raw.githubusercontent.com/gchq/CyberChef/master/README.md
- CyberChef Node API wiki — `npm install --save cyberchef`, `chef.bake`, recipe arrays, Dish `.value`/`toString` — https://github.com/gchq/CyberChef/wiki/Node-API
- CyberChef Magic detection wiki — automatic encoding/encryption detection — https://github.com/gchq/CyberChef/wiki/Automatic-detection-of-encoded-data-using-CyberChef-Magic
- CyberChef npm package — https://www.npmjs.com/package/cyberchef
- CyberChef live hosted instance (non-sensitive scratch only) — https://gchq.github.io/CyberChef/

*Research supplement added 2026-12-03, grounded in the gchq/CyberChef repository, README, and Node-API wiki at https://github.com/gchq/CyberChef (model: claude-opus-4-8).*
