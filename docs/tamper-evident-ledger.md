# The tamper-evident ledger

*An engineering deep-dive from the Apollo Markets backend. The implementation is
private; this doc explains the design and the two problems that make it
interesting: what "tamper-evident" adds over "immutable", and the concurrency trap
that silently kills naive hash chains.*

## Immutable is a claim. Tamper-evident is evidence.

Apollo's books are a classic **double-entry ledger**: every money event (an
evaluation fee, a fill, a settlement, a payout) writes a balanced transaction —
debits equal credits across accounts like *trader balances*, *fee revenue*, and
*payout liability*. A reconciliation invariant continuously proves the arithmetic
is consistent: assets and liabilities always net to zero drift.

The ledger is also **immutable**: database triggers block `UPDATE`, `DELETE`, and
`TRUNCATE` on ledger rows. Append-only, enforced at the lowest layer the
application controls.

But immutability is a *claim about the present configuration*. A sufficiently
privileged actor — a DB superuser, a compromised admin credential — can disable a
trigger, rewrite a row, and re-enable it. Nothing would look wrong afterwards.
**Tamper-evidence** is the next step up: make any after-the-fact edit to history
*detectable*, not just blocked. For an auditor, "we prevent edits" is an
assertion; "here is a hash chain you can independently recompute, and it proves
the books were never altered" is evidence.

## The mechanism: a hash chain in a sidecar table

Each ledger entry gets sealed by a hash that commits to (a) the entry's content
and (b) the hash of the previous seal:

```
entry_hash(n) = sha256( entry_hash(n-1) || canonical(entry n) )
```

`canonical(entry)` is a deterministic, version-tagged byte encoding of the
tamper-relevant fields — amounts, accounts, references, and the creation
timestamp (which the immutability triggers freeze at insert, so including it
makes *backdating a payout* detectable at zero false-positive cost).

Change any historical field and that entry's hash breaks — along with every hash
after it. Delete or insert a row and the chain breaks at that point. Verification
is a pure read: walk the chain in order, recompute every hash, report the first
broken link or "intact".

**The seals live in a separate insert-only sidecar table, not as columns on the
ledger itself.** This isn't cosmetic. The first draft put `prev_hash`/`entry_hash`
columns directly on the ledger — and was broken by the system's own guarantees:
filling those columns after insert is an `UPDATE`, and the immutability trigger
*correctly rejects it*. The sidecar resolves the conflict cleanly: the money table
is never touched, gains zero columns, and keeps its unconditional no-mutation
guarantee. The lesson generalizes: **when a new feature needs to write to a table
your own invariants protect, the answer is a new table, not a weaker invariant.**

## The concurrency trap that kills naive designs

A hash chain needs a **total order**, and each seal needs the *previous* seal's
hash. That's a serialization point in a system where money RPCs commit
concurrently. Two designs fail here, one of them subtly:

**Failure 1 — chain inside the write path.** Have each money transaction read the
"latest" hash and chain off it. Under concurrency, two transactions read the same
latest seal, both chain off it, and the chain forks — a *false* tamper signal.
Fixing that with a global lock serializes every money write in the system. Wrong
both ways.

**Failure 2 — the subtle one: chain over the sequence ID.** Seal asynchronously
(good), ordered by the ledger's auto-increment ID, sealing the contiguous prefix
and waiting whenever the next ID hasn't shown up yet. This looks correct and
**stalls forever in production**. Postgres sequence values are
*non-transactional*: a transaction that rolls back permanently burns the IDs it
consumed. Rollbacks are routine in a trading engine — a compare-and-set fill
rejected under contention, any constraint abort. The first burned ID leaves a
permanent hole; the sealer waits at the gap for a row that will never arrive, and
every valid entry after it stays unsealed. The chain dies at the first rollback.

**The fix: the chain gets its own ordering.** An asynchronous sealer (a tick in
the worker, off the money hot path) picks up committed-but-unsealed entries and
assigns each a **sealer-issued, gap-free sequence** — and the hash chain is
defined over *that* sequence, not the raw ledger ID. Holes in the ID stream become
irrelevant: the chain is a total order over content the sealer actually observed
committed. A uniqueness constraint on the sealed-entry reference is the backstop
against double-sealing, and a small bounded wait keeps seal order approximately
insert order without ever blocking forever on a dead ID.

The general lesson: **never build an ordering guarantee on top of a sequence that
can burn values.** Auto-increment IDs order *attempts*; audit chains need to order
*commits*. Those are different things, and the difference only shows up under
concurrent load with rollbacks — i.e., in production.

## Anchoring trust outside the database

A hash chain alone has a residual weakness: an attacker powerful enough to rewrite
a row can also recompute every hash after it. The chain proves *internal
consistency*, not *external truth*. The anchor is a **periodically signed
checkpoint**: at intervals, sign a tuple of (position, chain hash) with a key the
database does not hold. A third party then verifies the signature and recomputes
the chain up to the checkpoint — trusting the key, not the database.

## Verifying the verifier

The test suite doesn't just assert the chain verifies after random money activity
— it includes a negative test that *forcibly mutates a sealed row with the
protection triggers disabled* and asserts the verifier catches it at exactly the
right entry. A tamper detector that has never seen a tamper is itself an untested
claim.
