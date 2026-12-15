# Vulnerability Class Vault

Class-centric knowledge base: the **third axis of the adversary
almanac**. The tools vault (`../tools`) answers "what tool is this and
how do I run it". The tech vault (`../tech`) answers "what is this
technology and how do I attack it". This vault answers **"I found a
vulnerability of class X in a custom-coded application — what is the
playbook"**. When the target's stack is unknown or hand-rolled, the
tech axis is empty and this vault is the engagement's first page.

Class-keyed, not availability-keyed: no HackTricks-style "what do I
have on the box" organization. The class entry owns the stack-generic
method; environment branches dispatch into the tech vault's units.

## Structure

    vulns/
      <class>/                   one folder per vulnerability class
        <class>.md              HUMAN page (offensive lens): the class
                                as one mental model, where it lives in
                                custom-coded applications, the
                                structural properties that produce it
        <class>-bug-bounty.md   AGENT playbook: detection heuristics,
                                confirmation, exploitation phases,
                                bypass classes, code pairs, report-grade
                                remediation, tool mapping in prose

- Flat folders; `family` is frontmatter metadata (injection,
  file-handling, object-handling, request-forgery, logic) and the
  grouping used in this Contents index.
- A class folder can carry extra skill files when the surface warrants
  (e.g. `-bypasses.md`); start with two and split only when a file
  outgrows a single read.

## Boundary rules (dedup against the tech vault)

- **Ecosystem-anchored units stay in the tech vault**: java
  deserialization gadget chains, JWT, OAuth, GraphQL, code-runners and
  every named product/protocol unit live there and are never
  duplicated here. This vault documents the class-generic mechanics
  and names those units in prose.
- **Tech-specific pivots stay in the tech vault**: SSRF pivots into
  docker, redis, php-fpm and the cloud providers live in those units
  (owner ruling, 2026-11). The class entry here carries the generic
  method plus the branch table that dispatches into them.
- Class material never lands as a unit in the tech vault, and product
  material never lands as a unit here. The intersection (class X on
  ecosystem Y) is covered from both sides in prose.
- Cross-vault Obsidian wikilinks do not resolve — tools and tech
  units are named in prose only, same as the other vaults.

## Conventions (inherited from the tech vault)

- Overview pages are for OFFENSIVE SECURITY PROFESSIONALS: every
  section orients toward target-modeling, not developer onboarding.
  Playbooks are written so an AI agent can execute the method:
  concrete commands, expected outputs, decision points, tool mapping.
- Placeholders in examples: `example.com`, `198.51.100.x`,
  `ATTACKER_IP` — never real hosts, never private-lab ranges. Factual
  constants (127.0.0.1, 169.254.169.254, port numbers) are legitimate
  content.
- Zero writeup references: pages never cite writeup sources, machine
  names, or evidence statistics; machine-to-unit mapping lives only
  in the internal coverage ledger (not shipped in this repo).
- Every page carries `provenance:` frontmatter (corpus counts +
  upstream sources). CVE numbers, version gates and flag semantics
  are verified against primary sources before writing.
- Third-party reference sites are REWRITTEN, never imported; credit
  with license travels in frontmatter.
- Git-tracked; obsidian-git auto-commits (push off), same setup as
  the tech vault (theme and plugins inherited).

## Contents

Structure pass 2026-11-28 (marker-gated probe over the writeup
corpus, deduped by machine basename;
placeholders pending approval — each folder holds a `<class>.md`
placeholder with its evidence line; counts are marker estimates to be
re-gated at enrichment):

- injection: [[command-injection]] (157), [[sql-injection]] (54),
  [[xss]] (40), [[ssti]] (20), [[xxe]] (13)
- file-handling: [[lfi-path-traversal]] (97), [[file-upload]] (68)
- object-handling: [[deserialization]] (47),
  [[prototype-pollution]] (3, thin)
- request-forgery: [[ssrf]] (26 — **pilot, written parent-direct to
  set the standard; audit this one first**), [[csrf]] (23),
  [[cors]] (9), [[request-smuggling]] (7), [[cache-attack]] (3, thin)
- logic: [[race-condition]] (10), [[access-control]] (9),
  [[open-redirect]] (owner-directed upstream-only, 2026-12-15)

Noise-checked during the pass: clickjacking collapsed (23
`X-Frame-Options` hits were recon-checklist mentions, 1 real
occurrence — no unit; canonical candidate for an owner-directed
upstream-only unit). Zero-evidence, skipped: open-redirect.
Canonical completeness (OWASP / Web Security Academy taxonomy) is a
later owner-gated expansion, not part of this corpus-driven pass.

Pilot (2026-11-28): [[ssrf]] — overview +
[[ssrf-bug-bounty|bug bounty methodology]], upstream-grounded
(PortSwigger Web Security Academy, AWS/GCP/Azure metadata docs),
internal coverage ledger. v1.1 (same day): owner-methodology import —
triage intake, scope discipline, credential forwarding, authority-gap
analysis, named internal targets, severity rubric, RCE-chain framing.
v1.2 (same day): external-review corrections — secure-example flaw
fixed (two-design remediation), claim ledger, four-question actor
model, impact statements, taxonomy and fact fixes. v1.2.1: reviewer
fact-check pass — definition narrowed to the destination-policy
failure, terminology and precision refinements.

Owner-directed expansion (2026-12-15, from the aw-junaid/bug-bounty
sweep — MIT, diffed from the local clone at /home/ops/refs/aw-junaid-bug-bounty):
[[open-redirect]] created parent-direct as the pilot of the new-class
wave — overview + playbook, every CVE anchor (Miniflux CVE-2025-67713
/GHSA-wqv2-4wpg-8hc9, ZITADEL CVE-2026-29067 / GHSA-pfrf-9r5f-73f5,
Onlook CVE-2025-63784 / GHSA-r4cg-5xmx-26h7, Pachno CVE-2026-40039 /
GHSA-qx2h-p95p-57w8) verified against its GitHub advisory record at
write time. Also owner-approved and queued for child authoring against
the same source: header-injection (the CRLF family), clickjacking,
tabnabbing, http-parameter-pollution, cookie-padding.
