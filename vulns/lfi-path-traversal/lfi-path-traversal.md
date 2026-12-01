---
class: lfi-path-traversal
kind: overview
audience: offensive-security
family: file-handling
aliases: [local file inclusion, LFI, directory traversal, path traversal, remote file inclusion]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (File path traversal; accessed 2026-12-02), OWASP Web Security Testing Guide (Testing for File Inclusion / LFI; accessed 2026-12-02), Synacktiv (PHP filters chain — what is it and how to use it; accessed 2026-12-02), PHP manual (filesystem null-byte security notes, stream wrappers; accessed 2026-12-02), nginx-devel alias-traversal thread + Acunetix off-by-slash note (accessed 2026-12-02); corpus: 97 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# LFI / Path Traversal

> The bug that lets the caller pick the file: the application meant to open one of its own resources, and the path it resolved walked out of the directory the feature was built to serve.

## What it is

Path traversal and local file inclusion are two dispositions of a single
boundary failure: caller-controlled input selects a filesystem path, and
the application resolves and opens it **outside the resource set the
feature was meant to allow**. The application is supposed to open files —
a template loader picks a template, a download endpoint streams an
attachment. The finding is not "it opened a file"; it is the
**path-selection failure** — the resolved path escaped the directory,
the file, or the type the feature was meant to keep fixed. Credential
disclosure, source leakage, and code execution can follow from that
failure, and can also occur through paths that are not traversal at all,
so each is a separate claim to evidence.

The triage question mirrors the other injection classes: not "did a file
open?" but **"what part of the resolved path did the caller control that
the feature meant to keep fixed — the directory, the filename, the
extension, or the scheme?"** The split that defines the class is between
the string the caller submits and the path the operating system actually
resolves; the two are rarely identical, and every gap between them is
where the finding lives.

Which disposition you have changes the whole exploitation plan:

- **Path / directory traversal** — the selected file's bytes are
  *returned or written*. The sink treats the file as data: a download
  streams it, a viewer echoes it, an upload writes to it. The reachable
  consequence is arbitrary file read (configuration, secrets, source)
  or, where the path is a write target, arbitrary file write.
- **Local file inclusion (LFI)** — the selected file is *interpreted by
  the application's execution engine*. The classic sink is PHP's
  `include`/`require`, which executes any included file as PHP source
  regardless of its name or extension. Here a file *read* becomes code
  *execution* the moment the attacker can route executable content into
  a path the include will reach — and that routing, not the include
  itself, is the escalation.

The same traversal string can be either; the disposition is a property
of the sink, not the payload. A sibling case sits one step further out:
when the included resource may be a remote URL (PHP's
`allow_url_include`), the class is **remote file inclusion** — different
reach, same selection failure, and it belongs to the inclusion branch of
the playbook. The operator takeaway: judge every finding by what the
resolved path was *evidenced* to reach and how the sink *disposed* of it,
never by the presence of a file parameter.

## The anatomy that matters on an engagement

Every finding flows through the same chain, and each link is a place
where both the misbehavior and the defense live:

    caller input (parameter, header, filename, archive entry, URL field)
        -> transport/URL decode   (the web server decodes once already)
        -> application decode / normalization
        -> traversal filter / allowlist / extension check
        -> path assembly          (prefix + input + suffix)
        -> OS canonicalization    (collapses . .. // , follows symlinks)
        -> open / include / extract
        -> disposition            (returned | included | rendered | written)

Four structural properties drive most findings:

- **The validator and the filesystem disagree about what a path is.**
  The filter inspects a string; the operating system resolves symlinks,
  collapses `.`, `..` and duplicate slashes, and on Windows accepts both
  `/` and `\`. The validator is ad-hoc; the resolver is decades of libc
  and kernel behavior. Every normalization step the filter does not
  replicate exactly — and every decode the web server already performed
  that the filter does not expect — is a bypass seam. This is the
  two-parser problem that drives request-forgery and command-injection
  findings, applied to the filesystem.
- **Validation happens before resolution.** The filter runs on the
  submitted string; canonicalization happens at `open()`. Anything that
  changes the path *between* the check and the open defeats a
  string-level defense: an encoding layer decoded after the check (the
  "superfluous URL-decode" shape), a symlink in the resolved path, a
  `..` the filter stripped only once.
- **The prefix and the suffix are the real constraints.** Applications
  rarely pass raw input to `open()`; they wrap it — a base directory in
  front (`/var/www/images/` + input) and often a forced extension behind
  (input + `.png`). A breakout has to defeat *both*: climb out of or
  replace the prefix (absolute path, traversal sequences), and neutralize
  the suffix (null byte on legacy runtimes, path-length truncation on
  legacy runtimes, a stream wrapper that ignores it, or a `?`/`#` on
  loaders that treat the string as URL-ish).
- **The disposition decides whether read is execution.** Identical
  traversal into `/etc/passwd` is a disclosure in a download endpoint
  and the first half of an RCE chain in a PHP `include`. Establish how
  the sink treats the opened bytes before you reason about impact.

## Where you'll meet it

- **Download, view, and export endpoints** — `?file=`, `?download=`,
  `?path=`, `?doc=`: the input *is* a filename by design. Easiest
  surface to find; the disposition is almost always read-and-return.
- **Template, theme, language, and page selectors** — `?page=`,
  `?template=`, `?view=`, `?lang=`, `?module=`: the classic PHP
  inclusion sink, where the selected file is executed, not streamed.
  This is the home of LFI-to-RCE.
- **File upload destinations** — where the uploaded *filename* controls
  where bytes land, traversal turns upload into an arbitrary write
  primitive; dropping an executable into the webroot is the
  high-value case. The upload-validation mechanics are the file-upload
  unit's; the path-selection failure is this class.
- **Archive extraction** — an archive entry whose name contains `../`
  writes outside the extraction directory (the "Zip Slip" shape). The
  selection failure is identical; the sink is the extractor.
- **Static file servers and reverse proxies** — an off-by-slash `alias`
  in nginx (a `location /static` prefix without a trailing slash mapped
  to an `alias` with one) lets `/static../` climb out of the mapped
  directory; proxy-versus-application normalization disagreements are a
  parser-logic class in their own right.
- **Log, report, and backup viewers** — features that read
  server-side paths by name, where the path is partly caller-influenced.
- **Products whose job is serving files** — their traversal problems
  arrive as named CVEs with version gates. The Spring static-resource
  traversal family (functional-web-framework and versioned-resource
  variants) and container/orchestrator file-serving advisories recur;
  check the product's advisory history before testing the class
  generically — the known-CVE path is faster and already report-grade.

## Framework-mind facts that change testing

- **PHP `include`/`require` execute whatever they read as PHP**, no
  matter the extension or whether the bytes look like a script. This
  single property is why LFI escalates to RCE in PHP where the same
  traversal in a Java `FileInputStream` or a Python `open()` stops at
  disclosure. Identify the language at the sink before predicting
  whether read becomes execution.
- **`php://filter` wrappers read source and, chained, generate it.**
  `php://filter/convert.base64-encode/resource=...` returns a PHP file's
  source as base64 (so the include does not execute it); none of this
  needs `allow_url_include`. Chained `convert.iconv` and base64 filters
  (the "filter chains" technique) synthesize arbitrary PHP byte-by-byte
  from a resource that need not even exist — turning any
  `include($user_input)` into RCE with no upload and no remote fetch.
- **The legacy suffix-defeat tricks are version-gated and mostly dead.**
  Null-byte truncation (`%00` cutting a forced extension) was closed in
  PHP 5.3.4, when all file functions began rejecting NUL in paths;
  path-length truncation (padding the path past ~4096 bytes with
  `./` and `/` to drop a suffix) is pre-5.3/5.4 behavior. Both matter
  only when auditing old runtimes — treat them as legacy, not default.
- **Remote inclusion and some wrappers are gated by configuration.**
  Including a remote URL or a `data://` payload requires
  `allow_url_include`, off by default since PHP 5.2; `expect://` needs
  the PECL expect extension installed. These settings decide whether the
  RFI and direct-wrapper-RCE branches exist at all.
- **Canonicalization is OS-specific.** Windows accepts `/` and `\`
  interchangeably, resolves `8.3` short names, honors UNC paths, and
  carries alternate-data-stream syntax; these change which traversal
  string resolves and which suffix survives. Validate paths *after*
  canonicalizing with a platform API, because the platform is what
  ultimately resolves them.

## Where to go next

The full hunting method — sink discovery, read-versus-include
confirmation, the capability ladder from file read into source and
secrets, the LFI-to-RCE escalation branches (filter chains, log and
session poisoning, `/proc` self-inspection, upload-and-include), the
filter-bypass classes, and report-grade remediation — is in
[[lfi-path-traversal-bug-bounty|the lfi/path-traversal methodology]].
