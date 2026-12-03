---
name: "ecapture"
categories:
  - sniffer
version: "git (2026-11-07)"
homepage: "https://github.com/gojue/ecapture"
origin: "kitploit"
recipe: "upstream"
packaged-by: [aur, nixpkgs]
build-system: go
meta-checked: "2026-11-09"
github-repo: "gojue/ecapture"
github-stars: 15530
github-pushed: "2026-11-08"
github-archived: false
github-match: "exact"
gh-checked: "2026-11-09"
github-commits-year: 169
gh-activity-checked: "2026-11-09"
worth: 8.8
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
license: see repository
github-issues: 3
last-refresh: "2026-12-03"
---

# ecapture

> Captures SSL/TLS plaintext in the process with eBPF uprobe hooks — no MITM proxy, no CA certificate.

## What it's for

eCapture (gojue, formerly published under the ehids organization) uses eBPF to capture the plaintext of encrypted connections from inside the processes that create it. Instead of interposing a proxy or planting a trusted CA, it attaches uprobes to the crypto libraries — OpenSSL/LibreSSL/BoringSSL, GnuTLS, NSS/NSPR — and to Go programs' TLS stacks, and reports the plaintext bytes each process reads and writes, tagged with PID, command and file descriptor. The same mechanism powers audit modules that record bash/zsh command lines and MySQL/PostgreSQL queries on the host. It runs on Linux (x86_64 kernel 4.18+, aarch64 5.5+, LoongArch64 6.6+) and Android, needs root or specific capabilities, and does not support Windows or macOS. TLS output comes in three modes: live text, a keylog of TLS master secrets for Wireshark, and a pcapng with embedded decryption secrets.

## Typical use cases

### Capture TLS plaintext live

See what an OpenSSL-linked process actually sends and receives.

```
sudo ecapture tls
```

Outcome: eCapture locates the system OpenSSL library, attaches its hooks, and prints plaintext reads and writes as they happen — each event timestamped with PID/TID, command name and FD, followed by the payload (e.g. `GET / HTTP/1.1` from a curl request).

### Export TLS keys for Wireshark

Decrypt a packet capture taken independently.

```
sudo ecapture tls -m keylog --keylogfile=openssl_keylog.log
```

Outcome: TLS master secrets are appended to `openssl_keylog.log` in NSS key-log format; capture traffic with tcpdump in parallel and Wireshark (or live `tshark -o tls.keylog_file:openssl_keylog.log`) decrypts those sessions with no proxy in the path.

### Record a decryptable pcapng

Keep both packets and secrets in one file.

```
sudo ecapture tls -m pcap -i eth0 --pcapfile=ecapture.pcapng tcp port 443
```

Outcome: encrypted packets and the TLS secrets needed to decrypt them are written together to `ecapture.pcapng` (filtered by the trailing pcap expression); Wireshark opens it and decrypts the captured sessions using the embedded secrets.

### Capture TLS inside a Go binary

Hook statically-linked Go TLS rather than a shared library.

```
sudo ecapture gotls --elfpath=/path/to/go-client --hex
```

Outcome: eCapture attaches to the Go program at the given path; once the program runs, its HTTPS/TLS plaintext is reported (hex-encoded with `--hex`), giving visibility into Go services that no library-level hook can reach.

### Audit shell commands on a host

Record what operators type, from the shell process itself.

```
sudo ecapture bash
```

Outcome: bash (module `zsh` for zsh) command lines are captured as they are executed and logged with process attribution — host-security monitoring without touching shell history files, which users can edit.

### Audit database queries

Watch SQL reaching MySQL or PostgreSQL.

```
sudo ecapture mysqld
```

Outcome: SQL queries sent to MySQL 5.6/5.7/8.0 or MariaDB are captured and printed with the issuing process (module `postgres` covers PostgreSQL 10+), providing query-level auditing without server-side logging or credentials.

*No corpus evidence — derived from upstream documentation.*

## Bug bounty workflow with ecapture

The single most important fact about ecapture on a program is positional: **it is a host-side tool that runs on a device *you* control, not against the target.** It attaches eBPF uprobes to the crypto library inside a process on your own test phone, emulator, or VM and reads the plaintext out of that library's buffers before encryption / after decryption. It never opens a socket to the target server. That gives it one capability nothing in the `gau | httpx | nuclei` chain has, and it shapes the whole workflow:

1. **It defeats TLS certificate pinning with no proxy and no CA.** A mobile app or thick client that rejects Burp's CA and refuses to honour `HTTP_PROXY` is exactly where MITM recon dies — and exactly where ecapture shines, because it hooks OpenSSL / BoringSSL / GnuTLS / NSPR / Go's TLS stack *directly*. The plaintext it recovers is the app's real API traffic: undocumented endpoints, bundled API keys, auth tokens, request/response shapes that the public web app never exposes. This under-tested surface is the payout.
2. **Everything it reveals is your own session on your own device.** The capture itself generates zero traffic to the program. Scope and rate discipline attach at the moment you *replay* a discovered request against the live server — that, not the capture, is where you touch the target.
3. **It is bounded by the capture host, not the target.** It needs root (or the minimum Linux capabilities for eBPF) and a supported kernel (x86_64 4.18+, aarch64 5.5+, loong64 6.6+; Android x86_64/aarch64 at the same minimums). It runs where the client runs, so you need a rooted Android device/emulator or a VM running the in-scope binary.

### Phase 0 — Scope the capture environment before you run it

Confirm the program's policy allows mobile/thick-client and API testing, and that you are using **your own test account on a device you own**. Then identify the TLS backend the target uses, because that picks the module:

- Native Android app, OkHttp/Conscrypt or a bundled `libssl.so` → `tls` (point `--libssl` at the app's library if it ships its own BoringSSL).
- Flutter app → BoringSSL inside `libflutter.so`; target that path with `tls --libssl`.
- Go binary / CLI client (statically linked, ignores proxy env) → `gotls` with `--elfpath`.
- Firefox / NSS-based client → `nspr` (alias `nss`); GnuTLS client → `gnutls`.

```bash
# confirm the build and which modules exist (Linux ships eight; Android ships tls, gotls, bash)
ecapture --help
ecapture tls --help          # or: ecapture help tls
```

### Phase 1 — Broad passive capture

Start ecapture in pcapng mode so packets *and* their decryption secrets land in one replayable file, then drive the app through every flow (login, browse, search, checkout, profile edit). `tls`, `gotls`, and `gnutls` default to the `pcapng` text source, so a bare `tls` already decrypts; pcapng mode persists it:

```bash
# capture everything on the device's interface, secrets embedded for later decryption
sudo ecapture tls -m pcap -i wlan0 --pcapfile=app.pcapng 'tcp port 443'
#   -> app.pcapng: encrypted packets + TLS secrets in one file. -i is your capture
#      interface (wlan0 on an Android handset, eth0 on a VM). The trailing
#      'tcp port 443' is a pcap filter expression, same grammar as tcpdump.
```

For a quick look without a file, `sudo ecapture tls` streams plaintext reads/writes to stdout tagged with PID/command/FD. For a Go client:

```bash
sudo ecapture gotls -m text --text-source=pcapng --elfpath=/path/to/go-client -i eth0 \
     --pcapfile=/tmp/raw.pcapng 'tcp port 443'
#   -> gotls requires --elfpath to locate the statically-linked binary; no library
#      hook can reach Go's in-tree TLS.
```

### Phase 2 — Normalize into an endpoint inventory, scope-filter, deduplicate

Open `app.pcapng` in Wireshark — the embedded secrets auto-decrypt the sessions, no keylog config needed. For a scriptable inventory, extract HTTP requests with `tshark` and collapse to a scoped URL list:

```bash
# turn captured requests into a unique https URL list
tshark -r app.pcapng -Y http.request \
  -T fields -e http.host -e http.request.uri \
  | awk 'NF==2 {print "https://" $1 $2}' | sort -u > app-endpoints.txt

# keep only in-scope hosts before anything else touches the server
grep -E '://([a-z0-9.-]+\.)?example\.com(/|:|$)' app-endpoints.txt > scoped.txt

# collapse URLs that differ only by parameter values
uro -i scoped.txt -o deduped.txt
```

A keylog capture is the alternative when you already have a separate packet trace: `sudo ecapture tls -m keylog --keylogfile=keys.log`, then `tshark -o tls.keylog_file:keys.log -r your.pcap`.

### Phase 3 — Triage by value (still no requests to the target)

Unlike an archive scraper, ecapture gives you full plaintext requests *including headers and bodies* — so the secrets and injection surface are right there:

```bash
# (a) credentials and tokens the app ships or sends
tshark -r app.pcapng -Y http.request -T fields -e http.authorization \
  -e http.request.full_uri | grep -iE 'bearer|api[_-]?key|token|secret|authorization'

# (b) hidden / internal / admin API routes the public web app never links
grep -iE '/(api/v[0-9]+|internal|admin|debug|graphql|actuator|mobile|_internal)' deduped.txt

# (c) object-id parameters — the BOLA/IDOR surface on mobile-only endpoints
grep -iE '[?/&](id|uid|user[_-]?id|account|order|doc|file)=?[0-9a-f]' deduped.txt

# (d) parameter mining for injection classes
gf xss  < deduped.txt > gf-xss.txt
gf ssrf < deduped.txt > gf-ssrf.txt
gf idor < deduped.txt > gf-idor.txt
```

Point (a) is the recurring money: mobile apps routinely embed a static API key or a long-lived bearer token in headers. Treat any such value as sensitive — do not paste it into third-party decoders, validate it only against the in-scope target, and report it as information disclosure if it is live.

### Phase 4 — First contact: replay a discovered request at low volume

Now, and only now, you touch the target server. Take one captured request — your own authenticated call — as the template and replay it through Burp or curl against the in-scope API, keeping the rate program-polite. This is the boundary where all scope and rate discipline begins.

### Phase 5 — Targeted active testing on the revealed surface

The endpoints ecapture surfaced are the point: a mobile-only API that no web crawler reached. Hunt the API bug classes on it — swap object IDs for BOLA/IDOR across two of your own accounts, probe broken auth and mass assignment, and run injection candidates — at low concurrency against only the scoped, live subset:

```bash
# liveness-check the scoped endpoints before scanning, program-polite rate
httpx -l deduped.txt -silent -rl 10 -mc 200,201,204,301,302,401,403 -o live.txt

# BOLA/IDOR: replay a captured object request with account B's token at account A's id
#   (manual in Burp Repeater — one request at a time, your own two test accounts)
```

### Phase 6 — Diff captures across versions and flows

A capture is a snapshot of the client's behaviour. Capture the app at version N and version N+1 (or the same version logged in as a low-priv vs a high-priv account), extract each endpoint set, and diff — new rows are freshly-shipped or privilege-gated routes, the least-reviewed code:

```bash
comm -13 <(sort -u endpoints-v1.txt) <(sort -u endpoints-v2.txt) > new-in-v2.txt
```

## Where the money is with ecapture

ecapture's job is to expose the thick-client / mobile API surface that proxy-based recon cannot reach; the payouts come from testing that surface. Priorities, with the ecapture feature that reaches each class and the realistic dupe risk (pinning deters most hunters, so this surface is comparatively fresh — your edge is getting past pinning at all and then doing disciplined API testing):

| Priority | Finding class | ecapture feature that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Hardcoded API keys / long-lived tokens in app requests | plaintext headers/bodies via `tls`/`gotls` | High–Critical | Low–Medium — pinning deters many hunters |
| 2 | BOLA/IDOR on mobile-only object endpoints | endpoint inventory (Phase 2/3) | High | Low–Medium |
| 3 | Hidden/undocumented API routes (internal, admin, `/api/v*`) | decrypted request URIs | Medium–High | Low |
| 4 | Broken auth / weak or guessable tokens in transit | captured `Authorization` headers | High | Medium |
| 5 | Mass assignment / excessive-data exposure in API responses | decrypted response bodies | Medium–High | Medium |
| 6 | GraphQL hidden mutations / introspection surface | captured GraphQL requests | Medium–High | Medium |
| 7 | Injection via mobile-only parameters (XSS/SSRF/SQLi) | param mining over captured URLs | Medium–High | Medium |
| 8 | Secrets in DB query / shell audit (host-security context) | `mysqld`/`postgres`/`bash` modules | Varies | — |

The best risk/reward lives in rows #1–#3: they exist *because* the app pins and most hunters walk away at the Burp-CA rejection. ecapture's library-level hook has no Frida script to maintain and survives app updates that break Frida pinning bypasses, so the mobile API surface it opens is consistently under-tested.

## Command recipes

Each block pairs a command with what you should see. Flags are verified against the ecapture v2.12.0 README and docs (`ecapture.cc`); v2.12.0 retired several older flags, so prefer `ecapture tls --help` over stale guides.

```bash
# Live plaintext to stdout — fastest smoke test that the hook is working
sudo ecapture tls
#   -> each OpenSSL/BoringSSL read/write printed with PID/TID, command, FD, payload.
#      Default text source is pcapng; add --text-source=hook to read straight from
#      the SSL_read/SSL_write hook instead.
```

```bash
# Decryptable pcapng — packets + secrets in one file for Wireshark/tshark
sudo ecapture tls -m pcap -i eth0 --pcapfile=app.pcapng 'tcp port 443'
#   -> -m pcap is an alias of -m pcapng. The trailing arg is a tcpdump-style pcap
#      filter. --pcapfile names the output (no default file; required in this mode).
```

```bash
# NSS keylog for an independent packet capture
sudo ecapture tls -m keylog --keylogfile=keys.log
#   -> -m keylog (alias -m key) appends TLS master secrets in NSS key-log format.
#      Decrypt a separate trace with: tshark -o tls.keylog_file:keys.log -r trace.pcap
```

```bash
# Target an app-bundled or statically-linked TLS library
sudo ecapture tls --libssl=/data/app/com.example/lib/arm64/libssl.so
#   -> --libssl points the OpenSSL/BoringSSL hook at a specific library (or a
#      statically-linked program), instead of the auto-located system libssl.
```

```bash
# Go binary — the only way to see Go's in-tree TLS plaintext
sudo ecapture gotls --elfpath=/path/to/go-client
#   -> gotls REQUIRES --elfpath to identify the target binary. Add
#      -m text --text-source=pcapng -i eth0 --pcapfile=/tmp/raw.pcapng for a trace.
```

```bash
# Other crypto backends
sudo ecapture gnutls          # GnuTLS clients, no CA needed
sudo ecapture nspr            # NSS/NSPR (alias: nss) — Firefox and NSS-linked apps
#   -> same plaintext-capture model, different library family.
```

```bash
# Richer text output when streaming live (v2.12.0 text options)
sudo ecapture tls -m text --text-http-events --text-max-decoded-body=4096 \
     --text-tls-upgrade=connect
#   -> --text-http-events surfaces parsed HTTP events; --text-max-decoded-body caps
#      decoded body bytes; --text-tls-upgrade handles STARTTLS/CONNECT upgrades
#      (smtp|imap|pop3|ldap|postgres|mysql|connect|https-connect).
```

```bash
# Host-security audit modules (query/command visibility, not TLS)
sudo ecapture mysqld          # MySQL 5.6/7/8 & MariaDB queries  (postgres: PG 10+)
sudo ecapture bash            # bash command lines (zsh: the zsh module)
#   -> process-attributed audit without server-side logging or editable shell history.
```

## Pitfalls, noise and scope discipline

ecapture doesn't touch the target, but it is the front of a chain that will, and it handles live secrets — the failure modes are about environment, authorization, and sensitive data:

- **Capturing on a device or account you don't own.** The whole model assumes *your* test device and *your* test account. Capturing another user's traffic, or running on a device you were not authorized to instrument, is out of scope regardless of how passive the hook is. Rooted device/emulator + your own account, always.
- **Treating captured endpoints as findings.** A URL seen in the app's traffic proves the client *called* it; it does not prove a bug. Scope-filter it, confirm it live against the in-scope server, and build a proper PoC before reporting — raw capture output is a lead, not a finding.
- **Mishandling the plaintext.** Captures contain your session tokens and, on a production target, potentially real PII. Do not upload `app.pcapng`/`keys.log` to online pcap analyzers or third-party "decode this" services — that is itself a disclosure. Redact tokens in reports and store captures as sensitive.
- **Wrong backend, empty capture.** Hooking the system `libssl` sees nothing when the app bundles its own BoringSSL (common on Android/Flutter) or is a Go binary. Point `--libssl` at the app's library, or use `gotls`/`gnutls`/`nspr` to match the actual TLS stack.
- **Kernel / privilege mismatch.** eBPF uprobes need root or the specific capabilities and a supported kernel (x86_64 4.18+, aarch64 5.5+, loong64 6.6+); no Windows or macOS. An old emulator kernel simply won't load the probes — check the minimum-privileges guidance before blaming the target.
- **Flag churn across versions.** v2.12.0 removed `--eventaddr`, `--logaddr`/`-l`, `--listen`, `--ecaptureq` and others in favour of `--output`, `--stream-listen`, and `--config-listen`. Older blog recipes will error on current builds — verify with `ecapture <module> --help`.
- **Firehose terminal in text mode.** A chatty app floods live text output; capture to pcapng and analyse offline instead of trying to read it scroll past.
- **Rate/scope discipline at replay.** The discipline that matters is downstream: when you replay or fuzz a discovered endpoint, cap the rate and stay inside the program's stated scope — the capture's passivity does not license a fast scan of the surface it revealed.

## Reporting evidence

The finding is almost never "ecapture output" — it is the validated API bug ecapture led you to, plus a trail that pre-empts the obvious triager questions about method and pinning:

- **The method, stated plainly:** eBPF in-process TLS capture on your own test device/account — no traffic was sent to the target server during capture, and TLS pinning was bypassed locally, not on the server. This heads off "how did you get past pinning" and "how much traffic did you send."
- **The captured request/response** (redacted) that revealed the endpoint, with the exact ecapture module and command used, so a triager can reproduce the discovery on their own device.
- **Live confirmation:** a Burp/curl request–response pair showing the endpoint responds on the in-scope server with your own account — the evidence that turns a captured call into a reproducible finding.
- **For BOLA/IDOR:** two of your own accounts, with the cross-account access shown request-by-request.
- **For leaked secrets/keys:** proof the value is live via one minimal authenticated call, the secret redacted in the report body, and where in the app's traffic it appeared.
- **Scope statement:** device and account ownership, in-scope hosts only, and that all active probing stayed within the program's rate and scope. Do not attach raw `app.pcapng`/`keys.log` — extract and redact the single relevant exchange.

## References

- eCapture (gojue/ecapture) — repository and README — https://github.com/gojue/ecapture
- eCapture README (raw) — modules, `tls`/`gotls` flags, platforms — https://raw.githubusercontent.com/gojue/ecapture/master/README.md
- eCapture releases — v2.12.0 and the v2.12.0 flag changes — https://github.com/gojue/ecapture/releases
- eCapture documentation site — module reference and examples — https://ecapture.cc/
- eCapture minimum-privileges guidance (`docs/minimum-privileges.md`) — https://github.com/gojue/ecapture/blob/master/docs/minimum-privileges.md
- Wireshark — TLS decryption with an NSS key-log file — https://wiki.wireshark.org/TLS
- tshark — extracting fields from a capture — https://www.wireshark.org/docs/man-pages/tshark.html
- OWASP MASTG — mobile app network interception / pinning context — https://mas.owasp.org/MASTG/
- gf (tomnomnom) — parameter mining — https://github.com/tomnomnom/gf
- uro — URL deduplication/normalization — https://github.com/s0md3v/uro
- httpx (ProjectDiscovery) — liveness/probe with rate limiting — https://github.com/projectdiscovery/httpx

*Research supplement added 2026-12-03, grounded in the gojue/ecapture repository, README, release notes (v2.12.0), and the ecapture.cc documentation site (model: claude-opus-4-8).*
