---
name: "seclists"
categories:
  - blackarch-wordlist
version: "2026.1.r441.gc5a0b8c"
homepage: "https://github.com/danielmiessler/SecLists/"
packaged-by: [blackarch, kali, aur, nixpkgs]
blackarch-builddate: "2026-10-31"
build-system: scripts
license: custom:unknown
meta-checked: "2026-11-09"
github-repo: "danielmiessler/SecLists"
github-stars: 74589
github-pushed: "2026-11-07"
github-archived: false
github-issues: 11
github-match: "exact"
gh-checked: "2026-11-07"
worth: 9.4
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-11-09"
github-commits-year: 1225
gh-activity-checked: "2026-11-09"
last-refresh: "2026-12-03"
---

# seclists

> The security tester's companion dataset: curated lists of usernames, passwords, directories, subdomains, fuzzing payloads and web shells that other tools consume by file path.

## What it's for

SecLists is not a program — it is a repository of reference wordlists that fuzzers, brute-forcers and scanners read as input (`-w`/`-L`/`-P` style arguments). Distro packages (Kali, BlackArch, AUR, nixpkgs) install it at `/usr/share/seclists`; a manual clone is often placed at `/usr/share/wordlists/seclists`. Every use case below is therefore a consumer command pointed at a SecLists file.

Directory taxonomy (top level):

- `Discovery/DNS/` — subdomain and hostname lists: `subdomains-top1million-5000.txt`, `subdomains-top1million-110000.txt`, `bitquark-subdomains-top100000.txt`, `namelist.txt`, `dns-Jhaddix.txt`.
- `Discovery/Web-Content/` — directory, file, extension and parameter lists: `common.txt`, `big.txt`, `combined_directories.txt`, the `raft-*` families, `DirBuster-2007_directory-list-2.3-*.txt`, `burp-parameter-names.txt`, `quickhits.txt`, and technology lists under `Programming-Language-Specific/` (e.g. `Java-Spring-Boot.txt`).
- `Discovery/SNMP/` — community-string lists (`common-snmp-community-strings.txt`).
- `Fuzzing/` — payload corpora: `LFI/LFI-Jhaddix.txt`, `LFI/Linux/LFI-gracefulsecurity-linux.txt`, `Databases/SQLi/Generic-SQLi.txt`, `special-chars.txt`, `alphanum-case-extra.txt`, plus `XSS/` and `User-Agents/`.
- `Passwords/` — `Common-Credentials/` (`darkweb2017_top-1000.txt`, `xato-net-10-million-passwords-*.txt`, `top-passwords-shortlist.txt`), `Default-Credentials/`, `Leaked-Databases/` (rockyou), `Permutations/`, `WiFi-WPA/`.
- `Usernames/` — `xato-net-10-million-usernames.txt` and `Names/` (per-country top given/family names plus `names.txt`).
- `Web-Shells/`, `Payloads/`, `Pattern-Matching/` (secret-detection regexes), `Miscellaneous/`, and `.bin/` (wordlist generators and mutators).

Older releases used flatter names (`Passwords/darkweb2017-top1000.txt`, `Discovery/Web-Content/spring-boot.txt`, `Fuzzing/generic-sqli.txt`); current trees reorganize these into the subdirectories shown above, so tab-complete the path on your install before scripting around it.

## Typical use cases

### Enumerate virtual hosts and subdomains

Fuzz the Host header of a wildcard-responding web server with a DNS subdomain list.

```
ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
     -u http://target.example.com -H 'Host: FUZZ.target.example.com' -fs 42
```

Outcome: ffuf substitutes each candidate into the Host header and filters out the baseline wildcard response by size (here 42 bytes), printing hostnames whose response differs — live vhosts to resolve and probe. `gobuster vhost -u http://target.example.com -w /usr/share/seclists/Discovery/DNS/bitquark-subdomains-top100000.txt` performs the same sweep with gobuster's vhost mode.

### Brute-force hidden directories and files

Point a content-discovery scanner at the Web-Content directory lists, sized from quick (`common.txt`) to exhaustive (`raft-large-*`, `DirBuster-2007_directory-list-2.3-big.txt`).

```
gobuster dir -u http://target.example.com -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories-lowercase.txt -q -b 403,404
```

Outcome: gobuster requests each path, silences 403/404 noise, and prints discovered directories with their status codes and sizes. The same list slots into `ffuf -w <list> -u http://target.example.com/FUZZ` or `feroxbuster --url http://target.example.com -w /usr/share/seclists/Discovery/Web-Content/common.txt`.

### Hunt technology-specific endpoints

Use a list tailored to the stack instead of a generic one once the framework is fingerprinted.

```
ffuf -w /usr/share/seclists/Discovery/Web-Content/Programming-Language-Specific/Java-Spring-Boot.txt \
     -u http://target.example.com/FUZZ -ic -t 100
```

Outcome: probes only paths known from Java Spring Boot deployments (actuator and friends) and auto-calibrates wildcard responses, quickly separating a real framework endpoint from boilerplate 404s. `quickhits.txt` serves the same purpose for high-signal "interesting file" hits.

### Discover hidden request parameters

Enumerate parameter names a server understands by fuzzing a GET parameter position with the Burp parameter-name list.

```
ffuf -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt \
     -u 'http://target.example.com/admin/?FUZZ=test' -fs 178
```

Outcome: candidate parameter names that change the response (different size than the baseline 178 bytes) are printed as found parameters — follow up by fuzzing each discovered parameter's value.

### Brute-force a login form with password lists

Drive a POST login with a common-passwords list, using response filtering to spot the successful attempt.

```
wfuzz -c -w /usr/share/seclists/Passwords/Common-Credentials/darkweb2017_top-1000.txt \
      -d 'username=admin&password=FUZZ&submit=Login' \
      -u http://target.example.com/login --hw 84
```

Outcome: wfuzz submits one candidate password per request; `--hw 84` hides responses with the failed-login word count (measure it on a known-bad attempt first), so the surviving entries are the credentials that logged in. `hydra -l admin -P /usr/share/seclists/Passwords/Common-Credentials/top-passwords-shortlist.txt 198.51.100.10 http-post-form '/login:user=^USER^&pass=^PASS^:invalid'` does the same against a form login.

### Spray usernames from username corpora

Attack user-controlled inputs (logins, API endpoints) with real-world username lists, or enumerate local accounts from per-country name lists.

```
hydra -L /usr/share/seclists/Usernames/xato-net-10-million-usernames.txt -p 'Password1' 198.51.100.10 ssh
```

Outcome: hydra tries one common password against every username in the corpus over SSH and prints any valid pairs. For host-level user enumeration, `finger-user-enum -U /usr/share/seclists/Usernames/Names/names.txt -t 198.51.100.10` tests first-name accounts against the finger service.

### Fuzz local-file-inclusion paths

Substitute traversal payload files into a vulnerable parameter.

```
ffuf -w /usr/share/seclists/Fuzzing/LFI/Linux/LFI-gracefulsecurity-linux.txt \
     -u 'http://target.example.com/download.php?file=FUZZ' -fs 26
```

Outcome: each candidate path (including traversal sequences and sensitive Linux files) is requested; responses deviating from the baseline size reveal readable files. `Fuzzing/LFI/LFI-Jhaddix.txt` is the larger alternative for deeper sweeps.

### Enumerate SNMP community strings

Community-string brute force against an SNMP service.

```
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt 198.51.100.10
```

Outcome: onesixtyone probes the target with each community string and prints the strings the agent answers to, along with the system description — a valid community string unlocks `snmpwalk` enumeration.

## Bug bounty workflow with seclists

The single most important fact about SecLists on an authorized program: **SecLists sends zero traffic by itself.** It is a static dataset on disk — a directory of text files. Nothing happens until a *consumer* (ffuf, feroxbuster, gobuster, hydra, nuclei, kr/kiterunner) reads a file and starts firing requests. That reframes the entire discipline: the risk, the rate, the scope, and the noise all live in the consumer command and its wordlist *choice*, not in SecLists. On a bounty program the wordlist is a volume dial. A 220k-line DirBuster list against one host is ~220k requests; the same scan across a 50-host scope is 11 million. Picking the list is the single decision that most determines whether you stay program-polite or get your IP blocked and your account flagged.

So the workflow is: choose the smallest list that could plausibly find the thing, scope it hard, start slow, and only escalate list size on hosts that have already proven interesting.

### Phase 0 — Confirm the install path and pin it

Distro packages and manual clones disagree on location, and the tree reorganizes between releases, so resolve the real path once before scripting:

```bash
# distro package (Kali/BlackArch/AUR/nixpkgs) vs. manual clone
ls -d /usr/share/seclists /usr/share/wordlists/seclists 2>/dev/null
SECLISTS=/usr/share/seclists        # adjust to whichever exists
```

Tab-complete every path on *your* install — older trees used flatter names (`generic-sqli.txt`, `spring-boot.txt`, `darkweb2017-top1000.txt`) that current trees nest under subdirectories, and a hard-coded path from a blog post is the most common reason a scan silently reads a missing file.

### Phase 1 — Pick the list to match the target, not the habit

The reflexive `raft-large` / `directory-list-2.3-big` choice is usually wrong for a bounty. Match list to stage and stack:

- **Framework known?** Use the tailored list first — `Discovery/Web-Content/Programming-Language-Specific/Java-Spring-Boot.txt`, `*-API.txt`, CMS lists — for high-signal hits at a fraction of the volume.
- **First-pass unknown host?** `common.txt` (~4.7k) or `quickhits.txt` (interesting-file hits), not `big.txt` (~20k) or `DirBuster-2007_directory-list-2.3-medium.txt` (~220k) yet.
- **Subdomain sweep?** `Discovery/DNS/subdomains-top1million-5000.txt` for a quick pass, `-110000.txt` or `bitquark-subdomains-top100000.txt` for depth — pair with an Assetnote/n0kovo list for coverage SecLists' 2015-era Alexa data misses.
- **Parameters?** `Discovery/Web-Content/burp-parameter-names.txt`.

### Phase 2 — Scope and size before launch

SecLists has no scope awareness — the consumer does. Enumerate your target list from the program scope, never fuzz a host not explicitly in scope, and compute the request budget before you commit:

```bash
wc -l "$SECLISTS/Discovery/Web-Content/raft-medium-directories-lowercase.txt"   # list size
#   requests ≈ list_size × hosts_in_scope × extensions. Multiply it out first.
```

If the product is in the millions, you chose the wrong tier — drop to `common.txt`, or split the big list and run it overnight at a capped rate, not in one burst.

### Phase 3 — First contact at low volume, calibrate filters

Start the consumer slow and auto-calibrate against wildcard/soft-404 responses before trusting any hit:

```bash
ffuf -w "$SECLISTS/Discovery/Web-Content/common.txt" \
     -u https://target.example.com/FUZZ -ac -t 20 -rate 20 -o run1.json
#   -ac auto-calibrates to filter wildcard responses; -rate 20 caps req/s.
#   Measure the baseline (size/words/lines of a known-404) and filter on it.
```

`-ac` (ffuf) / `--dont-filter`-off defaults / gobuster `-b 403,404` are what separate real paths from a host that answers 200 to everything. Skipping calibration turns a wordlist into a list of false positives.

### Phase 4 — Escalate list size only on proven hosts

A host that returned real content on `common.txt` earns a bigger list; a host that returned nothing does not. Escalate per-host, rate still capped:

```bash
# only after common.txt found something here
ffuf -w "$SECLISTS/Discovery/Web-Content/raft-large-directories.txt" \
     -u https://app.target.example.com/FUZZ -ac -t 20 -rate 20 -recursion -recursion-depth 1
```

Reserve `big.txt`, `combined_directories.txt`, and `DirBuster-2007_directory-list-2.3-medium.txt` for the one or two hosts that look like the real application — never fan them across the whole scope.

### Phase 5 — Chain discovered inputs into the next list

Content discovery feeds credential and payload lists. Found a login form → spray a *short* credential list (`Passwords/Common-Credentials/top-passwords-shortlist.txt`, not rockyou) within the program's auth-testing rules. Found a traversal-looking parameter → `Fuzzing/LFI/`. Found a reflected parameter → `Fuzzing/XSS/`. Each handoff is a new consumer with its own rate cap, and credential spraying in particular must respect the program's explicit account-lockout and brute-force rules.

## Where the money is with seclists

SecLists is an enabler, so payouts come from what the right list *reaches*. The edge is almost never "I ran the biggest list" — common paths dupe within hours of a program launching. It is list *selection*: a stack-specific or long-tail list that the `ffuf | common.txt` crowd never points at the right host.

| Priority | Finding class | List that reaches it | Typical severity | Dupe risk |
|---|---|---|---|---|
| 1 | Framework admin/debug surfaces (actuator, console, swagger) | `Programming-Language-Specific/*`, `quickhits.txt` | High–Critical | Medium — needs correct stack match |
| 2 | Exposed backup/config/secret files | `quickhits.txt`, extension fuzzing, `Pattern-Matching/` for triage | High–Critical | Medium |
| 3 | Hidden parameters → injection/IDOR | `burp-parameter-names.txt` | Medium–High | Medium |
| 4 | Forgotten subdomains / vhosts | `Discovery/DNS/*`, vhost mode | Varies | High for top-5000, low for deep lists |
| 5 | Weak/default credentials on exposed panels | `Default-Credentials/`, `top-passwords-shortlist.txt` | High–Critical | Low — most skip auth testing |
| 6 | LFI / traversal | `Fuzzing/LFI/LFI-Jhaddix.txt`, `Linux/` lists | High | Medium |
| 7 | Reflected/stored XSS seeds | `Fuzzing/XSS/` | Medium–High | High |
| 8 | SNMP community strings → device enumeration | `Discovery/SNMP/` | Medium–High | Low |

The best risk/reward rows are #1 and #5: stack-specific endpoint lists because they hit high-value surfaces at low volume when you match the fingerprint, and default/weak credentials on exposed admin panels because most hunters stop at "panel exists" and never test a short, in-rules credential list against it.

## Command recipes

Each block pairs a list with a scoped, rate-capped consumer command and what you should see. Paths assume `$SECLISTS` from Phase 0; filenames verified against the current danielmiessler/SecLists tree.

```bash
# Quick first-pass content discovery — small list, calibrated, rate-capped
ffuf -w "$SECLISTS/Discovery/Web-Content/common.txt" \
     -u https://target.example.com/FUZZ -ac -t 20 -rate 20
#   -> ~4.7k requests. -ac filters wildcard/soft-404. Start here, not big.txt.
```

```bash
# Extension-aware file hunt (append common extensions to each word)
ffuf -w "$SECLISTS/Discovery/Web-Content/raft-medium-files.txt" \
     -u https://target.example.com/FUZZ -e .php,.bak,.old,.zip,.txt -ac -rate 20
#   -> multiplies the list by the extension count — budget accordingly.
```

```bash
# Stack-specific endpoints once the framework is fingerprinted
feroxbuster -u https://target.example.com \
     -w "$SECLISTS/Discovery/Web-Content/Programming-Language-Specific/Java-Spring-Boot.txt" \
     --rate-limit 20 -C 404
#   -> probes only Spring Boot paths (actuator, env, heapdump). High signal.
```

```bash
# Parameter discovery
ffuf -w "$SECLISTS/Discovery/Web-Content/burp-parameter-names.txt" \
     -u 'https://target.example.com/api/item?FUZZ=1' -fs 0 -ac -rate 20
#   -> parameter names that change the response are candidate hidden inputs.
```

```bash
# Virtual-host sweep against a wildcard responder
ffuf -w "$SECLISTS/Discovery/DNS/subdomains-top1million-5000.txt" \
     -u https://target.example.com -H 'Host: FUZZ.target.example.com' -ac -rate 20
#   -> -ac baselines the wildcard; survivors are live vhosts to resolve.
```

```bash
# rockyou is NOT a plain .txt in SecLists — it ships compressed
ls "$SECLISTS/Passwords/Leaked-Databases/"
#   -> rockyou.txt.tar.gz (full), plus rockyou-05.txt ... rockyou-75.txt (split
#      by frequency; the -NN is thousands-of-top-passwords). Extract the full
#      list first, or point tools at a split file:
tar -xzf "$SECLISTS/Passwords/Leaked-Databases/rockyou.txt.tar.gz" -C /tmp/
#   On a program, prefer the short split or top-passwords-shortlist.txt and
#      respect the account-lockout / brute-force rules before any spray.
```

```bash
# Triage discovered loot / source for secrets with the Pattern-Matching lists
grep -riE -f "$SECLISTS/Pattern-Matching/grepstrings-basic.txt" ./downloaded-js/
#   -> grepstrings-basic.txt / repo-scan.txt are regex/keyword seeds for
#      finding keys, tokens and dangerous calls in retrieved content (passive).
```

```bash
# Combined mega-lists for the one host that deserves depth (overnight, capped)
ffuf -w "$SECLISTS/Discovery/Web-Content/combined_directories.txt" \
     -u https://app.target.example.com/FUZZ -ac -t 20 -rate 15 -maxtime 28800
#   -> ~1.1 MB list. -maxtime bounds the run. One proven host only, never fan-out.
```

## Pitfalls, noise and scope discipline

SecLists never gets a hunter banned on its own — the consumer does — but list choice is the biggest lever on that outcome. The failure modes:

- **Oversized list × multi-host scope.** `DirBuster-2007_directory-list-2.3-medium.txt` (~220k) or `big.txt` fanned across every in-scope host is millions of requests — it trips the WAF, blows the program's rate limit, and buries any real finding in noise. Size the list to the stage (Phase 1–2); escalate per-host (Phase 4), never scope-wide.
- **No calibration → false-positive storm.** A host that answers 200/302 to everything turns any wordlist into a list of "findings." Always auto-calibrate (`ffuf -ac`, gobuster `-b`, feroxbuster filters) and measure the soft-404 baseline before trusting hits.
- **Fuzzing out-of-scope hosts.** SecLists has no scope model; `--subs`-style vhost and subdomain lists happily generate names the program excludes. Enumerate from the program's explicit scope and never point a consumer at a host that isn't in it — the dataset being passive does not make the requests in-scope.
- **rockyou path assumptions.** There is no plain `rockyou.txt` in SecLists — it ships as `rockyou.txt.tar.gz` plus frequency-split `rockyou-NN.txt` files. A tool pointed at `Passwords/Leaked-Databases/rockyou.txt` reads nothing. Extract first, or use a split/shortlist.
- **Credential lists against lockout policies.** Spraying rockyou or a 10M username list at a login violates most programs' brute-force and account-lockout rules and locks real users out. Use the shortest list that fits the rules, confirm the program permits auth testing, and throttle hard.
- **Stale path names after a tree reorg.** The repo renames and renests files between releases (old `generic-sqli.txt` / `spring-boot.txt` → nested paths). Scripts with hard-coded paths silently read nothing. Re-resolve paths (Phase 0) on each install.
- **Mismatched list for the target era/stack.** The `subdomains-top1million` DNS lists derive from 2015 Alexa data; the `-top1million` name is historical, not a live ranking. Supplement with current Assetnote/n0kovo subdomain lists for coverage SecLists alone misses.

## Reporting evidence

SecLists is an enabler, so the report is almost never "I used a wordlist" — it is the validated finding the list led you to, plus a reproducible trail:

- **The exact consumer command**, including the full `-w` path and list name (e.g. `Discovery/Web-Content/Programming-Language-Specific/Java-Spring-Boot.txt`) and the rate flags, so the triager can reproduce the discovery and see you stayed within rate. State the run date — the list's contents change between SecLists releases, so note the package/commit version if precision matters.
- **The specific line/entry** from the list that produced the hit (the path, parameter name, or credential), so the discovery is traceable to a public, inspectable source rather than a private wordlist.
- **The live request/response pair** proving the discovered path/parameter/credential actually exists and behaves as claimed — status, relevant headers, and a redacted body snippet. A wordlist hit alone is not a finding; the confirmed response is.
- **For credential findings:** proof the pair authenticates against the in-scope target (one minimal authenticated call), secret redacted in the report body, plus which list and line it came from.
- **For injection/LFI/XSS seeded from Fuzzing lists:** the payload entry used, the parameter, and before/after responses — standard PoC discipline from the consumer tool.
- **Scope/volume statement:** note the list size, the rate cap, and that all fuzzing stayed within the program's stated scope and rate — pre-empts the "how many requests did you send" question that oversized wordlists invite.

## References

- SecLists (danielmiessler) — official repository and README — https://github.com/danielmiessler/SecLists
- SecLists — Discovery/Web-Content directory (raft-*, common.txt, big.txt, DirBuster-2007_directory-list-2.3-*, combined_directories.txt, burp-parameter-names.txt, quickhits.txt) — https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content
- SecLists — Discovery/DNS directory (subdomains-top1million-*, bitquark-*) — https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS
- SecLists — Passwords/Leaked-Databases (rockyou.txt.tar.gz, rockyou-NN.txt splits) — https://github.com/danielmiessler/SecLists/tree/master/Passwords/Leaked-Databases
- SecLists — Pattern-Matching (grepstrings-basic.txt, repo-scan.txt, errors.txt) — https://github.com/danielmiessler/SecLists/tree/master/Pattern-Matching
- SecLists — Fuzzing (LFI/, XSS/, Databases/SQLi/, User-Agents/) — https://github.com/danielmiessler/SecLists/tree/master/Fuzzing
- SecLists on Kali — tool page and install path — https://www.kali.org/tools/seclists/
- ffuf — content/parameter fuzzer with `-ac` auto-calibration and `-rate` — https://github.com/ffuf/ffuf
- feroxbuster — recursive content discovery with `--rate-limit` — https://github.com/epi052/feroxbuster
- gobuster — dir/dns/vhost brute-forcer — https://github.com/OJ/gobuster
- Assetnote wordlists — monthly-updated content/subdomain lists complementing SecLists — https://wordlists.assetnote.io/
- n0kovo_subdomains — large cert-derived subdomain wordlist — https://github.com/n0kovo/n0kovo_subdomains

*Research supplement added 2026-12-03, grounded in the danielmiessler/SecLists repository tree (Discovery/Web-Content, Passwords/Leaked-Databases, Pattern-Matching, Fuzzing directory listings verified via the GitHub contents API) and the Kali tool page (model: claude-opus-4-8).*
