---
technology: "Squid"
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
family: network-services
evidence: "5 files (see ../internal coverage ledger)"
last-refresh: 2026-12-02
provenance: "mined from 5 evidence files + upstream-verified 2026-11-12: squid-cache.org wiki Features/CacheManager + CacheManager/Index (/squid-internal-mgr well-known path, Basic-auth password check against cachemgr_passwd with username ignored, cache_object:// scheme until Squid 6.5), squid-cache.org/Doc/config/cachemgr_passwd (syntax, action list, disable/none/all keywords), wiki SquidClientTool page (curl -u against the manager). Supplement (2026-11-13) rewritten from HackTricks (src/network-services-pentesting/3128-pentesting-squid.md), CC BY-NC 4.0, accessed 2026-11-13 (egress validation, metadata/IPv6/s_client pivoting, spose + mysquidscanner verified against their repositories, megamansec audit verified at source, extra manager actions). Enrichment 2026-12-02 (expanded to the FastAPI methodology standard): added the where-the-money-is triage table, per-phase decision points and evidence-capture notes, squid.conf INSECURE→HARDENED config pairs, noise/scope discipline, a current-year-weighted CVE quick table, a coverage-closeout falsifiable-claims section, and a References verification trail. Current-year advisories verified against primary/vendor sources: CVE-2026-47729 'Squidbleed' FTP-gateway heap over-read (Calif.io disclosure + Debian tracker, fixed 7.6), CVE-2026-61642 Transfer-Encoding smuggling (SUSE), CVE-2026-50012 / CVE-2026-33526 / CVE-2026-32748 (Squid squid-announce archives + RHSA-2026:8880), CVE-2025-62168 error-page credential disclosure (SQUID-2025:2 via openwall, NVD, Red Hat, Tenable; fixed 7.2), CVE-2025-59362 SNMP OID DoS (CCB), CVE-2025-54574 URN heap overflow RCE (SQUID-2025:1, Ubuntu tracker; fixed 6.4); cachemgr_passwd disable/none/all semantics re-verified against squid-cache.org config docs + cache_manager.cc source; older smuggling context CVE-2023-46846 / CVE-2023-49288 (Red Hat bugzilla)."
---

Companion page: [[squid|Squid overview]] — what the technology is and where you will meet it. Tool reference notes live in the separate tools vault; Appendix A names the relevant tools in prose.

# Squid Bug Bounty Methodology

**Scope:** attacking a Squid (or generic HTTP forward) proxy — enum through it, auth bypass, cache-manager abuse, WPAD/PAC discovery — and the SSRF-via-open-proxy pattern. **Out of scope:** reverse proxies and WAFs (web-platform units), attacker-side proxychains pivoting after a foothold (tooling, not target surface).

**Authorization:** presume written permission. Requests through a corporate proxy land on production internal systems; cache-manager admin actions (`shutdown`, `reconfigure`) are service-killing — never fire them. Rate-limit scanning through the proxy as you would direct scanning.

## Where the money is (triage priority)

A Squid finding is almost never "3128 is open" — it is what the proxy's position and leaks let you reach. Work this list top-down; the top four are where the payouts concentrate.

| Priority | Class | Typical Squid shape | Typical severity |
|---|---|---|---|
| 1 | Through-proxy pivot to internal services | Open or credentialed proxy reaches RFC1918, loopback, and internal vhosts; exploit what you find there | High–Critical |
| 2 | Cloud-metadata SSRF via the proxy | ACL does not exclude `169.254.169.254`/link-local → the proxy host's instance-role credentials | Critical |
| 3 | Proxy credential capture and reuse | `squid.conf`/passwd-DB leak, or error-page credential disclosure (CVE-2025-62168) → enterprise-reused creds | High |
| 4 | Cache-manager inventory disclosure | `/squid-internal-mgr/{fqdncache,server_list,config}` reachable → internal topology map | Medium–High |
| 5 | WPAD/PAC exposure | proxy serves `wpad.dat` → every domain browser re-pointable at attacker infrastructure | High |
| 6 | Authenticated-client memory disclosure | Squidbleed (CVE-2026-47729) — a permitted client reads other users' cleartext requests/tokens | Medium–High |
| 7 | Request smuggling / cache poisoning | lenient chunked/Transfer-Encoding decoding (CVE-2026-61642, CVE-2023-46846) on a stale/edge tier | High |
| 8 | Proxy-as-target RCE / DoS | URN heap overflow (CVE-2025-54574), ICP/SNMP/cache-digest DoS on an unpatched build | Critical / Medium |
| 9 | Loopback/localhost ACL trust bypass | `http_access allow localhost` + a chained loopback hop skips client auth | Medium–High |

Phases 1–2 establish state and credentials; Phase 3 is the pivot where most payouts live; Phases 4–5 and the Supplement round out inventory, SSRF, and the proxy-as-target class. Work them in order on a fresh target.

## Decision tree (one screen)

1. 3128 open, service banner `http-proxy`/`squid-http` → Phase 1 (state test).
2. Open, no auth → Phase 3 (through-proxy enumeration) immediately.
3. 407 auth required → Phase 2 (credential acquisition) → Phase 3.
4. Any `squid.conf` read (backup/rsync/git) → Phase 2 creds + Phase 4 (cache manager with `cachemgr_passwd`).
5. Internal host found through proxy → exploit it there (its own unit); come back only for more inventory.

## Phase 1 — Fingerprinting the proxy's state

```bash
nmap -sC -sV example.com          # 3128/tcp open http-proxy Squid http proxy 4.11; X-Squid headers
curl --proxy http://example.com:3128 http://example.com/     # self-fetch: open? error flavor?
```

Read the response as one of four states: **open** (forwards anywhere) → Phase 3; **403 Access Denied** (ACL blocks the destination) → map which destinations the ACL *allows*; **Invalid URL** (destination class refused, e.g. localhost) → note it, but chained-loopback may still work (observed); **407 Proxy Authentication Required** → Phase 2. Error pages carry `X-Squid-Error`, the `squid/N.M` version, and the generating host's FQDN — record it as the first internal hostname (observed: an internal `srv01.<domain>` style FQDN from the error footer).

**Decision point — version banner → CVE track.** The `squid/N.M` string in the error footer and `Via: 1.1 host (squid/N.M)` header is the single most useful recon fact: it gates the whole CVE quick table below. A build below 6.4 is a URN-overflow RCE candidate (CVE-2025-54574); below 7.2 leaks credentials in error output (CVE-2025-62168); below 7.6 is a Squidbleed and Transfer-Encoding-smuggling candidate. Pin the exact build before deciding whether the proxy is only a pivot or also a target.

*Evidence to capture:* the raw `curl -i` response (status line + `X-Squid-Error` + `Via`/`X-Cache` + the generating FQDN) and the nmap service line, verbatim. The four-way state (open / 403 / Invalid URL / 407) is the finding's first fact — quote it, do not paraphrase it.

## Phase 2 — Credential acquisition (proxy auth is a password like any other)

Observed sources, in hit order:

- **The Squid user database / config store itself**, reached by another bug: one chain mounted a GlusterFS volume holding the proxy's DB — the `passwd` table (readable via MariaDB or plain `strings` on the file) yielded `user:password` for the proxy; same box kept using `curl --proxy http://user:pass@...:3128` afterwards.
- **`squid.conf` in backups or config repos**: one observed chain decrypted an rsync backup module containing `squid.conf` with an `acl ... intranet.example.com` rule (internal hostname inventory) and inline credentials.
- **Credential reuse from other hosts** in the environment.

Using them: `curl --proxy http://user:pass@example.com:3128 http://target/` — **URL-encode password specials** (`<` `>` `^` `#` `%`) or the userinfo parses wrong (one observed gobuster run needed exactly this); alternatively send `Proxy-Authorization: Basic <b64>` per request. Auth scheme is whatever `auth_param` configured (Basic/Digest/Negotiate — Negotiate implies Kerberos, which means the proxy account is a domain principal worth attacking via the kerberos unit's surface).

**Error-page credential disclosure (current technique, no config leak required).** On Squid before 7.2, `Proxy-Authorization`/`Authorization` credentials are *not redacted from error output* (CVE-2025-62168, SQUID-2025:2, fixed 7.2): a request that errors can echo the client's credentials back into the error page, and in a backend-load-balancing deployment the *internal application* credentials and tokens Squid forwards upstream leak the same way. Tenable's analysis notes this does not require HTTP auth to be configured on the proxy at all. Probe by driving one authenticated request to a reliably-erroring destination and reading the response body for the `Basic <b64>` / token echo:

```bash
curl -i --proxy http://user:pass@example.com:3128 http://no-such-host.invalid/   # force an error, read body
```

*Evidence to capture:* the error response body with the leaked credential bytes highlighted, plus the `squid/N.M` banner proving a pre-7.2 build. Redact the credential value in the report to the minimum needed to prove the echo; do not reuse any *third-party* credential you harvest this way beyond demonstrating the leak.

## Phase 3 — Through-proxy enumeration (the pivot)

Enumerate as if the proxy were your network position:

```bash
# vhosts: resolve internal names via the proxy's DNS behavior + the box's own services
curl --proxy http://example.com:3128 http://127.0.0.1/            # loopback webapps (observed: default nginx page)
curl --proxy http://example.com:3128 http://intranet.example.com/ # internal vhost named in squid.conf/ACLs
# port/host sweep through the proxy
wfuzz/ffuf via the proxy; or a Go/port-scan tool built for it (squidscan used with proxyURL set, observed)
```

Observed patterns: **hostname-suffix ↔ IP-octet mapping** — when load-balanced backends are named `intranet-host2`, `intranet-host3`, guess the missing host1 at the matching last octet and probe it (one chain found a host "removed for security maintenance" exactly this way); **response-header inventory** — custom `Intranet-Host:` headers name the serving backend per request (observed); **WPAD through the proxy** — the proxy is allowed to fetch `http://wpad.<domain>/wpad.dat` even when other destinations are denied (observed: the PAC file enumerated the proxy fleet); **chained proxies** — if `127.0.0.1:3128` is fetchable through the external proxy, chain onward (`http_access allow localhost` defaults make the loopback hop unauthenticated — observed) and note each hop's version banner.

Interactive testing through the proxy: browser + Burp with **Project Options → Upstream Proxy Servers** pointing at the squid (observed), or proxychains with a dynamic chain listing each hop. Post-exploitation of an internal webapp (SQLi, XPath injection per its own unit) proceeds normally — the proxy only changes your source address.

**Decision point — does a reached internal host warrant leaving this unit?** The moment a probe returns an internal body (a loopback webapp, an RFC1918 admin panel), you have crossed from "proxy finding" into "that host's own unit." Finish the *inventory* sweep through the proxy first (every destination class, every named vhost, every adjacent `:3128`), then hand each live host to its own methodology — come back to Squid only for more inventory. This keeps the proxy finding (a segmentation failure) distinct from the downstream findings it unlocks, which matters for severity and for de-duplication in the report.

*Evidence to capture:* one request/response pair per reached destination class (loopback, RFC1918, named vhost), showing the internal body returned *through* the proxy, with the `Via:`/`X-Cache:` header that proves Squid relayed it. A list of reachable destinations beats a single screenshot: the destination *classes* (loopback, RFC1918, specific vhosts) are the segmentation-failure finding.

## Phase 4 — Cache manager abuse (inventory oracle)

The manager is plain HTTP on the proxy port at `/squid-internal-mgr/<action>`, Basic auth where the password is checked against `squid.conf`'s `cachemgr_passwd <password> <action>...` and **the username is ignored** (upstream wiki; older squids also spoke `cache_object://`, removed in 6.5):

```bash
curl -u x:「cachemgr-password」 --proxy off \
  http://example.com:3128/squid-internal-mgr/menu        # list available actions
curl -u x:「cachemgr-password» http://example.com:3128/squid-internal-mgr/fqdncache   # DNS cache
```

Observed chain: `squid.conf`'s `cachemgr_passwd Thah$Sh1 menu pconn mem diskd fqdncache ...` → invoke `fqdncache` → the DNS cache table lists internal hostnames with IPs (`172.31.0.x intranet-host2...`, `172.31.0.y intranet-host3...` — internal IPs from the cache table) → those IPs are fetchable through the proxy → attack the enumerated backends. `menu` always enumerates the action set; `server_list` maps peers; `config` dumps effective config if password-listed. No password set = admin actions denied by default (upstream: "No password. Actions which require password are denied") — but the *reports* (non-starred actions) may still answer.

**Password-match semantics (upstream-verified).** The `cachemgr_passwd` lookup matches the requested action name *or* the literal keyword `all`; a password value of `disable` (or `none`) turns the matched action(s) off, so `cachemgr_passwd disable all` is the hardened state. The directive does not exist in Squid 8 — on an 8.x build the manager is gated at the ACL layer instead, so an absent `cachemgr_passwd` there is not proof the manager is open. When `auth_param` is configured, the manager verifies username+password through that helper; otherwise the username is ignored and only the password is checked — the asymmetry the exploit relies on.

*Evidence to capture:* the `menu` output (proves the manager is reachable at all) plus the single action table that leaked topology (`fqdncache`/`server_list`), trimmed to the minimum internal rows needed to prove disclosure. Rate the finding by what the leaked hostnames unlock downstream, not by manager access alone. **Never invoke a `*`-marked (admin) action** — `shutdown`, `reconfigure`, `offline_toggle`, `rotate` are service-killing on production egress.

## Phase 5 — SSRF-via-open-proxy (web-app chaining)

An open proxy is a universal SSRF sink for any other bug that fetches URLs: point a vulnerable webapp's fetch/preview/import feature at `http://proxy:3128` semantics, or when *you* control a request through any intermediary (File > URL import, webhook validators), route internal destinations via the proxy so the *proxy's* egress permissions do the work. In observed engagements the pattern is the inverse — squid as the pivot that makes an app-server-side request look internal — but the same property (the app behind squid trusts loopback/proxy-source requests) is what turns proxy access into app exploitation (observed: loopback nginx → source disclosure → SSTI).

The highest-value destination for this is **cloud metadata**: if the proxy's ACL does not exclude link-local space, one request through it to `http://169.254.169.254/latest/meta-data/` (per the Supplement) returns the proxy host's instance-role credentials — a Critical that needs a single request to prove.

*Evidence to capture:* the single request whose response body echoes the internal/metadata content, plus the proof it transited the proxy (`Via:`/`X-Cache:`). One PoC request is the finding — do not walk the whole metadata tree, and do not use any role credentials you retrieve beyond showing they were reachable.

## Disclosure notes

- An open/authenticated proxy that reaches internal ranges is a segmentation failure: document destination classes (loopback, RFC1918, specific vhosts) with request/response pairs, not just "3128 open".
- Cache-manager access = information disclosure of internal topology; rate it against what the leaked hostnames unlock, not the manager itself.
- Never invoke `shutdown`/`reconfigure`/`offline_toggle` — password-gated admin actions on production egress (upstream marks them with `*`).
- WPAD/PAC exposure deserves its own finding: it is how every domain browser can be pointed at attacker infrastructure.

## Appendix A — Tool mapping (prose)

- **nmap** (`-sC -sV`) — service/version detection on 3128; the `X-Squid` error banners do the confirming.
- **curl** (`--proxy`, `-u`, `--upload-file` n/a here) — every phase: state test, credentialed use, cache-manager actions, URL userinfo encoding.
- **wfuzz / ffuf / gobuster** — directory and vhost enumeration through the proxy (remember userinfo URL-encoding when embedding credentials).
- **squidscan** (Go, community-built) — TCP port scanning through a squid proxy by setting its `proxyURL`.
- **proxychains** — chaining multiple proxy hops (dynamic chain) for tools without native proxy support.
- **Burp Suite** — Upstream Proxy Servers config gives Repeater/Intruder through the proxy for interactive webapp testing.
- **MariaDB / strings** — reading the proxy's password table out of its own storage once the box is reachable (observed).
- **dnsenum / DNS tools** — WPAD host discovery (`wpad.<domain>`) once the internal domain is known.

## Supplement (2026-11-13): egress validation, dedicated pivot scanners, and the smuggler-class audit surface

Rewritten from HackTricks (src/network-services-pentesting/3128-pentesting-squid.md), CC BY-NC 4.0, accessed 2026-11-13; tools verified against their repositories and the vulnerability research at its source page before writing.

### Egress validation and the proxy's public identity

Before deep enumeration, establish what the proxy will actually relay: nmap's `http-open-proxy` script is the fast open-proxy check, and one request through the proxy to an echo service (`curl -x http://198.51.100.10:3128 https://ifconfig.me`) both confirms Internet egress and **reveals the egress IP** — useful for scope/attribute questions and for detecting chained egress. A proxy that relays but cannot reach the Internet is still a pure **internal pivot**: proceed against RFC1918 and loopback space.

### Destination classes worth adding to Phase 3

Two target classes the loopback/RFC1918 probes above should explicitly include:

- **Cloud metadata endpoints through the proxy** — `curl -x http://198.51.100.10:3128 http://169.254.169.254/latest/meta-data/` (and the instance-metadata variants per cloud). The proxy is a server-side request forger by trade; if its ACL does not exclude link-local metadata space, whatever cloud role the proxy host holds is the loot.
- **IPv6 loopback and internal TLS via CONNECT** — `curl -x ... http://[::1]:8080/` catches dual-stack admin panels that the IPv4 loopback probe misses, and `openssl s_client -proxy 198.51.100.10:3128 -connect 10.0.0.x:8443 -quiet` forces a CONNECT tunnel and handshakes TLS with internal services that curl's plain-HTTP mode never reaches (`10.0.0.x` = the internal host you enumerated).

### Dedicated pivoting scanners (beyond hand-rolled curl loops)

- **spose** (Squid Pivoting Open Port Scanner) — the classic: `python spose.py --proxy http://198.51.100.10:3128 --target 198.51.100.10` scans ports *on the proxy host itself* (and other reachable hosts) through CONNECT; `--allports` for the full sweep.
- **mysquidscanner** — an asyncio CONNECT scanner that classifies every port as OPEN / BLOCKED (403 from the Squid ACL) / CLOSED / AUTH (407) / TIMEOUT / ERROR and grabs a banner from each open port; the classification makes it the quickest way to fingerprint internal services reachable from the proxy and to tell "filtered by Squid policy" from "closed".
- **proxychains config for HTTP proxies**: the ProxyList entry form is `http <ip> <port> [user pass]` — a strict HTTP entry, not socks4/5. Caveats: proxychains only intercepts TCP `connect()` calls, so run full-TCP-connect scans (`-sT`), avoid SYN/UDP scans through it, and verify hits manually — proxy error responses masquerade as port states.

### Manager action names to add to Phase 4

Alongside `menu`/`fqdncache`/`ipcache`/`server_list`/`config`: `info` (version/build/runtime summary), `counters` (traffic counters), and `active_requests` (in-flight requests with URLs and peers — a live-traffic sample). Same Basic-auth semantics as Phase 4: password checked against `cachemgr_passwd`, username ignored.

### Squid as the target (not just the pivot)

When the engagement audits Squid itself on an outdated or vendor-patched build, add the parser/cache class to the plan: the public "Squid Caching Proxy Security Audit" (Joshua Hu / megamansec, begun Feb 2021 — 55 vulnerabilities, 35 of them 0-days at publication) documents repeated request-smuggling, lenient chunked-decoding, and cache-poisoning style flaws in Squid's HTTP processing. Controlled TE/CL desync tests and cache-variant poisoning checks are in scope against such builds — smuggle findings are their own class (the web-platform units own the general technique), but Squid's history says an old proxy tier deserves them specifically.

### Squidbleed — the authenticated client reads other users' traffic (current, 2026)

The Supplement above treated the proxy as a pivot and, at most, a smuggling target. **CVE-2026-47729 ("Squidbleed", SQUID/GHSA-5vmx-9x64-9284, disclosed June 2026)** adds a distinct class that fits the position this whole methodology gets you into: a *trusted, already-permitted* proxy client. A Heartbleed-style heap over-read in Squid's FTP gateway leaks adjacent process memory, which in practice contains **other users' cleartext HTTP requests — their URLs, cookies, `Authorization`/`Proxy-Authorization` credentials, and session tokens**. It affects essentially every Squid in its default configuration; Debian records the fix in 7.6 (a maintainer note and Horizon3 initially cited 7.7 — gate on the vendor advisory for your build). CVSS is a moderate 6.5 precisely because it requires client access to the proxy, which on an internal or credentialed engagement you already have.

The implication for the plan: once Phase 2 gives you a legitimate proxy credential (or the proxy is open), the proxy is not only a pivot outward — it is a disclosure oracle for *every other user sharing it*. That is the loot on a shared corporate egress proxy. Treat the memory you retrieve as live third-party data: **one over-read that demonstrably returns another session's bytes is the finding — stop there.** Repeatedly hammering the FTP gateway to harvest more memory is exfiltration of real users' credentials, not proof-of-concept, and belongs nowhere in a report.

## squid.conf configuration pairs (INSECURE → HARDENED)

Squid's "code-level failure modes" live in `squid.conf` — the access policy *is* the program. These are the config shapes that produce the findings above; cite the hardened side in remediation. All placeholders are RFC 5737 / `example.com`.

### Open egress / missing destination denials (Phase 3, Phase 5)

```conf
# VULNERABLE — relays anywhere, including RFC1918, loopback, and link-local metadata
http_access allow all
#   or an http_access chain that authorizes clients but never *denies* internal destinations

# HARDENED — default-deny; intended clients to intended destinations only, internals blocked first
acl localnet      src 198.51.100.0/24
acl Safe_ports    port 80 443
acl to_metadata   dst 169.254.169.254 fe80::/10
http_access deny  to_metadata
http_access deny  to_localhost                 # built-in ACL: 127.0.0.0/8 and ::1
http_access deny  to_linklocal                 # built-in ACL: 169.254.0.0/16
http_access allow localnet Safe_ports
http_access deny  all                          # explicit terminal deny
```

The attacker's whole Phase 3/Phase 5 surface is the gap between "authorizes the client" and "restricts the destination." A proxy that denies nothing internal is a segmentation failure regardless of whether it also demands a password.

### Cache-manager exposure (Phase 4)

```conf
# VULNERABLE — a password sitting in the config file unlocks topology-leaking actions
cachemgr_passwd secret123 menu fqdncache server_list config

# HARDENED — manager actions disabled outright, and/or reachable only from localhost
cachemgr_passwd disable all
acl manager   url_regex -i ^cache_object:// ^https?://[^/]+/squid-internal-mgr/
http_access   allow manager localhost
http_access   deny  manager
```

`disable`/`none` as the password value turns actions off; `all` matches every action. Never password-list the destructive actions (`shutdown`, `reconfigure`, `offline_toggle`) — the hardened config leaves them password-less, which upstream denies by default.

### Credential and smuggling exposure (version-gated, not config-fixable)

```conf
# MITIGATION ONLY — the real fix is upgrading the build
email_err_data off        # blunts CVE-2025-62168 credential echo in error pages (fix: Squid >= 7.2)
# URN access off           # workaround for the CVE-2025-54574 URN heap overflow (fix: Squid >= 6.4)
```

These are workarounds the vendor advisories name; the finding is the stale build, and the remediation is the version floor in the CVE table below.

## Noise and scope discipline (what NOT to do at volume)

Everything here is single-request / low-volume by default. The proxy's defining risk — that it relays to production internal systems and serves many real users — makes volume uniquely dangerous on this target class.

- **No full internal port sweeps through the proxy.** `spose --allports` and `mysquidscanner` fan out CONNECTs across the internal estate; that is a scan of production from the inside. Probe the specific host:port you have a reason to, throttled, and only run the broad sweep under explicit written authorization with the client watching.
- **Never fire `*`-marked manager actions.** `shutdown`/`reconfigure`/`offline_toggle`/`rotate` kill or disrupt production egress. The `menu` listing and the report actions are all the proof a disclosure finding needs.
- **Squidbleed / over-read PoCs read *live* third-party memory.** A single over-read that returns another session's bytes proves it; looping to collect more is exfiltrating real users' credentials.
- **No 407 credential-stuffing at scale.** A handful of attempts demonstrates a missing rate limit; a flood is an availability attack on the gateway everyone authenticates through.
- **Metadata/SSRF is one PoC request.** Echo the response once; do not walk the metadata tree, and do not *use* any role credentials you retrieve beyond showing reachability.
- **Cache-poisoning tests poison the shared cache for real users.** Gate them behind explicit authorization and a cache key you alone request; a mis-scoped variant poisons production responses.

## Verified CVE quick table (current-year weighted)

Build gate everything on the `squid/N.M` banner from Phase 1. Current-year advisories first (they define live technique); the two older rows are one-line context for the smuggling class.

| Version | CVE / advisory | Problem (attacker view) | Fixed |
|---|---|---|---|
| < 7.6 | **CVE-2026-47729** ("Squidbleed", GHSA-5vmx-9x64-9284) | Heap over-read in the FTP gateway leaks adjacent memory → other users' cleartext requests, cookies, and credentials; default config; needs only client access to the proxy | 7.6 (vendor advisory authoritative vs. 7.7 reports) |
| 3.3.0.1 – < 7.6 | **CVE-2026-61642** | Improper Transfer-Encoding workflow enforcement → HTTP/1.1 request smuggling (proxy/app desync) | 7.6 |
| < 7.6 | **CVE-2026-50012** (SQUID-2026:5) | Memory corruption in `cache_digest` reply handling; only `--enable-cache-digests` builds | 7.6 |
| < 7.5 | **CVE-2026-33526** (SQUID-2026:1) + CVE-2026-32748 | Heap use-after-free / DoS in ICP request handling | 7.5 |
| < 7.2 | **CVE-2025-62168** (SQUID-2025:2) | HTTP auth credentials not redacted from error output → remote disclosure; worse under backend load-balancing (leaks internal app creds/tokens); does not require proxy auth to be configured | 7.2 (workaround: `email_err_data off`) |
| < 7.1 | **CVE-2025-59362** | ASN.1 encoding flaw handling long SNMP OIDs → DoS | 7.1 |
| ≤ 6.3 | **CVE-2025-54574** (SQUID-2025:1) | Heap buffer overflow in URN handling → potential RCE; CVSS 9.3 | 6.4 (workaround: disable URN access) |
| ≤ 6.1-ish | CVE-2023-46846 (one-line context) | Lenient chunked decoding → request/response smuggling in HTTP/1.1 and ICAP — the root of the smuggler class | upstream patch |
| 3.5–5.x | CVE-2023-49288 (one-line context) | Use-after-free in Collapsed Forwarding → DoS crash | upstream patch |

The Squidbleed, CVE-2025-62168, and smuggling rows are the ones that convert a mere banner into a technique; the DoS/RCE rows (ICP, SNMP, cache-digest, URN) are proxy-as-target checks for an explicitly in-scope audit of an unpatched build — never fire a DoS primitive at a production proxy to "confirm" it.

## Coverage closeout — falsifiable claims

Frame coverage as claims you *tried to disprove* and could not. For each, record the method, the request, the result, and the boundary you did not cross so any residual-risk note stays honest.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The proxy relays to internal/loopback/link-local destinations | every RFC1918, `127.0.0.0/8`/`::1`, and `169.254.169.254` request returns 403 Access Denied (destination ACL denies them before any allow) |
| An unauthenticated client can use the proxy | 407 on every destination, with no open-relay or chained-loopback path around it |
| The cache manager discloses internal topology | `/squid-internal-mgr/` report actions are denied (no `cachemgr_passwd` list, or manager ACL-gated to localhost) |
| Proxy credentials are recoverable and reused | no `squid.conf`/passwd-DB leak reachable, and the build is ≥ 7.2 (no CVE-2025-62168 error-page echo) |
| A permitted client can read other users' traffic | the build is ≥ 7.6 (Squidbleed patched) — the one claim you can usually only close by version, not by probing |
| The proxy serves WPAD/PAC to the domain | `wpad.<domain>/wpad.dat` is not fetchable through the proxy, or is not the proxy's own host |
| The build carries a known smuggling/RCE/DoS CVE | the `squid/N.M` banner sits at or above every fixed version in the table above |

The claim you can rarely close from outside is Squidbleed: without the exact patched build you cannot assert the over-read is unreachable. Name the patched version as a requirement on the operator, not a property you verified.

## References

- Squid wiki — Features/CacheManager and CacheManager/Index (the `/squid-internal-mgr` well-known path, Basic-auth semantics, `cache_object://` removed in 6.5) — https://wiki.squid-cache.org/Features/CacheManager/Index
- Squid config directive — `cachemgr_passwd` (syntax, action list, `disable`/`none`/`all` keywords; not present in v8) — https://www.squid-cache.org/Doc/config/cachemgr_passwd/
- Squid `cache_manager.cc` source (password match on action name or `all`; `disable`/`none` handling) — https://www.squid-cache.org/Doc/code/cache__manager_8cc_source.dyn
- SQUID-2025:1 / CVE-2025-54574 — URN heap buffer overflow (RCE), fixed 6.4 — https://ml-archives.squid-cache.org/squid-announce/2025-July/000172.html
- CVE-2025-54574, Ubuntu tracker (CVSS 9.3, URN workaround) — https://ubuntu.com/security/CVE-2025-54574
- SQUID-2025:2 / CVE-2025-62168 — credentials not redacted in error handling, fixed 7.2 — https://openwall.com/lists/oss-security/2025/11/05/6
- CVE-2025-62168, NVD — https://nvd.nist.gov/vuln/detail/CVE-2025-62168
- CVE-2025-62168, Red Hat (backend-load-balancing credential exposure; `email_err_data off` workaround) — https://access.redhat.com/security/cve/CVE-2025-62168
- CVE-2025-62168, Tenable (does not require proxy HTTP auth) — https://www.tenable.com/cve/CVE-2025-62168
- CVE-2025-59362 — SNMP ASN.1 long-OID DoS, before 7.1 — https://ccb.belgium.be/advisories/warning-vulnerability-squid-web-proxy-cache-cve-2025-59362-patch-immediately
- SQUID-2026:1 / CVE-2026-33526 — ICP request-handling use-after-free DoS, fixed 7.5 — https://ml-archives.squid-cache.org/squid-announce/2026-March/000179.html
- RHSA-2026:8880 — CVE-2026-33526 + CVE-2026-32748 (ICP DoS) — https://access.redhat.com/security/cve/CVE-2026-32748
- SQUID-2026:5 / CVE-2026-50012 — `cache_digest` memory corruption, fixed 7.6 — https://ml-archives.squid-cache.org/squid-announce/2026-June/000184.html
- CVE-2026-61642 — Transfer-Encoding request smuggling (3.3.0.1 – < 7.6) — https://www.suse.com/security/cve/CVE-2026-61642
- CVE-2026-47729 ("Squidbleed"), Calif.io disclosure (FTP-gateway heap over-read, cleartext-request leak) — https://blog.calif.io/p/squidbleed-cve-2026-47729
- CVE-2026-47729, Debian tracker (fixed 7.6) — https://security-tracker.debian.org/tracker/CVE-2026-47729
- CVE-2023-46846 — chunked-decoder leniency / request-response smuggling (HTTP/1.1 + ICAP) — https://bugzilla.redhat.com/show_bug.cgi?id=2245910
- CVE-2023-49288 — Collapsed Forwarding use-after-free DoS — https://bugzilla.redhat.com/show_bug.cgi?id=2252918
- Squid Caching Proxy Security Audit (Joshua Hu / megamansec) — https://megamansec.github.io/Squid-Security-Audit/
