# Configuration Reference: Engine, Exits and Protections

← [Configuration Reference](Configuration-Reference)

How the trading loop runs, how orders are executed, when positions are
closed, and the circuit breakers that stop the bot when things go wrong.
(The sizing keys of `engine:` are on
[Money Limits and Sizing](Configuration-Reference-Money-Limits-and-Sizing#position-sizing-engine).)

**Contents:** [engine](#engine) · [execution](#execution) · [entries](#entries) · [exits](#exits) · [calibrating ATR stops](#calibrating-atr-stops) · [protections](#protections) · [safety](#safety)

---

## engine

### Timing and the master switch

| Key | Default | Description |
|---|---|---|
| `engine.trading_enabled` | `false` | **The master switch.** `false` = dry run: signals are computed and decisions recorded as `dry-run`, no order is sent. `true` places real orders on the configured broker. Refused at startup unless `max_order_value` and `max_total_invested` are set. Env: `BOT_TRADING_ENABLED`. Toggled at runtime with the dashboard button or `POST /api/trading` (not saved to the file). |
| `engine.eval_interval` | `30s` | How often every symbol is re-evaluated. |
| `engine.bar_interval` | `1m` | Candle size built from live ticks. Every indicator period counts these bars. Coarser bars are less noisy and make ATR-based settings meaningful. |
| `engine.sync_interval` | `0s` | Minimum gap between background broker polls (account, positions, working orders). `0` = half of `eval_interval` for the portfolio, 15 s for working orders. Use `60s`+ on Trading 212. Order paths always sync right after a fill. |

### Holding and confirmation

| Key | Default | Description |
|---|---|---|
| `engine.keep_interval` | `0s` (example: `2h`) | Minimum holding time before a **strategy** sell is allowed. Protective exits still fire at once. `0` = off. |
| `engine.confirm_buy` | `1` (example: `2`) | Consecutive evaluations that must agree before buying. `1` = act at once. |
| `engine.confirm_sell` | `1` (example: `2`) | Same for selling. |

Live-editable as "Holding & confirmation" and via `PUT /api/behavior`.

### Market hours and price checks

| Key | Default | Description |
|---|---|---|
| `engine.market_hours_check` | `true` | Only place automated orders while the symbol's exchange is open (derived from the symbol suffix, or Saxo's trading calendar). A triggered **exit** outside hours waits for the open instead of hammering a closed venue. Holidays are not modelled; unknown venues count as open. |
| `engine.pre_open_window` | `5m` | Also allow orders this long before the open. |
| `engine.venue_price_check` | `true` | Re-confirm the price from market data right before an automated order (the feed may lag, or be another listing or currency) and use it for sizing and risk. |
| `engine.max_price_deviation` | `0.02` | Block an automated **buy** if the confirmed venue price differs more than this (2%) from the signal price. `0` = never block. |

## execution

How an approved order reaches the venue. **Protective exits ignore all of
this and always go to market**: when a stop fires, filling matters more than
filling well.

| Key | Default | Description |
|---|---|---|
| `engine.execution.type` | `""` (= `market`) | `market` or `limit`. A `limit` order is placed passively (below the market for a buy) to earn the spread instead of paying it, at the risk of not filling. |
| `engine.execution.limit_offset_pct` | `0` (example: `0.0005`) | How far inside the touch the limit is placed (5 bps). `0` = at the reference price. |
| `engine.execution.limit_timeout` | `0` (= `2m`) | Give up on an unfilled limit order after this. |
| `engine.execution.market_fallback` | `false` (example: `true`) | After the timeout, re-send the unfilled remainder as a market order. A fallback **buy** is re-authorised against the limits and trading switch at that moment. **Set it explicitly** if you use limit orders. |
| `engine.execution.slice_notional` | `0` | Split orders larger than this value into child orders of at most this size. `0` = off. |
| `engine.execution.max_slices` | `0` (= `5`) | Maximum number of child orders. |

Broker support matters:

- **Saxo** places real limit orders and can list and cancel them; children are
  paced by `safety.min_order_interval`.
- **Trading 212** has no limit endpoint: a `limit` order is sent as market
  (noted once on the Diagnostics screen).
- **Alpaca** and the **simulator** (and therefore test mode) cannot list or
  cancel resting orders, so `limit` falls back to market orders there.

## entries

| Key | Default | Description |
|---|---|---|
| `engine.allow_pyramiding` | `false` | `false`: one entry per symbol until it is exited. `true`: repeated BUY signals may add to an open position. |
| `engine.skip_full_slots` | `false` | When `max_open_positions` is reached, skip evaluating symbols that are not held (they could not be bought anyway). Saves LLM and ML work; held symbols are always evaluated. |
| `engine.scale_in.enabled` | `false` | **Averaging down** on a capped schedule. Read the warning below before enabling. |
| `engine.scale_in.step_pct` | `0` (example: `0.03`) | Add when the price is this far below the **average** entry. Required > 0. |
| `engine.scale_in.max_adds` | `0` (example: `2`) | Hard cap on adds per position. **Required** > 0 when enabled. |
| `engine.scale_in.size_pct` | `0` (example: `0.5`) | Each add as a fraction of a normal order. Must be > 0 and **≤ 1** (larger would be martingale sizing; refused). |
| `engine.scale_in.require_signal` | `false` (example: `true`) | Only add while the strategy still says BUY. Off = buy purely because the price fell. |

> ⚠️ **Scale-in is averaging down.** It improves the entry of every trade
> that recovers and enlarges every trade that does not, converting a series
> of small losses into fewer, larger ones. The stop-loss still applies to the
> enlarged position. Backtest it before using it.

Live-editable as "Entries" and via `PUT /api/settings/entries`.

---

## exits

Protective exits are checked on every evaluation **before** any strategy
signal, and a triggered exit always wins. They sell on price alone.
Percentages are fractions; `0` disables a rule.

| Key | Default | Description |
|---|---|---|
| `exits.enabled` | `true` | Master switch for every rule below. |
| `exits.bypass_trading_halt` | `false` | `false`: when trading is off (toggle, protection halt or circuit breaker), protective exits are recorded as `dry-run` like every other order. `true`: stop-loss, trailing stop, take-profit, max-hold and scale-out keep sending **real** sell orders while trading is off. Strategy entries and exits still respect the halt. |
| `exits.stop_loss_pct` | `0.05` | Sell when the price falls this far below the average entry. |
| `exits.trailing_stop_pct` | `0.08` | Sell when the price falls this far below the highest price since entry. |
| `exits.take_profit_pct` | `0.20` | Sell when the price rises this far above the entry. |
| `exits.atr_period` | `0` (= `14`) | ATR lookback for the volatility-adaptive stops. |
| `exits.atr_stop_mult` | `0` | Stop this many ATRs below entry. With `stop_loss_pct` also set, the **wider** stop wins (the percentage is a floor). `0` = off. See [calibration](#calibrating-atr-stops). |
| `exits.atr_trail_mult` | `0` | Trail this many ATRs below the peak; the wider trail wins. `0` = off. |
| `exits.trailing_offset_pct` | `0` | **Two-stage trail:** once the position is up this much… |
| `exits.trailing_tight_pct` | `0` | …trail this much below the peak instead of `trailing_stop_pct`. `0` = single stage. |
| `exits.trailing_only_after_offset` | `false` | `true`: no trailing stop at all until `trailing_offset_pct` is reached (only the stop-loss protects before that). |
| `exits.max_hold` | `0s` | Close the position unconditionally after this long (wall clock from entry: weekends count; `720h` = 30 calendar days). `0s` = off. |
| `exits.partial_take_profit` | `[]` | **Scale-out ladder:** list of `{profit_pct, sell_pct}`. Each rung sells `sell_pct` of the **original** size once, at `profit_pct` gain. Rungs must sum to ≤ 1. |
| `exits.roi` | `{}` | **Time-decaying profit target:** map of holding time → required gain. Whichever of this and `take_profit_pct` is nearer wins. Keys are Go durations **without a dot** (`"90m"`, not `"1.5h"`). |

```yaml
exits:
  enabled: true
  stop_loss_pct: 0.05
  trailing_stop_pct: 0.10
  trailing_offset_pct: 0.05        # once up 5%…
  trailing_tight_pct: 0.02         # …trail 2% below the peak
  take_profit_pct: 0.20
  max_hold: 240h
  partial_take_profit:
    - profit_pct: 0.05
      sell_pct: 0.33
    - profit_pct: 0.12
      sell_pct: 0.33
  roi:
    "0s": 0.10
    "30m": 0.05
    "2h": 0.02
    "6h": 0
```

Rules that matter:

- Downside rules (stop, trail) always outrank targets and the ladder; when a
  bar touches both, the stop wins.
- Protective exits always go to market and are never blocked by limits,
  portfolio caps or protections.
- With `engine.market_hours_check`, an exit triggered while the venue is
  closed waits for the open.
- Adding to a position (pyramiding, scale-in) re-bases the trailing stop to
  the new average entry, keeping the previous trail level as a floor.
- The live engine and the backtester use the **same** exit rule engine.

Live-editable as "Exits" and via `PUT /api/settings/exits`.

### Calibrating ATR stops

The textbook `atr_stop_mult: 2` assumes **daily** bars. ATR averages
*per-bar* ranges, so on 1-minute bars it is tiny. Measured on AAPL, against
a 5% `stop_loss_pct`:

| `bar_interval` | `atr_period` | ATR / price | multiple needed to exceed a 5% stop |
|---|---|---|---|
| 1m | 14 | 0.074% | 68× |
| 1m | 390 | 0.096% | 52× |
| 15m | 14 | 0.296% | 17× |
| 1h | 14 | 0.787% | 6× |
| 1d | 14 | 2.422% | 2× |

Lengthening `atr_period` on 1-minute bars does not help. The honest options
are: keep `atr_stop_mult: 0`, lower `stop_loss_pct` until an ATR multiple can
reach it, or trade a coarser `bar_interval`. This also decides whether risk
sizing does anything (it only scales when the ATR stop is the wider one).

---

## protections

Circuit breakers on **outcomes over time**, independent of the per-order
limits. They gate **entries only**: an exit is never blocked.

| Key | Default | Description |
|---|---|---|
| `protections.enabled` | `true` | Master switch. |
| `protections.cooldown_after_loss` | `30m` | No new entry in a symbol for this long after it closed at a loss. |
| `protections.stop_guard_trades` | `4` | N protective stop-outs of one symbol… |
| `protections.stop_guard_lookback` | `24h` | …within this window… |
| `protections.stop_guard_lock` | `4h` | …lock that symbol for this long. |
| `protections.low_profit_trades` | `0` | **Low-profit guard:** N closed trades in one symbol… (0 = off) |
| `protections.low_profit_lookback` | `0s` (example: `168h`) | …within this window… |
| `protections.low_profit_min_pnl` | `0` | …netting no more than this… |
| `protections.low_profit_lock` | `0s` (example: `24h`) | …lock that symbol for this long. |
| `protections.max_drawdown_pct` | `0.20` | **Halt all automated trading** when equity falls this far below its peak (realised + unrealised). |
| `protections.max_daily_loss_pct` | `0.08` | **Halt** after losing this much of the day's starting equity. |
| `protections.max_realized_drawdown_pct` | `0` | **Halt** when cumulative *realised* P&L (closed trades only) falls this far below its own peak. `0` = off. |
| `protections.drop_after_losses` | `0` | After N **consecutive** losing closes, remove the symbol from the watchlist and comment it out in `watchlist:` (with reason and date). A win resets the count; a held symbol is never dropped. `0` = never. |

Behaviour:

- **Halts are sticky.** They stay until you resume on the Diagnostics screen
  or with `POST /api/protections/resume`, which also re-bases the drawdown
  peak to current equity. A protection that cleared itself on a timer would
  let an unattended bot walk back into whatever was draining it.
- **One trade, one verdict.** Cooldown, stop guard and low-profit guard judge
  a round trip once, on its net P&L, when the position is fully closed.
- **Deposits and withdrawals look like P&L.** A withdrawal can trip a halt
  (safe); a same-day deposit can hide that day's losses from
  `max_daily_loss_pct` (not safe). Move money while trading is off; after a
  withdrawal use `POST /api/protections/resume?rebase=1`.
- Editing the thresholds keeps an active halt and existing locks.
- Halt state is saved and survives a restart.

Live-editable as "Protections" and via `PUT /api/settings/protections`.

---

## safety

| Key | Default | Description |
|---|---|---|
| `safety.max_orders_per_min` | `20` | **Circuit breaker:** if the engine submits this many automated orders within a rolling minute, automated trading is switched **off** until you re-enable it. Also ends an active test mode and records a `halted` event. Manual orders do not count; exits are never refused by it. `0` = off. Set it well below anything a healthy bot does (a few per minute). |
| `safety.min_order_interval` | `1.1s` | Minimum gap between submissions, enforced by the **Saxo** adapter (Saxo allows about one order per second per session). Orders queue behind it. Other brokers pace themselves. |
