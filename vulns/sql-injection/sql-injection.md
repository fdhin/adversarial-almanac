---
class: sql-injection
kind: overview
audience: offensive-security
family: injection
aliases: [SQLi, SQL injection]
version: 1.0
last-refresh: "2026-12-02"
provenance: "upstream: PortSwigger Web Security Academy (SQL injection, Blind SQL injection, UNION attacks, Examining the database, SQL injection cheat sheet; accessed 2026-12-02), sqlmap usage documentation (technique codes, enumeration flags; accessed 2026-12-02); corpus: 54 writeup files (marker-gated; internal coverage ledger); rewritten, not imported"
---

# SQL injection

> The bug that turns your operand into grammar: the application meant to pass your string to the database as a value, and the query parser read part of it as structure.

## What it is

SQL injection is caller-controlled data crossing into the grammar of a
SQL statement. The application intends the value to be an operand — a
filter value, an identifier to look up, a sort key, a row to insert.
Instead, the database parser reads part of it as the query itself: what
is selected, which rows match, which statements run, or where the
results go. The finding is the data-to-code boundary failure inside the
query parser — the caller changed the *structure or meaning* of the
statement, not merely the data it operated on.

The triage question is not "did the query return rows the user wanted?"
— an application is designed to return rows. A search that returns more
products because the business logic is permissive is a logic bug, not
this class. The question is "what did the caller control that the
application meant to keep fixed as query structure?"

| What the caller controls | Parser or boundary | Triage label |
|---|---|---|
| The structure of a SQL statement, read as query grammar | The DBMS SQL parser | SQL injection; name the DBMS and driver if known |
| A value placed in a bound/parameterized slot that still widened the result set | Application logic, not the parser | Logic / authorization flaw — not SQLi on this evidence |
| An identifier (table, column, `ORDER BY` key, sort direction) concatenated where binding is impossible | The SQL parser, identifier position | SQL injection in an identifier context; allowlisting is the only fix |
| Operators or fields in a document-database query object | A NoSQL query engine | NoSQL injection — different grammar; dispatch to that unit |
| An ORM method or filter string compiled to SQL | The ORM query builder | Injection only where the builder emits caller text as a raw SQL fragment |

These distinctions describe mechanism, not severity. An identifier-context
injection confined to `ORDER BY` can still leak a whole table through a
boolean oracle; conversely, proof that a quote broke a query does not
establish data exfiltration, write access, or server compromise — each
is a separate claim to evidence. Consequences (reading other users'
data, modifying rows, reaching the host) follow from the parser failure
and are reported as their own evidenced steps, never assumed from the
breakout alone.

## The anatomy that matters on an engagement

A useful finding identifies the original writer, the transformations,
the quoting context, the DBMS, and the channel that carries the answer
back:

```
caller-controlled field
  → transport decoding        (URL, JSON, XML, multipart, header)
  → application validation / normalization
  → query construction        (concatenation | interpolation | ORM fragment)
  → driver                    (single statement | multi-statement policy)
  → DBMS parser               (dialect: comments, concat, time, stacking)
  → execution privilege + result channel
                              (reflected | boolean | error | time | OAST | discarded)
```

Four structural properties drive most of the work:

- **The quoting context decides the breakout, and it is knowable
  before any payload.** A value spliced inside `'...'` needs a `'` to
  escape the literal; a numeric operand spliced unquoted needs no quote
  at all; an identifier position (`ORDER BY <input>`) cannot be a bound
  parameter by construction, so concatenation there is the norm, not the
  exception. Classify the context first — it tells you what a confirming
  probe must contain.
- **The result channel is independent of the injection.** Whether the
  query's output is reflected in the page, leaks through a boolean
  difference, surfaces in a database error, shows only as a time delay,
  or escapes only over DNS has nothing to do with *where* the input
  enters. A reflected parameter can be fully blind; a stored profile
  field can drive a visible UNION. Observability describes what crosses
  back, not how the injection was reached.
- **The dialect decides the toolset.** Comment token, string
  concatenation operator, version query, conditional syntax, time-delay
  function, and out-of-band primitive all differ across Oracle,
  Microsoft SQL Server, PostgreSQL, and MySQL. The same logical attack
  is written five different ways; fingerprinting the DBMS is the step
  that unlocks every subsequent one.
- **The driver decides whether a second statement runs at all.**
  Stacked queries (`; DROP TABLE ...`) are not a property of SQL — they
  are a property of the database driver's multi-statement policy. Some
  stacks execute a trailing statement; others silently run only the
  first. The breakout being real does not mean your `;`-separated
  payload executed.

## Where you'll meet it

| Custom application surface | Boundary worth examining |
|---|---|
| Search, filter, and faceting | Free-text and numeric filters concatenated into a `WHERE` clause; `LIKE` patterns built from input |
| Sort and pagination | `ORDER BY <column>` / `ASC`/`DESC` and `LIMIT`/`OFFSET` — identifier and numeric contexts binding cannot cover |
| Authentication and account lookup | Login queries, password-reset token lookups, "remember me" and tracking cookies used as query keys |
| Reporting and export with dynamic filters | User-chosen columns, groupings, and date ranges assembled into generated SQL |
| REST/GraphQL filters compiled to SQL | API filter objects or query strings translated into `WHERE` fragments by hand-rolled builders |
| Admin and bulk operations | Dynamic `UPDATE`/`DELETE` where input reaches the `SET` values or the `WHERE` clause — accidental data loss risk |
| Second-order / stored paths | A username, profile field, or imported record stored safely, then concatenated into a later query that trusts it |
| Logging and analytics ingestion | Header or referrer values written to a table and re-queried by a downstream job |

A small internal reporting endpoint can be more consequential than a
public search box when it runs as a higher-privilege database principal
and assembles more of the query from input; neither surface alone
establishes impact.

## Five implementation facts that change testing

1. **Parameterized queries bind values, not identifiers.** Prepared
   statements cover `WHERE` values and `INSERT`/`UPDATE` values, but
   *cannot* parameterize a table name, column name, or `ORDER BY` key.
   Those positions are where correctly-written applications still
   concatenate — test sort, grouping, and dynamic-column features even
   when value parameters are clearly bound.
2. **Stacked queries are driver-gated.** Microsoft SQL Server and
   PostgreSQL stacks commonly execute a second statement in one call;
   most MySQL PHP paths (`mysqli_query`, classic `mysql_*`) run only the
   first statement, with batched execution reaching the database only
   through `mysqli_multi_query`; Oracle does not stack outside a PL/SQL
   block. A `;`-separated payload that "fails" may simply have hit a
   non-stacking driver.
3. **Comment tokens are dialect-specific.** MySQL's `--` comment
   requires a trailing space or newline (`-- `) and also accepts `#`;
   Oracle, SQL Server, and PostgreSQL accept `--` and (except Oracle)
   `/* */`. A payload that works on one engine's comment can leave a
   dangling clause on another.
4. **ORMs are not immunity.** Raw-fragment escape hatches (`.extra()`,
   `.raw()`, string-built `order_by`, hand-assembled `IN (...)` lists,
   `LIKE` pattern concatenation) emit caller text as SQL. The presence
   of an ORM narrows where to look; it does not close the class.
5. **Error suppression is not the absence of injection.** Many
   applications catch and hide database errors. Boolean-differential,
   time-based, and out-of-band channels extract data with no error and
   no reflected output at all; a verbose error is a convenience, never a
   prerequisite for a finding.

## Where to go next

The full hunting method — surface discovery, context classification,
the confirmation channel ladder, DBMS fingerprinting, UNION and blind
extraction, stacked-query and out-of-band escalation, the filter-bypass
classes, and report-grade remediation — is in
[[sql-injection-bug-bounty|sql-injection methodology]].
