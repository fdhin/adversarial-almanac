# Technology Vault

Technology-centric knowledge base: **what a technology is** (for humans)
and **how to hunt bugs on it** (for AI agents). Deliberately separate
from the tool-centric vault (`../tools`), which answers "what tool is
this and how do I run it". This vault answers "what is this technology
and how do I attack it".

## Structure

    tech/
      <technology>/            one folder per technology (lowercase-hyphen)
        <technology>.md        HUMAN page: what it is, what it's used for,
                               solid base of understanding (prose-first)
        <technology>-*.md      AGENT skill files: bug bounty methodology for
                               this technology — what tools to use, what to
                               look for, how to parse results

- A technology folder can carry several skill files when the surface
  warrants it (e.g. `-bug-bounty.md`, later `-hardening.md` or per-area
  files); start with one and split when it outgrows a single read.
- Overview pages are self-contained prose written for OFFENSIVE SECURITY
  PROFESSIONALS — a base of understanding aimed at target-modeling (what
  the technology is, where you'll meet it, how it behaves on the wire,
  what its characteristic mistakes look like), not developer onboarding.
  Skill files are
  written so an AI agent can execute the methodology: concrete
  commands, expected outputs, decision points, tool mapping.
- No tool notes here — reference tools by name; the tools vault owns
  their reference pages. Cross-vault links don't resolve in Obsidian,
  so name tools in prose/code, not wikilinks.
- Placeholders in examples: `example.com`, `198.51.100.0/24`,
  `ATTACKER_IP` — never real hosts, never private-lab addresses.
- Git-tracked; obsidian-git auto-commits (push off), same setup as the
  tools vault (theme and plugins inherited).

## Contents

Written (overview + methodology):

- [[fastapi|FastAPI]] — overview + [[fastapi-bug-bounty|bug bounty methodology]] (v0.4)
- [[graphql|GraphQL]] — overview + [[graphql-bug-bounty|bug bounty methodology]] (rewritten from HackTricks)
- [[jwt|JWT]] — overview + [[jwt-bug-bounty|bug bounty methodology]] (rewritten from HackTricks)
- [[oauth|OAuth 2.0 / OIDC]] — overview + [[oauth-bug-bounty|bug bounty methodology]] (rewritten from HackTricks)
- [[redis|Redis]] — overview + [[redis-bug-bounty|bug bounty methodology]] (rewritten from HackTricks)
- [[activemq|ActiveMQ]] — overview + [[activemq-bug-bounty|bug bounty methodology]] (upstream-grounded; evidence count corrected after port-marker noise check)
- [[ajp|AJP]] — overview + [[ajp-bug-bounty|bug bounty methodology]] (upstream-grounded; evidence count corrected after port-marker noise check)

Pass 1 wave 1 (engagement-grounded, upstream-verified; counts = strict command-context
gating, superseding the structure-pass marker estimates; ledgers in internal-coverage/):

- databases: [[mysql]] (84; area router + [[mysql-mariadb]] divergence page), [[mongodb]] (11), [[memcached]] (7)
- windows: [[iis]] (63), [[windows-secrets]] (16), [[rdp]] (4), [[sccm]] (1), [[wsus]] (2)
- network-access: [[ssh]] (281; area router + [[ssh-openssh]]), [[ftp]] (55; area router + [[ftp-vsftpd]]), [[telnet]] (2 service-side), [[finger]] (1)
- windows-services: [[winrm]] (87), [[rpc]] (72)

Pass 1 wave 2 (2026-11-12; counts = strict command-context gates; AD-core
counts rose sharply vs markers, several others collapsed — ledgers record
both; ipmi/upnp/irc kept first-class upstream-grounded per thin doctrine):

- web-platforms: [[flask]] (46), [[node-express]] (30), [[gitea]] (29), [[gitlab]] (7)
- directory-services: [[smb]] (95; router + [[smb-samba]] + [[smb-windows-native]]), [[ad-acl]] (47), [[kerberos]] (60)
- network-services: [[upnp]] (0 real chains — HTTPAPI banner noise; upstream-only), [[irc]] (1: UnrealIRCd), [[rsync]] (7), [[ntp]] (1 attack: Timeroasting)
- data/infra: [[postgres]] (14), [[cups]] (2: Antique, EvilCUPS), [[ipmi]] (1: Shibboleth), [[wordpress]] (14)

Structure pass 2026-11-12 (placeholders only, pending approval — evidence =
matched engagement records; each folder holds a `<unit>.md`
placeholder with its evidence line):

- directory-services: [[smb]] (32), [[ad-acl|AD ACL abuse]] (31), [[kerberos]] (24), [[ldap]] (18), [[ad-cs|AD CS]] (9), [[ntds|NTDS.dit / DC secrets]] (9), [[ntlm]] (6), [[gpo|GPO]] (2, thin)
- windows: [[mssql]] (14)
- web-platforms: [[wordpress]] (19), [[tomcat]] (15), [[git-exposed|Exposed .git]] (7), [[jenkins]] (6), [[joomla]] (4, thin), [[drupal]] (3, thin)
- network-services: [[nfs]] (12), [[dns]] (10), [[snmp]] (9), [[smtp]] (8), [[sip]] (5), [[mqtt]] (4, thin), [[pop3]] (3, thin)
- databases: [[postgres]] (25), [[elasticsearch]] (13), [[mongodb]] (10)
- containers: [[docker]] (13), [[kubernetes]] (6)

Structure pass 2 (evidence-driven discovery: nmap-service harvest + marker
probes; noise-checked — x11 dropped as User-Agent strings, minio/grafana
demoted to port-collision thin):

- web-platforms: [[flask]] (33), [[node-express|Node.js/Express]] (32), [[gitea|Gitea/Gogs]] (27), [[php-fpm|PHP-FPM]] (8), [[django]] (6), [[gitlab]] (6)
- network-services: [[upnp|UPnP/SSDP]] (41), [[irc]] (31), [[rsync]] (29), [[http-proxy|HTTP proxies]] (15), [[ntp]] (14), [[vnc]] (10), [[jetdirect]] (9), [[finger]] (6), [[mdns]] (6), [[telnet]] (5)
- hardware: [[ipmi|IPMI/BMC]] (24)
- databases: [[memcached]] (7)
- messaging: [[kafka]] (5), [[rabbitmq|RabbitMQ/AMQP]] (6)

Structure pass 3 (user-approved thin units, 2-4 files each):

- network-services: [[svn]] (4), [[distcc]] (4), [[java-rmi|Java RMI]] (4), [[pptp]] (3), [[tftp]] (2)
- databases: [[etcd]] (4), [[cassandra]] (4), [[couchdb]] (3), [[minio]] (2), [[oracle-db|Oracle DB/TNS]] (1)
- messaging: [[activemq]] (3)
- web-platforms: [[grafana]] (4), [[kibana]] (3)

Thin units are first-class, not filler: least-documented surfaces are the
hardest and the most valuable to cover — their enrichment leans on upstream
documentation, advisory history, and default-configuration analysis, at the
same depth as evidence-rich units (user direction, 2026-11-12). Zero-evidence, skipped: consul,
zookeeper, sharepoint, coldfusion, struts, uac-bypass.

Pass 1 wave 3 (2026-11-12; area splits resolved by evidence — several parent
expectations reversed; squid/ split out of http-proxy/):

- directory-services: [[ldap]] (48; router + [[ldap-ad]] — OpenLDAP gate failed: "$OpenLDAP:" banner pollution), [[ntds]] (40), [[ad-cs]] (29), [[ntlm]] (38), [[gpo]] (6)
- web-platforms: [[tomcat]] (14), [[http-proxy]] (router) + [[squid]] (5), [[git-exposed]] (18), [[jenkins]] (3, thin), [[joomla]] (3), [[drupal]] (2)
- network-services: [[dns]] (router; AD-integrated 14 > BIND 3 — reversed vs expectation) + [[dns-bind]] (thin), [[nfs]] (13), [[snmp]] (12), [[smtp]] (router + [[smtp-exchange]] thin 4 + [[smtp-postfix]]; Exim gate failed), [[vnc]] (1: Cascade — hint was base64 noise), [[mdns]] (5)
- data/services: [[mssql]] (23), [[elasticsearch]] (3, thin), [[jetdirect]] (3, thin), [[sip]] (2, thin), [[kafka]] (2, thin)

Pass 1 wave 4 (2026-11-12 — the thin tail, all first-class):

- web/dev: [[django]] (9), [[php-fpm]] (12), [[svn]] (1), [[java-rmi]] (4)
- data-stores: [[etcd]] (2), [[cassandra]] (0 — unobserved, upstream-only), [[couchdb]] (0 — unobserved, upstream-only), [[minio]] (2), [[oracle-db]] (0 — upstream-only)
- network: [[mqtt]] (2), [[pop3]] (2), [[distcc]] (0 — unobserved, upstream-only), [[tftp]] (2)
- misc: [[pptp]] (3), [[grafana]] (4), [[kibana]] (3), [[rabbitmq]] (6)

Pass 1 closure (wave 5, in flight): docker + kubernetes (missed in wave
planning — audit caught it). Zero-evidence units carry stub ledgers so the
pass-2 engagement-by-engagement diff has complete coverage data.

Pass 1 wave 5 (closure, 2026-11-12): [[docker]] (30 — structure-pass hint
undercounted daemon-adjacent patterns), [[kubernetes]] (5).

**PASS 1 COMPLETE: 76/76 units enriched** (5 imported/rewritten + 71
evidence-mined/upstream-grounded). Every unit: overview page (offensive
audience) + agent methodology; multi-implementation areas carry router +
implementation pages (mysql/mariadb, ssh/openssh, ftp/vsftpd, smb/samba +
windows-native, ldap/ad, dns/bind, smtp/exchange + postfix,
http-proxy/squid). Evidence ledgers in internal-coverage/ carry the honest
command-context counts (many structure-pass estimates collapsed; several
rose). Pass 2 (engagement-by-engagement coverage audit against the ledgers) is
next.

Pass 2 extensions + new units (2026-11-12, owner-approved; gates honest — see internal-coverage/pass2-report.md):

Extensions: ssh (weak keys CVE-2008-0166, CA cert forgery), dns (unbound-control),
node-express (ORM injection), django (FileBasedCache pickle), snmp (trap injection),
git-exposed (write-side git abuse), php-fpm (Xdebug), docker (host-PID ns loot, lxd),
mysql-mariadb (wsrep CVE-2021-27928), smtp (maildrop LFI, OpenSMTPD CVE-2020-7247),
ftp (FXP pivot), [[haproxy]] (new impl page under http-proxy).

New units — wave A: [[sqlite]] (43), [[laravel]] (14), [[keepass]] (13),
[[monitoring]] area ([[monitoring-zabbix|zabbix]], [[monitoring-cacti|cacti]]; nagios/pandora/nsclient/centreon sections),
[[file-processing]] area ([[file-processing-exiftool|exiftool]], [[file-processing-imagemagick|imagemagick]]; ffmpeg/pdfkit sections), [[ansible]] (5).
New units — wave B: [[ruby-on-rails]] (6), [[websocket]] (7), [[spring-boot]] (3),
[[teamcity]] (3), [[mattermost]] (3), [[roundcube]] (4), [[openvpn]] (4).
Rejected by gate: jackson-databind (1 real chain; marker noise) — pending owner
ruling on java-deserialization class unit.

New units — wave C: [[web-server]] area ([[web-server-nginx|nginx]] 19, [[web-server-apache|apache]] 10; caddy/other sections; 50 machines total — largest unit), [[log4j]] (2, thin), [[x11]] (2, thin — original structure-pass kill was correct), [[code-runner]] (5), [[ml-models]] (4), [[aws]] (6), [[wifi]] (4).
New units — wave D: [[latex]] (3), [[fail2ban]] (3), [[gophish]] (3), [[package-managers]] (7), [[gpg]] (9), [[next-js]] (3).
New unit — final: [[java-deserialization]] (9; owner-approved class framing; .NET ViewState chains excluded by adjudication).

**PASS 2 COMPLETE (2026-11-12).** 260 writeups audited against the pass-1
ledger; 12 extensions applied to existing units; 26 new units/areas created
(owner-approved set, SSRF rejected, jackson-databind gate-failed);
haproxy implementation page added under http-proxy. Honest gate counts in
internal-coverage/ ledgers; every CVE verified against primary sources during writing.

HackTricks enrichment wave (2026-11-13): 29 units enriched additively from the upstream reference (155 techniques added, 216 skipped as already-documented), rewritten in vault voice with CC BY-NC 4.0 credit; includes new [[ldap-injection]] technique page, LPD/IPP phases under [[jetdirect]], OMI section under [[winrm]], request-smuggling sections under [[http-proxy]]. Notable upstream errors caught at the gate: phantom Erlang/OTP TFTP advisory, nonexistent metasploit/nmap module names, JDK LDAP-codebase date error, a phantom 2026 CVE trap note. 4 falsified pre-existing claims surgically corrected (MS18-055 bulletin name, @RSYNCD banner semantics, OMI operation name, TigerVNC flag).

Bucket-2 wave 1 (owner-approved comprehensive expansion, upstream-only units): [[ics]] area (router + 6 implementation pages + safety-doctrine runbook — passive-first ICS method), [[h2-database]] (H2/hsqldb console RCE chains), [[jdwp]], [[epmd]], [[sap]] (incl. saprouter pivot), [[ipsec-ike]] (IKE PSK offline dictionary), [[turn]], [[socks]], [[r-services]] (rexec/rlogin/rusersd family + router), [[ws-discovery]], [[nats]], [[ibmmq]], [[tidb]], [[redshift]], [[influxdb]]. All rewritten from HackTricks with CC BY-NC credit; CVEs re-gated against primary advisories (5 HT miscitations corrected on OPC UA alone; CVE-2018-5389 hint corrected to DH-reuse dictionary attack; CVE-2019-20933 range fixed to <1.7.6).

Bucket-2 wave 2 (final, 2026-11-13): [[splunk]], [[veeam]], [[solarwinds]], [[hadoop]], [[tiller]], [[rtsp]] (PPPP/CS2 P2P camera section), [[adbd]], [[insight-manager]], [[gdbserver]], [[iso-8583]], [[iscsi]], [[glusterfs]], [[check-point]], [[sd-wan]], [[small-services]] (whois/ident/echo trio). Bucket-2 expansion complete: 30 upstream-only units total, every CVE primary-source-verified, unverifiable dispatch hints refused rather than written (sd-wan cert leak, gdbserver/adbd carry zero CVEs by design).

pentest-book ingest wave 1 (2026-11-13, six2dez/pentest-book — unlicensed source, facts-only rewrites with attribution): 17 service units enriched from the ports cheat sheet (42 additions; ftp/dns/tftp/finger/pop3/nfs/ipsec-ike all-dupes — prior waves already cover them); 10 cloud/auth/AD units enriched (aws 12, kubernetes 16 incl. corrected admission-bypass material, oauth, graphql, AD core); new units [[azure]], [[gcp]], [[llm]] (prompt-injection surface, OWASP GenAI-verified), [[mobile]] area (android + ios), [[macos]], [[edr]]. Source errors caught at the gate: swapped Kerberoast/ASREPRoast tool labels, nonexistent impacket scripts, kubectl-patch TOCTOU claim falsified at API level, dcsync permission-count error, CVE-2023-32364 mislabeled TCC (actually sandbox escape).

pentest-book wave 2 (2026-11-13): new units [[fortinet]] (SSL VPN/FortiOS, PSIRT-verified; dispatch hint about a 2019 backdoor cohort refuted via CNA records), [[ssl-tls]], [[browser-extension]], [[hardware]] (area router: UART/JTAG/SPI, firmware extraction, RFID/sub-GHz — vault's first bench-methodology unit), domain-fronting section into [[http-proxy]]. Dispatch-hint error rate this campaign: 3 (FortiOS cohort, FG-IR mapping, k8s TOCTOU) — all caught by children against primary sources.

Azure supplement wave (2026-11-14, MicroBurst source-analysis enrichment): [[azure]] both pages supplemented additively (owner-approved comprehensive scope) from NetSPI/MicroBurst repo analysis — 7 gaps closed: Global Administrator elevateAccess bridge (verified against Microsoft Learn elevate-access doc + Sentinel detection template), token-only bearer-token attack state (new Phase 4B with verified ARM REST shapes from MicroBurst source), automation RunAs pivot identities (new Phase 3A), control-plane identity-token family (Arc/ACR/deploymentScripts), guest-side VM extension protectedSettings decryption incl. Wire Server 168.63.129.16 (new Phase 4C), Kudu command execution + Entra token decryption on App Services (new Phase 8B), and Phase 6 persistence additions (Bastion shareable links, DSC ApplyAndAutoCorrect, owner-mint webhook). Appendix A now maps MicroBurst functions to phases. Additions-only contract kept; version 1.0 → 1.1; both provenance lines extended. No corpus ledger rows (upstream by design).

Azure supplement 2 (2026-11-14, PowerZure source-analysis): [[azure-bug-bounty]] Phase 5 additions — VM OS-disk SAS export appended to the Contributor bullet, new bullets for Custom Script Extension/UserData-channel execution (beyond Run Command) and Intune script push as fleet execution; Appendix A PowerZure clause expanded from a bare mention to a full function-to-phase mapping. Provenance extended. No overview changes.

CloudPentestCheatsheets ingest (2026-11-13, dafthack, MIT): azure +10, aws +13, gcp +8 verified additions; 2020-era stale material excluded by name (MSOnline retired cmdlets, WeirdAAL dormant, legacy gsutil ACL chains); AzureHound flows re-verified against current SpecterOps docs (source link dead).

HowToHunt ingest (2026-11-13, KathanP19, GPL-3.0, technology-shaped subset only — vuln-class dirs excluded per shape rule): dns +6 (dangling-CNAME takeover verification, new coverage), wordpress +4 (CVE-2018-6389 gate corrected to NVD's through-4.9.2), graphql/jwt/drupal/http-proxy +1 each; oauth all-dupes. jira source dir link-only; aem flagged as unit-proposal candidate (owner-gated).

New unit — [[aem]] (Adobe Experience Manager, upstream-only from HowToHunt CMS source + Adobe PSIRT-verified history; dispatch CVE hints refuted via CVE Program API — trap note in Phase 5).

JWT supplement 8 (2026-12-15, Intigriti article deltas): [[jwt-bug-bounty]] additions-only — two-segment missing-signature variant (8.1), kid URL-fetch SSRF + NoSQL rungs (8.2), OSINT hardcoded-secret hunting via GitHub code search and dorking (8.3), non-session JWT scope: password-reset/confirmation/invitation/object tokens (8.4), payload-hygiene-alone-is-informative reporting note (8.5). Source was already in References; five unmapped deltas closed. Version 0.4 → 0.5.

JWT supplement 9 (2026-12-15, Vaadata article deltas): [[jwt-bug-bounty]] additions-only — RSA public-key recovery from two signatures (rsa_sign2n / jwt-key-recovery) as the last rung of key acquisition (9.1), revocation-lifecycle probes: logout / password-rotation / account-deactivation replay (9.2), jku kid-match mechanic (9.3), SecLists scraped-JWT-secrets.txt named (9.4). Version 0.5 → 0.6.
JWT supplement 10 (2026-12-15, deep-research digest, advisories re-verified): [[jwt-bug-bounty]] additions-only — the 2026 confusion-guard bypass wave: JWK-string-as-HMAC-secret (10.1, CVE-2026-48526), fast-jwt PEM-prefix (CVE-2026-34950/107722), zero-key HMAC via missing-alg JWK (CVE-2026-44699), header-driven alg (CVE-2026-22817); JWE PlainJWT bypass (10.2, CVE-2026-29000) + sign/encrypt confusion; JWKS cache surface: kid-fetch flood + cross-tenant kid collision (10.3); time-claim type confusion (10.4); token-in-URL leakage (10.5); b64=false DoS (10.6); IdP gotchas: Keycloak / Supabase (10.7); jti / refresh-rotation / cross-channel revocation probes (10.8); tooling + library safe floors (10.9). Version 0.6 → 0.7.

JWT supplement 11 (2026-12-15, IBB disclosure: Argo CD CVE-2023-22482): [[jwt-bug-bounty]] additions-only — matrix row 7 gains its paid application-level anchor: signature+issuer verified, aud never checked, groups-claim privileges, CVSS 9.0 Critical via Internet Bug Bounty; severity branch the generic High rating misses (11.1); new audience-less-token variant — absent aud vs foreign aud, require-vs-verify-if-present remediation split (11.2). Version 0.7 → 0.8.

JWT supplement 12 (2026-12-15, aw-junaid methodology deltas, MIT): [[jwt-bug-bounty]] additions-only — fast-jwt's original confusion CVE-2023-48223 (PKCS#1 `BEGIN RSA PUBLIC KEY` PEM precondition, ssh-keygen-key tell, fix 3.3.2) extends 10.1's 2026 rows (12.1); JWT_X509_Re-Signer Burp extension from Kurt Muhl's TrustedSec X.509 article, June 2025 — distinct from supplement 7's source (12.2); Windows kid separators, target-derived secret mutations, claims-as-injection-source (12.3). Version 0.8 → 0.9.

aw-junaid sweep wave 2 — tech units (2026-12-15, 2 children, 7 units, additions-only, MIT source diffed from the local clone): oauth supplement 3 (+6 — Host-header-derived redirect_uri + SignalK CVE-2026-34083, ROPC/device-code MFA-free grants, WebFinger + Entra tenant recon, Chrome CVE-2025-4664 Link-header Referer amplifier, 8-row verified precedent table [Authentik CVE-2024-23647, Keycloak CVE-2026-3872/CVE-2026-1180, Backstage CVE-2026-32235, Tinyauth CVE-2026-32245, Traccar CVE-2026-25649, authlib CVE-2026-28802, Nim CVE-2024-42476], OAUTH-Flow-Analyzer + Turbo Intruder token race); graphql supplement 4 (+6 — identity-header auth bypass + Erxes CVE-2024-57190, token-scope enforcement + GitLab CVE-2025-11340, mass assignment via input objects, AAAA/sslip.io IPv6 SSRF blocklist bypass + Craft CMS CVE-2025-68437, WS transport skipping HTTP middleware + Parse Server CVE-2026-32594, Wayback CDX recon + Directus CVE-2024-39895); websocket supplement 2 (+7 — loopback CSWSH with Chrome LNA/PNA gating caveat, /ws-sibling-of-authed-REST recon + Hoverfly CVE-2025-54376, absent-Origin + session-outlives-socket probes, raw Engine.IO frame grammar, frame-level races, broadcast-XSS/prototype-pollution sinks, STEWS/SocketSleuth/wscat tooling); wordpress +5 (v1.3), joomla +6 (v1.2), flask +6 (v1.1 — source:/last-refresh frontmatter lines added, they were missing), tomcat +6 (v1.2). ~35 CVE verifications across 21+14 lookups; gate catches: Keycloak CVE-2020-1714/1728 mechanism miscites refused (deserialization and missing-headers, not the claimed classes), GCP fd20:ce::254 metadata claim excluded as unverifiable (AWS fd00:ec2::254 verified and written instead), Flask CVE-2018-1000656 phantom mechanism refused (real record = JSON-encoding DoS, trap note written), Tomcat CVE-2021-33037 corrected to TE request smuggling, SSTImap owner/flag corrected (vladko312, --os-shell), Joomla "Jmail" anecdote identified as garbled CVE-2015-8562. Tools-vault candidates surfaced for the owner: OAUTH-Flow-Analyzer, graphql-authz-fuzzer, SocketSleuth, STEWS, WebSocket Turbo Intruder.

aw-junaid sweep wave 3 — final tech units (2026-12-15, 2 children, 7 units, additions-only, MIT source): jenkins supplement 1 (+6 — legacy pre-auth chain CVE-2018-1000861 + CVE-2019-1003029/-3030, @Grab compile-phase family CVE-2019-1003000/-01/-02, git-client CVE-2019-10392, CLI deserialization CVE-2015-8103, build-log secret mining, verified MSF module rows; four source-misstated version gates corrected against GHSA); gitlab supplement 1 (+6 — CVE-2021-22205/-22214/-4191, CVE-2023-2825 with the five-groups/attachment gate, CVE-2024-8641 [severity corrected 8.8→6.7]/12570, rails-console loot; two FABRICATED Metasploit module names caught — gitlab_exifthumb_rce and gitlab_graphql_user_enumeration 404 against the MSF repo, trap note left); package-managers +3 (typosquat manifest audit, third-party artifact inspection, confused tool; CI/CD pull_request_target material surfaced as a new-unit gap candidate); elasticsearch +2 (CVE-2022-23712 DoS row, NSE tooling row); kibana +3 (CVE-2019-7610 with the xpack.security.audit.enabled config gate, CVE-2019-7608, Timelion NODE_OPTIONS gadget); mongodb +6 (Mongoose CVE-2024-53900 $where search-injection — the source's "RCE" framing bounded to the mongod JS sandbox, form→JSON Content-Type switching, unknown-operator error fingerprint, NoSQLMap/nosqli tool rows, compression knob, parser-disagreement cross-ref to couchdb CVE-2017-12635); dns +6 (browser-side SOP-bypass rebinding — the half Phase 5 lacked, zero-setup rbndr.us/sslip.io rebind infrastructure, verified anchors F5 CVE-2019-6663 + SillyTavern CVE-2025-59159 [fix ships DISABLED by default], non-HTTP-service rebinding after the flip, resolver-log rebind detection, broken-link hijacking via lapsed-domain registration with the registrar-level claimability gate). 32 CVE verifications (20+12, zero phantoms); the dns child refused five real-ID-wrong-mechanism misattributions (CVE-2016-0788, CVE-2025-33081, CVE-2017-1000107, CVE-2018-1000001, CVE-2019-14234 — all cited for unrelated bugs) plus one unverifiable Guacamole ID. New-unit gap candidates surfaced: logstash (verified material, no unit), cicd/github-actions (pull_request_target family), couchbase (N1QL injection). Tools-vault candidates: pwn_jenkins, jenkins-attack-framework, confused, syft/grype, kics, NoSQLMap, nosqli, N1QLMap, mongobleed, dnsrebinder, blc, Nosql-Exploitation-Framework.

aw-junaid sweep wave 4 — new units (2026-12-16, 2 children, owner-approved): [[webdav]] (overview + methodology, 71/335 lines — the WebDAV method surface across IIS WebDAV, Apache mod_dav, nginx dav module and Tomcat DAV servlets, plus the Windows WebClient client side; anchors CVE-2009-1535/MS09-020 auth-bypass era, CVE-2025-33053 .url WorkingDirectory CWD side-load [KEV 2025-06-10, MSF module verified], CVE-2026-21509 Office OLE → WebDAV fetch without macros [APT28 ITW, KEV]); [[asp-net]] (overview + methodology, 71/242 — the ASP.NET framework layer distinct from IIS: ViewState/machineKey, trace.axd, event validation; anchors CVE-2010-3332/MS10-070, CVE-2025-54459 unauth trace.axd [CVSS corrected 8.7→7.5], and a sweep-surfaced anchor the source never named: CVE-2026-142119 ONLYOFFICE-on-Mono honoring enableViewStateMac=false → pre-auth ViewState RCE, CVSS 9.8, KEV 2026-12-15); [[waf]] as an http-proxy implementation page (waf.md, 123 lines, haproxy.md-shaped — two-pass fingerprint with engine tells read line-by-line from wafw00f v2.4.2 plugin sources, five moves incl. the two-parser seam and inspection-skip configs, 5 verified engine CVEs incl. FortiWeb CVE-2025-64446 [watchTowr analysis, KEV 2025-11-14] and Imperva CVE-2020-22669 duplicate Content-Encoding POST-inspection skip) + http-proxy-bug-bounty.md Supplement 1 (+3 WAF middlebox deltas) + router WAF dispatch bullet. cookie-padding class pointers re-pointed from iis to asp-net for viewstate oracle depth. Gate catches: trace viewer requestLimit corrected (default 10, not "50 to 80"), trace.axd?id= not ?rid=, hydra module mapping fixed, MSF module names verified in-repo, WAFtester 197 signatures not 198, whatwaf -u form + slow-maintenance status, Ethiack study dated August not September 2025, victim/lab narratives excluded (advisory product names kept for version gates). Tools-vault candidates: wsgidav (attacker-side DAV host), Blacklist3r (machineKey corpus/viewer).
