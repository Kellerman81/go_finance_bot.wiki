# go_finance_bot

> ## ⚠️ This software can trade real money
>
> Connected to a live broker, go_finance_bot places real orders. **All trading
> is at your own risk.** The authors accept no liability for losses, fees, tax
> consequences or anything else. It is not financial advice. Read
> **[Risk and Security Warnings](Risk-and-Security-Warnings)** before you
> connect a live account.

go_finance_bot is a self-hosted trading bot written in Go. It tracks a
watchlist of shares and ETFs (and, read-only, crypto) in near real time,
decides when to buy and sell from technical indicators, and places paper or
live orders through a supported broker. Every order, automated or manual,
passes a set of hard money limits that cannot be bypassed.

It ships as one static binary (no cgo, no external database) with a built-in
web interface and a JSON API.

## Menu

| | Page | What you find there |
|---|---|---|
| 🚀 | **[Installation](Installation)** | Docker (pull or build) and building from source |
| 🔐 | **[Initial Setup and Security](Initial-Setup-and-Security)** | First configuration, locking down access, going from paper to live safely |
| 🔑 | **[Broker and API Keys](Broker-and-API-Keys)** | Getting credentials for Finnhub, Alpaca, Trading 212, Saxo, AI and alert services |
| 📈 | **[Technical Indicators](Technical-Indicators)** | Every detector, how it votes, how votes are combined, the gates |
| 🖥️ | **[Web UI](Web-UI)** | A tour of every screen in the browser interface |
| 🔌 | **[API Reference](API-Reference)** | Every HTTP endpoint with request and response examples |
| 🧪 | **[Backtesting and Optimization](Backtesting-and-Optimization)** | `backtest` and `optimize`: how they work and how to read them |
| ⚙️ | **[Configuration Reference](Configuration-Reference)** | Every setting in `config.yaml`, with defaults |
| ⚠️ | **[Risk and Security Warnings](Risk-and-Security-Warnings)** | What can go wrong with money, and with the machine it runs on |

## What it does

```
 price feed (Finnhub / Binance / mock)          history (Yahoo, cached)
              │ live ticks                              │ warmup candles
              ▼                                         ▼
   ┌──────────────────────── engine ────────────────────────────┐
   │ build bars → detectors vote → combiner → gates → sizing     │
   │                                   │                          │
   │                                   ▼                          │
   │      risk limits ── portfolio caps ── protections            │
   │                                   │ approved order           │
   └───────────────────────────────────┼──────────────────────────┘
                                       ▼
            broker: Sim │ Alpaca │ Trading 212 │ Saxo
                                       │
           exits (stop / trail / target / time) ◀── every open position
```

- **Signals.** 13 technical detectors (EMA cross, RSI, MACD, Bollinger,
  Stochastic, regression trend, Supertrend, ADX, Donchian, ATR breakout,
  VWAP, relative volume, volume profile), plus an optional local LLM advisor
  and an optional learned classifier. You choose which run and how their
  votes are merged.
- **Money limits.** Per-order, per-position, total-invested, daily-spend,
  cash-reserve and open-position caps, as fixed amounts or as a share of
  equity. A buy that cannot be checked is refused.
- **Exits.** Stop-loss, ATR stops, two-stage trailing stop, take-profit, a
  time-decaying profit ladder, a maximum holding time and a scale-out ladder.
  Exits are never blocked by any limit.
- **Protections.** Loss cooldowns, stop-out guards, low-profit locks and
  account-wide drawdown and daily-loss halts that stay halted until you resume.
- **Brokers.** A built-in paper simulator (the default), Alpaca (US), Trading
  212 (EU) and Saxo Bank (EU). Every broker starts on its paper or demo
  environment.
- **Tools.** A backtester that replays history through the same strategy,
  limits and exits, and an optimizer with grid, random, guided,
  walk-forward and sensitivity modes.
- **Operations.** Web UI in English and German, JSON API, SQLite persistence
  that survives restarts, alerts to webhook, Discord, Telegram, Pushover and
  Apprise, a screener that maintains the watchlist, and an optional
  auto-tuner.

## The safe path in five steps

1. [Install](Installation) it and open `http://localhost:8080/v2/`. It starts
   offline: mock prices, simulated broker, trading off.
2. Follow [Initial Setup and Security](Initial-Setup-and-Security): set an
   auth token, a watchlist, a market-data key and money limits that fit your
   account.
3. [Backtest](Backtesting-and-Optimization) the strategy on real history.
4. Run against your broker's **paper or demo** account, with test mode and
   alerts on, for long enough to see it lose.
5. Only then switch to a live endpoint, with small limits.

## Where things live

| | |
|---|---|
| Source | <https://github.com/Kellerman81/go_finance_bot> |
| Docker image | [`kellerman81/go_finance_bot`](https://hub.docker.com/r/kellerman81/go_finance_bot) |
| Releases (prebuilt binaries) | <https://github.com/Kellerman81/go_finance_bot/releases> |
| Annotated config | [`data/config.example.yaml`](https://github.com/Kellerman81/go_finance_bot/blob/main/data/config.example.yaml) |
| Operator manual (long form) | [`README.md`](https://github.com/Kellerman81/go_finance_bot/blob/main/README.md) |
