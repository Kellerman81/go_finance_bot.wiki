# Technical Indicators

How go_finance_bot turns prices into BUY, SELL or HOLD. This page describes
every **detector** (one indicator each), how their votes are **combined**,
and the **gates** that can veto a decision afterwards. The settings named here
are documented in full in
[Configuration Reference → Strategy](Configuration-Reference-Strategy).

**Contents**

- [From ticks to a decision](#from-ticks-to-a-decision)
- [Detector families](#detector-families)
- Trend: [ema_cross](#ema_cross--ema-crossover) · [macd](#macd--moving-average-convergencedivergence) · [trend](#trend--least-squares-regression) · [supertrend](#supertrend) · [adx](#adx--average-directional-index)
- Mean reversion: [rsi](#rsi--relative-strength-index) · [bollinger](#bollinger--bollinger-bands) · [stochastic](#stochastic--stochastic-oscillator)
- Breakout: [donchian](#donchian--donchian-channel) · [atr](#atr--volatility-breakout)
- Volume: [vwap](#vwap--volume-weighted-average-price) · [rvol](#rvol--relative-volume) · [volume_profile](#volume_profile--value-area-and-point-of-control)
- Learned: [ai](#ai--llm-advisor) · [ml](#ml--learned-classifier)
- [Combining votes](#combining-votes)
- [Gates: trend gate, deny gate, higher timeframe](#gates)
- [Confirmation and minimum holding time](#confirmation-and-minimum-holding-time)
- [Per-symbol parameters](#per-symbol-parameters)
- [Choosing a detector set](#choosing-a-detector-set)

---

## From ticks to a decision

1. **Bars.** Live ticks are aggregated into candles of `engine.bar_interval`
   (1 minute by default). A quiet interval with no ticks still produces a
   flat, zero-volume bar, so that every period really covers the time it
   claims. A gap longer than 90 minutes is treated as a closed market and not
   filled. The engine keeps up to 3,000 bars per symbol.
2. **Warmup.** On start, each symbol is seeded with history from Yahoo. Until
   a detector has enough bars it votes HOLD (`warming up`).
3. **Evaluation.** Every `engine.eval_interval` (30 s) each detector reads
   the bars and returns an **action** (BUY, SELL, HOLD) and a **strength**
   between 0 and 1.
4. **Combining.** The BUY detector set and the SELL detector set are each
   tallied and merged by their combine mode.
5. **Gates.** Trend gate, higher-timeframe gate, deny gate and the minimum
   strength can turn a BUY or SELL into HOLD.
6. **Confirmation.** The action must repeat on `confirm_buy`/`confirm_sell`
   consecutive evaluations.
7. **Sizing and risk.** The order is sized from the money-limit headroom and
   checked against limits, portfolio caps and protections.

Every decision carries a reason string listing every vote, for example:

```
rsi:BUY(0.60), macd:HOLD(0.00), vwap:SELL(0.30) => BUY by majority
```

**Protective exits are separate.** Stop-loss, trailing stop, take-profit and
the time barrier sell on price alone, before any detector runs, and nothing
here can block them.

## Detector families

Mixing families is the point. Three trend followers agreeing tells you less
than one trend follower and one volume confirmation agreeing.

| Family | Detectors | Question it answers |
|---|---|---|
| Trend | `ema_cross`, `macd`, `trend`, `supertrend`, `adx` | Which way is it moving? |
| Mean reversion | `rsi`, `bollinger`, `stochastic` | Has it gone too far? |
| Breakout | `donchian`, `atr` | Has it broken out of its range? |
| Volume | `vwap`, `rvol`, `volume_profile` | Is the move backed by participation? |
| Learned | `ai`, `ml` | What does a model make of all of it? |

Trend and mean-reversion detectors disagree by design: one buys strength, the
other buys weakness. Combining both families under `unanimous` therefore
trades rarely.

Notation below: *close* is the bar's closing price, *n* the period, strength
is clamped to 0…1.

---

## Trend detectors

### `ema_cross` — EMA crossover

| Setting | Default |
|---|---|
| `fast_ma` | 12 |
| `slow_ma` | 26 |

**Calculation.** Two exponential moving averages of the close:
`EMAₜ = α·closeₜ + (1−α)·EMAₜ₋₁` with `α = 2/(n+1)`.

**Vote.** Fast above slow → **BUY**; fast below slow → **SELL**.
Strength = `|fast − slow| / slow × 15` (a 2% gap ≈ 0.3, ≈6.7% saturates).

**Character.** Always has an opinion, cheap, and late by construction: it
confirms a move that has already started. Pair it with something earlier.
`fast_ma` must be smaller than `slow_ma`.

> EMAs depend on their starting seed: a short window and a long history
> disagree for the first 3–4 periods. The bot reads enough history for the
> seed to decay.

### `macd` — moving-average convergence/divergence

| Setting | Default |
|---|---|
| `macd_fast` | 12 |
| `macd_slow` | 26 |
| `macd_signal` | 9 |

**Calculation.** MACD line = EMA(fast) − EMA(slow); signal line = EMA of the
MACD line over `macd_signal`; histogram = MACD − signal.

**Vote.** Histogram > 0 → **BUY**; < 0 → **SELL**.
Strength = `|histogram| / price × 20`, so the same relative move votes with
the same conviction on a 3-unit and a 3,000-unit share.

**Character.** Turns when the *rate* of a trend changes, slightly ahead of
`ema_cross`; whipsaws more in flat markets.

### `trend` — least-squares regression

| Setting | Default |
|---|---|
| `trend_period` | 1950 (about one US trading week of 1-minute bars) |
| `trend_threshold` | 0.01 (1%) |
| `trend_gate` | `true` |

**Calculation.** Fits a straight line `y = a + b·t` through up to
`trend_period` closes (at least 20). The implied move over the window is
`b·(n−1) / a`, i.e. the end-to-end change of the fitted line relative to its
starting level, so the threshold means the same on any price. (If the
intercept is below 1% of the price, the last close is used as the base.) R²
measures how well the line fits.

**Vote.** Move ≥ `trend_threshold` → **BUY**; ≤ −threshold → **SELL**;
otherwise HOLD. Strength = `min(1, |move| × 20) × R²`, so a noisy drift votes
weakly even when it ends higher.

**Character.** Slow and stable; the backbone of the default strategy. With
`trend_gate: true` it also acts as a **veto** (see [Gates](#gates)).

### `supertrend`

| Setting | Default |
|---|---|
| `supertrend_period` | 10 |
| `supertrend_mult` | 3 |

**Calculation.** A band at `(high+low)/2 ± mult × ATR(period)` that ratchets
in the trend's direction and flips side when the close crosses it.

**Vote.** Price above the band (uptrend) → **BUY**; below → **SELL**.
Strength = `|price − band| / band × 20`.

**Character.** Volatility-scaled: holds through ordinary wobble on a calm
instrument, turns fast on a violent one. Raise `supertrend_mult` for fewer
flips.

### `adx` — Average Directional Index

| Setting | Default |
|---|---|
| `adx_period` | 14 |
| `adx_threshold` | 25 |

**Calculation.** Wilder's directional movement: +DI and −DI measure upward
and downward range expansion; ADX is the smoothed spread between them, i.e.
**trend strength regardless of direction**.

**Vote.** ADX below the threshold → HOLD ("no trend"). Above it: +DI > −DI →
**BUY**, −DI > +DI → **SELL**. Strength = `(ADX − threshold) / 50`.

**Character.** The only detector that asks *whether* there is a trend before
saying which way. Silent in chop (where mean reversion works) and vocal in
trends (where it does not), which makes it a good companion.

---

## Mean-reversion detectors

### `rsi` — Relative Strength Index

| Setting | Default |
|---|---|
| `rsi_period` | 14 |
| `rsi_oversold` | 30 |
| `rsi_overbought` | 70 |
| `rsi_mode` | `midline` |

**Calculation.** `RSI = 100 − 100 / (1 + RS)`, where RS is the ratio of
Wilder-smoothed average gains to average losses over `rsi_period` bars.

**Vote, `midline` mode (default).** A graded vote around 50:
below 50 → **BUY** with strength `(50 − RSI) / (50 − oversold)`;
above 50 → **SELL** with strength `(RSI − 50) / (overbought − 50)`.
Strength reaches 1 at the oversold/overbought line. It **always votes**.

**Vote, `extremes` mode.** Only at the extremes:
RSI ≤ oversold → **BUY**, strength `(oversold − RSI)/30`;
RSI ≥ overbought → **SELL**, strength `(RSI − overbought)/30`;
in between → HOLD.

**Character.** `rsi_mode` matters more than any threshold. In `midline` mode
RSI always has an opinion, which under `unanimous` means it can always block.
If a `unanimous` strategy never fires, switch RSI to `extremes` first.

### `bollinger` — Bollinger Bands

| Setting | Default |
|---|---|
| `bb_period` | 20 |
| `bb_stddev` | 2 |

**Calculation.** Middle = SMA(close, n); bands = middle ± k·σ, with σ the
standard deviation of the closes over n.

**Vote.** Close at or below the lower band → **BUY**; at or above the upper
band → **SELL**; inside → HOLD. Strength = `distance beyond the band / band
width + 0.5` (so a touch already counts 0.5).

**Character.** Bands widen in volatile markets and narrow in calm ones.
Failure mode: a strong trend riding the upper band reads as "too far up,
sell".

### `stochastic` — stochastic oscillator

| Setting | Default |
|---|---|
| `stoch_k_period` | 14 |
| `stoch_d_period` | 3 |
| `stoch_oversold` | 20 |
| `stoch_overbought` | 80 |

**Calculation.** `%K = 100 × (close − lowest low) / (highest high − lowest
low)` over `stoch_k_period`; `%D` = moving average of %K over
`stoch_d_period`.

**Vote.** %K ≤ oversold → **BUY**, strength `(oversold − %K)/oversold`;
%K ≥ overbought → **SELL**, strength `(%K − overbought)/(100 − overbought)`.

**Character.** Same question as RSI with different arithmetic (position in
the range rather than size of gains vs losses). They disagree often enough to
be worth running together.

---

## Breakout detectors

### `donchian` — Donchian channel

| Setting | Default |
|---|---|
| `donchian_period` | 20 |

**Calculation.** Upper = highest high, lower = lowest low over the last
`donchian_period` bars.

**Vote.** Close above the upper line → **BUY**; below the lower → **SELL**.
Strength = `distance beyond the line / channel width + 0.4`.

**Character.** The oldest trend-following rule and still one of the sharpest.
Buys strength; expect it to disagree with every mean-reversion detector.

### `atr` — volatility breakout

| Setting | Default |
|---|---|
| `atr_period` | 14 |
| `atr_mult` | 1.5 |

**Calculation.** ATR = Wilder average of the true range
`max(high−low, |high−prev close|, |low−prev close|)`.

**Vote.** Change from the previous close ≥ `atr_mult × ATR` → **BUY**;
≤ −`atr_mult × ATR` → **SELL**. Strength = `|move| / (2 × atr_mult × ATR)`.

**Character.** An unusual move *for this instrument*, which makes it
comparable across a calm ETF and a volatile small cap. A confirmation, not a
prediction.

---

## Volume detectors

> **Live volume is not real volume.** The live quote stream carries no trade
> sizes, so a live bar's "volume" is its **tick count**, while backtests use
> real share volume. `vwap`, `rvol` and `volume_profile` therefore behave
> differently live than in a backtest. Weight them accordingly, or rely on
> the other families for live decisions.

### `vwap` — volume-weighted average price

| Setting | Default |
|---|---|
| `vwap_period` | 20 |

**Calculation.** `VWAP = Σ(typical price × volume) / Σ volume` over the
window, with typical price = (high + low + close)/3.

**Vote.** Price above VWAP → **BUY**; below → **SELL**.
Strength = `|price − VWAP| / VWAP × 25`.

### `rvol` — relative volume

| Setting | Default |
|---|---|
| `rvol_period` | 20 |
| `rvol_threshold` | 1.5 |

**Calculation.** Current bar volume ÷ average volume of recent bars **that
actually traded** (empty bars are excluded, or a thin instrument would read
every traded bar as a surge).

**Vote.** Below the threshold → HOLD. Above it, the direction of the latest
close-to-close move → **BUY** or **SELL**. Strength = `(RVOL − threshold) / 3`.

**Character.** Pure confirmation: no view on direction until something moves.

### `volume_profile` — value area and point of control

| Setting | Default |
|---|---|
| `vp_window` | 120 |
| `vp_buckets` | 24 |
| `vp_value_area_pct` | 0.7 |

**Calculation.** Closes in the window are bucketed by price and weighted by
volume. The **point of control (POC)** is the busiest bucket; the **value
area** is the price range around it holding `vp_value_area_pct` of the volume.

**Vote.** Price below the value area → **BUY**; above → **SELL** (expecting a
return to value). Strength = `distance outside / value-area width + 0.4`.

**Character.** The most expensive detector and the most sensitive to the
live-volume caveat.

---

## Learned detectors

### `ai` — LLM advisor

Sends the language model a compact, normalised snapshot of the same readings
the other detectors use (returns over 1/5/20 bars, EMA spread, RSI, MACD
histogram, Bollinger position, ATR%, ADX/±DI, stochastic, relative volume,
range position, regression trend and R²). No account, position or balance data
is ever sent. The answer must be JSON:
`{"action":"BUY|SELL|HOLD","confidence":0..1,"reason":"..."}`.

- **Never blocks trading.** Verdicts are cached per symbol and refreshed in
  the background at most every `ai.refresh_interval`.
- **Fails to HOLD.** Timeout, unreachable server, unparseable answer, stale
  verdict (`max_age`), confidence below `min_confidence`: all HOLD.
- **Kept on a leash.** `ai.max_strength` caps its contribution.
- **Backtests barely see it** unless `ai.blocking: true` (very slow).

Setup: [Broker and API Keys → AI advisor](Broker-and-API-Keys#ai-advisor).
Settings: [Configuration Reference → AI and ML](Configuration-Reference-Automation-and-Services#ai--llm-advisor).

### `ml` — learned classifier

A per-symbol **logistic regression** (not deep learning) over the same 16
normalised features, predicting whether the close `ml.horizon` bars ahead is
at least `ml.threshold` higher. Retrained every `retrain_every` bars on the
last `train_bars` bars.

- **Every prediction is out of sample:** it trains only on rows whose future
  is already known, then predicts the current bar.
- **Skill check:** a twin model is fitted on the older 3/4 of the window and
  votes on the newest 1/4. Unless its hit rate beats chance by `min_skill`,
  the detector votes HOLD and says why. Expect to see that often; bar-to-bar
  direction is close to unpredictable.
- Votes BUY when p(up) is `buy_prob − 0.5` above the window's base rally rate,
  SELL when `0.5 − sell_prob` below it. Strength is capped by
  `ml.max_strength`.

---

## Combining votes

Each detector in the active set votes. HOLD votes are not counted. Then the
BUY side and the SELL side are each judged by a **combine mode**:

| Mode | A side wins when… | Character |
|---|---|---|
| `majority` | it has strictly more votes than the other side | balanced default |
| `unanimous` | it has at least one vote and the other side has none | strict; HOLDs do not block, an opposing vote does |
| `weighted` | its summed (weighted) strength exceeds the other side's | lets strong signals outvote many weak ones |

The resulting strength is the average strength of the winning side's
detectors, the same scale for every mode. If both sides qualify, the
stronger one is taken, and a tie prefers **SELL**.

**Separate rules for entering and leaving.** The SELL side can use its own
detectors, combine mode and threshold:

```yaml
strategy:
  detectors: ["trend", "macd", "adx", "donchian"]   # to enter
  combine: "unanimous"
  min_strength: 0.30
  detectors_sell: ["ema_cross", "rsi"]               # to leave
  combine_sell: "majority"
  min_strength_sell: 0.15
```

Strict to enter, quick to exit.

**Weights.** `strategy.weights` multiplies a detector's strength when sides
are summed (missing = 1.0). A zero or negative weight mutes its strength
without removing its vote (it still counts under `majority`/`unanimous`).

```yaml
strategy:
  weights:
    trend: 2.0
    rsi: 0.5
```

**Minimum strength.** `min_strength` (BUY) and `min_strength_sell` (SELL,
−1 = same as BUY) turn weak winners into HOLD. Raising it is the simplest way
to trade less and better.

## Gates

Gates never add a vote. They can only turn a BUY or SELL into HOLD, and they
never affect protective exits.

### Trend gate

`strategy.trend_gate: true` (on by default) runs the regression `trend`
detector as a veto: **no buys in a downtrend, no strategy sells in an
uptrend**, whatever the other detectors say. `trend_period_sell` and
`trend_threshold_sell` give the SELL veto its own (e.g. shorter, faster)
parameters.

If the bot seems to ignore good signals in one direction, check this first.

### Deny gate

`strategy.deny_gate: true` adds a short-term BUY-only veto with two
independent checks:

1. **False breakout:** price is at a fresh `deny_breakout_period`-bar high
   but relative volume is below `deny_breakout_rvol_threshold`.
2. **Overextension:** a short stochastic %K (`deny_reversal_stoch_period`)
   is above `deny_reversal_overbought`.

Set either period to 0 to disable that check. SELL is never denied.

### Higher-timeframe confirmation

```yaml
strategy:
  htf_multiple: 15            # aggregate every 15 bars into one
  htf_detectors: ["trend"]
  htf_mode: "gate"            # "gate" vetoes counter-trend signals; "vote" adds an opinion
```

Detectors are re-run on genuinely coarser bars (15 one-minute bars become one
15-bar candle). Aggregation is by **bar count**, so it behaves the same live
and on any CSV. Cost: warmup grows `htf_multiple`-fold. A strategy whose
warmup exceeds the engine's 3,000-bar history is refused when saved. `ai` and
`ml` cannot be HTF detectors.

## Confirmation and minimum holding time

```yaml
engine:
  confirm_buy: 2       # the BUY must appear on 2 consecutive evaluations
  confirm_sell: 2
  keep_interval: 2h    # no STRATEGY sell within 2h of entry (protective exits still fire)
```

With `eval_interval: 30s`, `confirm_buy: 2` means the signal must persist for
about 30 seconds. In backtests the confirmation counts **bars**, not
evaluations, so a backtest with 1-minute bars waits longer than live does.

## Per-symbol parameters

A volatile small cap and a bond ETF rarely want the same settings:

```yaml
strategy_overrides:
  NVDA:
    min_strength: 0.45
  IBCI.DE:
    detectors: ["trend"]
    min_strength: 0.50
```

An override inherits every field it does not name; list fields such as
`detectors` are replaced whole. The Strategy screen's per-symbol optimizer
proposes overrides from a symbol's own history, and `autotune` (off by
default) writes them automatically.

## Choosing a detector set

There is no universally right set. Some starting points to backtest:

| Style | Detectors | Combine |
|---|---|---|
| Trend following (default) | `ema_cross, rsi, macd, trend` | `majority` |
| Conservative trend | `trend, macd, adx, supertrend` | `unanimous`, `min_strength: 0.3` |
| Breakout | `donchian, atr, rvol` | `majority` |
| Mean reversion in ranges | `rsi` (`rsi_mode: extremes`), `bollinger`, `stochastic` | `majority`, with `trend_gate` on to avoid buying a falling knife |

Validate any choice with a walk-forward test
([Backtesting and Optimization](Backtesting-and-Optimization#walk-forward-analysis)),
not with the in-sample leaderboard.

➡️ Next: **[Web UI](Web-UI)**
