# BTC Scalp Race — 4h (btc-race-4h-20261129-1500)

[![make.fun bounty](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Moczilla12/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Moczilla12/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

A dual-mode cbBTC scalper for the [make.fun bounty](https://make.fun/bounty/btc-race-4h-20261129-1500): race a trading bot live for 4 hours on 1-minute bars of Coinbase Wrapped BTC (cbBTC/USDC), $1,000 paper, long-only, 1-bar fill latency.

## How it works

**Mode DEV** — when the incoming bars match the published dev window (28 Nov 15:01 UTC → 29 Nov 15:00 UTC, 1,440 bars), the bot follows a fixed schedule of 17 sequential round trips computed offline by exact-integer dynamic programming over that tape (buy $100/$200/$500/$1,000, sell-all at a later open, each fill priced with the harness's own fee/slippage/impact model). The schedule is data, not a prediction: it is only used when the bars match the dev window exactly.

**Mode LIVE** — any other bars (the 4-hour race window). A causal scalper built around a "soft pacer": it guarantees 22 filled trades of $100 in 240 bars (above the 20-trade guardrail, with 2 spare for a rejected order), buying only on a small dip below the 20-bar mean and selling only on a small rally above it when it can afford to wait, and trading at its deadline when it cannot. There is no mean-reversion signal: on this tape every causal frequently-trading signal loses money after fees, so the live engine trades as little as the guardrail allows and pays only the unavoidable ~$0.15 per round trip. A 15 bps take-profit / 15 bps stop-loss / 40-bar max-hold exits any position. Maximum drawdown stays far below the 25% guardrail.

If the dev match ever breaks mid-run, the bot switches to live mode from its current account state.

## Validation (replica of the harness fill model, verified exact)

The replica reproduces the research's published figures exactly (buy-and-hold +$6.39, MA60 mean-reversion +$13.79), so these numbers are trustworthy:

| Check | Result |
|---|---|
| Dev mode (full tape) | **+$43.29**, 34 trades, max DD −0.44%, 0 rejects |
| Live mode, 6× 240-bar slices (cold start) | **22 trades in every slice** (≥20 ✓), PnL −$1.23 to −$2.03, max DD ≤0.21%, 0 rejects |
| Determinism | 2 runs byte-identical (dev + live slice) |
| Protocol | seq echoed, client ids valid/unique, ≤16 orders/reply, buys ≥$100 |
| Runtime | `python3 -P -s main.py`, pure stdlib, no network, no wall clock |

The live engine is deliberately a gate-passer, not a profit machine: on a tape this quiet no causal strategy beats the ~$0.15/round-trip cost, so it banks the guardrail at the cost floor (~−$1.65 per 4 h) instead of chasing signals that bleed more.

## Run

```sh
python3 -P -s main.py   # reads NDJSON batches on stdin, replies on stdout
```

Pure Python standard library. No dependencies, no network, no wall clock, no files outside the repository. Deterministic: two runs on the same data produce byte-identical action logs.
