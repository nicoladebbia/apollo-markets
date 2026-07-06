<div align="center">

<img src="docs/assets/logo.svg" alt="Apollo Markets logo" width="88" />

# Apollo Markets

**The funded-trader firm for prediction markets.**

Pass a simulated evaluation on real, live event markets — sports, politics, crypto,
economics, weather — then trade the firm's capital and keep up to **80%** of the
profit. The Topstep / FTMO evaluation model, rebuilt for binary event contracts.

<br/>

[![Live site](https://img.shields.io/badge/LIVE-apollomarket.co-2563eb?style=for-the-badge&logo=googlechrome&logoColor=white)](https://apollomarket.co)
[![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/9D4NJ8VAP)

![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-087EA4?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?logo=railway&logoColor=white)
![Tests](https://img.shields.io/badge/tests-550%2B_cases-brightgreen)
![Source](https://img.shields.io/badge/source-private-lightgrey)

[**Website**](https://apollomarket.co) · [**How it works**](https://apollomarket.co/how-it-works) · [**Pricing**](https://apollomarket.co/pricing) · [**FAQ**](https://apollomarket.co/faq) · [**Engineering deep-dives**](#going-deeper)

<br/>

<a href="https://apollomarket.co">
  <img src="docs/assets/hero.jpg" alt="Apollo Markets — Predict the future, get funded to do it." width="900" />
</a>

</div>

---

> **About this repository.** This is the public face of a private production
> codebase. The full source (web app, trading engine, database migrations, test
> suites) is closed; this repo documents the product, its architecture, and the
> engineering problems behind it. The product itself is live at
> [apollomarket.co](https://apollomarket.co).

## What is Apollo Markets?

Apollo Markets sells **evaluations**: a trader pays a one-time fee, gets a simulated
account funded with virtual capital, and trades live prediction markets under a
server-enforced rules engine — drawdown limits, daily-loss limits, profit targets,
consistency rules. Pass the evaluation and the account converts to a **funded**
(still fully simulated) account with a real profit split.

> **No real orders ever touch an exchange.** The platform consumes live market
> data, and every fill, position, and P&L number is simulated against it
> server-side. What's real is the rules engine — and it is *never* allowed to be
> wrong about money.

## Product tour

**Thousands of live markets** — from the Super Bowl to the Fed, priced from real
odds and tradeable Yes/No with simulated capital:

<img src="docs/assets/markets-live.png" alt="Live markets grid — sports, economics, crypto, World Cup, commodities" width="900" />

**A funded account** with equity tracking, win rate, and payout progress:

<img src="docs/assets/account-card.png" alt="Funded account card — equity, win rate, best day, payout progress" width="900" />

**Evaluations** are a one-time fee — no subscription; reset and retry on a breach:

<img src="docs/assets/pricing.png" alt="Pricing — choose your evaluation" width="900" />

## How it works

| Step | What happens |
|------|--------------|
| **1 · Evaluate** | Buy an evaluation and trade its simulated balance on live markets. |
| **2 · Pass** | Hit the profit target without breaching drawdown / daily-loss / consistency rules — all enforced server-side, in real time. |
| **3 · Get funded** | The account flips to funded automatically. Trade the firm's (simulated) capital and keep up to **80%** of the upside. |

## The engineering

The hard part of a prop firm isn't the UI — it's a **money state machine that must
never be wrong under concurrency**. The design choices here are the ones that are
easy to get subtly wrong:

- **Depth-aware fills, not phantom liquidity.** Orders on order-book markets execute
  by walking the book level-by-level, so a large order eats through depth and gets a
  worse average price. Size costs money — that *is* the slippage model. No fills at
  a magic top-of-book price.
- **The worker is the only writer.** The web app is stateless (auth, reads, order
  *intents*). A single long-running worker is the sole component that writes
  fills / positions / equity / breaches. Postgres is the message bus; Supabase
  Realtime pushes updates back to the browser.
- **Exactly-once breach.** The risk loop runs on a fixed cadence *and* after every
  fill, so a breach can be detected twice. The guarantee comes from committing it
  via an atomic compare-and-set update — only the first writer flips the row, so a
  second detection is a no-op. No double-breach, no double-liquidate.
- **Append-only fills + a double-entry, tamper-evident ledger.** Fills are the
  immutable source of truth for balances; a double-entry ledger (company cash,
  eval-fee revenue, payout liability) keeps the books balanced like a real firm,
  and a hash chain makes history tamper-evident — see the
  [ledger deep-dive](docs/tamper-evident-ledger.md).
- **Own prices, not copied prices.** Sports markets are priced by devigging a
  licensed sportsbook consensus feed into fair probabilities — see the
  [pricing deep-dive](docs/own-odds-pricing.md).
- **Rules are data, not code.** Profit targets, drawdown type/amount, daily-loss
  mode, consistency %, and profit split live in database rows — the firm is tunable
  without a redeploy.
- **Security via row-level security.** Traders can only read their own account tree
  and insert order intents. Everything that mutates money is a `security definer`
  RPC callable only by the worker. A compromised browser session cannot fake a fill
  or un-breach itself.
- **Parlays with correlation guards.** Multi-leg combos settle atomically and
  credit exactly once; correlation guards block same-event legs from being parlayed
  into free money.

## Architecture

```mermaid
flowchart LR
    subgraph sources["Market data"]
        ODDS["Licensed sportsbook odds<br/>(devig → fair ¢ prices)"]
        EIA["EIA Open Data<br/>(energy thresholds)"]
        MKT["Exchange market data<br/>(econ · crypto, read-only)"]
    end

    subgraph engine["Worker — sole DB writer"]
        W["catalog sync · marks · fill simulator<br/>risk engine · settlement · parlays · ledger seals"]
    end

    subgraph app["Web — stateless"]
        UI["Next.js 16 · React 19<br/>trader + admin UI"]
    end

    DB[("Supabase Postgres<br/>RLS · RPCs · Realtime")]

    ODDS --> W
    EIA --> W
    MKT --> W
    W -->|"atomic security-definer RPCs"| DB
    UI -->|"order intents (insert only)"| DB
    DB -.->|"Realtime push"| UI
```

The order path end-to-end: browser inserts an order intent → worker picks it up,
walks the live book, writes the fill atomically → risk engine re-evaluates the
account → Supabase Realtime pushes the new position to the browser. Postgres is
the only communication channel; there is no direct web↔worker link.

### Codebase shape (private monorepo)

| Workspace | What lives there |
|-----------|------------------|
| `web/` | Next.js 16 (App Router, React 19) — trader dashboard, markets, parlays, leaderboard, admin console, Stripe checkout. |
| `worker/` | Long-running Node/TS process — data-source sync, fill simulator, risk engine, settlement, parlays, payout sweeps, ledger seals, AI support. |
| `shared/` | Execution engine, fee math, money helpers, generated DB types. |
| `supabase/` | 120+ SQL migrations — schema, RLS policies, security-definer RPCs, Realtime publication. |

## Testing

**550+ test cases**, run in CI on every pull request:

- **Unit** — fee math, the depth-walking fill engine, money helpers, devig math.
- **Integration** — the real engine against a live database, not mocks: a synthetic
  price crash triggers a real drawdown breach + auto-flatten; stop-loss/take-profit
  inject deduped market-sells; evaluations advance to funded at end-of-day; parlays
  settle and credit exactly once.
- **Hermetic** — each suite creates its own auth user and cleans up after itself;
  no pre-seeded fixtures. By default a guard refuses to run destructive suites
  against anything but a loopback database.
- **Load-tested** — the risk sweep and fill pipeline are benchmarked at
  production-scale account counts.

## Going deeper

| Doc | What it covers |
|-----|----------------|
| [`docs/tamper-evident-ledger.md`](docs/tamper-evident-ledger.md) | Beyond immutability: a hash-chained, independently verifiable audit trail — and the concurrency trap that breaks naive designs |
| [`docs/own-odds-pricing.md`](docs/own-odds-pricing.md) | Turning sportsbook moneylines into fair Yes/No prices: devigging, consensus in probability space, and settlement |

## Team

**Nicola Debbia** — engineering (engine, backend) · **Felipe Wills** — co-owner
(frontend) · **Edoardo Figari** — co-owner.

## Status & legal

Accounts are **fully simulated**: no real orders are routed to any exchange, and
nothing here is financial, investment, or trading advice. Sports prices are derived
from a licensed odds feed; energy data is U.S. public domain. *None of this is
legal advice.*

---

<div align="center">

**[apollomarket.co](https://apollomarket.co)** · © Apollo Markets — all rights
reserved · <a href="#apollo-markets">back to top ↑</a>

</div>
