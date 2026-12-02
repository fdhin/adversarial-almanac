---
technology: TiDB
kind: bug-bounty-methodology
audience: ai-agent
status: upstream-only
family: databases
version: "1.1"
source: "upstream-only; zero corpus evidence by design (owner-approved new-unit wave 2026-11-13) — endpoints/ports verified against docs.pingcap.com TiDB monitoring API and port requirements 2026-11-13; status-port route inventory cross-checked against pingcap/tidb docs/tidb_http_api.md (master) 2026-12-02; component-TLS semantics verified against docs.pingcap.com enable-tls-between-components 2026-12-02; exposure framing cross-checked against the NCC Group TiDB assessment public report + rewritten from HackTricks (src/network-services-pentesting/4000-10080-pentesting-tidb.md), CC BY-NC 4.0, accessed 2026-11-13"
provenance: "hybrid: corpus-grounded (1 ledger rows, internal coverage ledger) + HackTricks enrichment 2026-11-13; FastAPI-standard enrichment 2026-12-02 (triage table, deepened phases with expected-output and decision points, config VULNERABLE/SECURE pairs, noise discipline, verified CVE table, coverage closeout, References) — sources: pingcap/tidb docs/tidb_http_api.md, docs.pingcap.com (monitoring API, enable-tls-between-components, PD API v1 reference download.pingcap.com/pd-api-v1.html), NVD/GitHub advisories for CVE-2022-31011/CVE-2024-37820/CVE-2023-30635, Apache HugeGraph CVE-2025-26866 (misattribution trap), PingCAP 2026 incident report; credit in source line"
last-refresh: "2026-12-02"
---

# TiDB bug-bounty methodology

Companion overview: [[tidb]].

Scope: the TiDB HTTP status port 10080, PD API 2379, TiKV status 20180, monitoring exposure, and component-transport checks. The MySQL-compatible listener on 4000 is standard SQL surface — method there is [[mysql]]. Honesty boundary: the demonstrated classes are information disclosure, management-plane abuse, and on-path interception; an open status endpoint is not by itself a host compromise — never inflate it into one.

## The TiDB security model in one page

TiDB is not one process; it is a cluster of Go and Rust services that trust each other over the network. The database authentication you would expect — MySQL auth on 4000 — guards exactly one of the listeners. Every other port is a *management plane* whose only access gate is reachability. The framework's guarantees stop where the cluster network begins:

- **SQL auth on 4000 proves a database login. It says nothing about the status port.** The status plane (10080) never authenticates SQL users; it inherits "trusted access controls" that in a stock deployment means *whoever can reach the port*.
- **A reachable read endpoint proves disclosure, not control.** A 200 on `/pd/api/v1/config` is recon; whether the sibling *mutator* on the same router passes through the deployment's proxies and is actually enabled is a separate, authorization-gated question.
- **Component TLS is supported but off by default, and it is all-or-nothing.** You cannot encrypt only some hops, and certificate-CN verification (`cluster-verify-cn` / `cert-allowed-cn`) is opt-in on top of that. A stock cluster talks plaintext on 2379/2380/10080/20160/20180.
- **The disclosures are self-enumerating.** `/config` and `/info/all` name the PD endpoints, directories, and peer addresses that lead to the rest of the cluster — one GET bootstraps the whole graph.
- **The 2026 PingCAP/TiDB Cloud incident was credential theft against the cloud control plane, not a TiDB-engine bug.** Do not cite it as a database-engine vulnerability; it is a reminder that the management plane, not the SQL parser, is where this product gets hit.

The single most productive sentence here: **reachability is the only authentication on the TiDB management plane.** Everything below is about finding which management listeners you can reach, proving disclosure cheaply, and fingerprinting (never firing) the mutators.

### Where the money is (triage priority)

| Priority | Class | Typical TiDB shape | Typical severity |
|---|---|---|---|
| 1 | Unauth status/config disclosure | 10080 `/config`, `/info/all`, `/settings`, `/schema` — cluster map, dirs, PD endpoints, socket/file paths | Medium–High (recon multiplier) |
| 2 | PD cluster-admin API reachable | 2379 `/pd/api/v1` mutators: operators, schedulers, placement rules, store state/weights, tombstone removal | High–Critical (if reachable + authorized to prove) |
| 3 | pprof / profile-bundle leak | `/debug/pprof/cmdline`, `/debug/zip` on every Go component — argv, config paths, runtime state | Medium |
| 4 | Cross-instance fetch primitive | `/plan_replayer/dump/{file}` pulls from *other* TiDB instances when the file is non-local; SSRF reach into status planes | Medium–High |
| 5 | State-changing status handlers | `/ddl/owner/resign`, `/upgrade/{op}`, `/tables/.../scatter` & `stop-scatter` (**mutating via plain GET**), `POST /settings` log toggles | High (reachable + authorized) |
| 6 | Plaintext component traffic | component TLS off by default → on-path capture of cluster data and inter-node messages | Medium–High (deployment property) |
| 7 | TiKV status plane | 20180 `/config`, `/region`, `/metrics`, pprof-shaped paths | Medium |
| 8 | Monitoring exposure | 9090 Prometheus `targets` = full component inventory; Grafana/exporters extend it | Low–Medium |
| 9 | MySQL listener (4000) | standard SQL surface — auth, injection, privileges | → [[mysql]] |

Phase 0 builds the listener map; Phases 1–4 are where disclosure payouts concentrate; Phases 5–7 round out component and transport coverage. Work them in order on a fresh target.

## Phase 0 — Map every listener, not just 4000

Goal: enumerate the full component port set and establish, per port, whether it speaks HTTP, HTTPS, or demands a client certificate. Record a baseline response per port — it is your diff anchor for everything after.

```bash
# on a cluster host
ss -lntp
# remotely — scan the full component set
nmap -sV -Pn -p 2379,2380,4000,9090,10080,20160,20180 198.51.100.10
```

Expected: 4000 fingerprints as MySQL; 10080/2379/20180/9090 answer HTTP (or TLS). 2380 is PD-to-PD peer traffic and 20160 is TiKV service traffic — not browsable HTTP status planes, but they matter in Phase 6.

Test HTTP and HTTPS separately per port; treat 9090 as Prometheus-when-deployed, not a TiDB protocol port. An mTLS boundary announces itself: a TLS alert demanding a client certificate is not a closed API, and a rejected self-signed client cert proves trust validation. With an authorized cluster cert, retest (`curl --cert client.pem --key client-key.pem --cacert ca.crt ...`).

**Decision point — HTTP vs TLS vs mTLS, per port:**

```bash
curl -sI http://198.51.100.10:10080/status      # plaintext answers → management plane open in the clear
openssl s_client -connect 198.51.100.10:10080 -brief </dev/null 2>&1 | head
# "sslv3 alert handshake failure" / "certificate required" → mTLS; -> Phase 7 CN checks, not a closed door
```

- **Plaintext 200** → proceed to the sweeps below; also a Phase 6 transport finding.
- **Server-only TLS** → add `-k` or `--cacert`; the API is still unauthenticated at the application layer.
- **mTLS (client cert demanded)** → not browsable without an authorized cert; note it as a *positive* hardening observation and move to transport verification.

Evidence to capture: the `nmap -sV` line per open port, and one `curl -sI` (or `openssl s_client -brief`) transcript per port establishing its transport. This baseline distinguishes "open management plane" from "TLS-fronted" in the report without ambiguity.

## Phase 1 — TiDB status port (10080)

Goal: turn the status port into a complete cluster map and a route inventory, using only read endpoints, before you touch anything that can change state.

`GET /` on many builds renders a route index from the named routes — the cheapest possible endpoint inventory; exact routes vary by release.

```bash
base=http://198.51.100.10:10080
curl -si "$base/"
curl -s  "$base/status"           | jq .     # connections, version, git_hash
curl -s  "$base/config"           | jq .     # addresses, PD endpoints, dirs, sockets
curl -s  "$base/info"             | jq .     # version, git_hash, ports, is_owner, ddl_id, lease
curl -s  "$base/info/all"         | jq .     # the same, for every TiDB node in the cluster
curl -s  "$base/schema"           | jq 'keys'       # all databases
curl -s  "$base/schema_storage"   | jq .     # table storage metadata
curl -s  "$base/ddl/history"      | jq '.[0]'
curl -s  "$base/metrics"          | head
```

Expected shapes to diff against later: `/status` returns `{"connections":N,"version":"8.5.x","git_hash":"...","init_stats_percentage":...}`; `/info/all` returns an array with one object per TiDB node (ports, `ddl_id`, `is_owner`) — a complete SQL-tier roster from a single request.

An unauthenticated `/config` discloses advertised addresses, PD endpoints, Unix sockets, storage/temporary directories, log and slow-query filenames, operational limits — feed the cluster graph from it. The same router can expose control handlers (`/ddl/owner/resign`, `/upgrade/{op}`, table scatter/stop-scatter): confirm their presence from the route index and the version's source, but do not invoke state-changing routes outside an explicitly authorized disposable environment.

### 1.1 Data-location and key-space disclosure

Beyond the config map, the status port leaks where data physically lives — region layout, hot regions, and raw MVCC rows by key:

```bash
curl -s "$base/regions/meta"              | jq '.[0]'     # region metadata for the whole cluster
curl -s "$base/regions/hot"               | jq .          # hottest read/write regions (table/index)
curl -s "$base/tables/mysql/user/regions" | jq .          # region distribution for one table
curl -s "$base/mvcc/key/test/t/1"         | jq .          # raw MVCC for a row handle
```

These confirm multi-tenant data layout and, on `/mvcc/*`, return actual row/index values by key — frame them as data disclosure, not just metadata. Capture one representative body; do not iterate handles at volume to "map the keyspace."

### 1.2 Profile bundle in one GET — `/debug/zip`

`/debug/zip` packages heap, CPU, mutex, and goroutine profiles **plus the config and version** into a single download. It is the richest single-request disclosure on the port, but the CPU-profile component actively consumes the target while collecting:

```bash
# seconds defaults to 10; keep it short and do it once, never on a hot production node
curl -s "$base/debug/zip?seconds=1" -o tidb-debug.zip && unzip -l tidb-debug.zip
```

Decision point: on production, prefer the targeted cheap endpoints in Phase 2 over `/debug/zip` — a 10-second CPU profile is a measurable load event. Reach for the zip only on an authorized disposable instance, or with `seconds=1` and explicit sign-off.

### 1.3 The cross-instance fetch primitive — `/plan_replayer/dump`

`/plan_replayer/dump/{filename}` returns a plan-replayer ZIP; the documented behavior is that **if the file is not present locally, this TiDB instance fetches it from the other TiDB instances in the cluster.** That is a server-side fetch primitive reachable from the status port — it moves a request between nodes that an external attacker cannot address directly, and it is the TiDB-native equivalent of the SSRF reach noted in Phase 2. Note its presence and the inter-node fetch behavior from the route index/source; do not fuzz filenames at volume.

Evidence for Phase 1: save `/config`, `/info/all`, and `/status` bodies verbatim (redact nothing structural — the paths and addresses *are* the finding), plus the `/` route index. In the report, present the cluster graph you reconstructed (nodes, PD endpoints, directories) and state plainly that no credential was presented.

### 1.4 Diagnostic mode is a fingerprint

When a node runs with diagnostic mode (`--diagnostic-mode` / `status.report-status`) restricted, only `/status`, `/metrics`, and `/debug/pprof/*` answer; `/info`, `/config`, `/settings` return 404. A port that serves `/status` but 404s `/info` is telling you it is locked down — record it as partial hardening rather than retrying the full sweep.

## Phase 2 — Go pprof triage

Goal: extract process arguments, config paths, and runtime state from the Go components using the cheapest profiles first, and repeat the surface against every Go listener you find.

TiDB and sibling Go services publish `net/http/pprof` below `/debug/pprof/`:

```bash
base=http://198.51.100.10:10080
curl -s "$base/debug/pprof/"                            # index of profiles
curl -s "$base/debug/pprof/cmdline" | tr '\0' ' '; echo # NUL-delimited argv
curl -s "$base/debug/pprof/goroutine?debug=1" | head -n 100
curl -s "$base/debug/pprof/heap" -o heap.pb.gz && go tool pprof -top heap.pb.gz
```

Expected: `cmdline` returns the full argv as NUL-separated tokens — the binary path plus `--config`, `--path` (PD endpoints), `--store`, data directories. That one string often hands you config-file locations and the PD address set without touching `/config`.

Triage with the cheap endpoints: `cmdline` (binary + config paths), short textual goroutine samples (function names, execution state), heap (memory addresses). CPU profiles and traces actively consume the target while collecting — avoid on production. Repeat against every discovered Go management listener; sidecar services carry the same surface (e.g. an ng-monitoring server exposing `cmdline` on its own port — deployment-specific, find it via Prometheus targets, don't assume a fixed number). An SSRF primitive reaches these even when they are not directly routable.

**Decision point — cheap vs expensive profiles:**

| Endpoint | Cost to target | When |
|---|---|---|
| `cmdline`, `goroutine?debug=1`, `heap` | negligible (snapshot) | always; these are the report-worthy leaks |
| `profile?seconds=N`, `trace?seconds=N`, `/debug/zip` | active CPU/trace load for N seconds | authorized disposable instance only |

Evidence: the decoded `cmdline` string and the first page of a goroutine dump. Do not attach raw multi-MB heap dumps to a report — summarize what they reveal (addresses confirming a build, config paths) and keep the raw artifact out of band.

## Phase 3 — PD API (2379)

Goal: prove unauthenticated disclosure of the cluster-control API, and *fingerprint* (not fire) its mutators.

```bash
pd=http://198.51.100.20:2379/pd/api/v1
curl -s "$pd/stores"          | jq .    # every TiKV node, capacities, versions
curl -s "$pd/schedulers"      | jq .
curl -s "$pd/operators"       | jq .
curl -s "$pd/config"          | jq .
curl -s "$pd/cluster/status"  | jq .
curl -s "$pd/members"         | jq .    # every PD member + peer/client URLs
```

Expected: `/stores` enumerates every TiKV/TiFlash node with address, capacity, region count, version, and state — the storage-tier roster. `/members` returns PD peer and client URLs, extending the graph to the PD quorum.

The audited route set also carried state-changing methods (operator/scheduler creation and deletion, configuration and placement-rule updates, store state/labels/weights, tombstone removal). A successful unauthenticated GET proves disclosure only — whether mutators pass through the deployment's proxies/middleware needs explicit authorization and a rollback plan. Port 2379 is also etcd's home port — distinguish the two before reporting ([[etcd]]).

**Fingerprint the mutator without invoking it.** The read side proves the API is reachable; the write side is proven by *presence*, not by execution, unless you are on an authorized disposable cluster:

```bash
# SAFE: confirm the route exists and whether auth middleware sits in front — do NOT send a create body
curl -s -o /dev/null -w '%{http_code}\n' -X POST "$pd/schedulers" \
  -H 'Content-Type: application/json' --data '{}'   # 400/422 (reached handler, rejected body) vs 401/403 (gated) vs 404 (absent)
```

Decision point: a `400`/`422` here means your empty body reached the handler — the mutator is reachable and ungated; that status alone is the finding, and you stop. A `401`/`403` means middleware guards it. Never send a well-formed operator/scheduler/placement body against a production PD to "confirm" write access — that reschedules real data.

**Is this actually PD, or etcd?** Both default to 2379.

```bash
curl -s "http://198.51.100.20:2379/pd/api/v1/version" | jq .   # PD responds
curl -s "http://198.51.100.20:2379/version"           | jq .   # etcd server/cluster version
```

If `/pd/api/v1/*` 404s but `/version` returns `etcdserver`/`etcdcluster`, you are on etcd — pivot to [[etcd]].

Evidence: the `/stores`, `/members`, and `/config` bodies, plus the single status-code probe proving a mutator is reachable-but-ungated. Report disclosure and *potential* control separately; the honesty boundary is that you demonstrated reads.

## Phase 4 — TiKV status (20180)

Goal: the storage-node equivalent of Phase 1 — confirm the TiKV status plane is open and read its config/region state. TiKV is Rust, so several paths merely *resemble* Go pprof.

Implemented in Rust, several paths merely resemble Go pprof:

```bash
tikv=http://198.51.100.30:20180
curl -si "$tikv/status"
curl -s  "$tikv/config"          | jq .
curl -s  "$tikv/engine_type"; echo
curl -s  "$tikv/region"          | jq .      # region metadata on this store
curl -s  "$tikv/resource_groups" | jq .
curl -s  "$tikv/debug/pprof/cmdline" | tr '\0' ' '; echo
curl -s  "$tikv/metrics"         | head
```

Expected: `/config` returns the full TiKV configuration (data dir, raftstore params, PD endpoints); `/engine_type` returns `raft-kv` or `partitioned-raft-kv`. The pprof-shaped paths exist but are served by TiKV's own HTTP stack, not Go's — do not assume Go `pprof` semantics for every subpath.

Destructive siblings on the same router (`POST /config`, `PUT /config/reload`, log-level changes, `PUT /pause_grpc`/`resume_grpc`): fingerprint from source/allowed methods; do not execute on production to "prove" the read side. The method-fingerprint probe from Phase 3 applies here too — an `OPTIONS` or malformed-body status code tells you the handler is reachable without mutating anything.

Evidence: `/config` and `/status` bodies, decoded `cmdline`. One status store's config confirms the pattern; you do not need to sweep every TiKV node to make the point.

## Phase 5 — Monitoring stack

Goal: harvest the Prometheus target list as a free, authoritative inventory of the whole deployment, and distinguish recon from compromise.

```bash
prom=http://198.51.100.40:9090
curl -s "$prom/api/v1/status/buildinfo" | jq .
curl -s "$prom/api/v1/targets" | jq '.data.activeTargets[] | {scrapeUrl,health,labels}'
curl -sG "$prom/api/v1/query" --data-urlencode 'query=up' | jq .
```

Expected: `targets` returns every scrape endpoint with `job` labels (`tidb`, `pd`, `tikv`, `tiflash`, `node_exporter`, `grafana`) and addresses — the complete component map, including the sidecar status ports you could not guess (Phase 2's ng-monitoring listener often appears here).

Prometheus targets are a free inventory of the whole deployment (component names, addresses, roles); Grafana and exporters on the same host extend the surface. Claiming admin impact requires verifying a state-changing endpoint (admin API/lifecycle) is actually enabled — an open query API is recon, not compromise.

Decision point: the Prometheus *query* API (`/api/v1/query`) is read-only recon. Impact escalates only if (a) the Prometheus *admin* API (`/api/v1/admin/tsdb/*`) is enabled — check `--web.enable-admin-api`, default off — or (b) Grafana on the same host is unauthenticated or on default creds (see [[grafana]]). Do not claim "monitoring compromise" from the query API alone.

Evidence: the `targets` list (redact nothing — addresses are the inventory) and the `buildinfo`. Pivot any newly discovered status port back through Phases 1–4.

## Phase 6 — Component-transport verification

Goal: prove whether cluster data crosses the segment in the clear. Component TLS is supported but, in the stock configuration, off — and it is all-or-nothing, so one plaintext hop means every hop is plaintext.

TLS between components is supported but not enforced in the stock configuration. From an authorized observation point:

```bash
sudo tcpdump -i eth0 -nn -s0 -w tidb.pcap \
  'tcp port 2379 or tcp port 2380 or tcp port 10080 or tcp port 20160 or tcp port 20180'
tshark -r tidb.pcap -Y 'tls.handshake or http.request' \
  -T fields -e ip.src -e ip.dst -e tcp.dstport -e http.request.full_uri
tshark -r tidb.pcap -Y 'tls.handshake.type == 1'   # ClientHello presence check
```

Expected (plaintext deployment): `http.request` rows on 10080/2379/20180 with full URIs and readable bodies; no `tls.handshake.type == 1` on the component ports. Expected (TLS deployment): ClientHellos on those ports, no cleartext `http.request`.

Absence of decoded TLS alone proves nothing — confirm the capture holds complete new connections, then look for the ClientHello or probe each listener with `openssl s_client`. Report SQL-client TLS (4000) and component TLS separately; a cluster can enforce one and not the other.

**Two transport checks, separately reported:**

```bash
# 1. Is the hop encrypted at all?
openssl s_client -connect 198.51.100.20:2379 -brief </dev/null 2>&1 | head
#    immediate plaintext/connection-refused-of-TLS → unencrypted component traffic

# 2. If TLS is on, is peer identity actually verified (cluster-verify-cn / cert-allowed-cn)?
openssl s_client -connect 198.51.100.20:2379 </dev/null 2>&1 | grep -i 'verify\|CN ='
#    a server that completes the handshake with NO client cert, or accepts a self-signed one,
#    has TLS-without-authentication — report it as "encrypted but not mutually authenticated"
```

Decision point: encryption and authentication are two findings, not one. A cluster can enable TLS (traffic encrypted) yet leave `cluster-verify-cn`/`cert-allowed-cn` unset (any cert, or none, accepted) — that is a weaker boundary than it looks, and it is only provable from an authorized vantage with a test cert.

Evidence: the pcap filename and the tshark summary table showing cleartext component requests (or their absence), plus the two `openssl s_client` transcripts. This is the one claim you often cannot close from a single external host — name it as a segment/deployment property.

## Phase 7 — Hardening checks to report

Status/control listeners bound to loopback or a dedicated management network; firewalls scoping 10080/20180/2379/2380/20160 and monitoring to required peers; client certificates for remote management with the CA/CN policy verified; pprof disabled or restricted where profiling is not operationally required. After TLS enablement, validate 10080/2379/20160 with the intended CA and again WITHOUT a client cert — a correct mTLS endpoint rejects it rather than silently falling back.

### Config pairs — the deployment failure modes

TiDB findings are configuration, not source-code, bugs. The VULNERABLE/SECURE pairs here are config, and they are what your remediation paragraph should point at.

**Status-port binding.** The single most common root cause: the status host left on a wildcard address.

```toml
# VULNERABLE (tidb.toml) — status plane reachable from every peer on the network
[status]
status-host = "0.0.0.0"
status-port = 10080
report-status = true

# SECURE — status plane on loopback / a management interface, firewalled to monitoring peers only
[status]
status-host = "127.0.0.1"     # or a dedicated management-NIC address
status-port = 10080
report-status = true          # monitoring still works; the port is not world-reachable
```

**Component TLS (all-or-nothing, plus CN verification).** Encryption without identity verification is the half-measure to watch for.

```toml
# VULNERABLE — no cluster TLS: component traffic is plaintext on the segment
# (security.cluster-ssl-ca / -cert / -key unset on TiDB, PD, and TiKV)

# SECURE (set consistently on TiDB, PD, TiKV, TiFlash) — encrypted AND peer-authenticated
[security]
cluster-ssl-ca   = "/etc/tidb/certs/ca.pem"
cluster-ssl-cert = "/etc/tidb/certs/tidb.pem"
cluster-ssl-key  = "/etc/tidb/certs/tidb-key.pem"
cluster-verify-cn = ["TiDBCluster"]   # reject peers whose cert CN is not on the list
# TiKV/PD equivalent: security.cert-allowed-cn = ["TiDBCluster"]
```

The failure mode to report explicitly: `cluster-ssl-*` set (traffic encrypted) but `cluster-verify-cn`/`cert-allowed-cn` empty — any valid-chain or self-signed peer is trusted. Verify the CN policy, do not assume TLS implies mutual auth.

**pprof / debug surface.** Where profiling is not operationally required, the whole `/debug/*` tree should not be reachable from untrusted networks — there is no per-endpoint auth toggle, so the control is network placement (bind + firewall) plus diagnostic-mode restriction, not an app flag.

## Noise and scope discipline — what NOT to do at volume

The TiDB management plane makes it trivial to generate load or state changes that read as abuse, not assessment. Keep every probe single-request and read-only unless an authorized disposable environment says otherwise.

- **Never fire PD/TiKV mutators on production to "confirm" write access.** Creating a scheduler, moving a store to tombstone, changing a placement rule, or `POST /settings log_level` reschedules real data or changes real logging. Prove reachability with a *status code* (Phase 3's empty-body probe), not an effect.
- **Treat the plain-GET state-changers as mines.** `/tables/{db}/{table}/scatter`, `/stop-scatter`, and `/binlog/recover?op=reset` mutate on a GET — a naive recursive crawler or an SSRF payload can trip them. Exclude them from any automated sweep; invoke only with explicit sign-off on a disposable cluster.
- **`/debug/zip` and `profile?seconds=N` are load events.** A 10-second CPU profile against a hot node is a measurable performance hit. Use `seconds=1`, once, and prefer the snapshot endpoints (`cmdline`, `heap`) for evidence.
- **Do not iterate `/mvcc/*`, `/regions/*`, or `/plan_replayer/dump/*` to "map" the keyspace.** One representative body proves the disclosure class; volume turns a Medium info-leak into an availability complaint.
- **Do not port-scan the internal cluster through an SSRF or `/plan_replayer` fetch** beyond the single request that demonstrates reach. The PoC is one hop, not a network map.
- **Scope the capture.** In Phase 6, filter tcpdump to the component ports and the hosts you are authorized to observe; do not mirror a production segment wholesale.

## Verified CVE quick table

Techniques above are the product; these are the few component CVEs worth a check, weighted to what is current and real. TiDB's engine CVE history is thin — the live surface is configuration and exposure, not a steady CVE stream.

| Component | CVE | Problem | Fixed | Note |
|---|---|---|---|---|
| TiDB | CVE-2024-37820 | Nil-pointer dereference reachable via crafted input → panic / request-level DoS (Medium) | see advisory | Current-ish; confirm the exact affected range against the pingcap/tidb advisory before claiming it |
| TiDB | CVE-2022-31011 | Auth bypass via crafted authentication requests (5.3.0; CVSS 7.8) | 5.3.1 | >1yr; one line of context only — unlikely live on a maintained cluster |
| TiKV | CVE-2023-30635 | Remote DoS: a crafted PD-timestamp response triggers a fatal error in TiKV 6.1.2 | patched post-6.1.2 | >1yr; context only |

**Verify-before-you-report trap — CVE-2025-26866.** Third-party trackers (e.g. stack.watch) title CVE-2025-26866 as *"RCE in TiDB PD via Hessian deserialization."* It is **not TiDB**. The affected product in the authoritative Apache record is `org.apache.hugegraph:hg-pd-core` 1.7.0 — the Placement Driver component of **Apache HugeGraph**, an unrelated project that also happens to name a component "PD." PingCAP's TiDB PD is written in Go and does not use Hessian/Java deserialization. Do not map this CVE onto a TiDB target; demand the Apache advisory link and read the affected-package coordinates.

**The 2026 PingCAP incident is not a TiDB-engine CVE.** Between 2026-09-09 and 2026-10-07 an attacker used stolen service-account credentials to access PingCAP's internal/cloud-control-plane systems (TiDB Cloud). It has no CVE, the entry point was credential theft, and PingCAP reports no evidence that customer TiDB databases were read. Cite it, if at all, as evidence that the management/control plane is the realistic target — never as a database-engine vulnerability or an RCE in the SQL layer.

A second trap from the same period: a widely shared post alleging a "critical FastAPI-style RCE in TiDB" or similar framework-crossover claims — there is no such advisory. Any extraordinary TiDB-core RCE claim needs a primary advisory link (NVD or the pingcap/tidb GitHub Security Advisories page) before it goes in a report.

## Coverage closeout — falsifiable claims

Know when you are done, and be able to defend it. Frame coverage as claims you actively tried to *disprove*: a claim you attacked and could not break is evidence; a checklist you ticked is not. For each, record the method, the request, the result — and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The TiDB status plane (10080) answers without a credential | every status endpoint demands mTLS or is unreachable off the management net (Phase 0/1) |
| The PD API (2379) discloses cluster state unauthenticated | `/pd/api/v1/*` requires a client cert or returns 401/403 (Phase 3) |
| A PD/TiKV mutator is reachable and ungated | every mutator probe returns 401/403, not a handler-level 400/422 (Phase 3/4) |
| pprof leaks argv / config paths | `/debug/pprof/*` and `/debug/zip` are absent or network-restricted (Phase 2) |
| A status-port fetch reaches other nodes | `/plan_replayer/dump` is absent or cannot be driven to fetch cross-instance (Phase 1.3) |
| Cluster data crosses the segment in cleartext | every component hop shows a ClientHello and no cleartext `http.request` (Phase 6) |
| Component TLS is encrypted *and* peer-authenticated | handshakes require a CN-allowlisted client cert; no-cert/self-signed is rejected (Phase 6/7) |
| Monitoring hands over a full inventory or admin control | Prometheus `targets` is gated and the admin API is disabled; Grafana is authenticated (Phase 5) |

The claims you can rarely close from a single external host: plaintext-on-the-wire and CN-less TLS (Phase 6) — both need an authorized on-segment vantage. Name them as deployment requirements on the operator, not as properties you confirmed from outside.

## Appendix — tools in prose

nmap (component-port sweep), curl and jq (status/API sweeps), openssl s_client (transport and mTLS/CN probing), go tool pprof (heap analysis), tcpdump/tshark (component-traffic capture), unzip (`/debug/zip` and plan-replayer bundles), ss/netstat (host-side listener mapping).

## References

- TiDB monitoring API (status port, `/status`, `/schema_storage`, PD API address/port) — https://docs.pingcap.com/tidb/stable/tidb-monitoring-api/
- TiDB HTTP API route inventory (status-port endpoints, `/debug/zip`, `/plan_replayer/dump` cross-instance fetch, `/settings` POST, scatter/stop-scatter, `/upgrade`, diagnostic mode) — https://github.com/pingcap/tidb/blob/master/docs/tidb_http_api.md
- PD API v1 reference (stores, schedulers, operators, config, members, mutators) — https://download.pingcap.com/pd-api-v1.html
- Enable TLS between TiDB components (all-or-nothing, `cluster-verify-cn` / `cert-allowed-cn`, per-component certs) — https://docs.pingcap.com/tidb/stable/enable-tls-between-components/
- NVD, CVE-2024-37820 (TiDB nil-pointer dereference) — https://nvd.nist.gov/vuln/detail/CVE-2024-37820
- GHSA-4whx-7p29-mq22 / CVE-2022-31011 (TiDB authentication bypass, fixed 5.3.1) — https://github.com/pingcap/tidb/security/advisories/GHSA-4whx-7p29-mq22
- CVE-2023-30635 (TiKV 6.1.2 DoS via crafted PD timestamp) — https://nvd.nist.gov/vuln/detail/CVE-2023-30635
- CVE-2025-26866 (Apache HugeGraph hg-pd-core Hessian deserialization — **not** TiDB PD; misattribution trap) — https://nvd.nist.gov/vuln/detail/CVE-2025-26866
- PingCAP security incident report (2026 TiDB Cloud control-plane credential theft; no CVE, not an engine bug) — https://www.pingcap.com/trust-hub/security/ceo-note-october-2026/
- NCC Group, TiDB security assessment (public report) — https://www.nccgroup.com/media/qetaerqm/ncc_group_pingcap_e022582_report_2026-06-25_v11.pdf
- pingcap/tidb GitHub Security Advisories (authoritative TiDB advisory index) — https://github.com/pingcap/tidb/security/advisories
- HackTricks, pentesting TiDB (4000/10080) — src/network-services-pentesting/4000-10080-pentesting-tidb.md (CC BY-NC 4.0)
