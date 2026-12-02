---
class: ssti
kind: overview
audience: offensive-security
family: injection
aliases: [server-side template injection, template injection]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (Server-side template injection, Exploiting SSTI; accessed 2026-12-02), OWASP WSTG Testing for Server-side Template Injection (accessed 2026-12-02), Jinja/Flask documentation (autoescape vs SandboxedEnvironment; accessed 2026-12-02), PayloadsAllTheThings SSTI (engine fingerprints and payloads; accessed 2026-12-02); corpus: 20 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# Server-side template injection

> The bug that turns your string into template source: the application meant to pass your value to the renderer as data, and instead concatenated it into the template the engine compiles and evaluates.

## What it is

Server-side template injection is caller-controlled input crossing from
a template's **data plane** into its **code plane**. A template engine
takes two inputs — a template (source the engine parses, compiles, and
evaluates) and a context (the data bound into that source at render
time). The intended design binds your value as context: the engine
treats `name` as an opaque string and substitutes it. SSTI is the
failure where your value is instead concatenated into the template
*source* — so the engine parses it as template grammar and evaluates
whatever expression it contains. This is the exact structural analog of
SQL injection and command injection: the data/code boundary collapses,
and the one input the designer meant to keep inert becomes instructions.

The finding is that crossing — input evaluated as template source where
it was meant to be bound data. It is NOT the same as several things it
is routinely confused with, each a separate claim:

- **Reflected data rendered safely is not SSTI.** `{{ username }}`
  where `username` is a *context variable* is the engine working as
  designed, even when the value is attacker-controlled. Auto-escaping
  may still matter for XSS, but no template grammar was injected.
- **Confirming the crossing is not confirming RCE.** A probe that
  returns `49` from `{{7*7}}` proves the engine evaluated your
  expression — the data/code crossing. Reaching arbitrary code
  execution from there is a *separate* escalation that the engine's
  expressiveness and any sandbox may block. "SSTI confirmed" and "RCE
  achieved" are two different evidence levels.
- **Client-side template injection is a different class.** Angular,
  Vue, and Handlebars expressions that evaluate in the *browser* (the
  `constructor.constructor` sandbox-escape family) run in the victim's
  local context and land as DOM-based XSS, not server compromise.
  Record where the rendering happens; it changes the whole impact
  story and the vault class.

The operator takeaway: SSTI hands you the server's *language runtime*,
not merely its output. Depending on the engine that ceiling runs from
"I can read a config secret" to "I have a shell as the render worker".
Judge every SSTI by what the reachable object graph was evidenced to
touch, not by the fact that `7*7` came back `49`.

## The anatomy that matters on an engagement

Every SSTI flows through the same chain, and each link decides how far
the crossing travels:

    caller input
        -> concatenated into template source   (the crossing — vs bound as context data)
        -> template compilation                (engine parses input as grammar)
        -> expression evaluation               (sandboxed? logic-less? full language?)
        -> reachable object graph              (globals, self/env, builtins, host types)
        -> native-code / OS boundary           (the escalation ceiling)

Three structural properties drive most findings:

- **Concatenation versus binding is the root.** The vulnerable code
  builds the template string with the user value inside it —
  `render("Hello " + name)`, `render_template_string("Hi " + name)`,
  an email "personalization" that string-joins merge fields into the
  template body. The safe design passes `name` as a bound context
  variable to a fixed template. Everything downstream is a consequence
  of that one decision; the crossing lives at the point the template
  *source* is assembled, not at the render call.
- **The engine's expressiveness sets the ceiling, not the crossing.**
  The same crossing is low or catastrophic depending on what the
  engine's expression language can reach. Logic-ful engines (Jinja2,
  Twig, Freemarker, Velocity, Smarty, ERB, Mako, Tornado, Thymeleaf)
  expose object access, host-language types, or native-code directives
  and trend toward RCE; logic-less engines (Mustache, pure Handlebars)
  constrain expressions to data access and often cap at information
  disclosure. Identify the engine before you price the finding.
- **A sandbox is a second, separate control.** Some engines ship a
  restricted mode (Jinja2's `SandboxedEnvironment`, Twig's sandbox
  extension, Thymeleaf's expression restrictions) that must be opted
  into — the default environments are unsandboxed. Where a sandbox is
  present, escaping it is its own version-gated step: reach is not
  execution until the escape is demonstrated.

## Where you'll meet it

- **Personalized messaging** — email, SMS, and notification templates
  where the user supplies part of the body (display name, signature,
  subject, a "custom message" field) and the product renders it through
  the same engine it uses for its own templates. The most common and
  most-missed home; frequently blind (you never see the rendered mail).
- **Report, invoice, and document builders** — merge-field or
  "liquid-tag" features where users author the template or its fields.
  Export to PDF/print often routes through a logic-ful engine with file
  reach.
- **CMS theme, snippet, and campaign editors** — marketing platforms
  and content systems that let a privileged user edit template source
  directly. The crossing is by design; the finding is who can reach it
  and under what identity it renders.
- **Wiki/markdown and i18n pipelines** — content or localization
  strings passed through a template pass before display; translation
  values and error-message templates are classic unexpected sinks.
- **Preview features** — any "render a preview of this template"
  endpoint. The sink is explicit; the question is whether the preview
  runs the real engine with real context objects.
- **Products whose feature is templating** — these ship SSTI as named
  CVEs with version gates (Freemarker in document/report add-ons, Twig
  in PHP CMSes, Velocity and OGNL in Java application servers, Spring
  view-name/Thymeleaf injection). Fingerprint the product and grep its
  advisory history before testing generically — the known-CVE path is
  faster and already report-grade.

## Framework-mind facts (how real engines behave)

- **Auto-escaping is an XSS control, not an SSTI control.** Escaping
  acts on the *output* of evaluation; it never stops the engine from
  *parsing* attacker input as template source. A fully auto-escaping
  Flask app still evaluates `{{7*7}}` if the value reached
  `render_template_string` as source. Escaping and sandboxing solve
  different problems.
- **The `{{7*'7'}}` divergence is a real fingerprint.** Jinja2 returns
  `7777777` (Python repeats the string); Twig returns `49` (PHP coerces
  to int). One probe splits the two most common double-brace engines
  because their *host languages* differ, not their template syntax.
- **Framework globals are the fast path to native code.** Flask exposes
  `request`, `config`, `cycler`, `lipsum`, and `joiner` in the Jinja
  context; Twig exposes `_self`; Java EL exposes the `T(...)` type
  accessor; Velocity exposes tool objects. "Thirty seconds of
  documentation" often reaches the object graph without any
  subclass-walking.
- **Default environments are unsandboxed.** A bare Jinja2 `Environment`
  and the default Twig setup evaluate the full expression language;
  the sandboxed variants are opt-in and separately configured. Do not
  assume a sandbox is present because the engine ships one.
- **Sandboxes have documented, version-gated escapes.** A present
  sandbox narrows but does not close the surface — Twig and Thymeleaf
  sandbox bypasses are published against specific version ranges, and
  each escape is its own research-grade sub-finding with a fix boundary.

## Where to go next

The full hunting method — surface discovery, confirming the data/code
crossing (including blind), engine fingerprinting, capability mapping,
sandbox-escape and filter-bypass classes, and the report chain that
keeps "crossing confirmed" separate from "RCE demonstrated" — is in
[[ssti-bug-bounty|ssti methodology]].
