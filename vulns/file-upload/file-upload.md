---
class: file-upload
kind: overview
audience: offensive-security
family: file-handling
aliases: [unrestricted file upload, arbitrary file upload, malicious file upload]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (File upload vulnerabilities; accessed 2026-12-02), OWASP File Upload Cheat Sheet and WSTG v4.2 Test Upload of Malicious Files (accessed 2026-12-02), Apache mod_mime / PHP manual per-directory .user.ini and AddHandler semantics (accessed 2026-12-02), MDN X-Content-Type-Options (accessed 2026-12-02); corpus: 68 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# File upload

> The bug that lets you put a file where something else will read it on terms you chose: the application accepted the bytes, but it does not own what the next consumer does with them.

## What it is

A file-upload vulnerability is the application accepting a file whose
later interpretation it does not control. Accepting uploads is not the
bug — a photo field is supposed to take a photo. The finding is the gap
between what the application validated about the file (its name, its
declared type, its contents, its size, where it lands) and what some
later consumer actually does with it: a web server that maps the stored
path to an interpreter, a browser that renders the response, a media
library that parses the bytes, an archive routine that writes entries
to disk. The defining property is not that a file was stored — the
property is the split between control and interpretation: the attacker
supplies the file, and a downstream component spends its own privilege,
its own parser, or its own execution context to act on it.

The triage question is not "did the upload succeed?" — the feature is
built to accept files. The question is "what consumer interprets this
file, and does my control over its name, type, content, or location
change what that consumer does?"

| What the stored file reaches | Consumer / parser | Triage label |
|---|---|---|
| A path the web server maps to a script interpreter | Server handler / MIME mapping | Server-side code execution (web shell) — name the interpreter |
| A response served to a browser from the application's own origin | Browser content handling and MIME sniffing | Stored XSS / client-side execution — consequence depends on serving origin |
| A media, document, or font processor | The library's own format detection and coders | Parser exploit, SSRF, or file read — second-order, consequence not upload |
| An archive extractor that writes entries to disk | Decompression / extraction routine | Write-path traversal (Zip Slip) or decompression DoS |
| A filesystem path chosen from the attacker's filename | Path resolution at save time | File placement / overwrite outside the intended directory |
| Inert storage with no interpreting consumer | — | Not this class on this evidence, or a weaker storage finding |

These distinctions describe mechanism, not severity. A stored web shell
and a stored XSS payload are different consumers failing, and each
carries its own evidence burden. Conversely, proof that a file was
stored establishes neither execution nor rendering: both depend on a
second fact — who reads the file and under what rules — that is a
property of the *deployment*, not of the upload response. "The server
accepted my .php" is not a finding; "a request for the stored path runs
it as PHP" is.

## The anatomy that matters on an engagement

Every upload finding flows through the same chain, and each link is a
place where validation — and the disagreement that defeats it — lives:

```
attacker file (name, declared type, magic bytes, body, size)
  → transport decoding (multipart, URL/percent, charset)
  → application validation (extension, Content-Type, signature, size)
  → naming + storage decision (where it lands, under what name, what perms)
  → the interpreting consumer (server interpreter | browser | parser | extractor)
  → execution identity and observable result
```

Three structural properties drive most findings:

- **The validator and the interpreter are different code with
  different rules.** The application checks the filename or the declared
  Content-Type with ad-hoc logic; a wholly separate component decides
  what the file *is*. The web server decides execution by its handler
  and MIME mapping, not by the app's allowlist. The browser decides
  HTML-ness partly by sniffing, not by the app's intent. An image
  library picks its decoder from the file's magic bytes, not from the
  extension the app checked. Every disagreement between "what the
  validator thought the file was" and "what the consumer treats it as"
  is a bypass — and this seam fails far more often than the validation
  rules themselves.
- **Upload and interpretation are separated in time, and often in
  principal.** The upload is one request that returns `200 OK`; the
  danger happens later — a second request that fetches the stored shell,
  a background worker that processes the image, a different user whose
  browser renders the stored file, an extraction step that runs on a
  schedule. The identity that can *place* a file is frequently not the
  identity that *triggers* its interpretation; record the write and the
  trigger as two distinct facts.
- **The server, not the application, decides whether a stored file
  executes.** Whether `shell.php` runs is a property of the handler
  configuration, the upload directory's execution policy, and
  per-directory overrides — none of it in the application code. An
  identical upload is remote code execution on one deployment and an
  inert blob on another. Capability must be evidenced on the target, not
  inferred from the file you managed to store.

## Where you'll meet it

| Custom application surface | Boundary worth examining |
|---|---|
| Avatar, profile photo, logo, and image galleries | Is the stored image served from the app origin; is the content re-encoded or stored as received? |
| Document and attachment handling (CV upload, ticketing, messaging) | Office/PDF/SVG files reach a parser or render inline to other users |
| Import / restore / "upload a config" features | The uploaded file is a config the server itself reads (`.htaccess`, `.user.ini`, `web.config`) |
| Media conversion, thumbnailing, transcoding | The bytes reach an image/video library whose coder is chosen by magic, not extension |
| Archive upload, backup restore, bulk import | Entry names control write paths during extraction; compressed size hides real size |
| Report / export / template upload | An uploaded template becomes renderer input or generated source |
| Any endpoint advertising `PUT`, WebDAV, or a signed-URL direct-to-storage flow | The write primitive may bypass the app's validation layer entirely |

A small internal "restore settings" endpoint can outweigh a public
avatar field when the file it accepts is one the server parses as its
own configuration, or when the worker that processes it runs with a
stronger identity than the uploader. Neither the surface nor the
file type alone establishes impact.

**Dispatch to the appropriate vault unit.** Once a web shell lands and
executes, onward exploitation (process APIs, language-specific shells)
continues in the technology vault's unit for PHP, ASP.NET, JSP/Java,
or the relevant runtime. A media library reached through an upload is
a parser-exploit surface — the ImageMagick/Ghostscript delegate class
and its hardening live in the tech vault's imagemagick unit; name the
mechanism here, exploit it there. SVG and Office files that reach an
XML parser are an XXE surface — see this vault's xxe class. A filename
that escapes the upload directory is a path-resolution failure — see
the lfi / path-traversal unit. A server-side fetch of a remote upload
URL without interpreter control is SSRF — see the ssrf class. The
stored-XSS consumer is the xss class; this page owns the upload path
that *delivers* the payload, not the script-execution mechanics.

## How real stacks actually behave

Five implementation facts that change how the class tests:

- **Apache `mod_mime` matches handlers on a contained extension, not
  the final one.** With an `AddHandler`/`AddType` mapping for PHP, a
  file whose name merely *contains* `.php` among multiple dotted
  segments (`shell.php.jpg`) can be handed to the PHP handler — the
  classic double-extension execution. The anchored fix is a
  `FilesMatch` on `\.(php[2-6]?|phtml)$`, which only matches the
  trailing extension.
- **A config-file upload can grant execution without an executable
  extension of its own.** On Apache with `mod_php` and per-directory
  overrides enabled, an uploaded `.htaccess` can `AddType`/`SetHandler`
  an arbitrary extension to PHP. On PHP-FPM (CGI/FastCGI SAPI), a
  per-directory `.user.ini` honors `auto_prepend_file`
  (an `INI_PERDIR` directive), prepending an attacker file to every
  script in the directory — subject to a default 300-second cache. IIS
  reads an uploaded `web.config`. The uploaded file is inert itself;
  it reconfigures the consumer.
- **Image and media libraries choose their decoder from file magic,
  not the extension.** A file named `.png` whose magic routes it to a
  different coder is decoded by that coder — the property behind the
  ImageMagick delegate-command class, where a crafted non-image reaches
  a shell-backed coder. Re-encoding an upload (decode then write a fresh
  file, metadata stripped) is the defense precisely because it forces
  the bytes through a known parser and discards everything else.
- **Browsers decide whether a response is HTML partly by sniffing its
  content, not only its declared type.** A file served from the
  application's own origin can be rendered as HTML (and run script) even
  when labeled `text/plain`. `X-Content-Type-Options: nosniff` plus
  `Content-Disposition: attachment`, or serving user files from a
  separate origin, is what severs this — their absence is what makes a
  stored `.svg` or `.html` a same-origin XSS sink.
- **An unmapped extension is commonly served as its own source text.**
  A server with no handler for a stored script frequently returns the
  file as `text/plain` — a source-disclosure outcome, not execution.
  Upload directories are also often configured stricter than the rest
  of the site, so the same file reached via path traversal into a
  different directory may execute where the upload directory would not.
  (Historical note: null-byte extension truncation — `shell.php%00.jpg`
  — was a real primitive against older PHP and C-string filename
  handling; treat it as live only where the stack is demonstrably old.)

## Where to go next

Use [[file-upload-bug-bounty]] for the operator kit: surface and sink
discovery, the confirmation ladder from stored-but-inert to executed,
the capability map for each consumer, the extension- and content-filter
bypass table with the parser disagreement that defeats each defense,
and the report chain that keeps a demonstrated consequence separate
from a stored file that merely could have one.
