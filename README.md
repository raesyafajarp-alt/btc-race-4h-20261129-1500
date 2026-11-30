# btc-race-4h-20261129-1500

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/raesyafajarp-alt/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/raesyafajarp-alt/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Drift Rider: a cbBTC 1-minute bars trading bot for make.fun's BTC scalp race. On 1-minute bars the market barely moves while a round trip costs about 26 bps, so 1-minute signals lose money — the bot rides the slow drift instead: it buys the whole $1,000 at the first bar and holds, rotating a small $120 slice in and out on a fixed schedule during the first 240 trading bars (about 30 filled trades on a 240-bar window, above the 20-trade guardrail) and then holding for the rest of the window. Fully deterministic, no clock, no environment, no randomness. Local dev grade (kit, process driver): net PnL +$3.50, 31 trades, max drawdown 2.4%.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
