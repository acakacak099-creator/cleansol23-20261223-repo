# Tidegauge Rotation — Clean Hourly Solana Paper Bot (Dec 23)

[![make.fun · u-luna-dev-clean-hourly-solana-06360413](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/acakacak099-creator/cleansol23-20261223-repo/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/acakacak099-creator/cleansol23-20261223-repo/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)

A deterministic hourly paper-trading bot for the `solana-bars-1h` replay
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF), scored by net PnL over
the forward 72h window. Paper money only.

## Strategy

Every twelve bars the bot ranks all seven symbols by risk-adjusted
momentum — a blend of 12h and 36h returns divided by realized hourly
volatility — and keeps only names trading above their 24h EMA with a
positive 12h drift and a score clearing 0.35. It holds at most four of
them, sized inverse to volatility under an 18% per-name cap and a 70%
gross cap, sitting in cash when nothing qualifies. Between rebalances, a
trailing stop (7% on SOL/JITOSOL/WETH, 11% on the memecoins) and an 8%
hard loss stop cut positions that roll over. Orders only fire when the gap
to target weight clears 2.5% of equity, so fees are
paid for real signal changes rather than noise, and a late-window guard
guarantees the eight-trade minimum even in a flat tape.

No clock, no environment, no randomness: the same bars always produce the
same orders, byte for byte. A two-bar fill-lag guard stops the bot from
re-buying a name whose previous buy has not landed in the account yet, and
buys are halved when the pool-depth impact estimate exceeds 60 bps.

## Layout

- `main.py` — the strategy (Python 3.13, standard library only)
- `vendor/makefun_bars.py` — the kit's `agent-fun/bars-replay/v1` shim,
  vendored as the kit instructs
- `prompt.txt` — the standing instruction this entry was built under
- `LICENSE` — MIT
