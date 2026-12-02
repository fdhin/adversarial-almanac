---
technology: "TLS/SSL server configuration attack surface"
kind: bug-bounty-methodology
audience: ai-agent
status: upstream-only
family: protocol
version: "1.1"
last-refresh: "2026-12-02"
provenance: "upstream-only; zero corpus evidence by design — Heartbleed (CVE-2014-0160) and POODLE (CVE-2014-3566, TLS_FALLBACK_SCSV, CVE-2014-3568) facts transcribed from OpenSSL security advisories 07 Apr 2014 / 15 Oct 2014; tool semantics transcribed from the testssl.sh man page (branch 3.3dev), rbsec sslscan README, and nmap ssl-enum-ciphers NSE docs (all fetched 2026-11-13); ROBOT / Lucky13 / CRIME / BREACH / CCS injection / Ticketbleed / DROWN / Logjam / Sweet32 stated as history by primary name and mechanism, no unverified CVE digits; source: \"six2dez/pentest-book (enumeration/ssl-tls.md, no license — rewritten with attribution), accessed 2026-11-13\" — the source's `testssl.sh --cert` invocation was checked against the testssl.sh man page and corrected (no such option; certificate checks are part of the default run). Enrichment 2026-12-02 (to the FastAPI-methodology standard): added the triage table, scope/noise discipline, VULNERABLE/SECURE configuration and mTLS code pairs, a coverage-closeout section, and a verified CVE quick table; grounded against the Opossum attack disclosure (opossum-attack.com, CVE-2025-49812 Apache) and its ALPACA lineage; the GitHub Security Lab mTLS failure taxonomy (Stepankin, 'mTLS: When certificate authentication is done wrong', CVE-2023-2422 Keycloak, CVE-2023-33201 Bouncy Castle, CVE-2023-28857 Apereo CAS); modern mTLS header-trust advisories (OpenShift Router CVE-2026-46579, Traefik 3.7.0–3.7.14 via Ingress-NGINX, Steeltoe fixed 4.3.0, RFC 9440 Client-Cert headers); and the OpenSSL security advisories of 13 Mar / 9 Jun / 25 Aug / 29 Sep 2026 (CVE-2026-2673 TLS 1.3 key-group selection, CVE-2026-84782 DTLS, CVE-2026-84783 X.509 extension-cache UAF, CVE-2026-45447 PKCS7_verify) — all fetched 2026-12-02"
---

# TLS/SSL bug-bounty methodology

Companion overview: [[ssl-tls]].

Scope: recon extraction from TLS endpoints, protocol/cipher downgrade reading, the named lineage bugs as history, client-certificate trust models, and the verified semantics of the three standard tools. This page covers the TLS wrapper on ANY TCP service; product-specific TLS-wrapped surfaces continue in their own units (e.g. [[fortinet-bug-bounty]] for FortiGate SSL-VPN).

Audience note: everything here assumes written authorization and a program's rules of engagement. Every technique is single-connection, low-volume, and evidence-oriented. The TLS layer is read-only to attack by design — you convict a server by what it discloses in one handshake, not by hammering it.

## Where the money is (triage priority)

TLS findings split into three economies: config findings that any scanner flags (low value, high volume, easy to dismiss as "informational"), trust-model findings that require understanding the deployment (mid-to-high value, under-reported), and recon that enables *other* findings (the highest ROI, because SAN gold scopes the whole engagement). Work top-down.

| Priority | Class | Where it lives | Typical bounty posture |
|---|---|---|---|
| 1 | **SAN / issuer recon → new attack surface** | Phase 0 | Not a finding itself; feeds subdomain/vhost inventory that yields the real bugs |
| 2 | **mTLS trust-model bypass** (header-trust, chain-order confusion, cert-store injection, CRLDP SSRF) | Phase 3 | High–Critical — authentication bypass; under-reported because it needs the deployment model |
| 3 | **Cross-protocol / STARTTLS desync** (Opossum, ALPACA) | Phase 1b | Medium–High where exploitable (HTTP); needs MITM position, so program-dependent |
| 4 | **Anonymous / NULL cipher acceptance** (aNULL/ADH/eNULL) | Phase 1 | Medium — encryption without authentication is a concrete finding, not just policy |
| 5 | **Live named-bug on a rotting endpoint** (Heartbleed, ROBOT, DROWN, Ticketbleed) | Phase 2 | High when the version-gated check convicts on an internal/appliance tier |
| 6 | **Forward-secrecy gaps / weak DH / downgrade-enabling order** | Phase 1 | Low–Medium — real on paper, often triaged as hardening |
| 7 | **Protocol floor** (SSLv2/v3, TLS 1.0/1.1 negotiating) | Phase 1 | Low–Info on perimeter; the *predictor* of everything above on internal tiers |
| 8 | **Certificate hygiene** (expiry, CN/SAN mismatch, SHA-1/MD5, <2048-bit) | Phase 0 | Low–Info; bundle them as patch-discipline evidence, don't file singly |

The inversion from a web-app engagement: on TLS, the lowest-severity reads (protocol/cipher/cert hygiene) are the *most* abundant and the *least* paid, while the recon that enables everything else (Phase 0) scores nothing on its own. Spend your time on Phases 0 and 3; file Phases 1 and 7 as a bundled hardening note unless a specific suite (aNULL, NULL, live Heartbleed) crosses into an exploitable finding.

## Scope and noise discipline — what NOT to do at volume

The TLS layer tempts automated abuse; most of it is noise or a RoE violation.

- **One tool pass, not three overlapping scans.** `testssl.sh`, `sslscan`, and `nmap --script ssl-enum-ciphers` each open dozens-to-hundreds of connections (testssl's `--each-cipher` alone probes ≈370). Run one comprehensive pass, read it, then send *targeted* `openssl s_client` probes to confirm the two or three reads that matter. Re-running all three on every host in a `/24` is a connection flood that proves nothing the first pass didn't.
- **Never convict a memory-corruption CVE by crashing the service.** Heartbleed, Ticketbleed and the OpenSSL CMS/PKCS7 heap bugs are demonstrated by the version/behavior marker, not by triggering the overflow. A segfaulted TLS listener is an availability incident and almost always out of scope.
- **Do not run Opossum/ALPACA exploitation without an explicit MITM authorization.** The *detection* probe (`curl -H "Upgrade: TLS/1.0"`) is one harmless request; the *exploit* requires an active man-in-the-middle, which most bounty programs forbid outright. Report the precondition, not a staged MITM, unless the RoE names active interception as in-scope.
- **Certificate-transparency pivots are passive — keep them that way.** crt.sh / Censys / CT-log lookups on the target's domains are free recon and touch the target zero times. Resolving and probing every SAN entry you find is the engagement proper; do it at the pace the program's rate rules allow, not in a burst.
- **`--each-cipher` and `-e` are for one host you care about**, not for sweeping a subnet. Full cipher enumeration is the noisiest thing in the toolkit.

## Phase 0 — Certificate and SAN recon (the goldmine)

Precondition: a reachable TLS port. This is the first thing you do on any HTTPS/STARTTLS/appliance target, before touching the application, because it is pre-authentication by design and costs one connection.

```bash
# full certificate detail
echo | openssl s_client -connect example.com:443 2>/dev/null \
  | openssl x509 -noout -text
# expiry dates only
echo | openssl s_client -connect example.com:443 2>/dev/null \
  | openssl x509 -noout -dates
# whole chain in order
openssl s_client -connect example.com:443 -showcerts </dev/null
# SAN list only — the enumeration feed, isolated
echo | openssl s_client -connect example.com:443 2>/dev/null \
  | openssl x509 -noout -ext subjectAltName
# a vhost that only answers to the right SNI — probe a specific name
echo | openssl s_client -connect 198.51.100.10:443 -servername staging.example.com 2>/dev/null \
  | openssl x509 -noout -subject -ext subjectAltName
```

Expected output to read:

```
# -ext subjectAltName on a healthy perimeter cert:
X509v3 Subject Alternative Name:
    DNS:example.com, DNS:www.example.com, DNS:api.example.com,
    DNS:*.internal.example.com, DNS:vpn-fra1.example.com
# -dates:
notBefore=... notAfter=Mar 14 00:00:00 2026 GMT    # past-due = hygiene finding
# an internal-CA issuer line names the real org and PKI:
issuer=C=US, O=Example Holdings Inc, OU=Corp PKI, CN=Example Issuing CA 02
```

Decision points: a wildcard `DNS:*.internal.example.com` on a *public* cert means internal naming leaked and every `host.internal.example.com` is a candidate; an issuer naming a corporate PKI behind a front domain reveals the real operator; a self-signed subject on an appliance names the device class (`CN=iLO`, `CN=FortiGate`). The SNI-sensitive probe (`-servername`) matters because one IP commonly fronts many vhosts — the default cert and the SNI-selected cert can differ, and the hidden one often carries the stale/internal name.

Extraction targets, in value order:

- **SAN entries** — a free hostname enumeration feed. Every `DNS:` entry is a vhost/subdomain candidate; wildcards show scope breadth; internal naming schemes leaked into public SANs hand you the org's host-naming convention. Feed all entries into the target inventory.
- **Issuer chain** — private/internal CA distinguished names reveal the PKI (and often the company's real name behind a front domain). Self-signed certs on internal appliances name the device class.
- **Serial numbers and fingerprints** — pivot keys for certificate-transparency log searchers and exposure databases (censys.io and crt.sh-style services, named in prose).
- **Certificate hygiene** — expiry, CN/SAN mismatch, SHA-1/MD5 signatures, sub-2048-bit RSA keys, missing intermediates. Each is a report finding in its own right, and together they score the operator's patch discipline.

**Evidence to capture:** the full `openssl x509 -noout -text` dump (or at minimum subject, issuer, SAN block, validity dates, signature algorithm, and public-key size), plus the SHA-256 fingerprint (`openssl x509 -noout -fingerprint -sha256`). Report SAN-derived hosts as a *derived inventory* with the cert as provenance, not as a vulnerability. Report hygiene issues as a single bundled table (field, observed value, expected), never one ticket per expired cert. Certificate-transparency confirmation (the same SAN appearing in a public CT log) strengthens an "internal name leaked publicly" claim.

## Phase 1 — Protocol and cipher downgrade reading

First pass with the comprehensive tool, then targeted probes. Read the first pass, decide which two or three reads matter, and confirm only those with `openssl` — do not re-sweep (see scope discipline above).

```bash
testssl.sh https://example.com                 # default run: protocols, ciphers,
                                               # preferences, cert, headers, vulns
nmap --script ssl-enum-ciphers -p 443 example.com
sslscan example.com:443

# STARTTLS services — the classic weak-TLS habitat; use the right wrapper
testssl.sh --starttls smtp example.com:587
sslscan --starttls-smtp example.com:25
openssl s_client -connect example.com:143 -starttls imap
nmap --script ssl-enum-ciphers -p 25,110,143,587 example.com

# single-protocol probes (openssl)
openssl s_client -connect example.com:443 -tls1_3
openssl s_client -connect example.com:443 -tls1_2
openssl s_client -connect example.com:443 -tls1_1
openssl s_client -connect example.com:443 -tls1
# does the server enforce its own ordering? offer two ciphers, both orders:
openssl s_client -tls1_2 -cipher 'AES128-GCM-SHA256:AES128-SHA' -connect example.com:443
openssl s_client -tls1_2 -cipher 'AES128-SHA:AES128-GCM-SHA256' -connect example.com:443
# fallback protection: a server implementing TLS_FALLBACK_SCSV answers this
# with an inappropriate_fallback alert instead of completing the handshake
openssl s_client -tls1 -fallback_scsv -connect example.com:443
```

Decision table for what the reads mean:

| Server behavior | Meaning |
|---|---|
| SSLv2 negotiates | DROWN-era stack; if the same RSA cert is used on a TLS server anywhere, cross-protocol attack surface |
| SSLv3 negotiates | POODLE-era; downgrade victim without fallback SCSV |
| TLS 1.0/1.1 negotiate | Deprecated protocols; policy finding + BEAST/Lucky13-class CBC exposure |
| 3DES/RC2/IDEA suites accepted | Sweet32-class 64-bit block ciphers |
| EXPORT / LOW suites accepted | FREAK/Logjam-era export crypto still live |
| aNULL/ADH suites accepted | Encryption without authentication — immediate finding |
| NULL / eNULL suites accepted | Cleartext masquerading as TLS |
| RSA key exchange only, no (EC)DHE | No forward secrecy — session-decryption-on-key-compromise model |
| Weak DH parameters (≤1024-bit) | Logjam-class parameter weakness |
| Client-ordered cipher selection | Server honors attacker's ordering — downgrade-enabling misconfiguration |
| TLS compression offered | CRIME-class compression side channel |
| HTTP body compression with reflected input | BREACH-class (application layer; needs the HTTP response, not just the handshake) |

Expected output to read on the `openssl` probes:

```
# protocol refused (good) — the version is disabled:
openssl s_client -tls1_1 -connect example.com:443
  -> ... alert protocol version ... no peer certificate available
     ... SSL handshake has read 7 bytes and written 0 bytes
# protocol accepted (finding) — a cert and cipher come back:
  -> ... New, TLSv1.1, Cipher is ECDHE-RSA-AES256-SHA
     ... SSL-Session: Protocol : TLSv1.1
# server-ordered cipher selection (good): offering two ciphers in BOTH orders
# yields the SAME negotiated suite — the server chose, not the client.
# client-ordered (finding): the negotiated suite FOLLOWS your -cipher order.
# fallback SCSV present (good):
openssl s_client -tls1 -fallback_scsv -connect example.com:443
  -> ... alert inappropriate fallback ... handshake failure
```

Decision point for conviction: a tool *flag* (sslscan highlighting a POODLE-marked CBC suite, testssl's `-O`) is a lead, not a finding — reproduce it with a single `openssl s_client` handshake that completes on the weak parameter, and keep that transcript. The version-negotiated or cipher-negotiated `SSL-Session` block in the `openssl` output is the evidence; a scanner's colored label is not.

**Evidence to capture:** the full `openssl s_client` transcript for each convicted read (showing the negotiated `Protocol` and `Cipher` lines), plus the relevant `testssl.sh`/`sslscan` section as corroboration. Report the *behavior* ("TLS 1.0 completes a handshake and negotiates `ECDHE-RSA-AES256-SHA`"), never the config you assume produced it — the CVE-2014-3568 lesson is that `no-ssl3`-style build claims lie; only the handshake convicts.

## Phase 1b — Cross-protocol and STARTTLS desynchronization (current technique)

Precondition: a host that offers **both** implicit TLS (e.g. HTTPS on 443) and opportunistic/STARTTLS on the same application protocol, plus — for exploitation — a man-in-the-middle position. Detection needs neither credentials nor MITM.

The **Opossum attack** (2025, opossum-attack.com) is the live member of the ALPACA family. A MITM intercepts a client's implicit-TLS connection, opens its own *plaintext* connection to the server's opportunistic port, sends the protocol's TLS-upgrade request, then splices the client's TLS handshake onto that upgraded channel. Because the opportunistic and implicit variants differ in what the server emits right after the handshake (an HTTP response vs. a protocol banner), the two sides end up one message out of phase — every subsequent request on the connection gets the previous request's response. The authors demonstrated HTTP content confusion, session fixation, and CSRF-token fixation; the paper lists HTTP, FTP, POP3, SMTP, LMTP and NNTP as theoretically affected, but only HTTP has a working exploit. All TLS versions including 1.3 are "affected" because the flaw is in how TLS is bolted onto the application protocol, not in the cryptography. It works even where every published ALPACA countermeasure (strict ALPN/SNI) is in place.

Detection is a single harmless request — does the HTTP server honor the RFC 2817 upgrade?

```bash
# 101 Switching Protocols => the upgrade path exists => Opossum precondition met
curl -H "Upgrade: TLS/1.0" -i http://example.com
# -> HTTP/1.1 101 Switching Protocols        (vulnerable precondition)
# -> HTTP/1.1 200 OK / 400 / no Upgrade      (not vulnerable to the HTTP variant)
```

Disclosure status: Apache tracks the HTTP upgrade deprecation as **CVE-2025-49812**; Cyrus IMAPd disabled STARTTLS by default in 3.12.1 / 3.10.2 / 3.8.6; CUPS and Icecast had patches in progress at disclosure. The fix is to drop opportunistic TLS and serve implicit TLS only (for Apache, disable the RFC 2817 upgrade; `SSLEngine optional` is the vulnerable shape).

**Evidence to capture:** the `101 Switching Protocols` response for the precondition, and the fact that the same host also serves implicit TLS on 443. **Do not stage the MITM splice** unless the RoE explicitly authorizes active interception — report the precondition and cite the technique. In most programs this is a Medium "opportunistic-TLS enabled alongside implicit TLS, Opossum-exploitable under a network-position attacker" hardening finding, not a demonstrated session hijack.

## Phase 2 — The named lineage bugs, as history

State these with their era and mechanism; convict only with a tool check, not a memory. Verified anchors first:

- **Heartbleed — CVE-2014-0160** (OpenSSL advisory, 7 Apr 2014): missing bounds check in the TLS heartbeat extension handling reveals up to 64k of server (or peer) memory per crafted heartbeat. Affected OpenSSL 1.0.1 through 1.0.1f and 1.0.2-beta1; fixed in 1.0.1g (or rebuilt with `-DOPENSSL_NO_HEARTBEATS`). Discovered by Neel Mehta, Google Security. Loot historically included private keys and session material. The heartbeat extension answering is the *precondition marker*; the version-gated check convicts.
- **POODLE — CVE-2014-3566** (OpenSSL advisory, 15 Oct 2014): SSL 3.0's CBC padding is unverifiable, giving a padding-oracle downgrade target. The advisory shipped `TLS_FALLBACK_SCSV` (draft-ietf-tls-downgrade-scsv) so clients can block MITM-forced downgrades. Companion trap from the same advisory: **CVE-2014-3568** — OpenSSL built with the `no-ssl3` option could STILL complete SSLv3 handshakes; the build flag was not the kill switch operators assumed. Check behavior, not config claims.

History stated by name and mechanism (no CVE digits carried without primary verification):

- **ROBOT** (Böck & Somorovsky, 2017): the Bleichenbacher RSA PKCS#1 v1.5 padding oracle returning — servers (including major sites at disclosure) leak timing/behavior differences on crafted premaster secrets, decrypting RSA key-exchange sessions without the key.
- **Lucky13** (AlFardan & Paterson, 2013): timing side channel in TLS CBC padding/MAC processing; the reason the whole CBC-in-TLS family, not just SSLv3, deserves the POODLE treatment.
- **CRIME** (Rizzo & Duong, 2012): TLS-level compression lets a MITM recover request secrets (session cookies) byte-by-byte; check the handshake for any non-NULL compression method.
- **BREACH**: the same idea against HTTP-layer compression (gzip) — handshake checks do not convict; test reflected secrets in compressed responses.
- **CCS injection** (OpenSSL, 2014): ChangeCipherSpec accepted early, weakening the handshake's finished-message integrity.
- **Ticketbleed** (2017): session-ticket memory over-read, BigIP lineage — the Heartbleed shape recurring in another vendor's stack.
- **Logjam / FREAK** (2015): export-grade DH/RSA parameters either accepted or forced, breaking key exchange.
- **DROWN** (2016): SSLv2 on any port as a cross-protocol oracle against the same RSA certificate's TLS servers; the reason "SSLv2 still answers somewhere" is a finding even when nothing uses it.
- **ALPACA** (Brinkmann et al., 2021): application-layer content confusion — a MITM redirects a TLS client to a *different* service that shares a compatible certificate (wildcard/multi-SAN), and the second service's protocol interprets the first's data. The parent of the live **Opossum** technique (Phase 1b); its countermeasure is strict ALPN + SNI validation, which Opossum sidesteps.

## Phase 3 — Client-certificate (mTLS) trust models — the money phase

This is where TLS pays like an application bug: an mTLS bypass is an authentication bypass. The payouts hide here because convicting one requires understanding the *deployment* (who terminates TLS, who extracts identity, what the backend trusts), which a scanner cannot model. Treat it the way you treat BOLA on a web API — systematically, with a crafted certificate instead of a swapped ID.

When the deployment uses mTLS, the server discloses its trust model during the handshake:

- The certificate-request message advertises the **acceptable CA distinguished names** — enumerate them with `sslscan --show-client-cas` (its dedicated flag) to map which PKIs the server honors, before any certificate forgery planning.
- Audit for the classic bypass classes: server *requests* a client cert but does not *verify* it (optional-verify misconfig); accepts a self-signed cert; accepts any cert from an over-broad CA; verifies chain but not identity/authorization mapping.
- To test past the handshake with a real client cert, `testssl.sh --mtls <PEM file>` supplies the pair (cert plus unencrypted key).
- RDP, Postgres, LDAP and mail STARTTLS all have their own client-cert quirks — probe each with the right tool mode (`sslscan --rdp`, `--starttls-ldap`, STARTTLS variants).

### 3.1 Enumerate the trust model (no certificate needed)

```bash
# Does the server request a client cert at all, and from which CAs?
sslscan --show-client-cas example.com:443
echo | openssl s_client -connect example.com:443 2>/dev/null \
  | grep -A20 'Acceptable client certificate CA names'
```

Expected output and reading:

```
Acceptable client certificate CA names
  C=US, O=Example Corp, CN=Example Device Issuing CA
  /CN=internal-mtls-ca            # an internal CA name = a PKI you now know to target
# empty list but a CertificateRequest was sent => the server accepts ANY CA
# (over-broad trust) — the single most common mTLS misconfiguration
```

An advertised CA list maps the PKIs the server honors; an *empty* acceptable-CA list alongside a certificate request is itself a signal of over-broad trust. Capturing this list is pre-authentication recon — you present nothing.

### 3.2 The five mTLS failure classes (technique-defining)

The GitHub Security Lab taxonomy (Stepankin, *mTLS: When certificate authentication is done wrong*) plus the modern reverse-proxy header class give five concrete bypasses. Each is a *method*, anchored to a one-line CVE:

1. **Chain-order confusion.** Some servers verify only the *first* certificate in the presented list (as the RFC requires it to be the sender's) but then extract *identity* from whichever certificate in the list matches a lookup key. Send a valid, CA-chained cert first and *append* a self-signed cert for the identity you want — the appended cert's private key is never needed (CVE-2023-2422, Keycloak: the server picked the cert matching the `client_id` form field). The craft:

   ```bash
   # valid cert+key first, then an appended self-signed cert for the target identity
   openssl req -newkey rsa:2048 -nodes -x509 -subj /CN=admin -out spoof.pem -keyout spoof.key
   cat valid-client.pem valid-client.key spoof.pem > chain.pem
   curl --cert chain.pem --tlsv1.2 --tls-max 1.2 https://example.com/admin
   ```

2. **Reverse-proxy header trust.** TLS terminates at a proxy that forwards the client cert (or a verification verdict) to the backend in a header. If the backend trusts that header and the *plaintext* / non-mTLS listener does not strip it, any client that reaches the backend forges identity. This is the dominant modern class: OpenShift Router **CVE-2026-46579** (a Route with `insecureEdgeTerminationPolicy: Allow` forwards attacker-set `X-SSL-Client-*` on plain HTTP because the HTTP listener lacks the HTTPS listener's header-strip rule); Traefik 3.7.0–3.7.14 via Ingress-NGINX (forged `Ssl-Client-Verify: SUCCESS` + chosen subject/issuer); Steeltoe < 4.3.0 (trusts `X-Client-Cert` without proof of private-key possession). Probe every identity header the stack might set:

   ```bash
   # forge the proxy->backend trust headers against the plaintext / direct listener
   curl -i http://example.com/account \
     -H 'X-SSL-Client-Verify: SUCCESS' \
     -H 'X-SSL-Client-S-DN: CN=admin,O=Example Corp' \
     -H 'Ssl-Client-Verify: SUCCESS' \
     -H 'X-Forwarded-Client-Cert: By=spiffe://...;Subject="CN=admin"' \
     -H 'Client-Cert: :MIIB...'               # RFC 9440 structured header
   ```

   A 200 (or an authenticated response) means the backend trusts a client-supplied identity header. Also try the header on the *HTTPS* listener — if the edge forwards rather than overwrites a client-sent copy, the same bypass applies even on the TLS path.

3. **Certificate-store injection.** When chain-building looks the issuer up in an external store (LDAP/SQL per RFC 4387), cert fields (Subject, Issuer, Serial) are interpolated into a query *before* the signature is checked. A crafted Subject injects (CVE-2023-33201, Bouncy Castle `LDAPCertStore`: Subject `CN=Client*)(userPassword=123` is unescaped into the LDAP filter). Usually blind; impact depends on store type and error visibility.

4. **Revocation-URL SSRF / credential leak.** OCSP AIA and CRL-Distribution-Point URLs come *from the attacker's certificate*. An application that fetches them can be driven to an attacker host — SSRF, and worse when the fetcher carries configured credentials (CVE-2023-28857, Apereo CAS: with `cas.authn.x509.crl-fetcher=ldap`, the server used the CRLDP URL from the attacker's cert but still sent the configured LDAP bind password to it). Craft a self-signed cert whose CRLDP points at a listener you control and watch what connects out.

5. **Optional-verify / wrong-CA acceptance (the baseline).** The server *requests* a client cert but does not *require* or *verify* it, or accepts any cert signed by an over-broad trust store (CA issued for another purpose, basic-constraints not checked so an end-entity cert signs others). Test: present (a) no cert, (b) a self-signed cert, (c) a cert from an unrelated public CA — any of these authenticating is the finding.

### 3.3 Code pairs — the server-side verification logic

```python
# VULNERABLE — identity taken from whichever cert in the list matches, not cert[0]
peer_certs = ssl_socket.getpeercertchain()          # returns the whole list
ident = next(c for c in peer_certs if c.subject_cn == requested_client_id)
authorize(ident)                                     # appended self-signed cert wins

# SECURE — verify, then take identity ONLY from the leaf the library validated
if ssl_socket.verify_result != X509_V_OK:
    raise AuthError
leaf = ssl_socket.getpeercert()                      # the single verified peer cert
authorize(leaf["subject"])                           # never scan the chain for identity
```

```nginx
# VULNERABLE — backend trusts a header the plaintext listener never strips
# (proxy sets it on 443; an attacker sets it directly on the :80 / direct path)
proxy_set_header ssl-client-cert $ssl_client_cert;   # and ssl_verify_client optional;

# SECURE — require verification, and STRIP any client-supplied copy on EVERY listener
ssl_verify_client on;
proxy_set_header ssl-client-cert "";                 # clear inbound before setting
proxy_set_header ssl-client-cert $ssl_client_cert;   # now proxy-controlled only
# plus: the plaintext/direct listener must delete X-SSL-Client-*/Ssl-Client-* headers,
# and the backend should be reachable only from the proxy's source IP
```

**Evidence to capture:** the acceptable-CA list from 3.1; for a header-trust bypass, the exact request headers and the authenticated response (redact any real identity you assumed); for chain-order confusion, the two-cert PEM and the privileged response, noting that you never held the appended cert's private key; for store-injection and CRLDP-SSRF, the crafted certificate plus the out-of-band callback (DNS/HTTP hit) as proof. Never forge an identity you are not authorized to impersonate — demonstrate the acceptance on a test identity and stop.

## Phase 4 — Reporting the fix

Protocol floor TLS 1.2+ (disable SSLv3/v2 outright — behaviorally verified, per the CVE-2014-3568 lesson), TLS compression off, PFS-only suites (ECDHE preferred; DHE with ≥2048-bit parameters), no export/LOW/anonymous/NULL/RC4/3DES suites, SHA-256+ signatures on ≥2048-bit RSA or ECDSA certs, server-enforced cipher ordering, fallback SCSV present on any mixed-version estate, automation for cert renewal (expiry findings are process failures, not one-offs), and HSTS for the HTTP tier.

The config pair your remediation paragraph should point at:

```nginx
# VULNERABLE — downgrade-enabling and anonymous-cipher-accepting
ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;         # floor far too low
ssl_ciphers 'ALL:!aNULL';                             # 'ALL' re-admits RC4/3DES/EXPORT
ssl_prefer_server_ciphers off;                        # client picks the weakest mutual
# (no OCSP stapling, no HSTS)

# SECURE — TLS 1.2 floor, explicit PFS allowlist, server-ordered
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-GCM-SHA256';
ssl_prefer_server_ciphers on;                         # server enforces its own order
ssl_ecdh_curve X25519:secp384r1;
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
```

Frame each finding impact-first and bundle the hardening items: "TLS 1.0/1.1 negotiate and the server honors client cipher ordering (downgrade-enabling)" is one ticket with a cipher-matrix table, not eight. An mTLS trust-model bypass is reported separately and at its real severity — authentication bypass, not hardening.

## Appendix — tool semantics (verified against each tool's own docs, 2026-11-13)

**testssl.sh** (branch 3.3dev man page): `testssl.sh <URI>` default run covers protocols (incl. QUIC/ALPN), standard cipher categories, server cipher preference, forward secrecy, server defaults incl. certificate info, HTTP headers, vulnerabilities, per-cipher tests and client simulation. Any single-check flag disables the default run. Vulnerability single checks: `-U/--vulnerable` (all of the following), `-H/--heartbleed`, `-I/--ccs`, `-T/--ticketbleed`, `--BB/--robot`, `-O/--poodle` (SSLv3+CBC), `-W/--sweet32` (64-bit block ciphers), `-F/--freak` (EXPORT RSA), `-D/--drown` (checks SSLv2 availability; does NOT detect the same-cert-elsewhere variant), `-A/--beast`, `-L/--lucky13`, `-J/--logjam`, `-B/--breach` (HTTP compression; only the supplied URL is tested), `-C/--compression/--crime`, `-R/--renegotiation`, `-Z/--tls-fallback` (TLS_FALLBACK_SCSV). Cipher mapping: `-e/--each-cipher` (≈370 ciphers), `-E/--cipher-per-proto`, `-s/--categories` (incl. NULL/aNULL/EXPORT/LOW/3DES buckets), `-f/--fs`; `--mapping <openssl|iana|...>` renames output. Input: `--file` accepts command lists or nmap grepable (`-oG`) output and auto-selects STARTTLS per port; `-t/--starttls <proto>` for ftp/smtp/pop3/imap/xmpp/sieve/telnet/ldap/irc/lmtp/nntp/postgres/mysql; `--mx <domain>` walks MX hosts. `--ids-friendly` skips Heartbleed/CCS/Ticketbleed/ROBOT. Note: there is no `--cert` option — certificate analysis is part of the default run's server-defaults section (the source note's `testssl.sh --cert` invocation is a miscite).

**sslscan** (rbsec fork README): v2 rewrote the backend so legacy protocol probes (SSLv2/v3 handshakes, TLS 1.3) no longer depend on the local OpenSSL build. Highlights weak findings in output (SSLv2/v3 suites, POODLE-flagged CBC, 3DES/RC4, anonymous ADH/AECDH, NULL/low-bit suites) and flags MD5/SHA-1-signed, short-key, expired and self-signed certificates. Dedicated checks: TLS compression (CRIME), Heartbleed (CVE-2014-0160), TLS fallback SCSV support. Recon flags: `--show-client-cas` (acceptable client-cert CA list), `--show-certificate`/`--show-certificates`, `--iana-names`, `--sni-name`, `--failed`, key-exchange group and signature-algorithm enumeration, `--rdp`, `--starttls-ldap` and MySQL STARTTLS, `--ipv6`, `--sleep`. The `bits` column reports effective strength (3DES shows 112, not 168).

**nmap ssl-enum-ciphers** (NSE docs): completes one handshake per candidate cipher/compressor and reports every accepted suite with an A–F grade derived from the Qualys SSL Labs rating guide — deliberately excluding protocol-version support, which is ~30% of SSL Labs' own score, so do not quote the grade as a Labs rating. The `Least strength` line is the weakest accepted cipher (usually the finding). When the server enforces its own ordering, extra probes recover its sorted preference list (`cipher preference: server` vs client). Built-in warnings flag Sweet32 (3DES), RC4 (RFC 7465), MD5 integrity, SHA-1 certificate signatures, weak DH. Classified intrusive/noisy (many connections); run with `-sV` so it finds TLS on unexpected ports, and set `tls.servername` for SNI.

## Verified CVE quick table (weighted to current-year)

A triage caution before the table: **most 2026 OpenSSL CVEs are NOT reachable over the TLS handshake.** They live in CMS, PKCS#7, PKCS#12 and CMP code paths — certificate/message-format parsing a TLS client or server never invokes on a normal connection. For a black-box engagement, the paying rows are the config/trust-model ones (above) and the handful of CVEs that *are* handshake- or cert-parse-reachable. Never claim an OpenSSL version CVE as a live TLS finding without the reachable path, and never convict a memory-corruption CVE by crashing the listener.

| Component | CVE | Reachable how | Operator relevance |
|---|---|---|---|
| Opportunistic/implicit TLS (Apache) | **CVE-2025-49812** (2025) | HTTP RFC 2817 upgrade enabled alongside HTTPS | Opossum precondition; one-request detection, MITM to exploit (Phase 1b) |
| Reverse-proxy mTLS (OpenShift Router) | **CVE-2026-46579** | `insecureEdgeTerminationPolicy: Allow` forwards forged `X-SSL-Client-*` on plain HTTP | mTLS identity spoof — authentication bypass (Phase 3.2) |
| Reverse-proxy mTLS (Traefik via Ingress-NGINX) | Traefik 3.7.0–< 3.7.14 (2026) | `ssl-redirect` off + `auth-tls-pass-certificate-to-upstream`; forge `Ssl-Client-Verify: SUCCESS` | mTLS identity spoof (Phase 3.2) |
| mTLS header trust (Steeltoe) | fixed 4.3.0 (2026) | Trusts `X-Client-Cert` without proof of possession when not IP-restricted | mTLS identity spoof (Phase 3.2) |
| OpenSSL TLS 1.3 | **CVE-2026-2673** (13 Mar 2026, Low) | Server may select an unexpected key-agreement group during the handshake | Handshake-reachable but Low; note, don't headline |
| OpenSSL DTLS | **CVE-2026-84782** (29 Sep 2026, High) | DTLS retransmit uses a stale buffer offset | Relevant to DTLS/VPN/WebRTC listeners; demonstrable only by crashing — don't |
| OpenSSL X.509 | **CVE-2026-84783** (29 Sep 2026, Moderate) | Use-after-free in the X.509 extension cache under concurrent use | Cert-parse-reachable in theory; not a safe remote PoC |
| OpenSSL PKCS7 | **CVE-2026-45447** (9 Jun 2026, High) | Heap use-after-free in `PKCS7_verify()` | **Not** TLS-handshake-reachable — CMS/PKCS7 path only |
| OpenSSL CMS/CMP | CVE-2026-34182 / CVE-2026-63073 (2026) | Forged AuthEnvelopedData accepted; untrusted CMP sender DN as format string | **Not** TLS-reachable; listed to pre-empt mis-triage |
| Keycloak mTLS | CVE-2023-2422 | Chain-order identity confusion — appended self-signed cert | Technique anchor for Phase 3.2(1), not version-chase |
| Bouncy Castle | CVE-2023-33201 | LDAP injection via unescaped cert Subject in `LDAPCertStore` | Technique anchor for Phase 3.2(3) |
| Apereo CAS | CVE-2023-28857 | CRLDP URL from attacker cert used with configured LDAP bind creds | Technique anchor for Phase 3.2(4) |
| OpenSSL (historical) | CVE-2014-0160 (Heartbleed) | Heartbeat extension memory over-read, 1.0.1–1.0.1f / 1.0.2-beta1 | Still pays on rotting internal/appliance tiers; version-gated conviction |

The three 2023 mTLS rows are >1 year old and kept only because they *define the live techniques* in Phase 3.2, per the one-line-of-context rule — chase the deployment pattern, not the CVE number. Audit the *deployed* stack (container images, ingress controller versions), not a `requirements`/`go.mod` snapshot, since the proxy tier is where these ship.

## Coverage closeout — falsifiable claims

Know when you are done, and defend it as claims you tried to *disprove* and could not. For each, record the method, the exact probe, and the boundary you did not cross (notably: you did not stage a MITM, you did not crash the listener, you did not impersonate a real identity).

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The server negotiates a deprecated protocol | `openssl s_client -tls1/-tls1_1/-ssl3` all return handshake-failure/alert, no `SSL-Session` protocol line |
| The server accepts an anonymous or NULL cipher | no aNULL/ADH/eNULL/NULL suite completes a handshake (confirmed by one `-cipher` probe, not just a scanner label) |
| The client can force cipher order (downgrade-enabling) | offering two suites in both orders yields the same server-chosen suite |
| Fallback downgrade is unprotected | `-fallback_scsv` on an older protocol returns `inappropriate fallback` |
| A client-supplied header forges mTLS identity | every identity header (`X-SSL-Client-*`, `Ssl-Client-Verify`, `X-Forwarded-Client-Cert`, `Client-Cert`) is stripped on both the TLS and the plaintext/direct listener (Phase 3.2) |
| The mTLS endpoint accepts an untrusted certificate | no-cert, self-signed, and unrelated-CA presentations are all rejected (Phase 3.2(5)) |
| Identity is taken from a non-leaf cert in the chain | an appended self-signed cert does not change the authenticated identity (Phase 3.2(1)) |
| The host is Opossum-exploitable | the HTTP listener does not answer `101 Switching Protocols`, or it does not also serve implicit TLS (Phase 1b) |
| A live named bug (Heartbleed/ROBOT/DROWN/Ticketbleed) is present | the version/behavior-gated tool check is negative |
| Internal structure leaked in the certificate | SAN/issuer carry no internal hostnames, no over-broad wildcard, no front-vs-real-org mismatch |

The claim you can rarely close from outside: whether TLS actually terminates *at* the service or at an upstream, leaving the app segment plaintext. Name it as a deployment property to confirm with the customer, not an asserted application finding.

## References

- OpenSSL security advisories index — https://openssl-library.org/news/vulnerabilities/
- OpenSSL advisory, 13 Mar 2026 (CVE-2026-2673, TLS 1.3 key-agreement group) — https://openssl-library.org/news/secadv/
- OpenSSL advisory, 9 Jun 2026 (CVE-2026-45447 PKCS7_verify UAF; CVE-2026-34182 CMS) — https://groups.google.com/a/openssl.org/g/openssl-announce/c/YscHCN2QSi0
- OpenSSL advisory, 25 Aug 2026 (CVE-2026-63072/63073 CMS/CMP) — https://groups.google.com/a/openssl.org/g/openssl-announce/c/MkITYirzZ2M
- OpenSSL advisory, 29 Sep 2026 (CVE-2026-84782 DTLS; CVE-2026-84783 X.509 extension-cache UAF) — https://groups.google.com/a/openssl.org/g/openssl-announce/c/Yl8YVPbo77s
- Opossum attack (2025), disclosure, preconditions, `curl -H "Upgrade: TLS/1.0"` detection, CVE-2025-49812 — https://opossum-attack.com/
- ALPACA attack (2021), cross-protocol content confusion — https://cs.uni-paderborn.de/en/syssec/news/news-entry/alpaca-attack
- Apache CVE-2025-49812 (HTTP opportunistic-TLS upgrade deprecation) — https://httpd.apache.org/security/vulnerabilities_24.html
- GitHub Security Lab — Stepankin, "mTLS: When certificate authentication is done wrong" (chain-order CVE-2023-2422, cert-store CVE-2023-33201, CRLDP CVE-2023-28857) — https://github.blog/security/vulnerability-research/mtls-when-certificate-authentication-is-done-wrong/
- OpenShift Router mTLS header spoofing (CVE-2026-46579) — https://bugzilla.redhat.com/show_bug.cgi?id=2483181
- Traefik 3.7.0–3.7.14 mTLS header spoofing via Ingress-NGINX — https://www.vulncheck.com/advisories/traefik-3.7.0-before-3.7.14-mtls-header-spoofing-via-ingress-nginx-http-router
- Cloudflare — mutual-TLS session-resumption vulnerability and `Client-Cert`/`Client-Cert-Chain` (RFC 9440) edge stripping — https://blog.cloudflare.com/resolving-a-mutual-tls-session-resumption-vulnerability/
- Telekom Security — smuggling HTTP headers through reverse proxies (identity-header prepend behavior) — https://github.security.telekom.com/2020/05/smuggling-http-headers-through-reverse-proxies.html
- OpenSSL advisories, 7 Apr 2014 (Heartbleed CVE-2014-0160) and 15 Oct 2014 (POODLE CVE-2014-3566, TLS_FALLBACK_SCSV, CVE-2014-3568) — https://www.openssl.org/news/vulnerabilities.html
- testssl.sh man page (branch 3.3dev) — https://testssl.sh/doc/testssl.1.html
- rbsec sslscan README — https://github.com/rbsec/sslscan
- nmap ssl-enum-ciphers NSE documentation — https://nmap.org/nsedoc/scripts/ssl-enum-ciphers.html
- RFC 8446 (TLS 1.3), RFC 9440 (Client-Cert HTTP header fields), RFC 2817 (HTTP Upgrade to TLS), RFC 4387 (certificate-store protocols) — https://datatracker.ietf.org/
