# 14. verify-privacy-inventory

Part of the `vpay-tooling` skill: read [SKILL.md](../SKILL.md) first. It continues [gates.md](gates.md).

## 14. `verify-privacy-inventory`

_The fourteenth gate, from [#187](https://github.com/vaam-apps/vpay/pull/187)
(issue #144, ADR-0020, RFC-0002). Written on its branch as the thirteenth and
renumbered when `verify-versions` landed first. Merged as `0799a8d2`, with the
review's parser hardening (`c4c542f3`) in it._

**Refuses, completely** — this is the whole list:

- a column any `backends/migrations` file creates that **no element in
  `schemas/privacy-inventory.yaml` classifies**;
- an inventory `column` copy naming a table/column **no migration creates**
  (stale or misspelled);
- an element whose `subject`, `purpose`, `tenant_boundary`, `retention`,
  `owner` or `control` is **empty**. Those are the six string fields of
  ADR-0020 §1's eight; `necessary` is a boolean and `recipients` a list, so
  "present" is all either can be;
- a `control` outside `{redact, none, forbid}` or a `subject` outside
  `{payer, staff, merchant, none, system}` — a typo like `redcat` would
  otherwise classify a column as protected when it is not;
- a copy whose `kind` is not `column`, a `column` copy missing its table or
  column, or a file whose `version` is not `1`;
- a **registered** non-database surface with a duplicate id, an id colliding
  with an element name, or an empty `surface`/`description`. (It cannot refuse
  an _unregistered_ one — nothing derives that list. The count of surfaces
  "not yet statically enumerable" is printed, not enforced.)
- **a `debug_protections`-registered type that derives `Debug`** — the
  hand-written redacting `Debug` boundary (RFC-0002 PR 3, issue #147,
  landed 2026-10-09 in #273, which carried #268): a `#[derive(Debug)]` on a struct holding a payer identifier,
  rail failure text, rendered API body or credential prints all of it into
  every log line a `{:?}` reaches;
- **a `debug_protections` entry naming a type no longer declared in its
  file**, or naming an element not in the inventory — the same both-directions
  rule as the columns, applied to the registration list;
- **a migration whose DDL the parser cannot read** — by name, see below.

**Implements:** `cargo xtask verify-privacy-inventory`, `verify_privacy_inventory`
in `.xtask/src/main.rs`.

**It parses the migrations themselves,** and that is the decision to remember.
`schemas/vpay.cstack` is a _projection_ — it deliberately models less than the
whole database — so the schema file is not the authoritative surface and a
manifest would be a second artifact that can itself drift. The parser is
string-aware and models `CREATE TABLE`, `ALTER TABLE … ADD/DROP/RENAME COLUMN`
and `DROP TABLE`, so the derived set is the **final** schema, not the union of
every column ever written.

> **DDL the parser cannot read is refused BY NAME, not skipped** (hardened
> `c4c542f3`, 2026-09-18). `AS SELECT`, `PARTITION OF`, `INHERITS` and a
> `CREATE TABLE` with no column list each fail naming the file and the table;
> a `(LIKE other)` body fails with its own message (it parses, but yields no
> columns, and "a table with no columns is one the inventory can never be
> asked about"); and `ALTER TABLE … RENAME TO` fails too, because every column
> would stay filed under the old name and the inventory would have to keep
> naming a table that no longer exists in order to pass.
>
> **Why a refusal and not a skip:** an unreadable table derives as nothing, and
> then _both_ directions agree about a table neither can see — direction A
> cannot report columns it never derived, and direction B has no stale row
> because an honest author classified none. **A green gate over an
> unclassified table is the one thing this gate exists to make impossible**,
> and that is also the limit of the both-directions property in general: the
> two directions share one oracle, so when the oracle is silent they agree.

> **The keyword match was one literal space, and every way it was wrong failed
> OPEN.** Until `c4c542f3` the parser did `stmt.to_uppercase().find("CREATE
TABLE")`. Measured, each against that parser: `CREATE  TABLE` (two spaces),
> `CREATE\tTABLE`, or a `CREATE` left at the end of a wrapped line **matched
> nothing at all** — the whole table, every column, invisible to both
> directions; `ALTER  TABLE t ADD COLUMN email` silently lost `email`, and
> `DROP  TABLE t` silently left `t` standing, reopening the exact defect
> `drop_table_targets` had been added to close. There was **no word boundary**
> (`RECREATE TABLE` contains `CREATE TABLE`) and **no string-literal
> awareness** — and these migrations' `COMMENT ON` bodies are essays _about
> migrations_, so one containing the words `DROP TABLE customers` would have
> removed the real table from the derived set. The only thing keeping the old
> spelling correct was that all 48 migrations happen to be typed with exactly
> one space, and nothing in this repository reformats SQL. `kw_end` now matches
> whitespace-tolerantly, at a word boundary, outside string literals — and on
> the original bytes rather than an uppercased copy, because `to_uppercase` is
> not length-preserving (`'ﬁ'` is three bytes, `"FI"` is two) and offsets from
> the copy were indexing the original.

**Schema qualification is dropped**: `authkestra.oauth_*` is filed under its
bare name, which is the spelling the inventory uses. Two tables of the same
bare name in different schemas would merge into one entry, and a column of
either would satisfy a classification written for the other. No such pair
exists (31 created tables, 31 distinct bare names, as of 2026-09-18).

**How you trip it:** adding a migration with a new column and not adding the
`kind: column` copy to an element in `schemas/privacy-inventory.yaml`. Dropping
a column and leaving its copy behind trips the other direction — and dropping a
**table** without deleting its rows is the same failure with more rows; that is
a real hole this gate's own review found, on migration 0009's
`merchant_api_keys`. **Since 2026-10-09 (#273, RFC-0002 PR 3):** adding a
row/wire/port type that holds a payer identifier, rail failure text, a rendered
API body or a credential and leaving `#[derive(Debug)]` on it — the
`debug_protections` row for that type then fails the build until it gets a
hand-written redacting `Debug` and a canary. A `debug_protections` entry for a
type that no longer exists fails too, so the list cannot rot.

**The file's shape**, so you can add a row without opening it: `version: 1`,
then `elements:` keyed by a stable element name, each carrying the eight
classification fields, then `copies:` — a list of
`{kind: column, table: …, column: …}`. Then `non_db_surfaces:`, a list of
registered disclosure surfaces (**10 as of 2026-09-18, 6 of them
`enumerable: false`**, which the gate counts and prints but does not enforce).
Then `debug_protections:` (**since 2026-10-09, #273**), a list of
`{type, file, elements}` where `type` must exist in `file` and must **not**
derive `Debug` — `elements` names the inventory elements the type's hand-written
`Debug` redacts, each checked to exist. **24 entries as of 2026-10-09** (17 when #268 opened on 2026-10-01; the maintainer's review added seven, among them `RedirectToUrl`/`NextAction`, whose URL carries Orange's `pay_token`), across
`vpay-db`, `vpay-api` and `vpay-provider` (the swept types all compose the
`vpay_core::privacy` wrappers). The published prose companion is
`docs/reference/personal-data-inventory.md`.
The gate's own behaviour is pinned by **33 mutation cases as of 2026-10-09**
(26 as of 2026-09-18; five more from `debug_protections` in #268 and two in its
review) in `mod privacy_inventory_tests`, inside `cargo test -p xtask`'s 315.
A derive is matched on its **last path segment**, so `#[derive(std::fmt::Debug)]`
and `core::fmt::Debug` are refused like a bare `Debug` (they slipped through
until the review). What the gate cannot do is notice a type nobody
registered: a **new** type holding one of these values is caught by review,
not by `verify-privacy-inventory`, so add its row in the same change.
