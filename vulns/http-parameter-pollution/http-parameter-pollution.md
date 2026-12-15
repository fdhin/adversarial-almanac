---
class: http-parameter-pollution
kind: overview
audience: offensive-security
family: injection
aliases: [HTTP parameter pollution, HPP, parameter pollution, duplicate parameter confusion]
version: 1.0
source: "authored to vault conventions; rewritten, not imported, from aw-junaid/bug-bounty HTTP Parameter Pollution methodology + cheatsheet (MIT; local clone accessed 2026-12-15)"
provenance: "upstream-only (owner-approved 2026-12-15): aw-junaid/bug-bounty (MIT; accessed 2026-12-15) + OWASP Web Security Testing Guide (Testing for HTTP Parameter Pollution; WSTG-INPV-04 in v4.2, WSTG-INJT-03 in the current guide; accessed 2026-12-15) + Ethiack WAF-bypass research (August 2025; accessed 2026-12-15); CVE anchor verified against its GitHub advisory record at write time (GHSA-fr54-72wr-cqvq / CVE-2017-20160, flitto express-param, affected < 1.0.0, fixed 1.0.0, reviewed record); zero corpus evidence by design; rewritten, not imported"
---

# HTTP Parameter Pollution

> One name, two values, two parsers: the component that validates the request and the component that acts on it answer different questions — and the request that passes the check is not the request the application executes.

## What it is

HTTP parameter pollution (HPP) is the exploitation of duplicate occurrences of the same parameter name in one request — query string, POST body, or duplicate keys in a JSON object. The HTTP and URI standards do not define what a recipient must do when a parameter appears twice, so every layer in the stack invents its own rule: keep the first, keep the last, join the values with commas, expose an array. The ambiguity itself is not a vulnerability. The finding is a disagreement between two consumers of the same request: the guard that validates one occurrence while the action uses another, or the filter that inspects fragments while the application reassembles them into the string the filter was looking for.

Work it as two exploitation shapes. **Server-side HPP** sends a request whose duplicate parameters are resolved differently by validator and emitter — the authorization check sees `role=user`, the privilege grant sees `role=admin`. **Client-side HPP** pollutes a URL the application builds and reflects: the server answers the first occurrence, the browser or front-end script reads the second, so a link handed to a victim carries your parameter as far as the client's parser. A third, hybrid shape is the filter bypass: a signature engine that inspects each parameter value in isolation never sees the payload a comma-joining framework reassembles server-side. The same disagreement exists inside JSON bodies — duplicate object keys, one parser keeping the first while another keeps the last.

Impact honesty first: HPP is a multiplier, not usually a standalone finding. A duplicated parameter that changes nothing is a curiosity; the report-grade claim is what the disagreement unlocked — an authorization decision bypassed, a credential handoff redirected, an injection that landed behind a WAF. Sibling classes in this vault already carry their per-surface HPP rows (the open-redirect playbook's first-validated/last-used redirect, the CSRF playbook's token-parameter bypass, the access-control playbook's representation-confusion table, the tech vault's oauth unit for `redirect_uri` duplication); this class owns the generic model — the parser-disagreement mechanism, the resolution matrix, and the differential that proves which layer resolves which way.

## The anatomy that matters on an engagement

Every HPP flows through the same chain, and each link is where misbehavior — and defense — lives:

    attacker input (query string | form body | JSON body | reflected link)
        -> parsing layer 1  (WAF / proxy / validator / front-end — resolves its way)
        -> parsing layer 2  (framework / emitter — resolves another way)
        -> the decision     (check passed on one occurrence, action taken on another)
        -> the action       (redirect, transfer, role grant, injection landing)

Three structural properties drive most findings:

- **Every layer re-parses the request, and no two layers agree by contract.** Parameter resolution is a per-layer implementation choice — first-wins, last-wins, comma-join, array — not a protocol guarantee. The disagreement is reachable in every multi-layer stack: WAF in front of application, gateway in front of microservice, front-end script in front of API, and microservice-to-microservice where each hop re-serializes parameters.
- **The seam is observable, not assumed.** A three-request differential (baseline, tampered single value, polluted pair) reveals which resolution each layer applies — empiricism beats framework fingerprinting, because middleware, proxies, and per-endpoint microservice heterogeneity make published framework behavior a hypothesis, never a fact about the target.
- **Split payloads reassemble after the check.** Comma-joining stacks concatenate duplicate values into a single string the application consumes; a filter that scores each parameter value in isolation sees only benign fragments. The reassembled string is the payload — this is the WAF-bypass engine, and it converts HPP from a logic quirk into a delivery mechanism for every injection class.

## Where you'll meet it

- **Authorization and role decision points** — `role`, `type`, `level`, `isAdmin` parameters where a guard and an action read different occurrences: the direct privilege-escalation shape.
- **OAuth and SSO login handoffs** — `host`, `consumer_key`, `redirect_uri`-family parameters validated on one occurrence and used on another; the credential-redirection shape. The tech vault's oauth unit owns the flow-specific rules.
- **Financial and transaction parameters** — `amount`, `currency`, account identifiers on transfer and order endpoints, where the disagreement swaps which value the ledger records.
- **WAF-fronted applications with comma-joining stacks** — ASP.NET-family targets where split payloads reassemble into JavaScript or SQL contexts after the signature engine has scored the fragments.
- **Pages that echo input into links** — search results, pagination, share links: the client-side shape, where a reflected second occurrence rides the app's own URL into the victim's browser.
- **Embedded form loaders and iframe builders** — parameters re-parsed by a downstream component that treats different characters (`;`) as delimiters than the outer URL parser does.
- **Product-CVE homes** — express-param (npm), CVE-2017-20160 / GHSA-fr54-72wr-cqvq: mishandled extra parameters in the parameter-fetching middleware itself, fixed in 1.0.0.

## Reading the app's mind

Five facts predict how a parameter-resolving target behaves — each expands into a full probe family in [[http-parameter-pollution-bug-bounty|the playbook]]:

1. **The ASP.NET family joins duplicates with commas.** The framework's query-string parser concatenates all occurrences of a name into one comma-separated value — the reassembly engine that turns split fragments back into a payload after the filter.
2. **PHP keeps the last; classic servlet containers keep the first.** That pair is the disagreement that authorization bypasses are made of — the direction that matters is which side the guard sits on.
3. **Everything else is a probe, not a fact.** Go and Node parse duplicates into arrays (a scalar read stringifies with commas); Python ecosystems split — Zope exposes a list, Django's mapping returns the last, Flask's accessor returns the first. Framework detection sets a hypothesis; the differential sets the truth.
4. **JSON parsers keep the last duplicate key, by default.** The common runtimes overwrite on collision — so any validator or second parser that reads the first key is the disagreement, in bodies as well as query strings.
5. **Delimiters are parser opinions.** `;` separates parameters for some parsers and rides inside the value for others; encoded delimiters (`%26`, `%3D`, `%3B`) split or fuse depending on which layer decodes when.

## Where to go next

[[http-parameter-pollution-bug-bounty|HTTP Parameter Pollution playbook]] — surface discovery (parameter and hot-spot lexicons), the three-request differential, per-layer capability mapping, the payload table with what each probe defeats, the escalation branches (authorization bypass, WAF reassembly delivery, client-side reflection, OAuth handoffs), the verified CVE anchor, and report-grade remediation code pairs.
