# Configuration Reference: Screener

← [Configuration Reference](Configuration-Reference)

The screener maintains the watchlist automatically. On a schedule it judges a
pool of candidates against a chain of filters, ranks the survivors and tracks
the best. Off by default.

**What it never does:** drop a symbol you hold. Open positions, unconfirmed
buys, resting orders and broker holdings not yet adopted are always kept, and
re-added if missing, whatever the filters say. The screener decides what may
be *entered*, not what may be forgotten.

The last pass, with the reason for every verdict, is on the
[Watchlist screen](Web-UI#watchlist) and at `GET /api/screener`. **Re-screen
now** / `POST /api/screener/rescreen` runs a pass immediately. Passes run off
the trading loop, so a long pass never delays an exit.

**Contents:** [Basics](#basics) · [Filters](#the-filter-chain) · [Thresholds](#thresholds) · [Where candidates come from](#where-candidates-come-from) · [Per asset class](#per-asset-class-profiles) · [The probe](#the-probe) · [Example](#example)

---

## Basics

| Key | Default | Description |
|---|---|---|
| `screener.enabled` | `false` | Master switch. |
| `screener.interval` | `6h` | Time between passes (`0` = 6h). Restart needed to change it. |
| `screener.max_symbols` | `0` (example: `25`) | Track the best N survivors by `rank`, per asset class. `0` = all survivors. |
| `screener.max_symbols_per_sector` | `0` | At most N selected symbols per sector label. Held symbols use up their sector's budget. Set it to `portfolio.max_positions_per_sector` (or slightly above), so the screener does not pick symbols the portfolio guard would refuse anyway. `0` = no cap. |
| `screener.rank` | `volume` | Ranking of survivors: `volume`, `volatility`, `momentum`, `trend` (slope × R²), `cost` (move relative to round-trip cost). |
| `screener.keep_held` | `true` | Only changes how a held but failing symbol's verdict reads; held symbols are kept either way. |
| `screener.keep_manual` | `false` | `true` = **purely additive**: symbols from `watchlist:` and those you added by hand are never dropped and do not count against `max_symbols`. `false` = the screener owns the whole watchlist and drops anything that stops ranking. |
| `screener.resolution` | `""` (= `"1"`) | Bar size candidates are judged on: `1`, `5`, `15`, `60` (minutes) or `D`. |
| `screener.lookback_days` | `0` (= `30`) | History to pull per candidate. Yahoo caps intraday depth (1m ≈ 5 days, 5/15m ≈ a month, 60m ≈ two years, D unlimited), so a long lookback needs a coarse resolution. |

With `keep_manual: true`, discoveries are tagged **auto** in the UI and may be
dropped again. Adding a discovery by hand pins it; removing a symbol by hand
unpins it.

## The filter chain

| Key | Default | Description |
|---|---|---|
| `screener.filters` | `[]` (= all, default order) | Ordered list of filter names. Evaluation stops at the **first** failure, so a verdict names the binding constraint. Remove a name to drop a filter. An unknown name is skipped (reported on Diagnostics), never fatal. |

| Filter | Rejects… | Uses |
|---|---|---|
| `history` | too few bars to warm the strategy up | `min_history_bars` |
| `price` | prices outside a band | `min_price`, `max_price` |
| `volume` | thin trading | `min_avg_volume` |
| `volatility` | too quiet or too wild (ATR as % of price) | `min_volatility_pct`, `max_volatility_pct` |
| `trend` | no clean trend (slope and R² of a regression line) | `min_trend_slope_pct`, `min_trend_r2` |
| `drawdown` | falling knives (own peak-to-trough decline) | `max_drawdown_pct` |
| `spread` | an estimated bid-ask spread that is too wide (Corwin–Schultz, from the bars) | `max_spread_pct` |
| `cost` | moves too small to beat one round trip (one spread + commission + slippage on both legs) | `min_cost_multiple` |

A threshold does nothing unless its filter is in the chain.

A candidate whose history provider can only serve **coarser** bars than
`resolution` (Yahoo falls back to hourly or daily for illiquid listings) is
rejected as "too few bars at resolution …" rather than judged on substitute
bars.

## Thresholds

`0` means "no bound" for every threshold.

| Key | Default | Description |
|---|---|---|
| `screener.min_history_bars` | `100` | Fewest bars at `resolution`. |
| `screener.min_price` | `0` (example: `5`) | Skip penny stocks. |
| `screener.max_price` | `0` | Upper price bound. |
| `screener.min_avg_volume` | `0` (example: `100000`) | Minimum average volume per bar. |
| `screener.min_volatility_pct` | `0` (example: `0.5`) | ATR as **percent** of price, lower bound (`0.5` = 0.5%). |
| `screener.max_volatility_pct` | `0` (example: `8`) | ATR as **percent** of price, upper bound. |
| `screener.max_spread_pct` | `0` | Estimated spread as a **fraction** (`0.005` = 50 bps). |
| `screener.min_trend_r2` | `0` | R² of the regression line, 0…1 (e.g. `0.5`). |
| `screener.min_trend_slope_pct` | `0` | Regression slope as a fraction of price per bar (e.g. `0.0005`). |
| `screener.max_drawdown_pct` | `0` | Own peak-to-trough decline, fraction (`0.30` = 30%). |
| `screener.min_cost_multiple` | `0` | Typical close-to-close move must be at least N × the round-trip cost (e.g. `3`). |

## Where candidates come from

| Key | Default | Description |
|---|---|---|
| `screener.universe` | `[]` | Candidate pool. **Empty = filter only** the current watchlist (it can drop but never find). |
| `screener.universe_by_asset_class` | `{}` | Separate pools per class, e.g. `{etf: [IWDA.AS, VWCE.DE], stock: [AAPL, NVDA]}`. |
| `screener.suggest_universe` | `false` | Seed every class that has **no pool of its own** from a built-in starter list of large, liquid US and European instruments. A starting point, not a recommendation: nothing skips a filter. Overridable per class. |

A class with its own pool (an entry in `universe_by_asset_class` or a profile
`universe`) is never seeded with suggestions. The suggestions are returned by
`GET /api/settings` as `screener_suggestions`.

## Per-asset-class profiles

One rule set cannot judge a broad ETF and a liquid megacap. Under
`by_asset_class`, every key above can be overridden per class, and each
profile **inherits** every key it does not name. Ranking and `max_symbols`
apply within a class.

| Key | Description |
|---|---|
| `screener.by_asset_class.<class>` | A profile for `stock`, `etf`, `fund`, `bond`, `crypto`, … (aliases like `ETF`, `stocks` are accepted). Any screener key may appear in it, including `universe`, `filters`, `resolution`, `lookback_days`, `rank`, `max_symbols` and `suggest_universe`. |

A symbol that cannot be classified is judged against the base settings.
`by_asset_class` and `universe_by_asset_class` are config-file only (the UI
form edits the base settings).

## The probe

The filters answer "is this instrument tradeable?". The probe answers "would
my strategy have made money on it?" by **backtesting** the top candidates.

| Key | Default | Description |
|---|---|---|
| `screener.probe.enabled` | `false` | Master switch. Needs `backtest` and/or `autotune` on to do anything. |
| `screener.probe.backtest` | `false` (example: `true`) | Run the **live** strategy over the candidate's bars: "would what I run now have worked here?" |
| `screener.probe.autotune` | `false` | Also search for the candidate's **best** configuration: "could this work if tuned?" Much slower, and the number is only achievable if you then tune for it. |
| `screener.probe.max_candidates` | `0` (= `10`) | Probe only the best N per class from the cheap ranking. Others keep their ranking. |
| `screener.probe.bars` | `0` | Candle window per probe; `0` = the profile's own screening window. |
| `screener.probe.min_trades` | `0` (= `5`) | A probe with fewer trades is ignored (the candidate keeps its cheap ranking). |
| `screener.probe.min_expectancy_pct` | `0` | Reject a candidate whose probed expectancy per trade is below this. `0` = must at least break even; below `-1` = score without ever rejecting. |

The probe can only **demote or reject**: a candidate that failed a filter
never reaches it. Probes run on `engine.bar_interval` bars; a profile with
coarser bars is not probed (noted once). Only one search runs at a time across
the bot (shared with autotune and the per-symbol optimizer).

## Example

```yaml
screener:
  enabled: true
  interval: 6h
  keep_manual: true                 # never drop my own picks
  max_symbols_per_sector: 2
  resolution: "15"
  lookback_days: 30
  rank: "momentum"
  filters: [history, price, volume, volatility, spread, cost]
  min_price: 5
  min_avg_volume: 50000
  min_volatility_pct: 0.3
  max_volatility_pct: 6
  max_spread_pct: 0.003
  min_cost_multiple: 3

  universe_by_asset_class:
    stock: ["AAPL", "MSFT", "NVDA", "SAP.DE", "ASML.AS"]

  by_asset_class:
    etf:
      suggest_universe: true
      resolution: "D"
      lookback_days: 365
      max_symbols: 5
      rank: "trend"
      filters: [history, price, volume, trend, drawdown, cost]
      min_trend_r2: 0.5
      max_drawdown_pct: 0.25
      min_avg_volume: 20000
    stock:
      max_symbols: 10

  probe:
    enabled: true
    backtest: true
    max_candidates: 8
    min_trades: 5
```
