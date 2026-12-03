# If you are asked to work on the ledger

Part of the `vpay-payments` skill: read [SKILL.md](../SKILL.md) first. It continues [ledger.md](ledger.md).

## If you are asked to work on the ledger

~~This section listed the pieces of persistence that did not exist.~~ **Most of
them landed on 2026-09-15 (RFC-0003 § 4).** What is left, so you can scope
honestly:

- **A runner for invariants 2, 3 and 4.** This is the big one. It is what
  `docs/flows/ledger.md` says is _intended_ to happen nightly (it claimed
  outright that it did until 2026-09-16), and nothing schedules it. Invariant 2's read exists; 3 and 4 have none.
- **A caller for the refund posting.** It is written and unreachable, and the
  blocker is not the ledger: it is that nothing settles a `pending` refund
  (RFC-0003 open question 8), which needs a refund poll ladder and therefore a
  refund status read on the provider port. That is work, not a doc comment.
- **A route for `merchant_payable_balance`**, if `GET /v1/balance` is the task
  — with the caller scoped to the merchant it asks about, and a decision about
  currency, since the read answers one at a time.
- **A second, independent guard for invariant 4**, if that is wanted. The
  minted `lt_…` id is not one; the guard today is `apply_succeeded`'s
  compare-and-swap, and anything stronger needs a schema change that is a
  maintainer's decision.
- **Invariant 1 in the database**, if you want belt and braces: a deferred
  constraint trigger **with a test that proves it rejects an unbalanced
  insert**.

What you must **not** do: add a `pub` posting method (one existed briefly and
was removed for good reason), post outside the settlement transaction that
makes the posting true, or move an invariant's row to ✅ because the code that
would satisfy it exists. A posting written by nothing is not an invariant held.

Then the ledger row in `docs/status/backend.md` and `docs/flows/ledger.md`'s
Status section, in the same commit.
