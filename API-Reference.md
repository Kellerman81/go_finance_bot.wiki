# API Reference

Everything the web UI does goes through a JSON HTTP API under `/api`. You can
script, monitor and control the bot with it.

> ⚠️ **The API can place orders and switch live trading on.** Never expose it
> without `server.auth_token`. See
> [Initial Setup and Security](Initial-Setup-and-Security#3-secure-access-to-the-web-ui-and-api).

**Contents**

- [Conventions](#conventions)
- Read: [Status and metrics](#status-and-metrics) · [Portfolio and positions](#portfolio-and-positions) · [Signals, trades and performance](#signals-trades-and-performance) · [Live event stream](#live-event-stream) · [Chart data](#chart-data)
- Control: [Trading switch](#trading-switch) · [Test mode](#test-mode) · [Manual orders](#manual-orders) · [Native broker orders](#native-broker-orders) · [Position records](#position-records) · [Unconfirmed orders](#unconfirmed-orders)
- Configuration: [Watchlist](#watchlist) · [Money limits](#money-limits) · [Sizing](#sizing) · [Holding and confirmation](#holding-and-confirmation) · [Strategy](#strategy) · [Exits](#exits) · [Settings sections](#settings-sections)
- Subsystems: [Protections](#protections) · [Screener](#screener) · [Autotune](#autotune) · [Detectors, AI and ML](#detectors-ai-and-ml) · [Notifications](#notifications) · [Errors](#api-errors)
- [Endpoint index](#endpoint-index)
- [Scripting examples](#scripting-examples)

---

## Conventions

**Base URL.** `http://<host>:8080` (whatever `server.addr` is). All API
routes start with `/api`.

**Authentication.** When `server.auth_token` (or `BOT_AUTH_TOKEN`) is set,
every `/api` request needs the token:

```
Authorization: Bearer <token>
```

A `?token=<token>` query parameter is also accepted (for clients that cannot
set headers), but query strings end up in logs: prefer the header. Without a
valid token the API answers `401`.

**Writes must be JSON.** Any `POST`, `PUT`, `PATCH` or `DELETE` that has a
body must send `Content-Type: application/json`; otherwise the bot answers
`415 Unsupported Media Type`. (This blocks cross-site form posts.) Writes
without a body need no content type.

**Cross-site protection.** Browser requests whose `Origin` or
`Sec-Fetch-Site` names another site are refused with `403`. `curl` and
scripts, which send neither header, are not affected.

**Limits.** Request bodies are limited to 1 MiB.

**Responses.** JSON. Errors look like `{"error": "message"}` with a 4xx/5xx
status. Times are RFC 3339 strings; `"0001-01-01T00:00:00Z"` means "never".
Money values are in the account's (or the configured preferred) currency.
Settings use fractions for percentages (`0.05` = 5%); a few status fields
report percent instead, and say so below.

**Saving settings.** Write endpoints that change configuration apply the
change immediately **and** write it to `config.yaml`. If the write fails, the
change is still active and the response's `note` says
`"applied, but not saved to config.yaml: …"`.

**Health check.** `GET /health` is outside `/api`, needs no token, and is
meant for monitoring and container health checks:

```json
{"auth_required": true, "status": "ok"}
```

The examples below use:

```bash
export BOT=http://127.0.0.1:8080
export TOKEN=your-token
alias api='curl -sS -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"'
```

---

## Status and metrics

### `GET /api/status`

Engine state.

```json
{
  "running": true,
  "trading_enabled": false,
  "broker": "sim",
  "strategy": "combined[ema_cross,rsi,macd,trend|majority]",
  "symbols": 6,
  "spent_today": 381,
  "last_eval": "2026-11-11T14:02:30+01:00",
  "test_mode_active": false
}
```

When test mode is active, `test_mode_deadline` is included.

### `GET /api/metrics`

```json
{
  "ticks_ingested": 18234,
  "bars_completed": 912,
  "eval_cycles": 455,
  "orders_submitted": 3,
  "open_orders": 0,
  "last_eval_ms": 14,
  "last_eval_time": "2026-11-11T14:02:30+01:00"
}
```

### `GET /api/dashboard`

Status, portfolio snapshot, open positions, signals and metrics in one
response (what the Dashboard screen uses).

---

## Portfolio and positions

### `GET /api/positions`

The account as the broker reports it.

```json
{
  "cash": 9619,
  "equity": 10000,
  "invested": 381,
  "open_positions": 1,
  "holdings": {
    "AAPL": {
      "symbol": "AAPL",
      "qty": 2,
      "avg_price": 190.5,
      "last_price": 190.5,
      "market_value": 381,
      "unrealized_pl": 0
    }
  }
}
```

### `GET /api/open`

The bot's own **open-position records**: what it bought and has not sold.
These survive restarts and drive the exits.

```json
[
  {
    "symbol": "AAPL",
    "qty": 2,
    "orig_qty": 2,
    "entry_price": 190.5,
    "entry_time": "2026-11-11T13:08:46+01:00",
    "peak": 190.5,
    "entry_indicators": "[{\"name\":\"rsi\",\"action\":\"BUY\",…}]"
  }
]
```

### `GET /api/quotes`

Latest price per symbol: `{"AAPL": 190.5, "SAP.DE": 231.1}`.

### `GET /api/orderable`

For each watchlist symbol: can the broker trade it, and under which ticker.
Answers `400` for a broker without symbol resolution (`sim`, `alpaca`).

```json
[
  {"symbol": "SAP.DE", "orderable": true, "ticker": "SAPd_EQ"},
  {"symbol": "SPY", "orderable": false, "note": "instrument not found"}
]
```

---

## Signals, trades and performance

### `GET /api/signals`

Latest signal per symbol, sorted by symbol.

```json
[
  {"symbol": "AAPL", "action": "BUY", "strength": 0.42, "price": 190.5,
   "reason": "ema_cross:BUY(0.31), rsi:BUY(0.60), macd:SELL(0.02), trend:BUY(0.71) => BUY by majority"}
]
```

### `GET /api/trades`

Recent decisions, newest first.

```json
[
  {
    "time": "2026-11-11T13:08:46+01:00",
    "symbol": "AAPL",
    "side": "buy",
    "qty": 2,
    "price": 190.5,
    "value": 381,
    "status": "filled",
    "reason": "manual | buy authorised",
    "order_id": "sim-0654b85f2a621c77f8d5452c",
    "indicators": "[…detector snapshot as JSON…]",
    "strategy_config": "{…the strategy in force…}"
  }
]
```

| Field | Meaning |
|---|---|
| `status` | `filled`, `dry-run` (trading off), `blocked` (a limit or protection refused, see `reason`), `error` (the broker refused, see `error`), `halted`, `cancelled`, `modified`, `bracket-submitted`, … |
| `pnl`, `pnl_pct`, `win` | on closing sells: realised P&L net of costs |
| `indicators` / `entry_indicators` | JSON-encoded detector snapshot at the decision / at entry |
| `strategy_config` | JSON-encoded strategy the decision was made with |
| `simulated` | `true` for test-mode trades |

### `GET /api/stats?period=week|month|all`

Realised performance of closed trades (default `week`).

```json
{
  "period": "month",
  "since": "2026-10-12T14:00:00+02:00",
  "trades": 14,
  "wins": 8,
  "losses": 6,
  "win_rate_pct": 57.1,
  "total_pnl": 212.4,
  "avg_win": 61.2,
  "avg_loss": -46.2,
  "by_symbol": [ … ]
}
```

---

## Live event stream

### `GET /api/events`

[Server-Sent Events](https://developer.mozilla.org/docs/Web/API/Server-sent_events).
Each event has a type and a JSON payload:

| Event | When | Payload |
|---|---|---|
| `signal` | a symbol's signal action changed | `{"type","time","symbol","signal":{symbol,action,strength,price,reason}}` |
| `trade` | a trade record was produced | `{"type","time","symbol","trade":{…trade record…}}` |
| `ping` | every 25 s, keep-alive | `{"t": <unix seconds>}` |

```bash
curl -N -H "Authorization: Bearer $TOKEN" $BOT/api/events
```

A slow consumer has events dropped rather than slowing the bot. Behind a
reverse proxy, disable response buffering (see
[Initial Setup](Initial-Setup-and-Security#33-reach-it-remotely-vpn-first-reverse-proxy-second)).

---

## Chart data

### `GET /api/chart/:symbol?bars=240&res=1`

Candles plus this bot's own decisions inside the window. `bars` defaults to
240 (max 1000); `res` is `1`, `5`, `15`, `60` or `D`.

```json
{
  "symbol": "AAPL",
  "candles": [
    {"symbol": "AAPL", "time": "2026-11-11T13:06:00+01:00",
     "open": 187.89, "high": 188.2, "low": 186.68, "close": 186.97, "volume": 3241}
  ],
  "trades": [
    {"time": "2026-11-11T13:08:46+01:00", "side": "buy", "price": 190.5,
     "qty": 2, "status": "filled", "reason": "manual | buy authorised"}
  ]
}
```

---

## Trading switch

### `POST /api/trading`

```bash
api -X POST $BOT/api/trading -d '{"enabled": false}'
# {"trading_enabled": false}
```

Turning trading **on** is refused (`400`) unless the money limits are valid
for trading (`max_order_value` and `max_total_invested` set). This switch is
not persisted; the next start uses `engine.trading_enabled` from the file or
`BOT_TRADING_ENABLED`.

---

## Test mode

### `POST /api/testmode/start`

Opens a simulated window seeded from the real account. Optional body
`{"duration": "2h"}`; without one the configured `test_mode.duration` is used.

```json
{"active": true, "deadline": "2026-11-11T16:08:46+01:00"}
```

Refused (`400`) while a protection halt is active or a real limit order is
resting.

### `POST /api/testmode/stop`

Ends the window; from now on orders go to the **real** broker again.

```json
{"active": false, "deadline": "0001-01-01T00:00:00Z"}
```

---

## Manual orders

### `POST /api/orders`

A manual **market** order. It passes the money limits (it can be clamped or
refused) and the per-class position slot, but not the trading switch, the
order-rate breaker or the sector/correlation caps: a human order is treated as
an override.

```bash
api -X POST $BOT/api/orders -d '{"symbol":"AAPL","side":"buy","qty":2}'
```

| Field | Required | Notes |
|---|---|---|
| `symbol` | ✅ | normalised to upper case |
| `side` | ✅ | `buy` or `sell` |
| `qty` | ✅ | > 0; may be clamped by the limits |

Response: the trade record. A refusal by the limits comes back as `200` with
`"status": "blocked"` and a `reason`; invalid input or a broker error comes
back as `400` with `error` (and the `trade` record when there is one).

---

## Native broker orders

Bracket, modify and the open-order list need broker support; see the
[capability matrix](Broker-and-API-Keys#broker-capability-matrix). An
unsupported call answers `400` naming the broker.

### `GET /api/orders/open`

Working (unfilled) orders at the broker.

```json
[{"order_id":"5012","symbol":"SAP.DE","side":"buy","type":"Limit","qty":5,
  "price":229.5,"status":"Working","duration":"DayOrder"}]
```

### `POST /api/orders/bracket` (Saxo)

Entry plus attached stop-loss and take-profit. The entry passes the money
limits and the order-rate guard.

```bash
api -X POST $BOT/api/orders/bracket -d '{
  "symbol": "SAP.DE", "side": "buy", "qty": 5,
  "entry_type": "limit", "entry_price": 229.5,
  "stop_loss": 218, "take_profit": 250,
  "duration": "DayOrder"
}'
```

`entry_type` is `market` (default) or `limit`. For a long bracket
`stop_loss` must be below `take_profit`. Response:

```json
{"entry_id":"5012","stop_id":"5013","take_profit_id":"5014","orders":[…]}
```

### `PATCH /api/orders/:id` (Saxo)

Change price and/or quantity of a working order. Authorised like a new order.

```bash
api -X PATCH $BOT/api/orders/5012 -d '{"symbol":"SAP.DE","side":"buy","qty":5,"price":228,"type":"limit"}'
```

### `DELETE /api/orders/:id` (Saxo, Trading 212)

Cancel one or more orders; `:id` may be a comma-separated list.

```bash
api -X DELETE $BOT/api/orders/5012,5013
# {"cancelled": ["5012","5013"]}
```

---

## Position records

### `DELETE /api/open/:symbol`

Forget a position you closed **outside** the bot. Places no order, books no
P&L. `404` if there is no record.

### `POST /api/open/:symbol/adopt`

Create a record for a broker holding the bot does not know about, so its
exits, `max_hold` and P&L work. Places no order. `409` while an order for the
symbol is in flight; `404` if the broker holds nothing adoptable.

---

## Unconfirmed orders

Orders whose outcome the broker never confirmed. The bot does not guess:
they keep their reserved budget until you reconcile them.

### `GET /api/unconfirmed`

List them.

### `DELETE /api/unconfirmed/:id`

After checking your broker, mark one as reconciled and release its
reservation. `404` for an unknown id.

---

## Watchlist

### `GET /api/watchlist`

```json
{"symbols": ["AAPL", "MSFT"]}
```

### `POST /api/watchlist`

```bash
api -X POST $BOT/api/watchlist -d '{"symbols":["tsla"," amd "]}'
# {"symbols": ["AAPL","AMD","MSFT","TSLA"]}
```

Symbols are trimmed and upper-cased. New symbols are warmed up with history
and pinned (the screener will not drop them when `keep_manual` is on).

### `DELETE /api/watchlist/:symbol`

Stop tracking a symbol. A held position is not sold.

---

## Money limits

### `GET /api/limits`

```json
{
  "limits": {
    "max_total_invested": 10000, "max_total_invested_pct": 0,
    "max_per_position": 1000,    "max_per_position_pct": 0,
    "max_order_value": 500,      "max_order_value_pct": 0,
    "max_daily_spend": 2000,     "max_daily_spend_pct": 0,
    "cash_reserve": 100,         "cash_reserve_pct": 0,
    "max_open_positions": 50
  },
  "spent_today": 381
}
```

### `PUT /api/limits`

Replaces **all** limits (send the full object; a missing key becomes 0).
Validated; while trading is enabled, a set that would not be valid for
trading is refused.

```bash
api -X PUT $BOT/api/limits -d '{
  "max_order_value": 300, "max_total_invested": 5000, "max_per_position": 800,
  "max_daily_spend": 1500, "cash_reserve": 200, "max_open_positions": 10
}'
```

## Sizing

### `GET /api/sizing` · `PUT /api/sizing`

```json
{"min_positions": 4, "max_risk_size_usd": 0, "min_order_size_usd": 50}
```

All three must be ≥ 0; `min_positions` must be compatible with the
portfolio's per-class slots.

## Holding and confirmation

### `GET /api/behavior` · `PUT /api/behavior`

```bash
api -X PUT $BOT/api/behavior -d '{"keep_interval":"2h","confirm_buy":2,"confirm_sell":2}'
# {"keep_interval":"2h0m0s","confirm_buy":2,"confirm_sell":2,"note":""}
```

`confirm_*` ≥ 1, `keep_interval` ≥ 0.

## Strategy

### `GET /api/strategy`

```json
{
  "available": "adx,ai,atr,bollinger,donchian,ema_cross,macd,ml,rsi,rvol,stochastic,supertrend,trend,volume_profile,vwap",
  "strategy": { "detectors": ["ema_cross","rsi","macd","trend"], "combine": "majority",
                "min_strength": 0.25, "min_strength_sell": -1, "fast_ma": 12, "…": "…" }
}
```

### `PUT /api/strategy`

The body is applied **on top of** the current strategy: keys you leave out
keep their value; a map you send (e.g. `weights`) replaces the old one whole.
Every per-symbol override is re-applied on the new base. A strategy whose
warmup the engine could never complete is refused.

```bash
api -X PUT $BOT/api/strategy -d '{"detectors":["trend","macd","adx"],"combine":"unanimous","min_strength":0.3}'
```

## Exits

### `GET /api/exits` · `PUT /api/exits`

The protective-exit block. Kept for compatibility; `PUT /api/settings/exits`
is the newer form. `max_hold` is returned in **nanoseconds** here; `PUT`
accepts a duration string (`"72h"`) or nanoseconds. Like the strategy, the
body is merged onto the current settings.

## Settings sections

### `GET /api/settings`

Every live-editable block in one response: `costs`, `exits`, `entries`,
`protections`, `portfolio`, `sectors`, `asset_classes`, `screener`,
`autotune`, `test_mode`, `notify`, `ai`, `ml`, plus `screener_suggestions`
(the built-in starter universes). Secrets are shown as `********`. Durations
are strings (`"30m"`).

### `PUT /api/settings/:section`

Apply one block. `section` is one of `costs`, `exits`, `entries`,
`protections`, `portfolio`, `screener`, `autotune`, `test_mode`, `notify`,
`ai`, `ml`. Blocks are applied independently, so a rejected block never
half-applies another.

- `exits` and `screener` merge onto the current values (missing keys are kept).
  The other sections take the body as the complete block.
- A secret sent back as `********` keeps the stored value.
- The response is `{"applied": "<section>", "note": "…"}`; the note mentions
  settings that only take effect after a restart (screener and autotune
  intervals) and any failure to save to the file.

```bash
api -X PUT $BOT/api/settings/protections -d '{
  "enabled": true, "cooldown_after_loss": "30m",
  "stop_guard_trades": 4, "stop_guard_lookback": "24h", "stop_guard_lock": "4h",
  "max_drawdown_pct": 0.10, "max_daily_loss_pct": 0.03,
  "max_realized_drawdown_pct": 0, "low_profit_trades": 0,
  "low_profit_lookback": "168h", "low_profit_lock": "24h",
  "low_profit_min_pnl": 0, "drop_after_losses": 8
}'
```

---

## Protections

### `GET /api/protections`

```json
{
  "enabled": true,
  "halted": true,
  "halt_reason": "max drawdown 21.4% >= 20.0%",
  "halted_at": "2026-11-11T14:05:00+01:00",
  "peak_equity": 11842,
  "drawdown_pct": 21.4,
  "realized_pnl": -812,
  "realized_peak": 0,
  "realized_drawdown_pct": 0,
  "locked": { "TSLA": { "until": "2026-11-11T18:05:00+01:00", "reason": "stop-loss guard" } }
}
```

`drawdown_pct` and `realized_drawdown_pct` are in **percent** here (21.4 =
21.4%), unlike the configuration, which uses fractions. Lock reasons are
`cooldown after a loss`, `stop-loss guard` or `low-profit guard`.

### `POST /api/protections/resume`

Clear a halt and re-base the drawdown peak to current equity. If trading had
been switched off by the halt, it is switched back on (if the limits allow).
`409` when nothing is halted; add `?rebase=1` to re-base the peak anyway
(after a withdrawal, for example). `400` when protections are disabled.

### `DELETE /api/protections/lock/:symbol`

Release one symbol's cooldown, stop-guard or low-profit lock.

---

## Screener

### `GET /api/screener`

The last pass: when it ran, which symbols were selected and a verdict per
candidate (passed or failed, which filter, asset class, sector, resolution,
spread estimate, trend R², drawdown, cost multiple, probe result).

### `POST /api/screener/rescreen`

Run a pass now. `400` if the screener is disabled, `409` while a pass is
already running. Response: `{"screen": …, "watchlist": […]}`.

---

## Autotune

### `POST /api/autotune/run`

Start a full autotune pass in the background **now**, across every eligible
symbol. It writes winning configs into `strategy_overrides` without asking.
`409` if a search is already running. Response `{"started": true}`.

### `POST /api/autotune/exclude/:symbol`

`{"excluded": true}` adds the symbol to `autotune.exclude_symbols`,
`false` removes it.

### `POST /api/autotune/run-only/:symbol`

`{"included": true}` adds the symbol to the `autotune.run_only_for_symbols`
allow-list, `false` removes it. While that list is non-empty, every other symbol is skipped.

---

## Detectors, AI and ML

| Endpoint | Returns |
|---|---|
| `GET /api/detectors` | every detector's current call for every watchlist symbol, active or not: `{"AAPL":[{"name","action","strength","reason","enabled","enabled_sell"}…]}` |
| `GET /api/ai` | `{"enabled","provider","model","base_url","calls","errors","cached_symbols","last_verdict_at","last_error"}` |
| `GET /api/ml` | `{"enabled","symbols","trained","failures","horizon","avg_skill"}` |

## Notifications

### `GET /api/notify`

```json
{"enabled": true, "sinks": ["telegram","pushover"], "sent": 42, "failed": 0, "dropped": 0}
```

## API errors

### `GET /api/errors`

The last 300 outbound failures (data feed, broker, Yahoo, AI, alerts) and
one-off notices, newest first:

```json
[{"time": "…", "source": "yahoo", "message": "SAP.DE: 429 Too Many Requests"}]
```

---

## Endpoint index

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | liveness (no token) |
| GET | `/api/status` | engine status |
| GET | `/api/dashboard` | dashboard bundle |
| GET | `/api/metrics` | runtime counters |
| GET | `/api/events` | SSE stream |
| GET | `/api/quotes` | latest prices |
| GET | `/api/positions` | broker portfolio |
| GET | `/api/open` | bot position records |
| DELETE | `/api/open/:symbol` | forget a record |
| POST | `/api/open/:symbol/adopt` | adopt a broker holding |
| GET | `/api/signals` | latest signals |
| GET | `/api/trades` | decision log |
| GET | `/api/stats` | realised performance |
| GET | `/api/chart/:symbol` | candles + decisions |
| GET | `/api/detectors` | detector matrix |
| GET | `/api/ai` | AI advisor status |
| GET | `/api/ml` | ML detector status |
| GET | `/api/errors` | recent upstream errors |
| GET | `/api/unconfirmed` | unconfirmed orders |
| DELETE | `/api/unconfirmed/:id` | reconcile one |
| GET / POST | `/api/watchlist` | list / add symbols |
| DELETE | `/api/watchlist/:symbol` | remove a symbol |
| GET / PUT | `/api/limits` | money limits |
| GET / PUT | `/api/sizing` | sizing |
| GET / PUT | `/api/behavior` | holding & confirmation |
| GET / PUT | `/api/strategy` | strategy |
| GET / PUT | `/api/exits` | protective exits (legacy) |
| GET | `/api/settings` | all settings blocks |
| PUT | `/api/settings/:section` | one settings block |
| GET | `/api/protections` | protection state |
| POST | `/api/protections/resume` | clear a halt |
| DELETE | `/api/protections/lock/:symbol` | unlock a symbol |
| GET | `/api/screener` | last screening pass |
| POST | `/api/screener/rescreen` | screen now |
| GET | `/api/notify` | alert delivery |
| POST | `/api/autotune/run` | autotune pass now |
| POST | `/api/autotune/exclude/:symbol` | autotune exclusion |
| POST | `/api/autotune/run-only/:symbol` | autotune allow-list |
| POST | `/api/trading` | trading on/off |
| POST | `/api/testmode/start` | start test mode |
| POST | `/api/testmode/stop` | stop test mode |
| POST | `/api/orders` | manual market order |
| GET | `/api/orderable` | broker tradability |
| GET | `/api/orders/open` | working orders |
| POST | `/api/orders/bracket` | bracket order |
| PATCH | `/api/orders/:id` | modify order |
| DELETE | `/api/orders/:id` | cancel order(s) |

The web UI itself lives under `/v2/` (`/v2/f/:screen` renders a screen,
`/v2/form/*` takes form posts). Those routes are for the UI, not a stable
API.

## Scripting examples

**Emergency stop** (cron, a phone shortcut, a home-automation button):

```bash
curl -sS -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
     -d '{"enabled": false}' "$BOT/api/trading"
```

**Alert on a halt from an external monitor:**

```bash
curl -sS -H "Authorization: Bearer $TOKEN" "$BOT/api/protections" | jq -e '.halted == false' \
  || echo "bot is HALTED"
```

**Daily performance digest:**

```bash
curl -sS -H "Authorization: Bearer $TOKEN" "$BOT/api/stats?period=week" \
  | jq '{trades, win_rate_pct, total_pnl}'
```

**Python: follow the live stream**

```python
import json, requests

BOT, TOKEN = "http://127.0.0.1:8080", "your-token"
with requests.get(f"{BOT}/api/events", stream=True,
                  headers={"Authorization": f"Bearer {TOKEN}"}) as r:
    event = None
    for line in r.iter_lines(decode_unicode=True):
        if line.startswith("event:"):
            event = line.split(":", 1)[1].strip()
        elif line.startswith("data:") and event in ("signal", "trade"):
            print(event, json.loads(line[5:]))
```

➡️ Next: **[Backtesting and Optimization](Backtesting-and-Optimization)**
