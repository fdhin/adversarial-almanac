---
class: command-injection
kind: overview
audience: offensive-security
family: injection
aliases: [OS command injection, shell injection]
version: 1.0
last-refresh: "2026-11-28"
provenance: "authored to vault conventions 2026-11-28; class model and triage structure from external review (Microsoft Copilot, GPT-6.2 Sol); operational sections operator-authored after the model declined payload content; dual fact-check: reviewer verdict table + agent-side primary-source verification (POSIX.1-2024 §2.2.4, RFC 1035 §2.3.4, GNU Bash manual, Microsoft cmd/PowerShell docs, PortSwigger Web Security Academy); corpus: 157 writeup files (marker-gated; internal coverage ledger)"
---

# Command injection

> The bug that turns your operand into source: the application meant to pass your string to a program as data, and something downstream read it as grammar.

## What it is

Command injection is caller-controlled data crossing into an
operating-system command interpreter's grammar. The application intends
the value to be an operand — a filename, hostname, or output format.
Instead, the interpreter treats part of it as the command itself: what
runs, how commands are connected, or where their output goes. A user who
can select arbitrary executables through a process launcher has crossed a
related command-selection boundary even when no shell is involved; record
that mechanism explicitly rather than calling it shell injection.

The triage question is not "did a process run?" — the application may be
designed to run one. The question is "what did the caller control that
the application meant to keep fixed?"

| What the caller controls | Parser or boundary | Triage label |
|---|---|---|
| The structure of an OS command, interpreted as source | Shell or command processor | OS command injection; name the interpreter if known |
| The executable itself, outside an authorized task mapping | Process launcher | Arbitrary executable selection; do not imply shell parsing |
| Options, switches, or argument boundaries for a fixed program | Argument construction and the program's option parser | Argument injection; describe the induced behavior separately |
| Source in the application's language or expression engine | Language evaluator | Code injection; OS execution downstream is a consequence, not the original boundary |
| An intended, authorized operand with no change in meaning | Typed interface or fixed argument slot | Not injection on this evidence |

These distinctions describe mechanism, not severity. Argument injection
into a fixed utility can still have serious consequences; conversely,
proof that a shell evaluated input does not establish root access,
credential access, or host control. Terminology note: some guidance
folds argument injection into command injection; this vault keeps them
separate so reports do not infer shell evaluation from a change in
utility behavior.

## The anatomy that matters on an engagement

A useful finding identifies the original writer, the transformations,
the interpreter, and the identity at execution:

```
caller-controlled field
  → transport decoding
  → application validation/normalization
  → direct use, storage, or queue serialization
  → worker or wrapper
  → command builder
  → final parser
  → execution identity and observable result
```

**Sink shapes.** Direct shell execution: a process API passes a
constructed string to a shell — the dangerous object is the final
command source, not the variable or API name in isolation. Shell wrapper
behind a structured launcher: the app launches a fixed script with
separate arguments and the script joins values into command text or
forwards a string to another interpreter — the first call can preserve
argument boundaries while the second erases them; review through the
last wrapper. Eval-adjacent builder: code assembles a command in a
template, configuration value, generated job, or environment variable —
construction is not execution; identify the consumer that reads the
value as source. Fixed executable, dynamic operands: removing the shell
closes the shell grammar boundary at that call, but the invoked program
may still interpret a supplied operand as an option or a file selector;
review the utility's argument contract separately.

**Where the command is assembled.** The request handler may only record
the value: image resizing happens in a background worker, a report
template renders in an export service, a backup description
materializes later as a scheduler entry. A normal save response tells
you nothing about how a later consumer interprets the value. For
delayed paths, record two distinct operations — the write (who can
create or modify the field, which object/tenant/job it belongs to) and
the trigger (what causes the consumer to read it, which principal
starts the job, which OS identity executes). A low-privilege writer and
a higher-privilege worker are two different principals; the role
required to plant the input is not necessarily the role required to
trigger it.

**Quoting and encoding boundaries.**

| Boundary | What to establish |
|---|---|
| Unquoted source | Whether the builder inserts a typed value into a fixed interface, or pastes text into source the parser tokenizes |
| Single-quoted source | Which interpreter owns the quotes and whether the builder preserves the literal boundary — POSIX, PowerShell, and cmd.exe rules are not interchangeable |
| Double-quoted source | Which expansion rules still apply — in bash and PowerShell, double quotes do not make source text literal |
| Structured process argument | Whether the next component preserves the boundary or reserializes the value as command/script text; on Windows, batch-file and native-executable boundaries differ |
| URL, JSON, or job encoding | Which component decodes, in what order, and whether canonicalization happens before or after validation |
| Generated script or scheduler entry | Whether the field is stored as data or emitted into source interpreted later |

Review rule: a value can be correctly encoded for HTTP, JSON, or a
filename field and still be unsafe as command source. Validate the
value's meaning after canonicalization, and preserve the data/code
boundary at the final consumer.

## Where you'll meet it

| Custom application surface | Boundary worth examining |
|---|---|
| Connectivity diagnostics, ping, DNS, WHOIS | Host or address enters a utility wrapper; ordinary resolution by the intended utility is not evidence of shell evaluation |
| Image, video, and document conversion | Filename, metadata, format, or dimensions move from upload handling into a renderer or conversion worker |
| PDF generation, print, and export | A report field becomes a renderer argument, an expression, or part of generated job source |
| Archives, compression, and backup | User-visible names, paths, or format choices become operands, destination selectors, or scheduled job parameters |
| Cron and scheduled maintenance | Text stored during configuration is used later to construct scheduler or script source |
| Mail piping and notification handlers | Message metadata, attachment names, or config values passed to an external handler |
| Feature flags and admin tooling | An enum-like field selects a trusted task, or a broad text field reaches a script runner — different designs |
| DevOps tooling called by application code | An application field arrives at a build, deployment, or repository wrapper running under a separate worker identity |

A small maintenance endpoint can be more consequential than a public
converter when it runs with a stronger identity and verifies less about
the original writer; neither architecture alone establishes impact.

**Dispatch to the appropriate vault unit.** A shell-backed wrapper,
process API, or language-specific argument builder continues in the
relevant tech-vault unit for Python, PHP, Node.js, Java, .NET, POSIX
shells, or Windows process launch and PowerShell. Renderer template
expressions go to the server-side template injection class. Object
reconstruction or lifecycle hooks go to the runtime's deserialization
unit. Database query grammar goes to the SQL injection class. A normal
server-side fetch without interpreter control goes to the SSRF class; a
normal file open outside the intended resource boundary goes to the
path traversal / local file inclusion unit.

## Where to go next

Use [[command-injection-bug-bounty]] for the operator kit: confirmation
canaries per channel, the quoting breakout patterns, escalation
primitives, the filter-evasion table, and the report chain that keeps
demonstrated consequences separate from plausible impact.
