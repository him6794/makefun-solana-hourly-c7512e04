# Solana 1H Bar Paper — mean-reversion bot

A deterministic paper-trading bot for make.fun's `solana-bars-1h` template
(`bars-forward-72h`, ranked by net PnL), entered on
[make.fun](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04).

[![make.fun · u-anhtan7d123-hourly-solana-trading-c7512e04](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-c7512e04)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04/him6794/makefun-solana-hourly-c7512e04/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-c7512e04)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04/him6794/makefun-solana-hourly-c7512e04/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-c7512e04)

## Strategy

Long only, per symbol over its own hourly closes (warm-up included, so
indicators are seeded before the scored window):

- **Entry:** RSI(14) at or below 25 **and** the close at or below the lower
  Bollinger band (SMA(20) − 2σ). An oversold snap, not a trend bet.
- **Exit** (whole position, first of): RSI(14) ≥ 70, close back above
  SMA(20), −8% against cost, or +12% against cost.
- **Stake:** equity over min(universe, max open positions) slots, capped by
  the max-weight room and unspent cash. Sells first, then buys in universe
  order, at most `max_orders_per_bar` orders, 100 bps slippage cap.

Everything is float64 arithmetic on closes alone — no clock, no
environment, no randomness — so the same bars give the same action log.

## Dev-window result

`node cli/makefun.mjs grade-local --kit . --bot <repo> --driver docker`
on the published dev window: **net PnL +171.66 USDC** (buy-and-hold: −869.34,
best house baseline: −20.22), 18 trades, max drawdown 3.0%. The final
window is recorded after entries close, so the dev score is a proxy, not a
promise.

## Run

The grader runs `node main.ts` with `vendor/makefun-bars.ts` (the kit's
`bars-replay/v1` shim) speaking the wire protocol over stdin/stdout.
License: MIT — see `LICENSE`.
