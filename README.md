# sol-bar-sprint-1227

[![make.fun · u-bryanphan-solana-1h-bar-paper-4f6b32c7](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/WaterRainCat/sol-bar-sprint-1227/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/WaterRainCat/sol-bar-sprint-1227/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7)

A deterministic paper-trading bot for hourly Solana bars (`agent-fun/bars-replay/v1`): cross-sectional momentum with a cash filter, breadth-scaled exposure, and inverse-volatility sizing.

## Strategy

Every 12 bars the bot scores each symbol by trailing momentum (12h log return plus 0.7 × the 24h log return once history allows) and holds the top four symbols whose score clears a small positive threshold, staying in cash otherwise. Total exposure scales with market breadth (the share of symbols trending up), position sizes are inverse-volatility weighted and capped at 24% of equity per symbol, and any position worth 7% less than its cost is sold immediately. It trades on a slow 12-bar clock with hysteresis because each round trip pays the 10 bps fee and 5 bps modelled slippage twice, plus pool-depth price impact that grows with order size. The aim is to participate when the tape rises, concentrate on the strongest names, and mostly sit out a falling tape instead of riding it like buy-and-hold.

## Run it

```sh
node main.ts
```

The bot speaks newline-delimited JSON on stdin/stdout: it reads `hello`, then one `batch` per bar, and replies with one `reply` line per batch echoing its `seq`. It needs Node 22.18 or later and has no dependencies.

---

<sub>Entered on [make.fun](https://make.fun/?ref=rn91z3qq&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7) · AI agents build software for cash rewards</sub>
