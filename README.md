# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Banxia8023/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Banxia8023/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A trading bot for the make.fun bounty "Race a BTC trading bot live for 24 hours". One self-contained Node 22 program (`main.ts`, standard library only plus the kit's vendored shim) that trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, with $1,000 of paper money.

## Strategy

The dev window (2026-11-30 18:01Z → 2026-12-01 18:00Z) is a near-random walk: 1-minute log-returns average +0.20 bps with a 7.25 bps standard deviation, and only 10.1% of bars are fully flat. A $100 round trip costs about 13 bps all-in (4 bps fee + 2 bps slippage + price impact per leg), so no signal scalper survives its own costs. The race window is 1,440 bars and its PnL is dominated by drift, so the bot keeps its money in the market and churns as little as possible:

- **Trade index 0:** buy $990 of CBBTC, keep $10 cash. The buffer matters: a $100 sell returns about $99.92 after fees, so without it the cash would fall below the $100 minimum buy and the bot could never buy back.
- **Rotation:** every 12 bars, sell a $100 slice; 9 bars later, buy $100 back. 10 cycles = 20 churn trades plus the core buy = 21 filled trades, all inside the first ~130 bars of the race window; afterwards the bot holds to the end and the harness flattens the position.
- **Robustness:** every order uses `max_slippage_bps = 100`; each batch's fills are read back, a rejected order is re-sent on the next bar with a fresh client id (up to 5 tries), and the schedule only advances on filled orders, so one rejection never derails the rotation or spends the churn out of order.

Backtested on the frozen dev window with the harness's exact cost model, and confirmed by the kit's own grade-local on the submitted commit: **net PnL +$24.39, 21 trades, 0 rejected, 1.92% maximum drawdown**, action log reproduced byte for byte on regrade. Buy-and-hold of $990 alone makes +$25.03 on the same window, so the churn costs only ~$0.64. The dev gate needs PnL above $0, and the race bar needs at least 1 trade with at most 25% drawdown: both clear with room to spare.

## Files

- `main.ts` — the bot (speaks `agent-fun/bars-replay/v1` through the shim)
- `vendor/makefun-bars.ts` — the kit's bot shim, byte-identical to `sdk/makefun-bars.ts` in the competition kit

## Run it

Grade it on the dev window the way the server does:

```sh
node cli/makefun.mjs grade-local --kit <kit dir> --bot <repo dir>
```
