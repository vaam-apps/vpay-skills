# Boundaries

Part of the `vpay-conventions` skill: read [SKILL.md](../SKILL.md) first. It continues [errors.md](errors.md).

## Boundaries

**HTTP.** Handlers return `Result<_, ApiError>` and use `?`. They never
construct an envelope, choose a status, or format a message for a merchant.
The two envelope renderers are `pub(crate)` to `vpay-api`, so a handler
_cannot_ build one by hand — one renderer is structural here, not a
convention. The full `Display` + source chain goes to the log; only
`public_message()` goes to the merchant.

**Worker.** Jobs return `Result<_, JobError>`; the loop calls `decision()` and
logs at `severity()`. The loop does not inspect variants. Two **handlers**
do, and they are the only composites that re-classify a leaf.
`rail_did_not_answer` escalates a rail error past the 24-hour horizon. Since
2026-10-23, it and `resubmit_charge` also escalate a `NeedsReconciliation` at
any age. Both branch on the _variant_, never on its text or code.

**Binaries.** `main` returns `ExitCode` and wraps an
`async fn run() -> anyhow::Result<()>` in which every fallible startup step
gets `.context("what we were doing")`. On `Err`, `main` prints the full chain
to **stderr** with `eprintln!("vpay-server: {error:#}")` — `tracing` may not
be initialised yet when configuration fails — then finds the first
classifiable leaf and exits with `category().exit_code()`, falling back to
`Internal`/`1`.

~~…finds the first classifiable leaf with `find_in_chain::<ConfigError>`
first, then `DbError`…~~ **Corrected 2026-09-23:** `exit_code_for` in
`backends/apps/vpay-server/src/main.rs` tries **four** leaves, in this order:
`StartupError` (a flag or knob the binary was not given, defined in the binary
itself), `ConfigError`, `SigningKeyError`, then `DbError` — last, because a
config naming a dead database is still a config problem. It has had that shape
since Step 1 (2026-09-02); the two-type version was copied from
`docs/flows/errors.md` § Boundaries, which said it until vaam-apps/vpay#255 —
~~which still says it as of vpay `b747e5d5`~~ _(corrected 2026-09-29: vaam-apps/vpay#255
rewrote that paragraph to name the same four leaves, in this order, and says
"this said `find_in_chain::<ConfigError>` first, then `DbError`" until
2026-09-23; the function itself is unchanged at vpay `a33aac61`)_.
Trust the function, and add a new startup leaf **there**: `find_in_chain` is
typed, so anything it does not name falls through to exit `1`.

## How to add an error

1. Add the variant to the crate's existing enum, or a new `thiserror` enum if
   it is a new concern. Keep `#[source]` on wrapped errors.
2. Classify it: extend the crate's `impl Classify`. If the category's defaults
   are wrong for it, override `code`/`retry`/`severity`/`public_message`
   **with a comment saying why**.
3. If a composite must carry it, add a `#[from]` variant there and delegate in
   **every** method that discriminates on `self`.
4. `just verify`.
5. Test the classification **if it overrides a default** — the override is the
   decision worth pinning.

Two properties to preserve when you add a variant that carries a payload: a
foreign object and a missing object must stay byte-identical
(`a_foreign_object_and_a_missing_object_are_byte_identical`), and an
idempotency key is never echoed past an 8-character hint, in the log only
(`an_idempotency_key_is_never_echoed_past_its_hint`).

## One decision left open

`Category::Idempotency` carries both `idempotency_key_in_use` (a key replayed
with a different body) and `idempotency_key_in_flight` (a key whose first
request has not finished). Both are `400`/`idempotency_error` because the
status comes from the category — **Stripe answers `409` for the second**, which
this policy table cannot express without splitting the category. That is an
ADR-level change and is deliberately left as a maintainer decision;
`ApiError::IdempotencyKeyInFlight`'s doc comment records it. Do not "fix" it in
passing.
