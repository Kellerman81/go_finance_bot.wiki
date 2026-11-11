# Configuration Reference: Money Limits and Sizing

← [Configuration Reference](Configuration-Reference)

How much the bot may spend, how large each order is, how concentrated the
book may become, and what trading costs. These are the settings that decide
how much money is at risk. Read them carefully.

**Contents:** [limits](#limits) · [Position sizing (engine)](#position-sizing-engine) · [portfolio](#portfolio) · [sectors and asset_classes](#sectors-and-asset_classes) · [costs](#costs)

---

## limits

Hard limits enforced on **every order**, automated and manual, by the risk
manager. An order that exceeds one is **clamped down**; one that cannot be
evaluated or has no headroom is **refused** (fail closed). Limits gate
**buys only**: sells and protective exits are never blocked.

Each limit except `max_open_positions` exists twice: as a **fixed amount**
and as a **`_pct` fraction of current equity** (cash + holdings).

- `0` means "not set" for either half.
- With both set, the **tighter** one binds (for `cash_reserve`, a floor, the
  **larger** one).
- If equity is not known yet, the fixed amounts stand.

| Key | Default | Description |
|---|---|---|
| `max_total_invested` | `10000` | Cap on the total market value of all positions. **Required** (amount or pct) when trading is enabled. |
| `max_total_invested_pct` | `0` | …as a fraction of equity (`0.95` = 95%). |
| `max_per_position` | `1000` | Cap on the market value held in one symbol. |
| `max_per_position_pct` | `0` | …as a fraction of equity. |
| `max_order_value` | `500` | Cap on one order's value. **Required** (amount or pct) when trading is enabled. |
| `max_order_value_pct` | `0` | …as a fraction of equity. |
| `max_daily_spend` | `2000` | Cap on the total value of buys per UTC day, commission included. |
| `max_daily_spend_pct` | `0` | …as a fraction of equity. |
| `cash_reserve` | `100` | Cash that must always stay uninvested. |
| `cash_reserve_pct` | `0` | …as a fraction of equity. The **larger** of the two wins. |
| `max_open_positions` | `50` | Maximum number of distinct symbols held at once. |

**The defaults assume a ~10,000 account.** On a smaller account they are not
a limit at all; set them before connecting a broker.

Orders still in flight (a resting limit order, an unconfirmed order) count
against `max_total_invested`, `max_open_positions` and the symbol's
`max_per_position`, so a second buy cannot spend headroom the first one
already claimed.

### Three ways to write a limit

| Written as | Behaviour |
|---|---|
| `max_total_invested: 950` | fixed ceiling, whatever the account does |
| `max_total_invested_pct: 0.95` | scales with the account forever |
| both | "95% of equity, but never more than 950" |

```yaml
# "use 95%, up to 5000" — usually the best choice
limits:
  max_total_invested: 5000
  max_total_invested_pct: 0.95
```

| Equity | Resolves to | Binding half |
|---|---|---|
| 1,000 | 950 | 95% |
| 5,000 | 4,750 | 95% |
| 6,000 | 5,000 | the 5,000 ceiling |
| 50,000 | 5,000 | the 5,000 ceiling |

A book that scales itself with no edits as the account grows:

```yaml
limits:
  max_total_invested: 0
  max_total_invested_pct: 0.95
  max_per_position: 0
  max_per_position_pct: 0.20
  max_order_value: 0
  max_order_value_pct: 0.20
  max_daily_spend: 0
  max_daily_spend_pct: 0.40
  cash_reserve: 0
  cash_reserve_pct: 0.05
  max_open_positions: 10
```

Equity includes unrealised P&L, so a winning book raises its own percentage
limits. That is what a percentage allocation means; tighter limits never
block exits.

Live-editable on the Settings screen and via `PUT /api/limits`.

---

## Position sizing (engine)

There is **no fixed order size**. Each buy starts from the **headroom**, the
smallest of: `max_order_value`, what is left of `max_per_position`, the
position slot (below), what is left of `max_total_invested`, of
`max_daily_spend` and of cash above `cash_reserve`. Then risk scaling may
shrink it.

| Key | Default | Description |
|---|---|---|
| `engine.min_positions` | `0` (example: `4`) | Spread the investable budget over at least N positions: no single position may exceed `investable / N`, where investable = equity − `cash_reserve`, capped at `max_total_invested`. `0` = no global split. Refined per asset class by `portfolio.min_positions_per_asset_class`. |
| `engine.max_risk_size_usd` | `0` | Absolute cap on what sizing may produce, whatever the limits allow. `0` = none. |
| `engine.min_order_size_usd` | `0` | Smallest order worth placing. An order sized below it is **refused**, never rounded up. `0` = no minimum. |

**Risk scaling** is always on when a stop exists. The headroom is multiplied
by `stop_loss_pct ÷ actual stop distance`. With only a percentage stop that
ratio is exactly 1 (no effect); it starts working once an ATR stop
(`exits.atr_stop_mult`) can be wider than `stop_loss_pct`, which on 1-minute
bars practically never happens (see
[Exits → calibrating ATR stops](Configuration-Reference-Engine-Exits-and-Protections#calibrating-atr-stops)).
Scaling can only shrink an order, never enlarge it.

If ATR is so large that an ATR stop would fall below zero, a new entry is
refused.

Live-editable via the Settings screen ("Position sizing") and
`PUT /api/sizing`.

---

## portfolio

Concentration caps that per-order limits cannot see. Ten tech stocks at 300
each is not a diversified 3,000 book; it is one 3,000 bet. Off by default.

| Key | Default | Description |
|---|---|---|
| `portfolio.enabled` | `false` | Master switch for every cap below. |
| `portfolio.max_per_sector` | `0` | Max combined market value per sector label. `0` = no cap. |
| `portfolio.max_positions_per_sector` | `0` | Max distinct symbols per sector. `0` = no cap. |
| `portfolio.sector_caps_per_asset_class` | `false` | Count the two sector caps **within each asset class**, so a tech ETF and a tech stock do not compete for one slot. Off = a sector is one bucket across all wrappers (stricter). Also applies to the screener's `max_symbols_per_sector`. |
| `portfolio.correlation_threshold` | `0` (example: `0.8`) | Above this correlation of bar returns, two symbols count as the same bet. |
| `portfolio.max_correlated_positions` | `0` | How many held symbols may be correlated above the threshold with a new buy. `0` = no cap. |
| `portfolio.correlation_lookback` | `0` (example: `200`) | Bars to correlate over. |
| `portfolio.max_pct_per_asset_class` | `{}` | Share of equity per asset class as a **fraction**, e.g. `{stock: 0.70, etf: 0.30}`. **`0` or missing = no cap** (not "blocked"). The reserved key `unclassified` budgets symbols nothing could classify. |
| `portfolio.min_positions_per_asset_class` | `{}` | Split each class's budget into at least N position slots, e.g. `{stock: 2, etf: 3}`. A ceiling per position, not a target. A class named here needs a `max_pct_per_asset_class` entry when the block is enabled, and the sum must not exceed `engine.min_positions` (if set). |

How the caps behave:

- **Sector and correlation caps** refuse a buy (recorded as `blocked`). They
  do **not** apply to topping up a symbol already held, nor to manual orders.
- **The asset-class cap** refuses buys once a class is at its share, and it
  **does** apply to top-ups and scale-ins. It does not apply to manual orders.
- **Per-class slots** (`min_positions_per_asset_class`) **size orders down**
  rather than refusing them, apply to every buy including manual orders, and
  are clamped against what the symbol already holds.
- A symbol with no sector is exempt from the sector caps; a symbol with no
  history passes the correlation check. Exits are never gated.

**How a slot is sized.** With a class share: `share × investable / N`. For
`stock: 0.70` and `stock: 2` on a 1,000 book with `cash_reserve: 50`:
`0.70 × 950 / 2 = 332.50` per position. Without a share: an equal cut of what
the named shares leave unclaimed.

**Which classes exist.** `stock`, `etf` (incl. ETC/ETN and bond ETFs), `fund`,
`bond`, `crypto`, `option`, `future`, `cfd`, `currency`, `index`, plus the
reserved `unclassified`. Aliases are folded (`ETF`, `ETFs` → `etf`; `equity`,
`stocks` → `stock`). **Only `stock` and `etf` can actually be traded**: the
bot is long-only and its broker adapters are cash-equity only, so a cap on any
other class never binds.

```yaml
portfolio:
  enabled: true
  max_positions_per_sector: 2
  correlation_threshold: 0.8
  max_correlated_positions: 2
  correlation_lookback: 200
  max_pct_per_asset_class:
    stock: 0.70
    etf: 0.30
    unclassified: 0.10
  min_positions_per_asset_class:
    stock: 3
    etf: 2
```

The **Positions** screen shows an allocation panel per class (value, share,
cap, headroom, *at cap*) computed exactly like the cap.

---

## sectors and asset_classes

You normally do **not** need these: the bot classifies every tracked symbol
from Yahoo's instrument data (falling back to the broker's instrument list)
and caches the result in its database. These maps are the **override layer**
and always win.

| Key | Default | Description |
|---|---|---|
| `sectors` | `{}` | Symbol → sector label. Auto-learned labels are Yahoo's sector names, lower-case (`technology`, `financial services`). Use the same words, or your labels form separate buckets. |
| `asset_classes` | `{}` | Symbol → asset class, to correct a classification or cover a symbol nothing can classify. |

```yaml
sectors:
  AAPL: technology
  XOM: energy
asset_classes:
  IWDA.AS: etf
  PRAJL.XC: stock
```

Editable in the Settings screen's portfolio form; saving rewrites these two
blocks whole (comments inside them are not kept).

---

## costs

The cost model is folded into sizing, the money limits (cash reserve and
daily spend include commission), the simulated broker and every backtest.
**All zero by default, which flatters every backtest.**

| Key | Default | Description |
|---|---|---|
| `costs.commission_pct` | `0` | Commission as a fraction of order value (`0.001` = 0.1%). |
| `costs.commission_flat` | `0` | Flat fee per order. |
| `costs.commission_min` | `0` | Minimum commission per order. Commission = `max(min, flat + pct × value)`. |
| `costs.spread_pct` | `0` | Full bid-ask spread as a fraction of price; half is paid on every fill. With `measure_spread` it is a **floor**. |
| `costs.slippage_pct` | `0` | Extra adverse price move per fill. |
| `costs.measure_spread` | `false` | Estimate each symbol's spread from its own bars (Corwin–Schultz high-low estimator) instead of one number for everything. Live uses the screener's estimates; backtests measure the series given. |

```yaml
costs:
  commission_flat: 1.0
  commission_min: 1.0
  spread_pct: 0.0005
  slippage_pct: 0.0002
  measure_spread: true
```

Never tune costs to make a backtest look better: they are a description of
your broker and market. The optimizer deliberately does not search them.
