---
technology: "Wi-Fi / 802.11 attack surface"
kind: bug-bounty-methodology
audience: ai-agent
version: 1.1
source: "corpus-grounded (wireless command-context gate, internal coverage ledger) + upstream-verified: pixiewps project FAQ (pixie-dust, Dominique Bongard summer 2014, E-S1/E-S2 32-bit weak PRNG, ~11k PIN-half candidates), reaver/pixiewps/OneShot tool docs, hostapd README-WPS (ap_setup_locked=1), aircrack-ng suite docs, wpa_supplicant reference, eaphammer docs (cert-wizard, wpa-eap rogue), 2026-11-12; enrichment 2026-12-03: hashcat wiki PMKID/mode-22000 workflow, hcxdumptool/hcxtools man pages + 6.3.0 flag-change discussion, CVE-2023-52160 (wpa_supplicant PEAP phase-2 bypass, NVD/Oracle/Ubuntu), Mathy Vanhoef Dragonblood paper + wpa3.mathyvanhoef.com (SAE transition-mode downgrade, group downgrade), w1.fi upstream security advisories 2024-1/2026-1..2026-5 (RADIUS forgery, multi-link validation, PMKSA caching, SAE H2E crash, mesh AMPE, Message-Authenticator), CVE-2025-24912 (hostapd RADIUS), CVE-2026-58374 (hostapd Wi-Fi 7 MLO)"
provenance: "corpus-grounded: 5 contributing writeups (internal coverage ledger, gate documented in header); upstream CVEs verified against primary sources during enrichment; basis of this page summarized from the unit ledger. Enrichment 2026-12-03 (additions-first): added triage table, PMKID clientless capture, WPA3/SAE downgrade phase, enterprise cert-validation code pairs, WPS config pairs, noise/scope discipline, verified CVE table, coverage closeout, and References trail — no existing field note removed."
last-refresh: 2026-12-03
---

Companion page: [[wifi|Wi-Fi attack surface overview]] — the radio + credential-reuse model. Tool notes live in the tools vault; Appendix A names tools in prose. The MSCHAPv2/NETNTLM cracking side is shared with [[pptp-bug-bounty|the CHAP-family methodology]].

# Wi-Fi bug bounty methodology

**Scope:** 802.11 reconnaissance and attacks from any position with radios or captures (foothold box, consultant workstation, handed-over pcap): monitor-mode survey, WPA-PSK handshake capture/crack/decrypt, WPS online brute and pixie dust, enterprise rogue-AP harvesting, network entry and credential reuse. **Out of scope:** wired-side post-access enumeration (generic network units), and pure MSCHAPv2/NETNTLM cracking theory (shared unit).

**Authorization:** deauthentication and rogue APs affect *users*, not just infrastructure — every real client you force off a network or credential you harvest is user-impacting. Confirm wireless testing is in scope, minimize deauth counts, prefer captures already on disk, and never join a production network without permission. Radio attacks also touch bystanders the program never enrolled: a rogue AP broadcasting a corporate ESSID will pull in phones from the coffee shop next door. Narrow the radio (specific BSSID, specific channel, lowest TX power that works), log every frame you inject, and treat "did not touch a non-target client" as a claim you must be able to defend (see Coverage closeout).

### Where the money is (triage priority)

The payout on a wireless engagement is almost never "I cracked a Wi-Fi password." It is the *reuse* of that secret on a login that matters. Rank your effort by what the recovered secret unlocks, not by which attack is most fun to run.

| Priority | Class | Typical 802.11 shape | Typical severity |
|---|---|---|---|
| 1 | **Credential reuse of a recovered wireless secret** | cracked PSK / MSCHAPv2 password == an SSH, `su`, or admin-panel password | Critical |
| 2 | WPA2-PSK handshake or PMKID crack | human/weak PSK; deauth-forced 4-way handshake *or* clientless PMKID → offline wordlist | High |
| 3 | WPS PIN recovery | WPS enabled + unlocked; pixie dust (weak-nonce chipset) or online half-PIN brute | High |
| 4 | Enterprise rogue-AP credential harvest | WPA-EAP clients that do not validate the server cert → MSCHAPv2 challenge/response captured and cracked | High–Critical |
| 5 | Client-side cert-validation bypass (CVE-2023-52160) | `wpa_supplicant` PEAP config without `ca_cert`/`domain_suffix_match` → impersonate the enterprise ESSID with *any* cert | High |
| 6 | Wireless secret written down on disk | `/etc/config/wireless`, router backups, SNMP descriptions, hostapd `eap_user` lists | High |
| 7 | Router/AP backend after join | OpenWrt LuCI with no root password; hard-coded panel creds; management plane on the wireless subnet | Critical |
| 8 | WPA3 transition-mode downgrade | SAE/WPA2-mixed BSS forced down to a WPA2 4-way handshake you then crack offline | Medium–High |
| 9 | Decrypt-and-mine captured traffic | `airdecap-ng` with a known PSK → session cookies, cleartext creds in the pcap | Medium–High |
| 10 | Availability-only (deauth flood, SAE/RADIUS crash CVEs) | mostly hardening notes; demonstrate once, never run at volume | Low–Info |

Priorities 1–7 are where authorized engagements pay. Priority 10 is where you get a program kicked off its own network — demonstrate the primitive on a lab or a single consented target and *stop*.

## Decision tree (one screen)

1. Radios present → Phase 1 (roles/modes/capabilities) then Phase 2 (survey).
2. Capture file already on disk → Phase 3C directly (aircrack-ng on the pcap).
3. PSK network with clients → Phase 3 (deauth → handshake → crack → decrypt).
4. PSK network with **no** clients → Phase 3A2 (clientless PMKID capture).
5. WPS IE present in scan output → Phase 4 (pixie dust first, online brute second).
6. MGT/EAP network → Phase 5 (cert theft → rogue AP → MSCHAPv2 capture → crack); client config without cert pinning → Phase 5 via CVE-2023-52160 (no stolen cert needed).
7. SAE/WPA3-Personal, mixed-mode BSS → Phase 4B (transition-mode downgrade to a crackable WPA2 handshake).
8. Key in hand → Phase 6 (join, loot the network, reuse credentials).

## Phase 1 — Interface and position enumeration

**Precondition:** a shell on a box that owns at least one wireless PHY, or physical proximity with your own radio. The question this phase answers: *what role does each radio play, and is the attack path already armed?*

```bash
iw dev                          # interfaces + type (AP/managed/monitor) per phy
iwconfig                        # legacy view: Mode, ESSID, Access Point, Tx-Power
iwlist <if> scan | grep -E 'ESSID|Channel|WPA|IE'   # quick survey without monitor mode
systemctl status hostapd wpa_supplicant   # who is AP, who is client
getcap -r / 2>/dev/null         # reaver/wash carrying cap_net_raw = the WPS path is pre-armed
```

**Expected output / how to read it:** `iw dev` prints a `type` per interface — `AP` (this box *is* a network, read its `hostapd.conf`), `managed` (it is a client, read its `wpa_supplicant.conf` for stored PSKs/EAP creds), or `monitor` (ready to capture). `iw phy` lists `Supported interface modes` — if `monitor` appears, you can create a capture interface; if it does not, this radio cannot sniff and you need another. The `getcap` line is the tell: a `reaver`/`wash`/`hcxdumptool` binary carrying `cap_net_raw+ep` means someone already set the WPS/capture path up with capabilities, so you may not even need root.

**Decision point:** AP interface present → its config files hold the PSK/EAP secrets *right now* (skip to Phase 6 loot if you can read them). Managed interface with saved networks → `wpa_supplicant.conf`/NetworkManager `system-connections/` often store the PSK in cleartext. Only if neither has the secret on disk do you proceed to radio attacks.

Map roles before attacking: the AP interface (master mode / hostapd), client interfaces (managed + wpa_supplicant), and the monitor interface (`mon0`-style, or create one). A foothold inside a container may still own a wlan interface — scan from wherever the radio lives.

**Evidence to capture:** `iw dev` output, the role mapping (which PHY is AP/client/monitor), and any secret found on disk *before* a single frame is transmitted — an on-disk PSK is a cleaner finding than a cracked one and touches no users.

## Phase 2 — Survey and target selection

**Precondition:** a radio that supports monitor mode (Phase 1 confirmed it). Stop any `NetworkManager`/`wpa_supplicant` that will fight you for the interface (`airmon-ng check kill` lists and kills the interferers; note you are taking the box off Wi-Fi if it is your only uplink).

```bash
airmon-ng start wlan1
airodump-ng wlan1mon --band abg        # both bands; one screen: BSSID, channel, ENC, cipher, AUTH
```

**Expected output / how to read it:** `airodump-ng` rows carry the whole plan in the `ENC`/`CIPHER`/`AUTH` columns. `WPA2 CCMP PSK` → Phase 3. `WPA2 CCMP MGT` → Phase 5 (enterprise). `WPA3 SAE` or `WPA2 WPA3` (mixed) → Phase 4B downgrade candidate. `OPN` → open network, no crypto. The `#Data` column climbing means clients are active (good for deauth); `0` data with no `STATION` rows below means clientless → Phase 3A2 (PMKID). The lower pane lists associated `STATION` MACs — those are the real clients you will (carefully) deauth.

Read the AUTH column as the plan: **PSK** rows → Phase 3; **MGT** rows → Phase 5; WPS-capable APs → Phase 4 (`iw <if> scan` shows the WPS IE — version, "Configured" state, config methods). Note multiple BSSIDs per ESSID (both must be handled later) and signal/channel for the capture setup. Non-wireless context loot that feeds this phase: network diagrams, SNMP descriptions with default passwords, `/etc/config/wireless` and backup archives holding SSID+PSK pairs (corpus: an OpenWrt backup tarball's wireless config gave the PSK that opened SSH before any radio work).

**Decision point:** pick *one* target BSSID, record its channel, and lock subsequent captures to that channel (`-c <ch>`) — channel-hopping captures miss the handshake and waste airtime. Two BSSIDs sharing one ESSID (common in enterprise and mesh) must *both* be handled later (deauth both, or clients stay put on the one you ignore).

**Evidence to capture:** the full `airodump-ng` survey (BSSID, ESSID, channel, encryption, cipher, auth, WPS state), annotated with which row you selected and why. This table is the "attack surface map" a wireless report opens with.

## Phase 3 — WPA-PSK: capture, crack, decrypt

**A. Force and capture the handshake:**

**Precondition:** a PSK network (Phase 2) with at least one associated client. The goal is the EAPOL 4-way handshake — specifically messages M1–M4, or at minimum M1+M2, which carry everything needed to verify a PSK guess offline.

```bash
airodump-ng wlan1mon -c <ch> -w cap        # terminal 1: stay on channel, watch for 'WPA handshake:'
aireplay-ng -0 5 wlan1mon -a <AP-BSSID> -c <CLIENT-MAC>   # terminal 2: kick one client, it reconnects
```

**Expected output / decision point:** the top-right of `airodump-ng` shows `WPA handshake: <AP-BSSID>` the instant a full handshake lands — that string is your go/no-go signal. Target **one** client with `-c <CLIENT-MAC>` and a **small** count (`-0 5`, not `-0 0`); a single client re-associating gives you the handshake with minimal user impact. Verify before you crack: `aircrack-ng cap-01.cap` will print `(1 handshake)` next to the ESSID, or run `tshark -r cap-01.cap -Y eapol` and confirm you have message pairs. No handshake after a couple of short deauths → the client may be idle or out of range; fall back to **A2 (PMKID)** rather than escalating the deauth.

**A2. Clientless capture (PMKID):** when the network has no associated clients — or you want to avoid deauthing anyone at all — a single PMKID from the AP's first EAPOL message is enough to crack the PSK offline. The PMKID is present in M1 on APs that compute it, so no client and no deauth are required; this is the quietest capture there is.

```bash
hcxdumptool -i wlan1mon -w pmkid.pcapng      # capture; let it collect PMKID / EAPOL pairs, then Ctrl-C
hcxpcapngtool -o hash.hc22000 pmkid.pcapng   # convert to hashcat mode-22000 hash file
hashcat -m 22000 hash.hc22000 /usr/share/wordlists/rockyou.txt
```

**Caveat (verify flags against your installed version):** `hcxdumptool` changed its CLI around 6.3.0 — `--enable_status` became `rds`, `-o` output moved to `-w`, and the real-time display went split-screen. Run `hcxdumptool -h` and check the man page for *your* build before copying older guides; use a `--filterlist_ap=<file> --filtermode=2` allowlist to constrain the attack to the authorized BSSID so you do not touch the whole band. Mode-22000 hash lines beginning `WPA*01` are PMKIDs, `WPA*02` are EAPOL handshakes — both crack with `-m 22000` (the deprecated `2500`/`16800` modes are gone).

**B. Crack offline:** `aircrack-ng cap-01.cap -w /usr/share/wordlists/rockyou.txt` — human PSKs fall to wordlists; keep capturing a minute past the handshake (traffic aids later decryption). For PMKID/mode-22000 captures, prefer `hashcat -m 22000` with rules (`-r best64.rule`) and a targeted wordlist built from the org's name, address, and phone number — operator-chosen PSKs cluster there. **Offline cracking touches no one** — it is the safe, unlimited-effort part of the chain; run it on your own hardware, not the target.

**C. No radio needed variant:** a `.cap` on disk (tool directories, incident exports) cracks identically — `aircrack-ng captured.cap -w <list>`; the recovered PSK's first reuse target is whatever account shares it (corpus: ESSID- and PSK-derived strings opened SSH directly).

**D. Decrypt everything:** `airdecap-ng -e <ESSID> -p <PSK> cap-01.cap` rewrites the capture in cleartext — then mine it like any pcap: `tshark -Y http.cookie -T fields -e http.cookie -r cap-dec.cap`. Corpus-proven impact: a session cookie with an embedded role claim, tampered to admin, turned a decrypted HTTP session into a webshell upload on the AP's admin panel.

**Evidence to capture for Phase 3:** the `WPA handshake:` line or the `WPA*01` PMKID hash (redact the full hash in a public report — it is crackable material), the cracking command and the moment of recovery (not the plaintext PSK in a shared doc), and the single reuse proof (one authenticated login). Record the deauth count you sent — a low, justified number is part of showing you minimized user impact.

## Phase 4 — WPS attacks

**A. Pixie dust (offline, seconds-to-minutes, chipset-dependent):** exploits weak E-S1/E-S2 nonce generation (32-bit-state PRNGs, no external entropy — Dominique Bongard's 2014 research; implemented by pixiewps, reaver's `-K`, OneShot). One M1–M3 exchange plus offline brute of the two PIN halves (~11,000 candidates) yields the PIN, then the PSK:

```bash
python3 oneshot.py -i wlan0 -K        # or: reaver -i mon0 -b <BSSID> -K -vv
```

**Precondition / decision point:** confirm the AP answers WPS at all and is **not** locked before you spend a run — `wash -i mon0` lists WPS APs with a `Lck` column (`No` = attackable). Pixie dust only works on vulnerable chipset families (older Ralink, Broadcom, Realtek); if the M1–M3 exchange completes but pixiewps reports no PIN, the chipset generates its nonces properly — move to **B (online brute)** rather than retrying.

**B. Online PIN brute (works where pixie dust fails):** the protocol leaks which half of the PIN is wrong — 10^4 first-half guesses, then 10^3 second-half, checksum digit computed — a space near 11,000 total guesses, not ten million:

```bash
wash -i mon0                          # confirm WPS + lock state first (needs the same caps)
reaver -i mon0 -b <AP-BSSID> -c <ch> -vv
```

Unlocked APs take the whole run; hostapd exposes `ap_setup_locked` (1 = locked) and auto-lock behavior varies by firmware — re-check `wash` after a burst. **Scope discipline:** the online brute is the one wireless attack that can *brick the service for real users* — many embedded APs lock WPS (or reboot) under sustained guessing, so pace it (`reaver`'s `-d`/`-T` delays), watch the `Lck` column, and stop the moment it flips to `Yes`. A locked AP is a defender win and a you-made-noise event.

**C. From PIN to network:** the tool prints the PSK; proceed to Phase 6. The corpus follow-through: recovered PSK reused as the root password on the AP's host (`su root`).

**The config pair behind every WPS finding** — the fix and the failure are both one line of `hostapd.conf`:

```ini
# VULNERABLE — WPS on, external-registrar PIN method, never locks
wps_state=2
ap_setup_locked=0
config_methods=label display push_button keypad   # 'keypad' = the 8-digit PIN the brute targets

# SECURE — WPS disabled entirely (pixie dust and online brute both die)
wps_state=0
# (if WPS is a business requirement: ap_setup_locked=1 and push-button only —
#  config_methods=virtual_push_button, no 'keypad'/'label' PIN method)
```

The finding to report is not "WPS is enabled" but "WPS PIN method is reachable and the AP does not lock" — demonstrate with one recovered PIN, then recommend `wps_state=0`.

**B2 — WPA3/SAE transition-mode downgrade.** A WPA3-Personal network running in **transition mode** (WPA3-SAE and WPA2-PSK advertised on the same BSS for backward compatibility) can be forced back onto the WPA2 4-way handshake, which you then crack exactly as in Phase 3 — the SAE protection is bypassed, not broken (Vanhoef & Ronen, *Dragonblood*, 2019). The operator model: SAE itself resists offline dictionary attacks, but transition mode re-exposes the same passphrase through the legacy handshake; and per the original research, enough information to run a dictionary attack leaks *even when the forced downgrade itself fails*. **Decision point:** if Phase 2 shows a row as `WPA2 WPA3` (mixed) rather than `WPA3` alone, the passphrase is a Phase-3 target — capture the WPA2 handshake/PMKID and crack offline. A WPA3-**only** BSS with H2E has no legacy handshake to downgrade to; note it as hardened and move on. Report framing: recommend disabling transition mode (the Wi-Fi Alliance always intended it as temporary) once clients support WPA3.

**Evidence to capture for Phase 4:** the `wash` output proving WPS was reachable and unlocked, the pixiewps/reaver recovery log showing the PIN (redact the PIN itself in public reports), and the lock-state before/after so you can show you stopped on lockout. For B2, the mixed-mode beacon (`iw <if> scan` showing both `RSN` SAE and PSK AKM suites) and the cracked WPA2 handshake.

## Phase 5 — Enterprise (WPA-EAP / MGT)

**Precondition:** a `MGT`/`WPA-EAP` row in the survey. The secret here is an MSCHAPv2 challenge/response (or the EAP identity+password behind it), harvested by convincing a client to authenticate to *you*. Two routes: steal the real server cert (clients that validate will trust only it), or exploit clients that validate *nothing* (CVE-2023-52160 / no cert pinning) and present any cert at all.

1. **Steal the EAP server's certificates** — from the PSK-side AP or a sync script (`certs-backup` directories, `send_certs.sh`-style cron): server cert, CA cert, private key + passphrase.
2. **Stand up a rogue AP with the trusted cert:**

```bash
eaphammer --cert-wizard import --server-cert server.crt --ca-cert ca.crt \
          --private-key server.key --private-key-passwd <pw>
eaphammer -i wlan3 --auth wpa-eap --essid <target-ESSID>
```

3. **Coerce clients:** deauth continuously (`aireplay-ng -0 0`) from a second radio — with two legitimate BSSIDs for the ESSID, deauthenticate *both* simultaneously or clients stay put. **Scope discipline:** `-0 0` is an *unbounded* deauth flood — this is the single most user-hostile command in the methodology. Use it only against a consented test client (ideally your own handset associated to the target ESSID), never against a production population, and gate it explicitly in your rules of engagement.
4. **Harvest and crack:** the rogue AP logs the MSCHAPv2 exchange (challenge/response) in both john NETNTLM and hashcat formats → `hashcat -m 5500 hash rockyou.txt` (cracking depth: [[pptp-bug-bounty|CHAP-family unit]] — including the DES-solve route for strong passwords).
5. **Join legitimately:** a `wpa_supplicant` config with `key_mgmt=WPA-EAP`, `eap=PEAP`, `identity=`, `password=`, `phase2="auth=MSCHAPV2"` authenticates the real network.

**The config pair behind the enterprise finding** — whether a rogue AP works at all is decided by the *client's* `wpa_supplicant` config, and this is the highest-value thing to check when source/config is in scope:

```ini
# VULNERABLE — no server-cert validation: trusts ANY cert, so any rogue AP
# harvests MSCHAPv2 (this is also the CVE-2023-52160 precondition)
network={
    ssid="corp-wifi"
    key_mgmt=WPA-EAP
    eap=PEAP
    identity="user@example.com"
    password="..."
    phase2="auth=MSCHAPV2"
    # no ca_cert, no domain_suffix_match  <-- the bug
}

# SECURE — cert pinned to the real CA and server name; a rogue cert is rejected
network={
    ssid="corp-wifi"
    key_mgmt=WPA-EAP
    eap=PEAP
    identity="user@example.com"
    password="..."
    ca_cert="/etc/ssl/corp-ca.pem"          # pin the issuing CA
    domain_suffix_match="radius.example.com" # pin the server identity
    phase2="auth=MSCHAPV2"
}
```

**CVE-2023-52160 (verified):** in `wpa_supplicant` through 2.10, when a client is configured *without* TLS cert verification for PEAP phase 1, a flaw in `eap_peap_decrypt` lets an attacker skip phase-2 authentication entirely by sending an EAP-TLV Success instead — the attacker impersonates the enterprise ESSID and the client associates without the attacker knowing any credential (CVSS 6.5, medium; fixed upstream, commit `8e6485a1...`). The precondition is the same missing `ca_cert`/`domain_suffix_match` shown above, so the **finding and the hardening are one check**: grep deployed `wpa_supplicant` configs (and MDM profiles) for EAP networks lacking cert pinning. Report it as "clients will authenticate to any access point advertising this ESSID" — that is the rogue-AP harvest and the CVE in one sentence.

**Evidence to capture for Phase 5:** the captured MSCHAPv2 hash in `hashcat -m 5500` format (redacted), the client config (or MDM profile) showing the missing cert pin, and — for the legitimate join — the authenticated `wpa_supplicant` association as the reuse proof. Note every client MAC you coerced; the number should be small and consented.

## Phase 6 — Network entry and aftermath

**Precondition:** a key in hand (PSK from Phase 3/4, or EAP identity+password from Phase 5). Joining a production network is a state-changing, outward-facing action — confirm it is authorized before `dhclient` sends a single DHCP request.

```bash
wpa_supplicant -B -i wlan0 -c wpa.conf && dhclient -v wlan0   # psk= or EAP stanza
arp -a                              # who is on this network (the .1 gateway is the router)
nmap <router-ip>                    # 22/53/80/443-class mgmt set
```

**Expected output / decision point:** `dhclient -v` printing a `bound to <ip>` line confirms the join and hands you the subnet (the gateway is almost always the router/AP management plane). `arp -a` after a minute of traffic shows the live hosts — the `.1` is your first target. Keep the join minimal: pull a lease, enumerate the management plane, prove reuse, and get off; do not pivot deeper into the wired network than your scope allows.

- **Router panels:** OpenWrt LuCI panels have shipped with root and *no* password — the Administration → SSH-Keys tab imports your public key for a straight root shell (corpus-proven).
- **AP loot:** `/etc/hostapd/hostapd_wpe.eap_user`-class files hold per-user credentials in cleartext; `login.php`-style panels hold hard-coded pairs.
- **Credential reuse loop:** every wireless secret (PSK, MSCHAPv2 password, hostapd file entries) goes into the SSH/su spray list — this is the unit's payoff step. **Spray discipline:** reuse is a targeted check (the recovered secret against the one account most likely to share it — router root, the AP's `su`, the admin panel), not a credential-stuffing run against every service in scope. One secret, the most-likely account, one attempt per account — that is a clean reuse finding, not a brute force.

**Evidence to capture for Phase 6:** the authenticated login (the single highest-impact artifact — one screenshot of `id`/`whoami` on a host reached by a reused wireless secret), the on-disk credential files you read (paths and a redacted sample), and a note of exactly which accounts you tried reuse against.

## Phase 7 — Defense and validation notes

- **Finding shape:** survey output (BSSIDs/modes), the attack artifact (handshake line, WPS PIN recovery log, rogue-AP MSCHAPv2 capture), the cracked secret, and the reuse proof (one authenticated login).
- **Defender telemetry to note and avoid:** deauth bursts (WIDS rules fire fast), unknown BSSIDs with a trusted-org ESSID, WPS authentication floods, clients roaming to channel-changed clones.
- **Hardening for the report:** disable WPS entirely (pixie dust and online brute both die); long random PSKs or certificate-based EAP with validated server certs (no cert validation = rogue-AP food — that is the finding to lead with); lock or rate-limit AP management; never reuse wireless secrets on infrastructure accounts.

### Noise and scope discipline (what NOT to do at volume)

Wireless is the vault surface most likely to generate collateral damage, because every attack frame goes out over the air to whoever is listening. The volume rules:

- **Never run `aireplay-ng -0 0` or `reaver` against a production client population.** Unbounded deauth is a denial-of-service against real users; sustained WPS guessing locks or reboots embedded APs. Demonstrate the primitive once against a consented target and stop.
- **Prefer clientless and on-disk paths.** A PMKID (Phase 3A2) or a PSK read from a backup archive (Phase 2) touches no user and no client — reach for those before you deauth anyone.
- **Do not broadcast a rogue ESSID in a shared space.** A corporate SSID clone pulls in bystanders' devices; constrain to a consented test client, lowest TX power, and a documented window.
- **Keep cracking offline and off-target.** Wordlist and mode-22000 cracking is unlimited and invisible — run it on your own hardware. The only on-air cost is the capture itself.
- **Availability-only CVEs (SAE H2E crash, RADIUS forgery, Wi-Fi 7 MLO OOB write; see the CVE table) are hardening notes, not exploits to fire.** A single demonstrated crash on a lab AP is the evidence; a crash loop against production is an outage you caused.

### Verified CVE quick table (weighted to current advisories)

Methods above are the product; these are the version-gated techniques and the DoS primitives to *note* (not spray). Confirm the deployed version before asserting any row — embedded firmware pins old `wpa`/`hostapd` long after upstream fixes ship.

| Component | CVE / advisory | Problem (attacker view) | Fixed |
|---|---|---|---|
| wpa_supplicant ≤ 2.10 | CVE-2023-52160 | PEAP phase-2 bypass when client does **not** verify the server TLS cert — impersonate the enterprise ESSID with any cert, client associates to the rogue AP (the Phase 5 cert-validation finding, library-level) | 2.11 / distro backports |
| hostapd | CVE-2025-24912 / w1.fi 2026-5 | Incomplete RADIUS Message-Authenticator validation — an attacker between hostapd and the RADIUS server injects crafted packets to force authentications to fail (availability; CVSS low) | distro updates (MGASA-2025-0113 and others) |
| wpa_supplicant 2.10–2.11 (`CONFIG_SAE`) | w1.fi 2026-3 | SAE H2E commit-message parsing NULL-pointer dereference — a misbehaving AP terminates a WPA3-Personal client (DoS against the station) | 2.12 / commit `f12d55ff...` |
| hostapd 2.11–pre-2.12 (`CONFIG_IEEE80211BE`) | CVE-2026-58374 / w1.fi 2026-1 | Wi-Fi 7 MLO association parsing: a `link_id=15` with 0–14 valid slots causes a small out-of-bounds write from an unauthenticated in-range frame → process termination | 2.12 |
| wpa_supplicant / hostapd | w1.fi 2026-2 | Missing network-context validation for PMKSA caching — cache reuse across contexts | upstream 2026-2 |
| wpa_supplicant (mesh) | w1.fi 2026-4 | Incomplete bounds checking of mesh AMPE messages | upstream 2026-4 |
| WPA3-Personal transition mode | Dragonblood (2019, technique) | Downgrade a mixed SAE/WPA2 BSS to the WPA2 handshake and crack offline; dictionary data leaks even on a failed downgrade (Phase 4B) | disable transition mode |

Context-only (older, one line each): **KRACK** (2017) — 4-way-handshake nonce reuse, long patched client-side; **FragAttacks** (2021) — aggregation/fragmentation design + implementation flaws, mostly patched; **Dragonblood** (2019) — the live technique is the transition-mode downgrade above, not the timing side-channels (those are patched). Do not build an engagement around these; they are background, not method.

### Coverage closeout — falsifiable claims

Frame coverage as claims you *tried to disprove and could not* — that is defensible; a ticked checklist is not. For each, record the method, what you sent, the result, and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The PSK is crackable from a captured handshake or PMKID | your wordlist + rules run (offline, unlimited) did not recover it — a long random PSK holds (Phase 3) |
| The network has a reachable, unlocked WPS PIN method | `wash` shows WPS off, or locked, or pixie+online both fail across the chipset (Phase 4) |
| A client will authenticate to a rogue AP | every target client pins the cert (`ca_cert` + `domain_suffix_match`) and rejects your cert (Phase 5, CVE-2023-52160) |
| A WPA3 network is downgradable | the BSS is SAE-only (no WPA2 mixed mode) and offers no legacy handshake (Phase 4B) |
| A recovered wireless secret unlocks a non-wireless login | the most-likely account (router root, AP `su`, admin panel) rejects the secret (Phase 6) |
| The wireless secret is written down somewhere readable | no backup archive, config file, SNMP string, or `eap_user` list on an accessible host restates it (Phase 2/6) |
| Testing did not touch a non-target user | every deauth was bounded and aimed at a consented client; no rogue ESSID broadcast in shared space (Authorization / Noise discipline) |

The claim you can rarely close from the air alone: *that no client anywhere validates nothing.* You can prove the clients you observed; you cannot prove the ones that never associated during your window. State the observed population and the window as the boundary.

## Appendix A — Tooling (named in prose)

- **iw / iwconfig / iwlist** — interface roles, scan, link state (no monitor mode needed).
- **aircrack-ng suite** — airmon-ng (monitor mode), airodump-ng (survey/capture), aireplay-ng (deauth), aircrack-ng (crack), airdecap-ng (decrypt).
- **hcxdumptool / hcxpcapngtool / hcxtools** — clientless PMKID capture and conversion to hashcat mode-22000; flags changed at 6.3.0 (`-w` output, `rds` status), so check `-h` for your build; use `--filterlist_ap`/`--filtermode` to constrain to the authorized BSSID.
- **reaver / wash** — online WPS PIN brute and WPS survey; reaver `-K` carries pixie dust.
- **pixiewps / OneShot** — offline pixie-dust implementations (Bongard's attack).
- **eaphammer** — rogue-AP with imported certificates; cert-wizard for the import.
- **wpa_supplicant / dhclient** — joining PSK and EAP networks; configs double as evidence of the org's auth shape (and of missing cert pinning — the CVE-2023-52160 tell).
- **tshark** — cookie/secret mining from decrypted captures; EAPOL/handshake verification (`-Y eapol`).
- **hashcat** — mode 22000 (PMKID + EAPOL, replaces 2500/16800), mode 5500 (NETNTLM/MSCHAPv2), and PSK wordlist cracking.
- References (upstream-verified for this page): pixiewps FAQ; reaver/OneShot docs; hostapd README-WPS; aircrack-ng and eaphammer documentation; hashcat wiki (PMKID/mode-22000); w1.fi security advisories; Dragonblood paper.

## Appendix B — Quick reference

```bash
airmon-ng start wlan1 && airodump-ng wlan1mon --band abg
aireplay-ng -0 5 wlan1mon -a <AP-BSSID> -c <CLIENT-MAC>      # handshake (bounded deauth)
hcxdumptool -i wlan1mon -w pmkid.pcapng                      # clientless PMKID capture
hcxpcapngtool -o hash.hc22000 pmkid.pcapng                  # -> mode-22000 hash
aircrack-ng cap-01.cap -w /usr/share/wordlists/rockyou.txt
hashcat -m 22000 hash.hc22000 /usr/share/wordlists/rockyou.txt  # PMKID / EAPOL
airdecap-ng -e <ESSID> -p <PSK> cap-01.cap
python3 oneshot.py -i wlan0 -K                              # pixie dust
wash -i mon0                                                # WPS + lock state (check before brute)
reaver -i mon0 -b <AP-BSSID> -c <ch> -vv                    # online PIN
hashcat -m 5500 hash /usr/share/wordlists/rockyou.txt       # MSCHAPv2 from rogue AP
wpa_supplicant -B -i wlan0 -c wpa.conf && dhclient wlan0
```

## References

- hashcat wiki — Cracking WPA/WPA2 (PMKID, hcxdumptool/hcxpcapngtool, mode 22000 vs deprecated 2500/16800) — https://hashcat.net/wiki/cracking_wpawpa2
- hcxdumptool / hcxtools (ZerBea) — project and man pages; 6.3.0 flag changes (`-w`, `rds`, split-screen display) — https://github.com/ZerBea/hcxdumptool
- pixiewps (project FAQ) — pixie-dust attack, Bongard 2014 weak-nonce detail — https://github.com/wiire-a/pixiewps
- reaver-wps-fork-t6x — online PIN brute and `-K` pixie dust — https://github.com/t6x/reaver-wps-fork-t6x
- hostapd README-WPS / `hostapd.conf` — `wps_state`, `ap_setup_locked`, `config_methods` — https://w1.fi/cgit/hostap/tree/hostapd/README-WPS
- wpa_supplicant configuration reference — `ca_cert`, `domain_suffix_match`, PEAP/MSCHAPv2 — https://w1.fi/cgit/hostap/tree/wpa_supplicant/wpa_supplicant.conf
- NVD, CVE-2023-52160 (wpa_supplicant PEAP phase-2 bypass, through 2.10) — https://nvd.nist.gov/vuln/detail/CVE-2023-52160
- Oracle Linux advisory, CVE-2023-52160 (EAP-TLV Success skips phase 2) — https://linux.oracle.com/cve/CVE-2023-52160.html
- NVD / Intruder, CVE-2025-24912 (hostapd RADIUS packet injection) — https://cvemon.intruder.io/cves/CVE-2025-24912
- Mageia MGASA-2025-0113 (wpa_supplicant & hostapd fixes) — https://advisories.mageia.org/MGASA-2025-0113.html
- w1.fi upstream security advisories index (2024-1 RADIUS forgery; 2026-1 multi-link; 2026-2 PMKSA caching; 2026-3 SAE H2E crash; 2026-4 mesh AMPE; 2026-5 Message-Authenticator) — https://w1.fi/security/
- w1.fi 2026-3 — Unexpected SAE commit message terminating wpa_supplicant (H2E NULL deref; 2.10/2.11, fix 2.12) — https://w1.fi/security/2026-3/
- Debian security tracker, CVE-2026-58374 (hostapd Wi-Fi 7 MLO out-of-bounds write; 2.11–pre-2.12 with `CONFIG_IEEE80211BE`; fix 2.12) — https://security-tracker.debian.org/tracker/CVE-2026-58374
- Vanhoef & Ronen, *Dragonblood: Attacking the Dragonfly Handshake of WPA3* (2019) — transition-mode downgrade, group downgrade — https://papers.mathyvanhoef.com/dragonblood.pdf
- WPA3 / Dragonblood project page — transition mode is temporary by design — https://wpa3.mathyvanhoef.com/
