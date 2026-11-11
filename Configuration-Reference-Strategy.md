# Configuration Reference: Strategy

← [Configuration Reference](Configuration-Reference)

The `strategy:` block decides **when** to buy and sell. How each detector
and gate behaves is explained in [Technical Indicators](Technical-Indicators);
this page lists every key. All periods count **bars** of
`engine.bar_interval` (1 minute by default).

Editable live in the UI (Strategy screen) and via `PUT /api/strategy`.

**Contents:** [Detector sets and combining](#detector-sets-and-combining) · [Indicator parameters](#indicator-parameters) · [Trend gate](#trend-gate) · [Deny gate](#deny-gate) · [Higher timeframe](#higher-timeframe) · [strategy_overrides](#strategy_overrides)

---

## Detector sets and combining

| Key | Default | Description |
|---|---|---|
| `strategy.detectors` | `[ema_cross, rsi, macd, trend]` | Detectors that decide **buys** (and sells, unless `detectors_sell` is set). Available: `ema_cross`, `rsi`, `macd`, `bollinger`, `vwap`, `atr`, `rvol`, `volume_profile`, `trend`, `adx`, `stochastic`, `supertrend`, `donchian`, `ai`, `ml`. Aliases are accepted (`ema`, `bb`, `stoch`, `dmi`, `st`, `dc`, `vp`, `linreg`, `llm`, `model`, …). An unknown name is reported on the Diagnostics screen. |
| `strategy.detectors_sell` | `[]` | Detectors that decide **sells**. Empty = same as `detectors`. |
| `strategy.combine` | `majority` | How buy votes are merged: `majority` (strictly more votes), `unanimous` (no opposing vote), `weighted` (net weighted strength). |
| `strategy.combine_sell` | `""` | Merge mode for sells; empty = same as `combine`. |
| `strategy.min_strength` | `0.25` | Minimum combined strength (0…1) to **buy**; weaker = HOLD. Outside 0…1 is refused. |
| `strategy.min_strength_sell` | `-1` | Minimum strength to **sell**; `-1` = same as `min_strength`. Lower lets the bot exit on weaker evidence than it needs to enter. |
| `strategy.weights` | `{}` | Per-detector multipliers on strength (missing = 1.0). Zero or negative mutes a detector's strength without removing its vote. Example: `{trend: 2.0, rsi: 0.5}`. |

## Indicator parameters

| Key | Default | Detector | Description |
|---|---|---|---|
| `fast_ma` | 12 | `ema_cross` | Fast EMA period; must be < `slow_ma`. |
| `slow_ma` | 26 | `ema_cross` | Slow EMA period. |
| `rsi_period` | 14 | `rsi` | RSI lookback. |
| `rsi_overbought` | 70 | `rsi` | Overbought level (SELL side). |
| `rsi_oversold` | 30 | `rsi` | Oversold level (BUY side). |
| `rsi_mode` | `midline` | `rsi` | `midline`: graded vote around 50, always votes. `extremes`: votes only beyond the levels. |
| `macd_fast` | 12 | `macd` | Fast EMA of the MACD line. |
| `macd_slow` | 26 | `macd` | Slow EMA of the MACD line. |
| `macd_signal` | 9 | `macd` | Signal-line EMA. |
| `bb_period` | 20 | `bollinger` | Moving-average window. |
| `bb_stddev` | 2 | `bollinger` | Band width in standard deviations. |
| `vwap_period` | 20 | `vwap` | VWAP window. |
| `atr_period` | 14 | `atr` | ATR window for the breakout detector (exits have their own `exits.atr_period`). |
| `atr_mult` | 1.5 | `atr` | Move from the previous close, in ATRs, that counts as a breakout. |
| `rvol_period` | 20 | `rvol` | Baseline window (traded bars only). |
| `rvol_threshold` | 1.5 | `rvol` | Relative volume needed to vote. |
| `vp_window` | 120 | `volume_profile` | Bars in the profile. |
| `vp_buckets` | 24 | `volume_profile` | Price buckets. |
| `vp_value_area_pct` | 0.7 | `volume_profile` | Share of volume in the value area. |
| `adx_period` | 14 | `adx` | Directional-movement period. |
| `adx_threshold` | 25 | `adx` | Minimum ADX to vote at all. |
| `stoch_k_period` | 14 | `stochastic` | %K lookback. |
| `stoch_d_period` | 3 | `stochastic` | %D smoothing. |
| `stoch_overbought` | 80 | `stochastic` | SELL level. |
| `stoch_oversold` | 20 | `stochastic` | BUY level. |
| `supertrend_period` | 10 | `supertrend` | ATR period of the band. |
| `supertrend_mult` | 3 | `supertrend` | ATR multiple; larger = fewer flips. |
| `donchian_period` | 20 | `donchian` | Channel lookback. |
| `trend_period` | 1950 | `trend` | Regression lookback (≈ one US trading week of 1-minute bars); uses what is available, at least 20 bars. |
| `trend_threshold` | 0.01 | `trend` | Minimum end-to-end move of the fitted line (1%) to call a trend. |

All indicator keys live directly under `strategy:` (e.g. `strategy.rsi_period`).

## Trend gate

| Key | Default | Description |
|---|---|---|
| `strategy.trend_gate` | `true` | Use the regression trend as a **veto**: no buys in a downtrend, no strategy sells in an uptrend. Protective exits are never vetoed. |
| `strategy.trend_period_sell` | `0` | Separate lookback for the SELL veto; 0 = `trend_period`. |
| `strategy.trend_threshold_sell` | `0` | Separate threshold for the SELL veto; 0 = `trend_threshold`. |

## Deny gate

A BUY-only veto against two classic bad entries. SELL is never denied.

| Key | Default | Description |
|---|---|---|
| `strategy.deny_gate` | `false` | Master switch. |
| `strategy.deny_breakout_period` | `20` | **False breakout** check: price at a fresh N-bar high… (0 = check off) |
| `strategy.deny_breakout_rvol_period` | `0` | …measured against relative volume over this window (0 = `deny_breakout_period`)… |
| `strategy.deny_breakout_rvol_threshold` | `1.2` | …must be at least this; otherwise the buy is denied. |
| `strategy.deny_reversal_stoch_period` | `5` | **Overextension** check: a short %K over this window (0 = check off)… |
| `strategy.deny_reversal_overbought` | `85` | …above this denies the buy. |

## Higher timeframe

| Key | Default | Description |
|---|---|---|
| `strategy.htf_multiple` | `0` | Aggregate every N bars into one higher-timeframe bar (0 or 1 = off). E.g. 15 on 1-minute bars = a 15-minute view. Warmup grows N-fold. |
| `strategy.htf_detectors` | `[]` (= `[trend]`) | Detectors run on the aggregated bars. `ai` and `ml` are refused here. |
| `strategy.htf_mode` | `""` (= `gate`) | `gate`: veto signals that disagree with the higher timeframe. `vote`: add its opinion as votes. |

A strategy whose warmup exceeds the engine's 3,000-bar history is refused when
saved from the UI and reported on the Diagnostics screen if it comes from the
file.

## strategy_overrides

Per-symbol strategies. Each override **inherits every field it does not
name** from `strategy:`; list fields (such as `detectors`) are replaced whole.
Order of resolution: profile → `strategy:` → `strategy_overrides:`. A bad
override stops the bot at startup naming the symbol.

```yaml
strategy_overrides:
  NVDA:
    min_strength: 0.45          # demand more conviction on a volatile name
  IBCI.DE:
    detectors: ["trend"]        # a quiet bond ETF: trend only
    min_strength: 0.50
  GOOG:
    detectors: ["ema_cross", "rsi", "macd"]
    combine: "unanimous"
    min_strength: 0.20
```

Any `strategy:` key can be overridden. Overrides are file-only in the UI
(shown read-only on the Strategy screen); the per-symbol optimizer proposes
them for you to paste, and **autotune**, if enabled, writes them itself.
Keys that autotune writes appear here like hand-written ones: if you do not
recognise an override, autotune put it there.

## Example

```yaml
strategy:
  detectors: ["trend", "macd", "adx", "supertrend"]
  combine: "unanimous"
  min_strength: 0.30
  detectors_sell: ["ema_cross", "rsi"]
  combine_sell: "majority"
  min_strength_sell: 0.15
  rsi_mode: "extremes"
  trend_gate: true
  htf_multiple: 15
  htf_detectors: ["trend"]
  htf_mode: "gate"
```
