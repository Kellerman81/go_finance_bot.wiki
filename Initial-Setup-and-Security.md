# Initial Setup and Security

This page takes a fresh installation to a bot that is **safe to reach** and
**safe to trade with**, in that order. Work through it top to bottom. Every
step is reversible on its own; doing them out of order is how the first thing
that works ends up being a live order against demo limits.

> Read **[Risk and Security Warnings](Risk-and-Security-Warnings)** first if
> you have not. This page tells you how to reduce risk, not that it is gone.

**Contents**

1. [Look around while it is offline](#1-look-around-while-it-is-offline)
2. [Where the configuration lives](#2-where-the-configuration-lives)
3. [Secure access to the web UI and API](#3-secure-access-to-the-web-ui-and-api)
4. [Keep secrets out of the file](#4-keep-secrets-out-of-the-file)
5. [Connect real market data](#5-connect-real-market-data)
6. [Choose what to trade](#6-choose-what-to-trade)
7. [Set money limits that fit your account](#7-set-money-limits-that-fit-your-account)
8. [Tell it what trading really costs](#8-tell-it-what-trading-really-costs)
9. [Review exits, protections and the circuit breaker](#9-review-exits-protections-and-the-circuit-breaker)
10. [Turn on alerts](#10-turn-on-alerts)
11. [Connect a broker's paper or demo account](#11-connect-a-brokers-paper-or-demo-account)
12. [Rehearse: dry run, then test mode](#12-rehearse-dry-run-then-test-mode)
13. [Going live: the checklist](#13-going-live-the-checklist)
14. [A complete starter config](#14-a-complete-starter-config)

---

## 1. Look around while it is offline

After [installation](Installation), open <http://127.0.0.1:8080/v2/>. Out of
the box the bot is harmless:

| | Default | Meaning |
|---|---|---|
| Price feed | mock | synthetic prices, useful for clicking around, useless for decisions |
| Broker | `sim` | an in-memory paper broker with 100,000 of play money |
| `engine.trading_enabled` | `false` | dry run: signals are computed and shown, no order is placed |
| `server.auth_token` | empty | **no authentication**: anyone who can reach the port controls the bot |

The last row is why the next real step is access control, before any key or
account is involved.

## 2. Where the configuration lives

Everything is in one YAML file, `data/config.yaml` by default (Docker:
`/app/data/config.yaml` on the mounted volume). It is created from the
annotated example on first start. Every key is described in the
[Configuration Reference](Configuration-Reference).

Changes are picked up in two ways:

- **Edit the file and restart** the bot. Always works.
- **Save a form in the web UI** (Settings, Strategy, …). The change applies
  immediately **and is written back into `config.yaml`**. The write is a
  surgical edit: only the values you changed are replaced; comments, key
  order and unknown keys are kept, and the file is replaced atomically. If the
  write fails, the UI says *"applied, but not saved"* and the running bot keeps
  the new value until restart.

> A few values only take effect at startup (the screener and autotune
> intervals, the listen address, broker selection and credentials). The UI
> says so when you save one.

Optional: start from a **profile** that sets strategy, exits and protections
coherently, then override what you like:

```yaml
profile: conservative     # conservative | balanced | aggressive
```

## 3. Secure access to the web UI and API

**One token controls everything**: placing orders, changing limits, switching
live trading on. There are no user accounts. Treat the token like your broker
password.

### 3.1 Set an auth token

Generate a long random value:

```bash
openssl rand -hex 32
# or: python3 -c "import secrets; print(secrets.token_hex(32))"
```

and set it, preferably as an environment variable (see [section 4](#4-keep-secrets-out-of-the-file)):

```bash
BOT_AUTH_TOKEN=3f9c…a71e
```

or in the file:

```yaml
server:
  auth_token: "3f9c…a71e"
```

With a token set, every `/api/*` request and every UI screen requires it. The
UI asks for it once and keeps it in the browser's `sessionStorage` (cleared
when the tab closes). API clients send `Authorization: Bearer <token>`.
`GET /health` stays open so monitoring works without the token.

> While no token is set, the UI shows a red **"This API is unauthenticated"**
> banner. Do not dismiss it mentally.

### 3.2 Bind to localhost

`server.addr: ":8080"` listens on **every** network interface. Unless the
machine is on a private network you fully trust, bind to loopback:

```yaml
server:
  addr: "127.0.0.1:8080"
```

In Docker, publish the port on loopback only: `-p 127.0.0.1:8080:8080` (the
container itself must keep listening on `:8080`).

### 3.3 Reach it remotely: VPN first, reverse proxy second

The safest way to reach the bot from your phone or another network is **not
to expose it at all**: run it behind a VPN such as WireGuard or Tailscale and
connect through that.

If it must be reachable through a web server, put a TLS-terminating reverse
proxy in front. Two rules matter:

1. **Forward the `Host` header unchanged.** The bot refuses browser writes
   whose `Origin`/`Sec-Fetch-Site` names a different site (that is what stops
   another web page from posting to it). A proxy that rewrites `Host` makes
   every save look cross-site and fail.
2. **Do not buffer the event stream** (`/api/events`), or the live activity
   panel stalls.

**Caddy** (automatic HTTPS):

```caddyfile
bot.example.com {
    reverse_proxy 127.0.0.1:8080 {
        flush_interval -1
    }
    # optional second factor in front of the token:
    # basicauth { you $2a$14$... }
}
```

**nginx**:

```nginx
server {
    listen 443 ssl http2;
    server_name bot.example.com;
    ssl_certificate     /etc/letsencrypt/live/bot.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/bot.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;               # required
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_http_version 1.1;
        proxy_buffering off;                       # for /api/events (SSE)
        proxy_read_timeout 1h;
    }
}
```

Consider adding a second layer at the proxy (HTTP basic auth, client
certificates, an IP allow-list or an SSO forward-auth). The bot's token has
no expiry, scoping or rate limit of its own.

### 3.4 Know the weaker paths

- The API also accepts the token as a `?token=` query parameter. That exists
  for clients that cannot set headers, and query strings end up in proxy logs
  and browser history. Prefer the header. The built-in UI never puts the
  token in a URL.
- The `/v2/` page shell, its stylesheet and script, and the login screen are
  served without a token by design. They contain no data.
- The UI uses a strict Content-Security-Policy (no inline script), denies
  framing and sends no referrer.

### 3.5 Rotate the token

Change `BOT_AUTH_TOKEN` (or `server.auth_token`) and restart. Every browser
tab will ask for the new one.

## 4. Keep secrets out of the file

`config.yaml` will end up holding broker credentials unless you prevent it.
Environment variables **override** the file, and the UI never writes an
env-supplied value back into the file. So the clean split is: settings in the
file, secrets in the environment.

| Secret | Environment variable |
|---|---|
| API auth token | `BOT_AUTH_TOKEN` |
| Finnhub key | `FINNHUB_API_KEY` |
| Alpaca | `ALPACA_KEY_ID`, `ALPACA_SECRET_KEY` |
| Trading 212 | `T212_API_KEY`, `T212_SECRET` |
| Saxo | `SAXO_TOKEN`, `SAXO_APP_SECRET`, `SAXO_CERT_PASSWORD` |
| LLM API key | `BOT_AI_API_KEY` |
| Alerts | `BOT_NOTIFY_WEBHOOK`, `BOT_NOTIFY_DISCORD`, `BOT_NOTIFY_TELEGRAM_TOKEN`, `BOT_NOTIFY_TELEGRAM_CHAT`, `BOT_NOTIFY_PUSHOVER_TOKEN`, `BOT_NOTIFY_PUSHOVER_USER`, `BOT_NOTIFY_APPRISE_URL` |

The full list is in [Configuration Reference → Environment variables](Configuration-Reference#environment-variables).

Docker Compose with an env file that is not committed anywhere:

```yaml
services:
  go_finance_bot:
    env_file: ./secrets.env          # chmod 600; never commit it
```

Whatever ends up in the file:

- Keep `config.yaml` at mode `0600` (the bot creates it that way and keeps
  the existing mode when it rewrites it).
- Never commit it, paste it into an issue or share a screenshot of it. When
  asking for help, `grep` for the keys you need.
- The settings API redacts secrets (`********`) when it shows them, and an
  unchanged `********` sent back keeps the stored value.
- Back up `data/` (config **and** `finance_bot.db`) somewhere access-controlled.

## 5. Connect real market data

Without a data source the bot trades on a mock feed. Pick one:

```yaml
finnhub:
  api_key: ""           # or FINNHUB_API_KEY — live stock/ETF ticks over WebSocket
feed: ""                # "" = Finnhub when a key is set, otherwise mock
# feed: "binance"       # public crypto prices, no key (read-only — never ordered)
```

Historical bars for warmup and backtests come from Yahoo Finance
automatically and need no key. See [Broker and API Keys](Broker-and-API-Keys#finnhub-market-data)
for getting a Finnhub key.

## 6. Choose what to trade

```yaml
watchlist:
  - AAPL
  - MSFT
  - SAP.DE      # Yahoo-style suffixes select the exchange
  - IWDA.AS
```

Use Yahoo Finance symbols. The Watchlist screen has a search box that finds
symbols by company name and marks which listings your broker can actually
trade. Start small: a handful of liquid names you understand. A
[screener](Configuration-Reference-Screener) can maintain the list later.

## 7. Set money limits that fit your account

The shipped limits assume roughly a 10,000 account (500 per order, 1,000 per
position, 10,000 in total). **On a smaller account they are no limit at
all.** Limits are the bot's hardest safety net: every automated and manual
buy is clamped to them, and a buy that cannot be checked is refused.

The most robust form is **a percentage of equity with a fixed ceiling**:
it scales while the account is small and stops growing at a number you chose.

Example for a 2,000 account where you never want more than 1,500 deployed:

```yaml
limits:
  max_total_invested: 1500        # never more than 1,500 in the market…
  max_total_invested_pct: 0.75    # …nor more than 75% of equity
  max_per_position: 400
  max_per_position_pct: 0.20
  max_order_value: 200            # no single order above 200
  max_daily_spend: 400            # at most 400 of buys per day
  cash_reserve: 100               # always keep 100 in cash
  cash_reserve_pct: 0.05          # …or 5%, whichever is larger
  max_open_positions: 5

engine:
  min_positions: 4                # no single position takes more than 1/4 of what can be invested
  min_order_size_usd: 50          # refuse orders too small to be worth the commission
```

Rules worth knowing:

- `0` means "not set" for either half; when both halves are set the
  **tighter** one wins (for `cash_reserve`, the **larger** one).
- The bot **refuses to start with trading enabled** unless
  `max_order_value` and `max_total_invested` are set.
- Percentages are fractions: `0.20` is 20%. `20` is refused.
- Limits gate buys only. Exits are never blocked by a limit.

Details: [Configuration Reference → Money Limits and Sizing](Configuration-Reference-Money-Limits-and-Sizing).

## 8. Tell it what trading really costs

Costs are zero by default, which flatters every backtest. Set what your
broker charges:

```yaml
costs:
  commission_pct: 0.0       # e.g. 0.001 = 0.1% of the order value
  commission_flat: 1.0      # per order
  commission_min: 1.0       # minimum per order
  spread_pct: 0.0005        # full bid/ask spread (half is paid on each fill)
  slippage_pct: 0.0002
  measure_spread: true      # estimate each symbol's spread from its own bars (spread_pct stays a floor)
```

## 9. Review exits, protections and the circuit breaker

These ship **on** with round numbers. Decide whether they fit, rather than
accepting them.

```yaml
exits:
  enabled: true
  stop_loss_pct: 0.05        # sell 5% below entry
  trailing_stop_pct: 0.08    # sell 8% below the peak since entry
  take_profit_pct: 0.20      # sell 20% above entry
  max_hold: 0s               # e.g. 240h to close dead positions

protections:
  enabled: true
  max_drawdown_pct: 0.20     # halt all automated buying 20% below the equity peak
  max_daily_loss_pct: 0.08   # halt after losing 8% of the day's starting equity
  cooldown_after_loss: 30m

safety:
  max_orders_per_min: 20     # runaway-loop breaker: trips and switches trading OFF
```

For a first live run, tighten the halts (for example 10% drawdown, 3% daily
loss) and lower `max_orders_per_min` to something a healthy bot never
approaches (a handful per minute). A halt is sticky: trading stays off until
you resume it on the Diagnostics screen or via `POST /api/protections/resume`.

## 10. Turn on alerts

An unattended bot you only see by opening its UI is one you will not see.
Configure at least one sink before trading anything real:

```yaml
notify:
  enabled: true
  events: ["trade", "halt", "error", "audit"]
  # one or more of:
  telegram_token: ""          # or BOT_NOTIFY_TELEGRAM_TOKEN
  telegram_chat_id: ""        # or BOT_NOTIFY_TELEGRAM_CHAT
  # pushover_token / pushover_user, discord_webhook, webhook, apprise_url …
```

`halt` (a protection or the circuit breaker stopped trading, or an order the
broker never confirmed) and `error` are the ones you must not miss. How to get
the tokens: [Broker and API Keys → Notification services](Broker-and-API-Keys#notification-services).

## 11. Connect a broker's paper or demo account

Every broker adapter **defaults to its paper/demo environment**. Keep it there
for now.

| Broker | Region | Start here |
|---|---|---|
| `sim` | any | already active, no account |
| `alpaca` | US | paper endpoint (default) |
| `trading212` | EU | demo endpoint (default) |
| `saxo` | EU | simulation gateway (default) |

```yaml
broker: "trading212"
trading212:
  base_url: "https://demo.trading212.com/api/v0"
  # api_key / secret via T212_API_KEY / T212_SECRET
```

Then open **Positions** and **Watchlist** in the UI: the bot should show the
demo account's cash and holdings, and `GET /api/orderable` tells you which
watchlist symbols the broker can trade. Step-by-step credentials for each
broker: [Broker and API Keys](Broker-and-API-Keys).

## 12. Rehearse: dry run, then test mode

There are three levels before real money:

| Mode | How | What is exercised |
|---|---|---|
| **Dry run** | `engine.trading_enabled: false` | data, signals, sizing decisions (recorded as `dry-run`); no order path |
| **Paper/demo account** | `trading_enabled: true` against a paper endpoint | the whole order path against a broker that is not real money |
| **Test mode** | `test_mode` or the dashboard button | a live account's own cash and positions copied into a simulator; real data, simulated fills |

**Test mode** is the bridge between paper and live: it seeds a simulator from
your *real* account and runs the full loop for a window (48h by default), then
reverts to the real broker on its own. Simulated trades are marked
`Simulated` and never written to the database.

```yaml
test_mode:
  enabled: true      # open a window automatically at every start
  duration: 48h
```

> If the `test_mode:` block is missing from your file, the built-in default is
> **enabled, 48h**, so every restart begins with a simulated window. The
> shipped example file sets it explicitly. Start and stop it any time from the
> dashboard.

Run the paper account for **weeks, not hours**, through at least one losing
streak and one halt. Read the trade log: every decision has a reason string
and the indicator snapshot that drove it.

## 13. Going live: the checklist

Only when everything below is true:

- [ ] `server.auth_token` set; the port is not reachable from the internet
      without a VPN or TLS proxy.
- [ ] Secrets come from environment variables; `config.yaml` is `0600` and
      backed up.
- [ ] Backtests on **real** history, including a walk-forward run, show an
      edge **after costs**. See [Backtesting and Optimization](Backtesting-and-Optimization).
- [ ] Weeks of paper or test-mode trading behaved the way the backtest said.
- [ ] Limits are sized for a **small** live stake you can afford to lose
      entirely.
- [ ] Protections are on, tightened, and you have seen a halt and resumed it.
- [ ] `safety.max_orders_per_min` is low.
- [ ] Alerts arrive on your phone for `trade`, `halt` and `error`.
- [ ] `autotune` is **off** (it rewrites the strategy without asking).
- [ ] You know how to stop it: the **Toggle trading** button,
      `POST /api/trading {"enabled":false}`, or stopping the container.

Then switch the broker to its live endpoint (Alpaca `base_url`, Trading 212
`base_url`, Saxo `base_url` with a live token or certificate), keep
`trading_enabled: true`, restart, and watch the first trades closely.

> **To stop trading in a hurry:** the dashboard's **Toggle trading** button,
> or `curl -X POST -H 'Authorization: Bearer …' -H 'Content-Type: application/json' -d '{"enabled":false}' http://127.0.0.1:8080/api/trading`.
> Open positions stay open; their protective exits continue to run only if
> `exits.bypass_trading_halt` is `true`. Close positions at your broker if in
> doubt.

## 14. A complete starter config

A conservative starting point for a paper account. Secrets are expected from
the environment.

```yaml
profile: conservative

server:
  addr: "127.0.0.1:8080"
  # auth_token via BOT_AUTH_TOKEN

feed: ""                               # Finnhub (FINNHUB_API_KEY)

broker: "trading212"
trading212:
  base_url: "https://demo.trading212.com/api/v0"
  preferred_currency: "EUR"

watchlist: [SAP.DE, SIE.DE, ALV.DE, IWDA.AS, AAPL]

limits:
  max_total_invested: 1500
  max_total_invested_pct: 0.75
  max_per_position: 400
  max_order_value: 200
  max_daily_spend: 400
  cash_reserve: 100
  cash_reserve_pct: 0.05
  max_open_positions: 5

costs:
  commission_flat: 0
  spread_pct: 0.0005
  slippage_pct: 0.0002
  measure_spread: true

engine:
  trading_enabled: false               # flip to true for the paper run
  min_positions: 4
  min_order_size_usd: 50
  keep_interval: 2h
  confirm_buy: 2
  confirm_sell: 2
  sync_interval: 60s                   # Trading 212 is rate-limited

exits:
  enabled: true
  stop_loss_pct: 0.04
  trailing_stop_pct: 0.06
  take_profit_pct: 0.15
  max_hold: 240h

protections:
  enabled: true
  max_drawdown_pct: 0.10
  max_daily_loss_pct: 0.03
  drop_after_losses: 8

safety:
  max_orders_per_min: 6

test_mode:
  enabled: false
  duration: 48h

notify:
  enabled: true
  events: ["trade", "halt", "error", "audit"]

autotune:
  enabled: false
```

➡️ Next: **[Broker and API Keys](Broker-and-API-Keys)**
