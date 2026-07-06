# Own-odds pricing: from moneylines to fair Yes/No prices

*An engineering deep-dive from the Apollo Markets backend. The implementation is
private; this doc explains how Apollo prices its sports markets — its own prices,
derived from licensed data, rather than prices copied from any prediction market.*

## The principle: copy the question, never the price

A prediction-market platform needs two things per market: the *question* ("Will
the home team win?") and a *price* (the probability the market currently
believes). Questions are facts — an event exists, it has two sides. Prices are
someone's data product.

Apollo's sports markets take the question structure from a **licensed sportsbook
odds feed** and generate their **own price** from that feed's consensus line, then
settle on the real-world outcome. Nothing is scraped or mirrored from any
prediction market.

## The pricing pipeline

```
sportsbook moneyline (e.g. −376 / +258)     ← real, moves when the real line moves
  → implied probability                      convert American odds to probability
  → devig                                    remove the bookmaker's margin
  → fair probability                         both sides now sum to exactly 100%
  → fair ¢ price ± a small spread            the tradeable Yes/No book
  → the money engine takes over              fills, marks, risk, settlement — unchanged
```

Two properties of the output matter:

- **Prices only move when the real line moves.** There is no simulated price
  motion, no random walk, no synthetic volatility. During a live game the
  sportsbook consensus shifts as the game unfolds, and Apollo's price tracks it.
  A trader's edge (or lack of it) is measured against *reality*, which is the
  entire point of an evaluation.
- **The spread is real market structure, not friction theater.** A small fixed
  spread around the fair price is how actual exchanges work; it is simultaneously
  the house edge and the defense against latency arbitrage between the feed's
  update cadence and the trader's click.

## The subtle bug: consensus must be averaged in probability space

The feed returns odds from multiple bookmakers, and a consensus is more robust
than any single book. The trap: **averaging American odds directly is wrong**, and
wrong in the worst way — it looks fine on most inputs and produces garbage
exactly when books disagree.

American odds are a *piecewise* encoding: a near-even game sits around −110/−110,
but the encoding jumps discontinuously around ±100. Averaging raw values like
−300 and +250 mixes two different scales and can turn "a close game the books
disagree about" into a lopsided 5/95 price. The fix is to convert **each book's
line to implied probability first, devig, and average in probability space** —
where the mean of {48%, 52%} is the intuitive 50%. A dedicated regression test
pins this: a near-even game across disagreeing books must price ~50/50, never
5/95.

The general lesson: **before averaging anything, ask what space the quantity is
linear in.** Odds formats are UI conventions; probability is the underlying
linear space.

## Settlement is decoupled from pricing

A finished game presents a nasty edge: once it ends, it *drops off the odds feed*
(there is nothing left to bet on). If settlement depended on the odds response, a
position could freeze forever at a stale mark. Apollo settles from the feed's
separate **scores endpoint** — completion status and final score — merged with the
odds data, so a market whose game has vanished from the odds feed still settles
correctly. Different questions ("what's the price?" vs "what happened?") get
different sources, even when one API offers both.

## Testing a pricing engine

- **Devig math** — unit tests over the conversion core: American/decimal odds →
  implied probability → vig removal → cents, including the sign-flip and
  boundary cases around even money.
- **Game-arc stress tests** — a full simulated game arc: lead changes, blowout
  clamping, flat fills at any size, round-trip cost equal to the spread, and
  settlement in the right direction at the end.
- **Consensus regression** — the probability-space averaging property above.
- **Vanished-game settlement** — a finished game absent from the odds feed but
  present in scores must still settle.

## Why this design (in one paragraph)

Deriving prices from a licensed odds feed keeps the platform's data provenance
clean: facts about events are free to use, the pricing input comes from a
licensed feed, and the resulting number is Apollo's own work product. It also makes the
product *better*, not just cleaner — an evaluation firm's promise is "prove your
edge against reality," and reality is exactly what a devigged consensus of real
books, moving only when real lines move, delivers.
