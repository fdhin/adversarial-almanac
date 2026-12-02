---
technology: GlusterFS
kind: bug-bounty-methodology
audience: ai-agent
status: upstream-only
family: storage
version: "1.1"
last-refresh: 2026-12-02
provenance: "upstream-only; zero corpus evidence by design — port facts and mount/auth behavior grounded against docs.gluster.org Setting-Up-Clients; CVE-2018-1088 chain, detection commands, and mitigation list grounded against Red Hat article 3414511; CVE-2022-48340 against the Red Hat CVE record; CVE-2023-26253 against gluster/glusterfs issue 3954 + rewritten from HackTricks (src/network-services-pentesting/24007-24008-24009-49152-pentesting-glusterfs.md), CC BY-NC 4.0, accessed 2026-11-13. v1.1 enrichment 2026-12-02 (Claude Opus 4.8 + web research): added the boundary-model page and 'where the money is' triage; deepened every phase with expected-output, decision-point, and evidence blocks; added VULNERABLE/SECURE volume-option config pairs; added a verified CVE quick table — CVE-2018-1112 (auth.allow regression of 2018-1088; any client mounts a volume relying only on auth.allow; TLS pools unaffected; fixed 3.10.12/4.0.2) per Red Hat article 3422521 + NVD CVE-2018-1112, and CVE-2018-10907 (server-rpc-fops.c alloca stack overflow reached by an authenticated-by-mount client; fixed 4.1.5) per Red Hat CVE record + Gentoo GLSA-201904-06; added a 'verify before you report' trap for the non-GlusterFS bulk Fedora advisory FEDORA-2026-91259c13b9 / CVE-2026-84975; added coverage-closeout falsifiable claims and a References trail. TLS/auth semantics grounded against docs.gluster.org SSL and Tuning-Volume-Options and the Red Hat RHGS administration guide (get-state is node-local; auth.allow/reject affect only FUSE, nfs.rpc-auth-* for NFS)"
---

# GlusterFS bug-bounty methodology

Companion overview: [[glusterfs]].

Scope: the glusterd management plane (24007–24008 and friends), unauthenticated native-client volume mounts, the `gluster_shared_storage` special volume, the server-side reach a mount buys you, transport posture, and verified CVE triage. Sibling storage surfaces with their own units: [[nfs]].

**Audience and rules of engagement.** This is written for operators and the AI agents assisting them under written authorization. Everything below is single-request, low-volume, and evidence-oriented. GlusterFS findings are unusually easy to make destructive — a read-write mount of a volume other machines trust is live production storage — so every state-changing step is gated to an explicitly authorized, disposable lab, never a customer pool, unless the program says otherwise in writing.

## The GlusterFS boundary model in one page

GlusterFS has no per-user authentication in its native path. There is no login, no token, no session. The boundary is the mount itself, and the whole security posture reduces to one question: **can you reach the ports, and does the volume narrow who may connect?** Four structural facts drive every finding:

- **Reachability tends to equal authorization.** By architecture any client that can reach the pool may mount any volume unless an administrator narrows that with per-volume CIDR filters (`auth.allow`/`auth.reject`) or TLS with certificate-identity checks. Defaults are permissive: `auth.allow` is `*` and `auth.reject` is `NONE`.
- **Authorization is address- or certificate-based, never identity-based.** `auth.allow` trusts a source IP (spoofable at the network layer and, under CVE-2018-1112, historically not enforced at all); `auth.ssl-allow` trusts a certificate common name (and admits *anyone* if set to `*`). Neither knows which user is behind the client.
- **The management plane enumerates the estate pre-authentication.** An exposed glusterd on 24007 answers remote peer- and volume-info queries without pool membership — the target list is handed over before you touch the data path.
- **Cluster features place root-consumed files inside mountable volumes.** The snapshot scheduler historically dropped a root cron source inside `gluster_shared_storage` (CVE-2018-1088), turning a data-plane mount into server-side code execution. The general lesson outlives that one CVE: inventory what consumes a special volume before assuming nothing executes from it.

Two mount behaviors compound these. First, the server named in `mount -t glusterfs HOST:VOL` is only used to fetch the volume's configuration file (the **volfile**); your client then connects directly to every peer that volfile lists, so management-plane reachability of one node and data-plane reachability of the brick-hosting nodes are *separate* findings. Second, once you hold a mount you are an authenticated-by-mount client — able to send native-protocol RPCs straight at the bricks, which is the precondition for the server-side memory-corruption class (Phase 4).

The single most productive sentence here: **a GlusterFS engagement is a reachability problem, not a credential problem.** You are not breaking a login; you are proving which machines can reach which bricks, and what the pool does — or fails to do — to narrow that set.

### Where the money is (triage priority)

| Priority | Class | Typical GlusterFS shape | Typical severity |
|---|---|---|---|
| 1 | Unauthenticated volume mount | Volume with default or `auth.allow`-only access control; no TLS. Full read-write to a filesystem other hosts trust. CVE-2018-1112 removed even the `auth.allow` fence on old builds | Critical |
| 2 | `gluster_shared_storage` → root cron (CVE-2018-1088) | 3.x server, snapshot scheduling ever enabled, shared volume mountable by a client → root-parsed cron source is attacker-writable | Critical |
| 3 | Mount as a protocol foothold | A mount makes you an authenticated-by-mount client; crafted native RPC reaches brick code → crash / possible RCE (CVE-2018-10907 class) | High |
| 4 | Unauthenticated management-plane enumeration | glusterd 24007 reachable → peer, volume, brick, and option topology without credentials | Medium–High (recon multiplier) |
| 5 | Weak access-control posture | `auth.allow` CIDR (spoofable), `auth.ssl-allow '*'` (admits any cert), NFS/SMB parallel paths that `auth.allow` never covered | High |
| 6 | Plaintext native protocol on the wire | `client.ssl`/`server.ssl` off → volfile + file data cross the segment in clear; no management encryption | Medium (bounty hardening) / High (assessment) |
| 7 | Version / port drift | Randomized brick ports (Gluster 10+), stale packages vs distribution backports — gates whether any CVE above applies | Info → gates everything |

Phases 0–1 build the target map without credentials; Phases 2–4 are where the payouts are; Phases 5–7 close out transport, version, and reporting. Work them in order on a fresh target.

### Noise and scope discipline

What *not* to do at volume: do not sweep brick-port ranges across a `/16` (Gluster 10+ randomizes them, so you will scan thousands of ports for nothing and light up every IDS on the segment — anchor on the management ports instead); do not mount read-write first (always read-only, see Phase 2); do not throw malformed XDR at glusterd hoping for a crash (a short generic record is not a reproducer for any of the memory-corruption CVEs — Phase 6); do not copy production TLS material outside scope to defeat an SSL gate; and never leave a cron marker, a remounted volume, or a test file behind. One mount, one enumeration pass, one documented PoC per finding.

## Phase 0 — Fingerprint the pool

Goal: confirm a GlusterFS pool is present and separate management-plane reachability from data-plane reachability before touching either.

```bash
nmap -p 24007,24008,24009,49152-49200 -sV 198.51.100.10
```

**Expected output / decision point.** 24007 open and answering is **glusterd** — the management daemon — even when this node hosts no brick for the volume you want; record it as a management-plane finding separate from data access. Brick ports live at 49152 upward on current builds (24009+ on legacy builds), but from Gluster 10 they are randomized within the `base-port`..`max-port` range in `glusterd.vol`, so **never gate your assessment on a brick port being visible** — treat 24007 as the anchor and let Phase 1's `volume info` tell you the real brick host/port pairs. If 24007 is filtered from your segment but a brick port answers, that itself is a topology note (someone firewalled management but not data).

Install the client utilities on the attacking host: `apt install -y glusterfs-cli glusterfs-client`. Match the client major version to the target where you can (`gluster --version`) — a wildly mismatched client can fail a mount for protocol reasons that look like an auth gate and send you chasing a non-finding.

**Evidence to capture:** the `nmap -sV` banner lines for 24007/24008 and any brick port, the target node's `gluster --version` if you can reach it, and a one-line statement of which planes (management, data) are reachable from your authorized vantage point.

## Phase 1 — Remote enumeration without credentials

Goal: turn an exposed glusterd into a map of volumes, bricks, and the exact options that will decide your mount — all without pool membership.

The CLI's `--remote-host` option points commands at a remote glusterd — no pool membership required:

```bash
gluster --remote-host 198.51.100.10 peer status
gluster --remote-host 198.51.100.10 volume info all
```

**Expected output / decision point.** `peer status` names the trusted pool (cluster membership); `volume info all` is the target list — volume names, brick host/path pairs, transport types, and the options that gate your mount: `auth.allow`/`auth.reject` CIDR filters and TLS settings. Read those options *before* attempting a mount, because they tell you which Phase 2 outcome to expect:

- `auth.allow: *` (or the option absent) → expect an unauthenticated mount to succeed (top-priority finding).
- `auth.allow: <CIDR>` with no TLS options → address-only control; note it for CVE-2018-1112 (historically unenforced) and for L3 spoofing discussion in the report.
- `client.ssl`/`server.ssl on`, or `auth.ssl-allow` present → TLS-gated; a mount needs provisioned certificate material (lab only), and an unauthenticated mount *should* fail. If it succeeds anyway, that is the finding.

If the pool serves NFSv3 or CIFS as well, those are parallel paths to the same bricks — and `auth.allow`/`auth.reject` do **not** cover them (NFS access is governed by `nfs.rpc-auth-*` instead), so a volume locked down for FUSE can still be wide open over NFS. Note every transport `volume info` reveals.

**What you cannot get this way.** `gluster get-state` produces a far richer dump (global options, per-brick client lists, every volume option set or not) but it is **node-local** — it writes to `/var/run/gluster/glusterd_state_*` on the server and is not a remote `--remote-host` procedure. Do not promise a client-list dump you can only obtain with local access; say so in the report.

**Evidence to capture:** the full `volume info all` output (it *is* your attack-surface table), the transport and auth options per volume, and the peer list. One pass is enough — there is no reason to poll.

## Phase 2 — Mount the volume

Goal: prove whether the access-control fence exists and holds. Read-only first, always.

```bash
sudo mkdir -p /mnt/gluster
sudo mount -t glusterfs -o ro 198.51.100.10:<vol_name> /mnt/gluster
```

Read-only first. If the mount fails, the client log (`/var/log/glusterfs/<vol_name>-*.log`) names the gate: TLS enforcement (`transport.socket.ssl`/client+server SSL volume options) or address-based access control (`auth.allow`). A TLS-gated volume in an authorized lab takes a provisioned client's material (`/etc/ssl/glusterfs.pem`, `.key`, `.ca` per the upstream TLS guide) — never copy production credentials outside scope. Remember the fan-out: the mount server only serves the volfile; your client then talks to every peer it lists.

**Decision point — read the log, do not guess.** The client log is explicit about *which* gate refused you, and the distinction is the finding:

- A successful read-only mount of a volume with `auth.allow: *` or no filter → **unauthenticated mount, Critical.** Inventory (read-only) and stop; the proof is the directory listing, not the data.
- `SSL/TLS` or `client.ssl`/handshake errors in the log → transport is enforced; an unauthenticated mount is *correctly* refused. Not a finding by itself.
- An `auth.allow` rejection (your source IP not in the CIDR) → address control is active. On servers before 3.10.12 / 4.0.2 this fence was a **regression victim (CVE-2018-1112)**: the allowlist was not enforced and any client could mount a volume relying only on `auth.allow`. Reconcile the server version from Phase 0 before claiming it; TLS-authenticated pools were never affected.

### 2.1 VULNERABLE / SECURE — the access-control configuration

The failure modes are configuration-level. These are the `gluster volume set` states you are reading in `volume info`:

```bash
# VULNERABLE — default, or address-only control
gluster volume set myvol auth.allow '*'                 # default: any reachable client mounts
gluster volume set myvol auth.allow '198.51.100.0/24'   # L3-spoofable, and on < 3.10.12 / 4.0.2
                                                        #   the allowlist was not enforced at all (CVE-2018-1112)
# no client.ssl / server.ssl → native protocol in cleartext, identity never proven

# SECURE — TLS with a certificate-identity allowlist and management encryption
gluster volume set myvol client.ssl on
gluster volume set myvol server.ssl on
gluster volume set myvol auth.ssl-allow 'client-cn-1,client-cn-2'   # explicit CNs, never '*'
gluster volume set myvol ssl.certificate-depth 2                    # bound the chain
# plus: create /var/lib/glusterd/secure-access on every node so the management plane is encrypted too
```

`auth.ssl-allow '*'` is the trap on the secure side: with TLS on but the allowlist wildcarded, *any* TLS-authenticated client mounts the volume — the certificate check becomes decorative. And GlusterFS always performs mutual TLS authentication, but clients do nothing with the authenticated server identity, so TLS buys you confidentiality and client-identity control, not server-impersonation protection.

**Evidence to capture:** the mount command, the relevant client-log lines (success, or the exact gate that refused you), and a read-only directory listing proving access — `find /mnt/gluster -xdev -maxdepth 2 -printf '%M %u:%g %p\n'` captures ownership and mode without reading file contents. Never exfiltrate more than the proof needs; unmount and remove the mountpoint when done.

## Phase 3 — `gluster_shared_storage` and the CVE-2018-1088 chain

`gluster_shared_storage` is a feature volume consumed by geo-replication and snapshot scheduling. The historical escalation (CVE-2018-1088, Red Hat–rated Important, fixed in the RHSA-2018:1136/1137 generation) is precise: on a 3.x server where an administrator ever ran `snap_scheduler.py init`, that script created `/etc/cron.d/glusterfs_snap_cron_tasks` as a **symlink into this volume** — and since any client may mount the volume, any client that can write it controls a file root's cron parses. Disabling scheduling later does not remove the symlink.

Server-side preconditions first (from the vendor's own detection steps):

```bash
gluster volume get all cluster.enable-shared-storage
ls -l /etc/cron.d/glusterfs_snap_cron_tasks      # symlink → shared_storage?
```

**Decision point.** Three conditions must all hold before this is live, and you confirm them in order: (1) the server is 3.x-era and pre-fix — reconcile from Phase 0; (2) snapshot scheduling was ever enabled, which is what created the symlink — the `ls -l` above is the tell; (3) the shared volume is mountable by your client — Phase 2 proves it. Miss any one and this is historical-precondition analysis, not an exploitable path — say so rather than forcing it.

Client-side, in an explicitly authorized disposable lab only: mount read-only, inventory the volume (`find /tmp/gss -xdev -printf '%M %u:%g %p\n'`-style), then remount read-write and validate with a marker rather than a shell:

```bash
sudo mount -o remount,rw /tmp/gss
printf '* * * * * root /usr/bin/touch /tmp/marker-cve-2018-1088\n' | \
  sudo tee /tmp/gss/glusterfs_snap_cron_tasks
```

The entry mutates a root cron source — remove it immediately after validation. Current releases changed the shared-storage access model; treat the chain as historical-precondition analysis, not a default expectation. An older hint worth one filesystem look: `/ss_bricks/` appeared in past guidance, but no documented version maps it to automatic execution — inventory consumers instead of assuming code runs from it.

**The lesson that outlives the CVE.** The reportable property is structural, not version-bound: *any* root-consumed file (cron entry, script, config loaded with elevated privilege) that lives inside a client-mountable volume is a data-plane-to-control-plane bridge. When you inventory a special volume, grep for symlinks pointing back out into `/etc`, `/usr/local`, or service config paths, and enumerate which daemons read from the volume at what privilege. The modern secure posture is to keep `gluster_shared_storage` unreachable by untrusted clients (TLS + non-wildcard `auth.ssl-allow`, Phase 2) and to verify no cron/script residue survived a scheduler that was later disabled.

**Evidence to capture:** the server-side `volume get`/`ls -l` output showing the symlink (if present) and the pre-fix version; on the client side, the read-only inventory showing the cron file is attacker-writable, and the `touch` marker's effect — then its removal. The marker *is* the PoC; a shell payload is never necessary and raises the blast radius.

## Phase 4 — Mount as a protocol foothold: server-side reach and parallel paths

Goal: recognize that a mount is not the end state — it makes you a client the bricks will talk native protocol with, and it is one of several transports to the same data.

### 4.1 The mount is an authenticated-by-mount RPC channel

Once a volume is mounted (or once you can speak the native protocol to a brick port), you are the kind of client the historical server-side memory-corruption CVEs assumed. The cleanest-documented example is **CVE-2018-10907**: fixed-size `alloca(3)` buffers in `server-rpc-fops.c` meant an authenticated attacker who mounted a volume and sent a string longer than the buffer could crash the brick or potentially execute code (fixed in 4.1.5). The 2018 batch around it (dict-unserialize memory read CVE-2018-10911, `posix_get_file_contents` info exposure CVE-2018-10913, and the symlink/RCE group in RHSA-2018:3432) all share the shape: *reachability to the brick + a crafted RPC field*, not a separate credential.

This reframes the mount finding. If an unauthenticated mount succeeds against an old build, the severity is not just "read/write to a trusted filesystem" — it is "unauthenticated attacker now holds the preconditions for server-side memory corruption." Reconcile the version and say which class is in reach; do not fuzz brick RPCs blindly on a production pool (that is a denial-of-service you were not authorized to cause).

### 4.2 Parallel protocols to the same bricks

`auth.allow`/`auth.reject` govern only the FUSE native client. A volume that refused your native mount may still be reachable over:

- **NFSv3** — governed by `nfs.rpc-auth-*` options, a completely separate allowlist. Probe with `showmount -e 198.51.100.10` and standard NFS methodology; a FUSE-locked volume exported over NFS with permissive `nfs.rpc-auth-allow` is the same data behind a different, often-forgotten fence. (Deep NFS technique lives in [[nfs]].)
- **SMB/CIFS** — if Samba fronts the volume, its own share ACLs apply, independent of the Gluster options.

**Decision point.** For every volume `volume info` lists, enumerate *all* its transports, not just native. The finding is frequently "native was locked down, NFS was not."

**Evidence to capture:** for 4.1, the version reconciliation plus the mount proof (the two together establish the class in reach) — never an actual crash on a production brick. For 4.2, `showmount`/SMB enumeration output and a read-only listing over the parallel path.

## Phase 5 — Wire posture: transport security and the fan-out

Goal: the deployment-boundary property no scanner asserts for you — is the native protocol actually encrypted, and does the volfile fan-out cross segments you can observe?

On a segment you are authorized to observe (tcpdump/mitmproxy), confirm whether brick and management traffic is TLS or plaintext. With `client.ssl`/`server.ssl` off, the volfile the server hands out — and every subsequent file-data connection to every peer it names — crosses the network in clear. Because the mounted server only serves the volfile and the client then fans out to all peers, plaintext exposure can span multiple hosts and segments from a single mount.

Management encryption is a separate switch: it requires `/var/lib/glusterd/secure-access` on each node. A pool can encrypt data-path brick traffic yet leave the management plane in cleartext, or vice versa — check both.

**Decision point.** In most bounty programs, plaintext-on-an-internal-segment is a hardening note; in an authorized assessment it is often the single most important observation, because it is a property of the *deployment* (where TLS terminates) that the application cannot assert for itself. Frame it as a customer deployment requirement, not an application bug.

**Evidence to capture:** a short packet capture (redacted) showing the native-protocol handshake in clear, or the `client.ssl`/`server.ssl`/management-encryption state from `volume info` plus the absence of `secure-access`. Passive observation also corroborates Phase 2 without sending a probe: a stream of real client traffic shows which volumes are actually in use.

## Phase 6 — Version triage against verified CVEs

Run `gluster --version` on every reachable node and reconcile package versions with distribution advisories before claiming anything.

- **CVE-2018-1112** — regression of CVE-2018-1088: the `auth.allow` allowlist was not enforced, so any client could mount any volume relying only on `auth.allow` (TLS-authenticated pools unaffected). Red Hat–rated Important, CVSS v3 8.8; fixed in glusterfs 3.10.12 / 4.0.2. Directly relevant to every Phase 2 address-only result on an old build.
- **CVE-2018-1088** — privilege escalation via the snapshot-scheduler symlink in shared storage (Phase 3). Preconditions: 3.x-era server, snapshot scheduling ever enabled, volume mountable by the client.
- **CVE-2018-10907** — stack buffer overflow via fixed-size `alloca` in `server-rpc-fops.c`, reachable by an authenticated-by-mount client sending an over-long string; crash or possible code execution (Phase 4). Fixed in 4.1.5.
- **CVE-2022-48340** — use-after-free in the DHT `dht_setxattr_mds_cbk` path; a remotely crafted request crashes the affected process. Network-vector, no privileges, availability impact (CVSS 7.5); the CVE record describes GlusterFS 11.0.
- **CVE-2023-26253** — stack buffer over-read in the FUSE notify path (`fuse-bridge.c`), reached through a client callback (`client_cbk_inodelk_contention` in the upstream report). Network-triggerable denial of service; the upstream report required a matching client/server setup on a development build — a generic short XDR record thrown at glusterd is *not* a reproducer, so do not report on that basis alone.

### 6.1 Quick table (verified)

| Component | CVE | Problem (attacker view) | Fixed |
|---|---|---|---|
| glusterfs-server (`auth.allow`) | CVE-2018-1112 | Regression of 2018-1088: allowlist not enforced — any client mounts a volume relying only on `auth.allow`; TLS pools unaffected | 3.10.12 / 4.0.2 |
| glusterfs (shared storage) | CVE-2018-1088 | Snapshot-scheduler cron symlink inside mountable `gluster_shared_storage` → root code execution from a client mount (Phase 3) | RHSA-2018:1136/1137 gen |
| glusterfs-server (`server-rpc-fops.c`) | CVE-2018-10907 | Authenticated-by-mount client sends over-long string → fixed-size `alloca` stack overflow → crash / possible RCE | 4.1.5 |
| DHT (`dht_setxattr_mds_cbk`) | CVE-2022-48340 | Network-vector use-after-free → process crash; availability only (CVSS 7.5); CVE record describes 11.0 | per distro advisory |
| FUSE bridge (`fuse-bridge.c`) | CVE-2023-26253 | Stack over-read via client callback → DoS; needs matching client/server dev setup, not a generic-XDR reproducer | upstream (issue 3954) |

Rule for all of these: never infer affected ranges or code execution from a CVE title; the title says "use-after-free", the advisory says denial of service. The 2018 cluster is historical — one line of context each — but the *techniques* they encode (address-only control is bypassable; a mount is an RPC foothold; shared volumes bridge to root) are current and are what the phases above test.

### 6.2 Verify before you report — the bulk-advisory trap

GlusterFS packages are rebuilt into large distribution batch advisories that share a single CVE ID across dozens of unrelated packages. In late 2026, **FEDORA-2026-91259c13b9 / CVE-2026-84975** swept glusterfs into a Fedora 45 batch whose actual fix was in unrelated code (flymake/libxml2-class), not in GlusterFS. A tracker listing glusterfs under a shared batch CVE is **not** a GlusterFS vulnerability — confirm the advisory describes a GlusterFS code path before reporting it. A GlusterFS-core RCE claim is extraordinary; demand an upstream advisory or commit, not a distro-rebuild row.

## Phase 7 — Reporting and remediation

Structure every finding impact-first, with copy-pasteable single-request PoC, expected-vs-actual output, and minimal redacted evidence. Severity rules of thumb: unauthenticated read-write mount of a trusted volume — Critical; shared-storage → root (CVE-2018-1088 preconditions met) — Critical; mount that establishes the server-side memory-corruption preconditions on an old build — High; unauthenticated management-plane enumeration — Medium–High as a recon multiplier; credential-free NFS/SMB path to a FUSE-locked volume — High; plaintext native protocol — Medium hardening / High in an assessment.

Remediation: upgrade to vendor-supported packages (mind backports); enforce TLS on client and server sides with certificate identity restrictions (`auth.ssl-allow` family per the upstream TLS guide, with explicit non-wildcard CNs) and CIDR filters (`auth.allow`) where TLS is impractical; enable management encryption (`/var/lib/glusterd/secure-access`); keep 24007–24008 on a private VLAN or behind SSH tunnels; govern NFS access separately with `nfs.rpc-auth-*`; monitor `glusterd.log` for unexpected peer and mount events. For the 1088 residue: verify `cluster.enable-shared-storage`, hunt lingering cron symlinks on servers where scheduling was ever enabled.

## Coverage closeout — falsifiable claims

Frame coverage as claims you actively tried to *disprove*. A claim you attacked and could not break is evidence; a ticked checklist is not. Record the method, the result, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| An unauthenticated client can mount a volume | every volume refuses the mount without provisioned TLS identity; the client log shows an SSL/handshake or `auth` gate (Phase 2) |
| The management plane enumerates the estate without credentials | 24007 is unreachable from your authorized segment, or `--remote-host` returns nothing without pool membership (Phase 1) |
| A client mount reaches a root-consumed file | no cron/script symlink points from `/etc` or service paths into a mountable volume; shared-storage uses the modern access model (Phase 3) |
| `auth.allow` alone is the access boundary | non-wildcard TLS certificate identity (`auth.ssl-allow`) is enforced in addition to any CIDR (Phase 2.1) |
| A mount establishes server-side memory-corruption preconditions | no reachable build predates the Phase 6 fixes, reconciled against distro backports (Phase 4.1, 6) |
| A parallel protocol bypasses the native filter | NFS/SMB are disabled or separately access-controlled (`nfs.rpc-auth-*`); no transport reaches a FUSE-locked volume (Phase 4.2) |
| Native traffic crosses an observable segment in clear | `client.ssl`/`server.ssl` on and management encryption present on every node (Phase 5) |

The one claim you can rarely close from outside: whether a TLS-gated volume you *cannot* mount would be read-write if you could. State it as a provisioned-client lab requirement on the customer, not a property you demonstrated.

## Appendix — tools in prose

`nmap` for port triage (anchor on 24007, not the randomized brick range), the `gluster` CLI in `--remote-host` mode for peer/volume enumeration, `mount -t glusterfs` with read-only discipline, `find`/`ls` for shared-storage inventory, `gluster volume get`/`volume info` for server-side precondition and access-control checks, `showmount`/SMB tooling for parallel-protocol paths, `tcpdump`/`mitmproxy` for wire-posture observation, and the upstream docs' TLS tooling (`/etc/ssl/glusterfs.{pem,key,ca}`, `ssl.certificate-depth`) for lab-gated volumes.

## References

- GlusterFS docs — Setting Up Clients (ports, volfile/mount behavior): https://docs.gluster.org/en/main/Administrator-Guide/Setting-Up-Clients/
- GlusterFS docs — SSL/TLS (`client.ssl`/`server.ssl`, `auth.ssl-allow`, `ssl.certificate-depth`, mutual auth, `secure-access`): https://docs.gluster.org/en/main/Administrator-Guide/SSL/
- GlusterFS docs — Tuning Volume Options (`auth.allow`/`auth.reject` FUSE-only, defaults, `nfs.rpc-auth-*`): https://docs.gluster.org/en/main/Administrator-Guide/Tuning-Volume-Options/
- Red Hat — CVE-2018-1088 detection and mitigation (article 3414511): https://access.redhat.com/articles/3414511
- Red Hat — CVE-2018-1112, `auth.allow` regression of 2018-1088 (article 3422521): https://access.redhat.com/articles/3422521
- Red Hat CVE record — CVE-2018-1112: https://access.redhat.com/security/cve/CVE-2018-1112
- NVD — CVE-2018-1112 (CVSS, affected < 3.10.12 / 4.0.2): https://nvd.nist.gov/vuln/detail/CVE-2018-1112
- Red Hat CVE record — CVE-2018-10907 (`server-rpc-fops.c` `alloca` overflow): https://access.redhat.com/security/cve/cve-2018-10907
- NVD — CVE-2018-10907: https://nvd.nist.gov/vuln/detail/CVE-2018-10907
- Gentoo GLSA-201904-06 — GlusterFS multiple vulnerabilities (authenticated-by-mount framing of 2018-10907): https://security.gentoo.org/glsa/201904-06
- Red Hat CVE record — CVE-2022-48340 (DHT use-after-free): https://access.redhat.com/security/cve/CVE-2022-48340
- gluster/glusterfs issue 3954 — CVE-2023-26253 FUSE over-read upstream report: https://github.com/gluster/glusterfs/issues/3954
- Red Hat RHGS Administration Guide — Obtaining Node Information (`get-state` is node-local): https://docs.redhat.com/en/documentation/red_hat_gluster_storage/3.5/html/administration_guide/obtaining_node_information
- Verify-before-report trap — FEDORA-2026-91259c13b9 / CVE-2026-84975 is a bulk Fedora batch advisory (non-GlusterFS fix); glusterfs was merely rebuilt in it: https://bodhi.fedoraproject.org/updates/FEDORA-2026-91259c13b9
