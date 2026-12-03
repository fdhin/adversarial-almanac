---
name: "frp"
categories:
  - tunnel
version: "git (2026-11-05)"
homepage: "https://github.com/fatedier/frp"
origin: "kitploit"
recipe: "upstream"
packaged-by: [nixpkgs]
build-system: go
meta-checked: "2026-11-09"
github-repo: "fatedier/frp"
github-stars: 110492
github-pushed: "2026-11-05"
github-archived: false
github-match: "exact"
gh-checked: "2026-11-09"
github-commits-year: 198
gh-activity-checked: "2026-11-09"
worth: 9.1
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
license: see repository
github-issues: 36
last-refresh: "2026-12-03"
---

# frp

> Fast reverse proxy in Go: a public-side server (`frps`) and a NAT-side client (`frpc`) that dials out and exposes local services on the public address.

## What it's for

Reaching services on machines that cannot accept inbound connections — behind NAT or a firewall that only lets traffic out. `frps` runs on a host with a public IP, `frpc` runs on the internal machine and keeps an outbound connection open to it; proxies declared in `frpc`'s TOML configuration map public ports or vhost domains onto local services. Proxy types include TCP, UDP, HTTP/HTTPS virtual hosting, Unix domain sockets, and secret (pre-shared) proxies; authentication can be token or OIDC, with optional TLS between client and server. Two static binaries, one per role. It is an exposure tool, not an anonymizer — it forwards traffic and adds auth between the frp components, but says nothing about what the exposed service itself allows.

## Typical use cases

### Expose an SSH service behind NAT

```
# frps.toml (public server 198.51.100.10)
bindPort = 7000

# frpc.toml (internal host)
serverAddr = "198.51.100.10"
serverPort = 7000

[[proxies]]
name = "ssh"
type = "tcp"
localPort = 22
remotePort = 6000

# start: ./frps -c ./frps.toml on the server, ./frpc -c ./frpc.toml internally
```

Outcome: `ssh -oPort=6000 user@198.51.100.10` reaches the internal host's SSH. `remotePort` is opened on the public server, `localPort` is the service behind frpc, and `serverPort` carries only the frpc-to-frps control channel — the three are independent.

### Expose a local web app on a vhost domain

```
# frps.toml
bindPort = 7000
vhostHTTPPort = 8080

# frpc.toml
serverAddr = "198.51.100.10"
serverPort = 7000

[[proxies]]
name = "web"
type = "http"
localPort = 80
customDomains = ["www.example.com"]
```

Outcome: with www.example.com's A record pointed at the frps host, `http://www.example.com:8080` serves the internal machine's port 80. Routing is by Host header, so many internal web apps share one public port; `vhostHTTPSPort` does the same for TLS.

### Relay UDP through the public server

```
# frpc.toml
serverAddr = "198.51.100.10"
serverPort = 7000

[[proxies]]
name = "dns"
type = "udp"
localIP = "8.8.8.8"
localPort = 53
remotePort = 6000
```

Outcome: `dig @198.51.100.10 -p 6000 example.com` resolves through the frpc host's network path. `localIP` can be any host reachable from frpc, so the proxy acts as a generic UDP relay, not just a forward to the frpc machine itself.

### Require a shared token between frpc and frps

```
# add to frps.toml and frpc.toml alike
auth.method = "token"
auth.token = "Password1"
```

Outcome: frpc connections that cannot present the same token are rejected during login. Without it, anyone who can reach `bindPort` can register proxies on the public address.

*No corpus evidence — derived from upstream documentation.*

## Bug bounty workflow with frp

frp is not a scanner and finds nothing by itself — it is **infrastructure**. On an authorized engagement it does one job: it moves a TCP/UDP/HTTP service across a NAT or firewall boundary. That makes it the plumbing behind three legitimate bounty workflows: standing up your own **out-of-band (OOB) callback server** so blind vulnerabilities (SSRF, blind XXE, blind RCE, blind XSS, deserialization) have somewhere to phone home; **pivoting** from a foothold into an internal network during an authorized internal/VPN engagement; and exposing a **local test harness or webhook sink** that an in-scope integration needs to reach. The thing that shapes the entire workflow is the direction of trust:

1. **frp exposes *your* side, not the target's.** Every proxy you declare in `frpc.toml` takes a service *you* control (your listener, your SOCKS endpoint, your test app) and makes it reachable from the public internet or across the tunnel. The one unforgivable mistake is pointing `localIP`/`localPort` at a *target's* internal service and publishing it — see scope discipline below. frp is the tool, the authorization boundary is yours to keep.
2. **An frp tunnel is itself an attack surface.** `frps` listens on a public IP. If you run it without `auth.token` and TLS, anyone who finds `bindPort` can register their own proxies through your server and ride your infrastructure. An frps dashboard left on `admin`/`admin` is a credentialed takeover of your relay. Secure the tunnel before you route anything sensitive through it.
3. **Nothing here touches the target's scope *except* what the exposed service does.** frp forwards bytes; it adds auth and encryption only between `frpc` and `frps`, says nothing about what the service behind it allows. Your rate/scope discipline lives in the testing you do *through* the tunnel, not in frp.

### Phase 0 — Authorize the tunnel before you build it

Decide, in writing, two things: **what you are exposing** and **to whom**. For an OOB server, you are exposing your own callback listener to the whole internet (so the target can reach it) — that is fine, it is your box. For a pivot, you are exposing an internal network to yourself — that requires the engagement to explicitly permit internal access and lateral movement; a public bug-bounty program almost never does. If the program is external-only, frp's legitimate role is the OOB/webhook case, not pivoting. Write down the public IP you own and will run `frps` on (`198.51.100.10` in the examples below), and never route a host you do not own through it.

### Phase 1 — Stand up the public side (`frps`) and lock it down

On a VPS you own, with a public IP, run the server with a shared secret and the dashboard bound to loopback:

```toml
# frps.toml
bindPort = 7000
auth.method = "token"
auth.token = "LONG-RANDOM-SECRET"       # same value in frpc.toml

# optional: cap what ports clients may claim, so a stolen token can't open anything
allowPorts = [
  { start = 6000, end = 6010 },
  { single = 8080 },
]

# dashboard on loopback only — reach it over an SSH tunnel, never 0.0.0.0
webServer.addr = "127.0.0.1"
webServer.port = 7500
webServer.user = "admin"
webServer.password = "LONG-RANDOM-DASHBOARD-PW"
```

```bash
./frps -c ./frps.toml
#   -> listens on :7000 for clients; dashboard on 127.0.0.1:7500.
#      allowPorts rejects any remotePort outside the set. Default webServer
#      creds are admin/admin — change them or the panel is a free takeover.
```

`transport.tls.enable` defaults to `true` on both sides since v0.50.0, so the control channel is already TLS by default — but `auth.token` is what actually stops a stranger registering proxies. Set both.

### Phase 2 — Attach the client (`frpc`) and expose only what you need

On the internal/behind-NAT machine, dial out and declare the single proxy the task needs — nothing more:

```toml
# frpc.toml
serverAddr = "198.51.100.10"
serverPort = 7000
auth.method = "token"
auth.token = "LONG-RANDOM-SECRET"

# frpc admin socket for status/reload, loopback only
webServer.addr = "127.0.0.1"
webServer.port = 7400

[[proxies]]
name = "oob-http"
type = "tcp"
localPort = 9000              # your listener (below)
remotePort = 8080            # public port on 198.51.100.10
transport.useEncryption = true   # aes-128-cfb frpc<->frps; redundant if global TLS is on
transport.useCompression = true  # snappy
```

```bash
./frpc verify -c ./frpc.toml   # validate config before it goes live
./frpc -c ./frpc.toml          # connect; proxy 'oob-http' now live on :8080
./frpc status -c ./frpc.toml   # per-proxy status/remote addr (needs webServer block)
```

One proxy, one port. Every extra `[[proxies]]` block is another door on your public IP.

### Phase 3 — Primary bounty use: an OOB/callback server for blind vulns

This is where frp earns its place in a bounty kit. Run your own interaction server (interactsh, a DNS/HTTP canary, or a bare `nc`/Python listener) on the internal box, and let frp publish it so an in-scope target can reach it from the internet:

```bash
# on the internal box: minimal HTTP callback sink on :9000
python3 -I -m http.server 9000     # or: interactsh-server / your canary of choice
```

With the Phase-2 proxy live, your canary URL is `http://198.51.100.10:8080/<token>`. Feed that into blind-vuln probes through the *target's* in-scope surface at the target's permitted rate:

```bash
# blind SSRF: point a vulnerable param at your frp-exposed canary
curl -s 'https://app.example.com/fetch?url=http://198.51.100.10:8080/ssrf-canary'
#   -> watch your listener: an inbound GET /ssrf-canary from the target's egress
#      IP confirms server-side fetch. The hit lands on YOUR box via the tunnel.
```

The callback proves the vulnerability; the inbound request's source IP and timing are your evidence (Phase "Reporting"). All volume/scope limits apply to the `curl` against `app.example.com`, not to frp.

### Phase 4 — Pivoting with the `socks5` plugin (authorized internal engagements only)

When the rules of engagement explicitly permit internal access, the `socks5` client plugin turns frp into a pivot: `frpc` runs on the foothold, exposes an in-memory SOCKS5 proxy, and you reach the internal network through it. **Prefer a `secret`/`stcp` proxy for this, not a public `remotePort`** — you do not want an internal-network SOCKS gateway on a public port.

```toml
# frpc.toml on the foothold — SOCKS5 as an stcp (pre-shared-key) service, not public
[[proxies]]
name = "pivot"
type = "stcp"
secretKey = "PIVOT-PSK"
[proxies.plugin]
type = "socks5"
username = "op"
password = "PIVOT-SOCKS-PW"
```

```toml
# frpc.toml on YOUR box — visitor side binds the SOCKS5 locally
[[visitors]]
name = "pivot-visitor"
type = "stcp"
serverName = "pivot"
secretKey = "PIVOT-PSK"
bindAddr = "127.0.0.1"
bindPort = 1080
```

```bash
# now proxy tooling through 127.0.0.1:1080 at a deliberate, low rate
proxychains -q nmap -sT -Pn -p 80,443,445 10.0.0.0/24
curl -s --socks5 op:PIVOT-SOCKS-PW@127.0.0.1:1080 http://10.0.0.5/
#   -> stcp keeps the SOCKS endpoint OFF any public port; only a visitor
#      holding PIVOT-PSK can bind it. Keep internal scans slow and scoped.
```

### Phase 5 — Private, unlisted access with stcp/xtcp

For access you do not want discoverable by a port scan of your VPS, `stcp` (secret TCP, pre-shared key, relayed through frps) and `xtcp` (peer-to-peer, direct between the two frpc nodes with frps only brokering) expose a service with **no public listening port** — a visitor must hold the `secretKey` to bind it locally. `xtcp` attempts a direct P2P path (availability depends on both NAT types; upstream says it "cannot be guaranteed" and to fall back to `stcp`). Use the visitor's `fallbackTo`/`fallbackTimeoutMs` to degrade to an stcp visitor, and `keepTunnelOpen = true` to keep re-punching:

```toml
# xtcp visitor with stcp fallback
[[visitors]]
name = "p2p-visitor"
type = "xtcp"
serverName = "p2p"
secretKey = "P2P-PSK"
bindAddr = "127.0.0.1"
bindPort = 9002
keepTunnelOpen = true
fallbackTo = "stcp-visitor"
fallbackTimeoutMs = 200
```

### Phase 6 — Tear down, rotate, and leave nothing listening

A relay you forgot about is a liability: an exposed `frps` with a stale proxy, or a dashboard with weak creds, is exactly the kind of thing *other* hunters report. When the engagement ends, stop `frpc` and `frps`, rotate `auth.token` and the dashboard password, and confirm the public ports (`remotePort`s, `vhostHTTPPort`, `webServer.port`) are closed. `frpc reload -c ./frpc.toml` hot-reloads proxy changes without dropping the control connection (allow ~10s); use it to *remove* proxies mid-engagement, not just add them.

## Where the money is with frp

frp never earns a bounty directly — the payout comes from the vulnerability it let you confirm or reach. Its value is as an enabler, and the two columns that matter are the finding class it unlocks and the frp feature that gets you there:

| Finding class frp enables | frp feature that reaches it | Why frp is the right tool |
|---|---|---|
| Blind SSRF / XXE / RCE / deserialization (OOB callback) | `tcp`/`http` proxy fronting your own canary on a public IP | Target's egress must reach a listener you control; frp publishes it from behind NAT |
| Blind XSS / webhook-driven bugs | `http`/`https` vhost proxy to a local collector | Gives an in-scope integration a public URL for your sink |
| Internal network findings via pivot (authorized internal pentest) | `socks5` plugin over an `stcp` proxy + visitor | Reach RFC1918 hosts from your box without a public SOCKS port |
| DNS-based OOB confirmation | `udp` proxy to a local DNS canary (`localIP`/`localPort`) | Relays UDP/53 so the target's resolver hits your authority |
| Exposing a self-hosted collaborator/interactsh | `tcp`/`udp`/`http` proxies to the interactsh ports | One VPS fronts the whole OOB stack behind NAT |

Separately, **an exposed frp deployment is a finding you may *encounter*** while testing a target: an open `frps` dashboard on `:7500` with default `admin`/`admin`, an frps `bindPort` with no `auth.token`, or a leaked `frpc.toml` containing `auth.token` — any of these is a reportable misconfiguration/credential exposure on the target's own infrastructure. Recognize frp's footprint (dashboard title "frp", `:7000`/`:7500`/`:7400` defaults) so you can report the target's mistake, not just use the tool for your own.

## Command recipes

Each block pairs a command with what you should see and the setting that keeps your relay from becoming a liability. Field names are verified against fatedier/frp v0.72.0 and the gofrp.org reference.

```bash
# Validate and start the server; dashboard stays on loopback
./frps -c ./frps.toml
#   -> binds :7000 (control) and 127.0.0.1:7500 (dashboard). With auth.token
#      set, clients lacking it are rejected at login. Reach the dashboard via
#      ssh -L 7500:127.0.0.1:7500 user@198.51.100.10 — never webServer.addr=0.0.0.0.
```

```bash
# Dry-run a client config before it touches the public server
./frpc verify -c ./frpc.toml
#   -> parses and validates without connecting. Catches a bad remotePort
#      (blocked by allowPorts) or malformed proxy before it goes live.
```

```bash
# Hot-reload proxies without dropping the tunnel
./frpc reload -c ./frpc.toml
#   -> applies added/removed [[proxies]] after ~10s. Requires the webServer
#      block in frpc.toml. Use it to REMOVE an exposure mid-engagement.
```

```bash
# Per-proxy status: is my OOB port actually live?
./frpc status -c ./frpc.toml
#   -> table of each proxy's name/type/status/remote-addr. "running" with the
#      expected 198.51.100.10:8080 means the canary is reachable from outside.
```

```toml
# Restrict what ports a client may claim (defense against a stolen token)
# frps.toml
allowPorts = [ { start = 6000, end = 6010 }, { single = 8080 } ]
#   -> frps refuses any remotePort outside this set. A compromised token can
#      then only open ports you pre-approved, not arbitrary high ports.
```

```toml
# Per-proxy encryption + compression (when global TLS is off)
transport.useEncryption = true    # aes-128-cfb, frpc<->frps only, OFF by default
transport.useCompression = true   # snappy, OFF by default
#   -> secures the hop between client and server, NOT end-to-end to the user's
#      browser. Redundant when transport.tls.enable is on (the default).
```

```toml
# Bandwidth cap a single proxy so a relayed service can't saturate your VPS
transport.bandwidthLimit = "1MB"       # MB or KB; 0 = unlimited
transport.bandwidthLimitMode = "client"  # or "server"
```

```toml
# UDP relay for DNS-based OOB (your own authoritative canary)
[[proxies]]
name = "dns-oob"
type = "udp"
localIP = "127.0.0.1"
localPort = 5353
remotePort = 6000
#   -> dig @198.51.100.10 -p 6000 <sub>.canary.example lands on your local DNS
#      sink via the tunnel; the query's source is the target's resolver.
```

```bash
# Route frps's own traffic/inspection isn't needed, but DO watch the dashboard
# over the loopback tunnel for live proxy/connection counts:
ssh -L 7500:127.0.0.1:7500 user@198.51.100.10   # then browse http://127.0.0.1:7500
```

## Pitfalls, noise and scope discipline

frp's danger is not noise against a scanner — it is the blast radius of a misconfigured public relay and the authorization line a tunnel makes easy to cross.

- **Never publish a target's internal service.** The cardinal sin: setting `localIP`/`localPort` to a host inside the target's network and giving it a public `remotePort`. That exposes *their* internal service to the internet — potentially to anyone, not just you — which is a serious violation regardless of your intent, and can breach data-protection obligations. frp exposes *your* infrastructure. If you are relaying something you do not own, stop.
- **No `auth.token` = your relay is open to the world.** Without the shared token, anyone who finds `bindPort` registers proxies through your `frps` and uses your public IP as theirs. Always set `auth.token` (and keep the default-on TLS). Consider `allowPorts` so even a leaked token can't open arbitrary ports.
- **Default dashboard creds are a takeover.** `webServer.user`/`password` default to `admin`/`admin`, and `webServer.addr` to `127.0.0.1` — but operators routinely set it to `0.0.0.0` for convenience and forget the password. An exposed frp dashboard is a credentialed foothold on your own relay. Bind to loopback, reach it over SSH, and set a strong password.
- **Pivoting without written internal-access authorization is out of scope.** The `socks5` plugin makes lateral movement trivial; that does not make it permitted. Public bug-bounty programs are almost always external-only. Use frp's pivot features only under an engagement that explicitly authorizes internal access, and keep the SOCKS endpoint on `stcp` (pre-shared key), never a public port.
- **Encryption scope is misunderstood.** `transport.useEncryption`/`tls.enable` protect only the `frpc`↔`frps` hop. The connection from the public internet to `frps`, and from `frpc` to the local service, is whatever those endpoints negotiate. Do not claim end-to-end encryption for a relayed plaintext service.
- **xtcp is best-effort.** P2P hole-punching "cannot be guaranteed" (upstream's words) and depends on both NAT types. For anything you rely on, configure an `stcp` `fallbackTo` or just use `stcp` outright.
- **A forgotten relay is a self-report.** An `frps` you left running with a stale proxy is exactly the exposed-frp finding described above — only now it is *yours*. Tear down and rotate at engagement end (Phase 6).

## Reporting evidence

For an frp-enabled finding, the report is about the *vulnerability*, with frp appearing only as the reproducible OOB/pivot plumbing:

- **The trigger request** sent through the target's in-scope surface (the SSRF `curl`, the XXE payload, the stored-XSS injection), with the canary URL/host you used (`http://198.51.100.10:8080/<token>`), timestamped.
- **The inbound callback proof** captured on your frp-exposed listener: the request line, the **source IP** (the target's egress address, which demonstrates server-side origin), and the timestamp matching the trigger. This correlation is the finding.
- **The tunnel topology, briefly** — that the listener runs on infrastructure *you* own and frp merely published it — so the triager understands no target asset was exposed. State that frp added nothing to the request against the target beyond the single trigger.
- **For a pivot finding:** the authorization reference permitting internal access, the SOCKS path (your box → `stcp` visitor → foothold `frpc` → internal host), and the per-host evidence from the internal target — standard internal-pentest PoC discipline, with scan rates noted.
- **Redact your own secrets:** scrub `auth.token`, `secretKey`, and dashboard passwords from any config you paste into the report.
- **When the finding is an exposed frp on the *target*:** screenshot the dashboard (default creds confirmed, redacted), the open `bindPort`/`:7500`, or the leaked `frpc.toml` — and report it as the target's misconfiguration, with no further use of the exposed relay beyond confirming access.

## References

- frp (fatedier/frp) — official repository and README — https://github.com/fatedier/frp
- frp README (dev branch) — proxy types, auth, transport, plugins — https://raw.githubusercontent.com/fatedier/frp/dev/README.md
- frp releases — latest stable v0.72.0 (2026-11-04) — https://github.com/fatedier/frp/releases
- frp documentation (gofrp.org, English) — configuration reference — https://gofrp.org/en/docs/
- frp configure reference (transport.useEncryption/useCompression, aes-128-cfb/snappy) — https://gofrp.org/en/docs/features/common/configure/
- frp STCP & SUDP (secret proxies, secretKey, allowUsers) — https://gofrp.org/en/docs/features/stcp-sudp/
- frp XTCP (P2P, keepTunnelOpen, fallbackTo, reliability caveat) — https://gofrp.org/en/docs/features/xtcp/
- frp client plugin reference (socks5, http_proxy, static_file, https2http, tls2raw, virtual_net) — https://gofrp.org/en/docs/reference/client-plugin/
- frp load-balancer reference (loadBalancer.group/groupKey) — https://gofrp.org/en/docs/features/common/load-balancer/

*Research supplement added 2026-12-03, grounded in the fatedier/frp repository, README, v0.72.0 release notes, and the gofrp.org configuration/plugin/proxy reference (model: claude-opus-4-8).*
