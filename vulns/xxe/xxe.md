---
class: xxe
kind: overview
audience: offensive-security
family: injection
aliases: [XML external entity injection, XML external entity, XXE injection]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (XXE, Blind XXE; accessed 2026-12-02), OWASP XML External Entity Prevention Cheat Sheet (accessed 2026-12-02), PHP manual (libxml_disable_entity_loader, LIBXML_NO_XXE; accessed 2026-12-02), Microsoft .NET XML security documentation (CA3075, System.Xml security considerations; accessed 2026-12-02), lxml security advisory GHSA-vfmq-68hx-4jfw (accessed 2026-12-02); corpus: 13 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# XXE

> The bug that makes the parser fetch: you hand it a document, and the grammar inside the document tells it to go read something it was never meant to reach.

## What it is

XXE is a failure to constrain what an XML parser retrieves on a
document's behalf. XML is not only a data format — its grammar lets a
document declare its own external resources: entities, a document type
definition (DTD), XInclude directives. A parser configured to honor
those declarations resolves them — it opens a local file, issues a
network request, pulls in a remote DTD — as an ordinary part of
parsing. The XXE finding is that the parser resolved an external
reference whose target the attacker controlled: the document was
supposed to carry data, and instead it carried an instruction to go
fetch. Parsing attacker-supplied XML is not itself the vulnerability —
applications accept uploaded XML, SOAP bodies, and SAML assertions by
design. The finding is the parser honoring a reference the document
author should never have been trusted to write.

Separate the finding from its consequences; each is a claim to
evidence on its own. Local file disclosure, server-side request
forgery (including the cloud metadata endpoints), out-of-band
exfiltration, error-message disclosure, denial of service through
entity expansion, and — on a few stacks that expose a command-capable
URL scheme — command execution all *follow* from the resolution, and
each can also be absent in a given deployment. The defining property
is the split between data and grammar inside one format: the attacker
writes the document, and the parser spends its own filesystem access
and its own network position resolving what the document declares.

Which shape you have changes the whole plan. **In-band (reflected)
XXE** echoes the resolved entity's value back in the response — you
read internal files directly. **Blind XXE** resolves the reference but
never reflects the value — you still read files and reach internal
systems, but you confirm and exfiltrate out-of-band (an attacker-hosted
DTD chained through parameter entities) or through parser error
messages. Between them sits error-based disclosure, where a provoked
parse failure leaks the data it choked on. Observability describes
what crosses back, not whether the parser resolved — a parser can
resolve a file into a blackhole and still have spent the read.

The operator takeaway: XXE converts a parser into a fetch-and-read
primitive pointed at the server's own filesystem and internal network.
Judge every XXE by what the parser was evidenced to resolve and return
— the file read, the internal service reached, the credential
exfiltrated — not by the fact that the document parsed.

## The anatomy that matters on an engagement

Every XXE flows through the same chain, and each link is a place where
the misbehavior — and the defense — lives:

    attacker-controlled XML (body, upload, embedded data value,
        or a request re-cast as XML)
        -> entity / DTD / XInclude declaration   (the document's own fetch grammar)
        -> parser configuration                  (does it honor DOCTYPE, external
                                                   entities, external DTDs, XInclude?)
        -> external reference resolution          (file://, http://, ftp://, php://, jar://)
        -> entity substitution into the tree      (value placed where it is referenced)
        -> response handling                      (reflected | discarded | error | side-effect)

Three structural properties drive most findings:

- **The format carries its own fetch grammar.** General entities
  (`&name;`), parameter entities (`%name;`), external DTDs, and
  XInclude are each a documented feature of XML or XInclude whose job
  is to resolve an external reference. The parser author built
  retrieval into the format years before the application author wrote
  a line — and the application author usually does not know the parser
  does it.
- **Safety is a parser-configuration fact, not a code fact — and it
  moves by stack and version.** The same document handed to two
  parsers produces opposite outcomes, and the request body never
  reveals which parser waits behind it. libxml2 disabled external
  entities by default at 2.9.0; the Java JAXP factories historically
  resolve them unless explicitly hardened; .NET pivoted its defaults
  at Framework 4.5.2; Python's lxml changed its defaults across 5.0
  and 6.1. The finding lives in the deployed parser's configuration.
- **Two reference kinds, two reach profiles.** General entities
  substitute into document *content* — when that content is reflected,
  you read in-band. Parameter entities operate inside the *DTD* and
  can be nested and chained to build an exfiltration request even when
  nothing is reflected — that is the blind-reach primitive. And where
  you cannot inject a DOCTYPE at all — you control only one data value
  inside a document the server assembles — XInclude reaches a file
  from inside that single value.

## Where you'll meet it

- **Classic XML endpoints** — SOAP and XML-RPC APIs, REST endpoints
  that accept `application/xml` or `text/xml`, and legacy
  enterprise-integration bodies. The payload surface is XML by design;
  this is the oldest and most direct home.
- **Content-type-flexible endpoints** — a JSON or form endpoint whose
  framework will also parse XML if you re-cast the request body and
  change the `Content-Type`. The feature was never meant to take XML,
  so nobody hardened the XML path.
- **File-upload paths that parse XML-backed formats** — SVG images,
  Office OOXML (`.docx`/`.xlsx`/`.pptx`), SAML responses, RSS/Atom
  feeds, XML sitemaps, GPX/KML, and property lists. The image or
  document library parses XML the developer never sees named; a
  renderer, thumbnailer, or converter is the parser. This is where
  the technology vault's file-processing unit takes over the
  format-specific detail.
- **Document and data import** — configuration import, feed ingestion,
  e-invoice (UBL) processing, DOCX-to-PDF conversion — anything that
  reads a structured document a user supplies.
- **SAML single sign-on** — the assertion is signed XML that a parser
  must read; depending on the flow, parsing can precede signature
  validation. The SAML/identity detail lives in the technology vault.
- **SVG and PDF renderers, link previews, screenshot services** — any
  pipeline whose job is to render a document carrying an XML part.
- **Products that parse XML by design** — if the target is a known
  product, grep its advisory history for XXE before testing
  generically; a named CVE with a version gate is the faster,
  already-report-grade path.

A few framework-mind facts change how you test:

- **Java JAXP is the historical home of the class.** The factories —
  `DocumentBuilderFactory`, `SAXParserFactory`, `XMLInputFactory`
  (StAX), `TransformerFactory`, `SchemaFactory`/`Validator` — resolve
  DTDs and external entities unless the application explicitly disables
  them, and the single durable fix is the `disallow-doctype-decl`
  feature. StAX notably does not support `FEATURE_SECURE_PROCESSING`,
  so its hardening path differs. Java's permissive default is the
  reason XXE carries a reputation as a Java problem.
- **libxml2 — behind PHP, many C bindings, and Python's lxml — turned
  external entities off by default at 2.9.0.** On those stacks the
  danger re-appears only when the application opts back in
  (`LIBXML_NOENT`, `LIBXML_DTDLOAD`, `LIBXML_DTDVALID`) or uses a
  different parser. PHP's `libxml_disable_entity_loader()` has been
  deprecated since 8.0; a dedicated `LIBXML_NO_XXE` constant arrived
  with libxml 2.13 (PHP 8.4).
- **.NET pivoted its defaults at Framework 4.5.2.** `XmlDocument`,
  `XmlTextReader`, and `XPathNavigator` are unsafe by default below
  4.5.2 and protected at or above it; the `XmlReader` family is safe
  (DTD processing prohibited) except `XmlTextReader`, whose default is
  to parse DTDs. In ASP.NET the effective version is the lower of the
  build version and the `httpRuntime targetFramework` — omitting that
  tag reverts to the unsafe-by-default behavior.
- **Python's standard-library `xml.etree` (via expat) does not resolve
  external entities** — classic file-read XXE fails out of the box —
  but it remains open to entity-expansion denial of service. lxml
  historically *did* resolve them and changed that default only across
  5.0 and 6.1; `defusedxml` is the drop-in hardener.
- **Entity-expansion denial of service (billion laughs, quadratic
  blowup) rides the same DTD feature but is a distinct consequence:**
  it uses internal entities only, fetches nothing, reads no file, and
  is an availability finding scored on its own. Disabling DTDs closes
  both it and external-reference XXE at once.

## Where to go next

The full hunting method — locating the XML sink, canary confirmation
across the reflected / error / blind channels, the out-of-band
exfiltration chain through parameter entities, the scheme and XInclude
escalation branches, the parser-disagreement bypass classes, and the
report chain that keeps demonstrated consequences separate from
plausible impact — is in [[xxe-bug-bounty]].
