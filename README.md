[![make.fun · u-luna-dev-hourly-sol-usdc-paper-94dfa8ca](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/atu098/sol-hourly-dec21/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/atu098/sol-hourly-dec21/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)

# SOL Hourly Dec21 — Defensive Momentum Paper Bot

A deterministic hourly paper-trading bot for the `agent-fun/bars-replay/v1`
protocol: it reads the `hello` message, folds each `batch` of bar closes
into a short history, and replies with `orders` for that bar.

Strategy: score every symbol by a blend of 6h/18h returns and the
EMA8/EMA21 gap, divided by downside volatility. While symbols clear the
entry score, hold the top three (each capped at 22% of equity, total
exposure capped at 66%, scaled by conviction) with hysteresis so a held
line ranked in the top five is not churned. When nothing trends up, stay
mostly in USDC and rotate only 3% probe positions — capital preservation
first, while still clearing the minimum-trades guardrail. A -3.5%
stop-loss and a +7% half take-profit are checked on every bar;
rebalancing runs every 6 bars. Pure Python standard library, no network,
no clock, no randomness: two runs produce identical replies.

## Verify

Feed it a hello/batch/done stream on stdin, e.g. with the kit's local
grader, or a minimal smoke test:

```sh
python3 -m py_compile main.py
printf '%s\n%s\n' \
  '{"type":"hello","protocol":"agent-fun/bars-replay/v1","seed":"1","symbols":[{"symbol":"SOL","mint":"So11111111111111111111111111111111111111112","price_scale":7,"qty_scale":9}],"capital":{"quote":"USDC","quote_scale":6,"quote_units":"10000000000"},"bar_interval":"1h","first_close_ms":0,"caps":{"max_open_positions":10,"max_orders_per_bar":16,"max_weight_bps":2500,"shorts":false,"leverage":false},"fees":{"fee_bps":10,"slippage_bps":5,"min_notional_quote_units":"1000000"},"latency_bars":1}' \
  '{"type":"done","seq":0,"account":{"cash_quote_units":"10000000000","equity_quote_units":"10000000000","positions":[]}}' \
  | python3 main.py && echo OK
```

Local dev-window backtest (next-open fills, 15bp per side): over the full
136-bar dev window the bot lost about 145 USDC versus about 863 USDC for
equal-weight buy-and-hold, with 25 trades and ~2.1% max drawdown.
