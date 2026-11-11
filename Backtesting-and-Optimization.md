# Backtesting and Optimization

Two command-line tools ship with the bot:

| Tool | Question it answers |
|---|---|
| **`backtest`** | How would *this configuration* have done on *this history*? |
| **`optimize`** | Which configuration does best on this history, and does that hold up on data it has not seen? |

Both read the same `config.yaml` as the live bot and run the **same**
strategy, money limits, sizing, exits, protections and cost model. Neither
needs a broker, an API key or a running bot.

> ⚠️ A backtest is a measurement of the past under simplifying assumptions,
> not a forecast. The optimizer will **always** find something that looked
> good in-sample. Read [Pitfalls](#pitfalls-read-this) before trusting a
> number.

**Contents**

- [Running the tools](#running-the-tools)
- [Data: CSV format and getting real history](#data)
- [backtest](#backtest) · [How a bar is simulated](#how-a-bar-is-simulated) · [Reading the report](#reading-the-report) · [Monte Carlo](#monte-carlo)
- [optimize](#optimize) · [Grid](#grid-search-default) · [Random and guided](#random-and-guided-search) · [Refinement](#refinement) · [Walk-forward](#walk-forward-analysis) · [Sensitivity](#sensitivity-analysis) · [Ranking objectives](#ranking-objectives)
- [In-app optimizers and autotune](#in-app-optimizers-and-autotune)
- [A sound workflow](#a-sound-workflow)
- [Pitfalls](#pitfalls-read-this)

---

## Running the tools

From source:

```bash
go run ./cmd/backtest  -generate AAPL,MSFT -bars 2000
go run ./cmd/optimize  -generate AAPL,MSFT -bars 2000 -random 300
```

From a release archive: `./finance_backtest …` and `./finance_optimize …`.

From Docker (the image contains only the bot, so use the Go toolchain image
against a checkout):

```bash
docker run --rm -v "$PWD:/src" -w /src golang:1.26 \
  go run ./cmd/backtest -csv data/set.csv -config data/config.yaml
```

Both tools default to `-config data/config.yaml`. A missing or broken config
does **not** stop them: they warn and fall back to built-in defaults, so check
the first lines of output for `WARNING: config … not found`.

## Data

### CSV format

```csv
symbol,time,open,high,low,close,volume
AAPL,2026-03-02T14:30:00Z,191.20,191.85,190.90,191.60,1203400
AAPL,2026-03-02T14:31:00Z,191.60,191.70,191.10,191.30,884100
MSFT,2026-03-02T14:30:00Z,402.10,402.90,401.70,402.50,512000
```

- The header row is required; columns are matched by name, in any order.
- `time` may be RFC 3339 (`2026-03-02T14:30:00Z`), `2026-03-02 14:30:00`,
  `2026-03-02`, or Unix seconds.
- Several symbols go in one file. Rows are sorted by time per symbol.
- Bar size is whatever your data is. Indicator periods count **bars**, so a
  strategy tuned on 1-minute bars behaves differently on daily bars.

### Synthetic data

`-generate SYM1,SYM2 -bars N` produces random-walk candles. Useful to check
that things run; **useless for judging a strategy** (a slightly upward random
walk is built to reward buy-and-hold).

### Reusing one dataset

Save the data once and replay the identical candles in every run, so
comparisons between configurations are fair:

```bash
go run ./cmd/backtest -generate AAPL,MSFT,NVDA -bars 5000 -save data/set.csv
go run ./cmd/backtest -csv data/set.csv
go run ./cmd/optimize -csv data/set.csv -random 2000
```

### Getting real history

The bot fetches history from Yahoo Finance internally but has no exporter.
One simple way to build a CSV is the Python package `yfinance`:

```python
# pip install yfinance pandas
import yfinance as yf, pandas as pd

symbols = ["AAPL", "MSFT", "SAP.DE"]
frames = []
for s in symbols:
    df = yf.download(s, period="60d", interval="15m", auto_adjust=False, progress=False)
    df = df.droplevel(1, axis=1) if isinstance(df.columns, pd.MultiIndex) else df
    df = df.reset_index().rename(columns=str.lower)
    df["symbol"] = s
    df["time"] = pd.to_datetime(df.iloc[:, 0], utc=True).dt.strftime("%Y-%m-%dT%H:%M:%SZ")
    frames.append(df[["symbol", "time", "open", "high", "low", "close", "volume"]])
pd.concat(frames).to_csv("data/real.csv", index=False)
```

Yahoo limits intraday depth (1-minute bars ~5 days, 15-minute ~60 days,
hourly ~2 years). For longer tests use hourly or daily bars, and set
`engine.bar_interval`-equivalent periods accordingly.

> The backtester steps through all symbols **by bar index**. Mixing symbols
> from different exchanges (different trading hours or holidays) makes their
> bars misalign; the report warns `symbols' bars do not line up in time`.
> Test such symbols in separate runs.

---

## backtest

```bash
go run ./cmd/backtest -csv data/real.csv -cash 10000
```

| Flag | Default | Meaning |
|---|---|---|
| `-config` | `data/config.yaml` | strategy, limits, exits, costs, protections |
| `-csv` | | CSV file to replay |
| `-generate` | | comma-separated symbols to synthesise instead |
| `-bars` | 500 | bars per symbol with `-generate` |
| `-cash` | 100000 | starting cash (must be > 0) |
| `-order-size` | 0 | extra per-trade ceiling (0 = only the money limits size orders) |
| `-save` | | write the loaded/generated candles to this CSV |
| `-montecarlo` | 0 | bootstrap N resamplings of the round trips |
| `-ruin` | 0.30 | drawdown counted as "ruin" in the Monte Carlo summary |
| `-seed` | 1 | random seed for reproducible Monte Carlo |
| `-json` | false | print the full result, every trade included, as JSON |
| `-db` | | a **copy** of the bot's database, to use its learned asset classes and sectors |

Exit codes: `0` success, `1` data could not be loaded or saved, `2` usage
error (no data source, `-cash` ≤ 0, `-bars` ≤ 0 with `-generate`).

**Portfolio caps in backtests.** Live, the bot learns each symbol's asset
class and sector. The backtester only knows the `asset_classes:`/`sectors:`
maps in your config, unless you give it the bot's database:

```bash
cp data/finance_bot.db /tmp/probe.db
go run ./cmd/backtest -csv data/real.csv -db /tmp/probe.db
```

It is opened read-only, but use a copy anyway. Without it, enabled portfolio
caps warn about every symbol they cannot classify.

### How a bar is simulated

Each bar is replayed in the order a real session experiences it:

1. **At the open:** orders decided on the *previous* bar are filled, paying
   half the spread plus slippage plus commission.
2. **During the bar:** protective exits are tested against the bar's **high
   and low**, so an intrabar stop fires even if the bar recovered. A gap
   through a stop fills at the open, not at the stop. If a bar touches both
   stop and target, the **stop** wins (the order inside a bar is unknowable).
   A due `max_hold` fills at the open.
3. **At the close:** the strategy is evaluated; its decision waits for the
   next bar's open.

Nothing is decided and filled on the same bar: that would be look-ahead.
`confirm_buy`/`confirm_sell` count consecutive **bars** here (live they count
30-second evaluations), and `keep_interval` and `max_hold` measure from the
bar timestamps.

Also modelled: the money limits and position sizing (`min_positions`
included), per-class slots, portfolio caps, protections (cooldowns, stop
guard, low-profit lock, drawdown and daily-loss halts, `max_realized_drawdown_pct`),
scale-in, pyramiding, scale-out and the ROI ladder.

Not modelled: market hours and holidays (your data only has bars when the
market was open), partial fills, order-book depth, broker rejections, the
live tick-count "volume", and an `ai` detector unless `ai.blocking: true`.

### Reading the report

```
================ BACKTEST REPORT ================
Symbols          : AAPL, MSFT
Bars             : 2000
Starting cash    :     10000.00
Final equity     :     10842.17
Total return     :        8.42%
CAGR             :       31.05%
Buy & hold       :        5.10%  (equal-weighted benchmark)
Max drawdown     :        4.37%
Exposure         :       38.20%  (share of time holding)
---- risk-adjusted (annualised) ----
Sharpe           :         1.84
Sortino          :         2.61  (downside deviation only)
Calmar           :         7.11  (CAGR / max drawdown)
---- trade quality ----
Trades           :           36  (11 wins / 7 losses)
Win rate         :       61.11%
Profit factor    :         1.92  (gross profit / gross loss)
Expectancy       :        0.47%  per round trip
Avg win / loss   :       1.62% / -1.31%
================================================
```

| Metric | What it tells you |
|---|---|
| Total return, CAGR | Net of commission, spread and slippage. CAGR is not shown for runs under 30 days, where annualising is meaningless. |
| Buy & hold | The equal-weighted benchmark of just holding the symbols. A strategy that cannot beat it after costs is adding risk, not value. |
| Max drawdown | The deepest peak-to-trough fall of equity. Would you have kept the bot running through it? |
| Exposure | Share of time any position was held. Low exposure with decent return is efficient capital use. |
| Sharpe / Sortino / Calmar | Return per unit of volatility / downside volatility / drawdown, annualised from the bar spacing. |
| Trades | `NumTrades` counts fills; wins and losses count **closed round trips**. |
| Profit factor | Gross profit ÷ gross loss. Below 1 loses money. |
| **Expectancy** | Average result per round trip. **The number that matters most**: a 90% win rate is worthless if the losses are ten times the wins. |

**Breakdowns** follow the summary:

- **P&L by exit rule.** A negative `take-profit` or `roi` row means your
  targets are wrong; a negative `stop-loss` row is expected.
- **P&L by symbol.** Which names carried the result, which bled.
- **Monthly returns** with a bar chart, so one lucky month cannot hide.
- **Holding periods.** Min/median/mean/max and average winner vs loser. The
  report warns when losers are held more than twice as long as winners.
- **Protection halts.** If a drawdown or daily-loss halt would have stopped
  the live bot, the report says when; the equity curve after that point is
  one the live bot would not have had.

### Monte Carlo

```bash
go run ./cmd/backtest -csv data/real.csv -montecarlo 5000 -ruin 0.25
```

```
---- Monte Carlo (5000 resamplings of 42 round trips) ----
Return   p5   -3.10%   p25    1.80%   median    4.90%   p75    8.10%   p95   13.40%
Max DD   median  6.20%   p95  14.80%   p99  19.10%   worst  24.30%
Probability of profit:  82.5%      probability of a 25% drawdown:   0.4%
```

The round trips are resampled with replacement to see how much the result
depends on the **order** trades happened in. Two strategies with the same
return are not equal if one reaches a 45% drawdown in a tenth of the orderings.
Size your account for the p95 drawdown, not the median. It refuses to run
on fewer than 10 round trips, and it cannot see losing streaks that cluster
in one market regime: treat its spread as a floor on uncertainty.

---

## optimize

`optimize` runs many backtests over a search space, ranks them, and prints a
leaderboard plus the best configuration as **paste-ready YAML**.

```bash
go run ./cmd/optimize -csv data/real.csv -random 2000 -rank expectancy -min-trades 20
```

| Flag | Default | Meaning |
|---|---|---|
| `-config` | `data/config.yaml` | base config (fixed periods, limits, costs) |
| `-csv` / `-generate` / `-bars` | | data, as for `backtest` |
| `-cash` | 50000 | starting cash |
| `-rank` | `blend` | ranking objective (see below); an unknown name warns and uses `blend` |
| `-min-trades` | 5 | ignore configurations with fewer trades |
| `-top` | 15 | leaderboard rows to print |
| `-respect-limits` | false | keep your money limits (default relaxes them so deployment is not capped) |
| `-random` | 0 | random search with N samples over the full space, including indicator periods (0 = grid) |
| `-generations` | 1 | with `-random`: spend the budget in G guided generations |
| `-seed` | 1 | seed for `-random` (reproducible) |
| `-refine` | true | after the search, sweep the axes the grid does not cover |
| `-walkforward` | 0 | walk-forward folds (a separate mode) |
| `-sensitivity` | false | one-factor-at-a-time analysis (a separate mode) |
| `-deploy` | 0.25 | baseline capital fraction for `-sensitivity` |
| `-json` | false | print every ranked trial as JSON |
| `-checkpoint` | `optimize_results.json` | write results here before printing (empty = off) |

Search, `-walkforward` and `-sensitivity` are **separate modes**. A flag the
chosen mode would ignore is an error, not silently dropped (e.g.
`-walkforward 5 -random 2000`, or `-checkpoint` with `-sensitivity`).

**Interrupting.** The first Ctrl+C stops the search and keeps what it has:
results are checkpointed, refinement is skipped, the report is printed. A
second Ctrl+C exits immediately.

### Grid search (default)

Exhaustive over the structural axes: detector set, combine mode,
`min_strength`, capital deployment (order size as a share of cash), stop-loss,
trailing stop and take-profit. Roughly 1,300–2,000 backtests; progress is
printed to stderr.

### Random and guided search

```bash
go run ./cmd/optimize -csv data/real.csv -random 5000 -seed 7
go run ./cmd/optimize -csv data/real.csv -random 5000 -generations 5
```

**Random** samples N configurations from the full space, **including every
indicator period and threshold** (MA lengths, RSI period and levels, MACD,
Bollinger, VWAP, ATR, RVOL, volume profile, ADX, stochastic, Supertrend,
Donchian), which a grid could never cover.

**Guided** spends the same budget in G generations: the first is random, each
later one is bred from the best so far with a shrinking mutation rate. It
concentrates effort where results are good, and on noise it converges on
noise harder than random search would. Judge it with `-walkforward`.

### Refinement

After the main search (unless `-refine=false`), the winner is challenged one
axis at a time on things the grid cannot afford to cross:

- the **sell side**: `detectors_sell`, `combine_sell`, `min_strength_sell`;
- **behaviour**: `confirm_buy`, `confirm_sell`, `keep_interval`;
- **adaptive exits**: `atr_stop_mult`, `atr_trail_mult`;
- the trend gate.

It reports what changed and what was left alone ("left alone" means the
grid's choice survived a direct challenge). This is coordinate descent: it
finds a local optimum and cannot discover parameters that only work together.

### Walk-forward analysis

```bash
go run ./cmd/optimize -csv data/real.csv -walkforward 4 -rank calmar
```

**The number to believe.** The history is split into N+1 segments. For each
fold the optimizer picks the best configuration on the past segments only and
scores it on the **next, unseen** segment:

```
fold  trainBars  testBars oosReturn%  oosScore     win%  trades  in-sample pick
1           400       400       1.72    -0.417     50.0       4  [ema_cross+macd] majority ms=0.20 …
2           800       400      -0.15    -2.453     33.3       3  [ema_cross+rsi+macd+vwap] weighted …
3          1200       400       0.92     0.311     60.0       5  [trend+macd] majority ms=0.30 …

Mean out-of-sample return: 0.83%   mean score: -0.853   over 3 folds
```

A negative mean out-of-sample return means the in-sample winners did not
generalise. Treat any single-run leaderboard from that dataset as overfitted.

### Sensitivity analysis

```bash
go run ./cmd/optimize -csv data/real.csv -sensitivity -deploy 0.5
```

From your configuration, varies **one** parameter at a time across its
candidate values and prints the change in return (`Δret`) for each. It shows
which settings matter and which do nothing (a parameter of a detector that is
not active shows `Δret +0.00`).

### Ranking objectives

| `-rank` | Ranks on |
|---|---|
| `blend` (default) | return and win rate, penalising drawdown |
| `return` | total return |
| `winrate` | win rate |
| `sharpe` / `sortino` | risk-adjusted return |
| `calmar` | CAGR ÷ (max drawdown + 1 point) |
| `profitfactor` | smoothed gross profit ÷ gross loss |
| `expectancy` | average result per round trip |

`-min-trades` matters as much as the objective: without it, a configuration
that traded twice and won both times tops every board. Identical outcomes
are de-duplicated so the leaderboard shows distinct results.

### What is deliberately not searched

- **Costs.** Spread, slippage and commission describe your broker, not a
  choice. An optimizer would drive them to zero.
- **Protections.** They can only cost return in-sample, so a return-seeking
  search would turn them off. Instead they are **applied in every run**, and a
  run that would have tripped a halt says so.

### The output

The best configuration is printed as YAML for `strategy:`, `exits:` and the
`engine:` sizing keys, with every tuned period. By default the search
**relaxed your money limits** to explore deployment; the printed block shows
the ceiling it used (`engine.max_risk_size_usd`) and the limits it needs.
Apply your own safety limits before going live, knowing that tighter limits
reduce return proportionally.

The checkpoint file (`optimize_results.json`) holds every ranked trial, the
best one, the refinements and any warnings.

---

## In-app optimizers and autotune

The **Strategy** screen of the [Web UI](Web-UI#strategy) offers two small
optimizers that run on a symbol's cached live history:

- **Field optimizer:** one setting, one symbol, every candidate value.
- **Per-symbol optimizer:** a bounded guided search plus refinement that
  proposes a `strategy_overrides` entry, compared with both a full-capital
  "what if" and the symbol's **real** track record. It applies nothing; you
  copy the proposal into the config yourself.

**Autotune** runs the per-symbol search on a schedule (and optionally after
a losing streak) and **writes the winner into `strategy_overrides` and the
live engine without asking**. It is off by default. A proposal must clear
`min_trades`, the objective, `min_return_pct`, and beat both an isolated
backtest and the symbol's real record. See
[Configuration Reference → Autotune](Configuration-Reference-Automation-and-Services#autotune).
Keep it off until the manual per-symbol optimizer has produced proposals you
agree with for weeks.

---

## A sound workflow

1. **Get real data** at the bar size you will trade, covering both rising
   and falling markets. Save it once (`-save`) and reuse it.
2. **Set real costs** in `costs:` before running anything.
3. **Baseline:** `backtest` your current config. Note expectancy, max
   drawdown and the exit-rule table.
4. **Hold out** the most recent 20–30% of the data. Do not look at it yet.
5. **Search** on the rest: a grid, then `-random 2000` with
   `-min-trades` ≥ 20 and an objective you believe in (`expectancy`,
   `calmar`).
6. **Walk-forward** the same search (`-walkforward 4`). If the mean
   out-of-sample return is negative, stop: there is no robust edge here.
7. **Sensitivity** around the winner: good parameters sit on a plateau, not
   a spike. If ±1 step changes the result drastically, it is fitted noise.
8. **Test on the hold-out once.** If it fails, do not tune again on the same
   hold-out; get new data.
9. **Monte Carlo** the final configuration and size the account for its p95
   drawdown.
10. **Paper or test-mode trade** for weeks, and compare live trades with what
    the backtest predicted.

## Pitfalls (read this)

- **Overfitting.** Thousands of configurations on one dataset guarantee a
  spectacular winner by chance. Walk-forward and a hold-out are the only
  defence.
- **Synthetic data proves nothing** about a strategy.
- **Too few trades.** Ten round trips cannot distinguish skill from luck.
  Expect to need dozens to hundreds.
- **Live is worse.** Real fills, rejected orders, outages, partial fills and
  the live volume caveat (tick counts instead of shares) all cost money the
  backtest did not charge.
- **Regime change.** A strategy fitted to a trending year can bleed in a
  sideways one.
- **Survivorship.** A watchlist of today's winners backtests beautifully over
  the years they won.
- **The AI detector is mostly absent from backtests** unless `ai.blocking:
  true`; never go live on results it did not participate in.
- **Results changed over versions.** Older versions filled on the same bar,
  triggered stops only on closes and ignored spread. Re-run anything you
  relied on.

➡️ Next: **[Configuration Reference](Configuration-Reference)**
