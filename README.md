# btc-scalp-4h-20261201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/ikun52521-max/btc-scalp-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/ikun52521-max/btc-scalp-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A cbBTC scalp bot for make.fun's BTC scalp race on 1-minute bars. It trades
Coinbase Wrapped BTC against USDC on the agent-fun/bars-replay/v1 protocol:
one JSON bar per minute in, buy/sell orders out, filled at the next bar's
open.

Strategy: 1-minute cbBTC returns on the dev window are nearly
unpredictable (non-overlapping 10-minute returns have ~0 autocorrelation)
while the slow drift is real (+2.9% over the 24-hour dev window), and a
round trip costs ~15 bps on a small order, so short-horizon timing cannot
pay for itself. The bot therefore holds a core long position ($870 of the
$1,000) from the first bar to the end of the window and never tries to
time an exit. The race also requires at least 20 filled trades, so the bot
keeps a $120 satellite slice that it sells and re-buys on a fixed 9-bar
cadence — real trades of at least $100, sized to stay above the minimum
even after a ~16% drop. Local grade on the frozen dev window: net PnL
+$10.12, 160 trades, 3.66% max drawdown, two runs byte-identical.

## Run it

```sh
python3 main.py
```

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout (see
`vendor/makefun_bars.py`, the kit's Python shim, vendored unchanged).
Python 3.13, standard library only. Deterministic: integer arithmetic
throughout, no wall clock, no randomness, no network, no files outside
the repository.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
