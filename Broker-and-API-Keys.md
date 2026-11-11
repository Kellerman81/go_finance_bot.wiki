# Broker and API Keys

How to get every credential the bot can use, and where to put it. Provider
websites change their menus often; the steps below describe what to look for
rather than promising exact button names.

> **General rules for every key**
>
> - Create keys for the **paper / demo / simulation** environment first. Every
>   adapter defaults to that environment.
> - Give a key the **fewest permissions** the provider lets you choose, and
>   restrict it to your server's IP address if the provider supports that.
> - Pass secrets as **environment variables**, not in `config.yaml` (see
>   [Initial Setup → Keep secrets out of the file](Initial-Setup-and-Security#4-keep-secrets-out-of-the-file)).
> - A key for one environment does not work on the other. Demo key + live URL
>   (or the reverse) fails with `401 Unauthorized`.

**Contents**

- Market data: [Finnhub](#finnhub-market-data) · [Yahoo Finance](#yahoo-finance-history) · [Binance](#binance-crypto-data)
- Brokers: [Sim](#sim-built-in-paper-broker) · [Alpaca](#alpaca-us) · [Trading 212](#trading-212-eu) · [Saxo Bank](#saxo-bank-eu)
- [AI advisor (Ollama / OpenAI-compatible)](#ai-advisor)
- [Notification services](#notification-services)
- [Broker capability matrix](#broker-capability-matrix)

---

## Market data

### Finnhub (market data)

Finnhub provides the **live tick stream** (WebSocket) for stocks and ETFs. The
free tier is enough for a modest watchlist.

1. Sign up at <https://finnhub.io>.
2. Your API key is shown on the dashboard after login.
3. Set it:

```bash
FINNHUB_API_KEY=your_key
```

```yaml
feed: ""               # "" = use Finnhub whenever a key is set
finnhub:
  api_key: ""          # leave empty when using the env var
  rest_base: "https://finnhub.io/api/v1"
  ws_base: "wss://ws.finnhub.io"
```

Notes:

- The free tier may not serve historical candles; that is fine, because
  warmup history comes from Yahoo.
- Coverage of non-US listings depends on your Finnhub plan. If a European
  symbol never gets a price, check `GET /api/errors` and the Diagnostics screen.

### Yahoo Finance (history)

Used automatically for indicator warmup, the screener, backtests, symbol
search and asset-class lookup. **No key, no setup.** Requests are paced and
retried across Yahoo's mirror hosts and cached for 15 seconds.

Yahoo limits intraday history by bar size: 1-minute bars reach back about
5 days, 5- and 15-minute bars about a month, hourly bars about two years,
daily bars without limit.

### Binance (crypto data)

Public market data, polled every 5 seconds. **No key.** Read-only by design:
the bot can track, signal on, backtest and paper-trade crypto, but it never
sends a crypto order to any broker.

```yaml
feed: "binance"
binance_base_url: ""         # e.g. "https://api.binance.us" where binance.com is geo-blocked
broker: "sim"
watchlist: ["BTCUSDT", "ETHUSDT"]
```

---

## Brokers

### Sim (built-in paper broker)

The default. An in-memory broker that fills market orders at the current price
(plus your configured spread, slippage and commission). No account, no key.

```yaml
broker: "sim"
alpaca:
  sim_cash: 100000        # starting balance of the simulator
```

### Alpaca (US)

US stocks and ETFs, commission-free, with a free paper-trading account.

**Paper keys**

1. Create an account at <https://alpaca.markets>.
2. In the dashboard switch to the **Paper** account (paper trading is the
   default for new accounts).
3. Find **API Keys** on the paper dashboard and generate a key. You get a
   **Key ID** and a **Secret Key**; the secret is shown once.

```bash
ALPACA_KEY_ID=PK...
ALPACA_SECRET_KEY=...
```

```yaml
broker: "alpaca"
alpaca:
  base_url: "https://paper-api.alpaca.markets"
  paper: true
  preferred_currency: ""     # e.g. "EUR" to report values converted to EUR
```

**Live keys.** Generate keys on the **live** account and switch:

```yaml
alpaca:
  base_url: "https://api.alpaca.markets"
  paper: false               # must agree with base_url; a mismatch is refused at load
```

Notes:

- `alpaca.use_sim` only matters with `broker: sim`; with `broker: alpaca` the
  bot always calls Alpaca.
- The Alpaca adapter cannot list or cancel resting orders, so
  `engine.execution.type: "limit"` falls back to market orders there (noted
  once on the Diagnostics screen).

### Trading 212 (EU)

Self-service API, **no application approval**, available for Invest and
Stocks ISA accounts (not CFD or SIPP).

1. In the Trading 212 app or web platform, open **Settings → API (Beta)**.
2. Make sure you are in the environment you want: the **practice/demo**
   account produces demo keys, the real account produces live keys.
3. Generate an **API key**. You receive a key and a **secret**; the secret is
   shown **only once**. If the screen offers permission scopes or an IP
   restriction, enable only what the bot needs (account data, portfolio,
   orders, instrument metadata) and restrict it to your server's IP.

```bash
T212_API_KEY=...
T212_SECRET=...
```

```yaml
broker: "trading212"
trading212:
  base_url: "https://demo.trading212.com/api/v0"     # live: https://live.trading212.com/api/v0
  preferred_currency: "EUR"      # picks the EUR listing when an instrument has several
  isins:                          # only for symbols the ticker lookup cannot resolve
    CSPXJ.SW: "IE00B52MJY50"

engine:
  sync_interval: 60s             # Trading 212 rate-limits hard; poll less often
```

How symbols are matched: the adapter downloads Trading 212's instrument list
and resolves your watchlist symbols to its tickers, including exchange
suffixes (`SAP.DE → SAPd_EQ`, `AAPL → AAPL_US_EQ`). Check the result with
`GET /api/orderable` or the **tradeable / not at your broker** tags on the
Watchlist screen.

Limitations:

- Market orders only. A `limit` execution type is sent as a market order (and
  noted once on the Diagnostics screen).
- No bracket orders and no order modification. Listing and cancelling working
  orders works.
- No market-data stream: keep Finnhub for prices.
- EU retail accounts cannot buy US-domiciled ETFs (e.g. `SPY`, `VOO`); they
  show as not orderable.
- London prices quoted in pence (GBX) are converted through GBP automatically.

### Saxo Bank (EU)

The only adapter with native bracket (OCO) orders, order modification and
exchange trading-calendar lookups. Saxo trades **whole shares**: fractional
sizes are rounded down, so make sure `limits.max_order_value` buys at least
one share of your most expensive symbol.

#### Simulation: the 24-hour token (`auth_mode: token`)

1. Register at the Saxo developer portal, <https://www.developer.saxo>.
2. Open the OpenAPI explorer or the token page and generate a **24-hour
   simulation token**.
3. Set it:

```bash
SAXO_TOKEN=eyJhbGciOi...
```

```yaml
broker: "saxo"
saxo:
  auth_mode: "token"
  base_url: "https://gateway.saxobank.com/sim/openapi"   # simulation gateway
  account_key: ""            # empty = first account
  asset_types: "Stock,Etf"
  preferred_currency: ""     # e.g. "EUR"
```

The token expires every 24 hours and has to be replaced by hand. Fine for
testing, unusable for unattended trading.

#### Live: certificate-based authentication (`auth_mode: certificate`)

For unattended live trading the bot signs a JWT with your Saxo certificate,
exchanges it for an access token and refreshes it in the background. This
requires an **approved live application** from Saxo.

1. On the developer portal, create a **live application** and request
   approval for automated trading. Saxo reviews it against a checklist
   (throttling, a circuit breaker, invalid-order handling, a dry-run mode,
   activity review). go_finance_bot's coverage of that checklist:

   | Saxo requirement | go_finance_bot |
   |---|---|
   | Throttle rapid orders | `safety.min_order_interval` (~1 order/second) |
   | Stop if trades per time exceed a limit | `safety.max_orders_per_min` circuit breaker |
   | Prevent invalid orders | side/quantity/price validation + money limits |
   | Handle rejections gracefully | rejections recorded as `error` trades, never a crash |
   | Dry run / final confirmation | `engine.trading_enabled: false` |
   | Daily review | every decision stored; `GET /api/trades` |
   | Order types | bracket, modify and cancel via `/api/orders/*` |

2. Link your live account and download the **certificate** (`.p12`/`.pfx`)
   from Saxo's MyAccount, with its password.
3. Note the application's **client ID** (app key), **client secret**, the
   registered **application URL**, and the **user ID** the certificate was
   issued for.

```bash
SAXO_APP_SECRET=...
SAXO_CERT_PASSWORD=...
```

```yaml
broker: "saxo"
saxo:
  auth_mode: "certificate"
  base_url: "https://gateway.saxobank.com/openapi"    # live gateway
  app_key: "<client id>"
  app_url: "<registered application URL>"
  user_id: "<user the certificate belongs to>"
  cert_path: "/app/data/saxo.p12"       # .p12/.pfx, or PEM with certificate + RSA key
  auth_url: ""                          # empty = derived from base_url (live/sim)
```

Store the certificate inside the data volume with mode `0600`. `auth_mode`
is case-sensitive: write `certificate` in lower case.

---

## AI advisor

The optional `ai` detector asks an LLM for a vote. Only normalised indicator
numbers are sent, never account, position or balance data.

**Ollama (local, default, no key).** Nothing leaves your machine.

```bash
ollama pull llama3.2
ollama serve                 # listens on http://localhost:11434
```

```yaml
ai:
  enabled: true
  provider: "ollama"
  base_url: "http://localhost:11434"    # from Docker: http://host.docker.internal:11434 or the service name
  model: "llama3.2"
strategy:
  detectors: ["ema_cross", "rsi", "macd", "trend", "ai"]
```

**OpenAI-compatible endpoints** (OpenAI, OpenRouter, LM Studio, vLLM,
llama.cpp server):

```bash
BOT_AI_API_KEY=sk-...
```

```yaml
ai:
  enabled: true
  provider: "openai"
  base_url: "https://api.openai.com"
  model: "gpt-4o-mini"
```

> With a hosted provider the indicator snapshots of your watchlist leave your
> machine. No account data is included, but your symbols and timing are.

---

## Notification services

Each sink needs its own credential. Configure as many as you like; every
configured sink receives every subscribed event.

### Telegram

1. In Telegram, talk to **@BotFather**, send `/newbot`, follow the prompts.
   You receive a **bot token** like `123456:ABC-DEF…`.
2. Send any message to your new bot (or add it to a group).
3. Find the **chat ID**: open
   `https://api.telegram.org/bot<TOKEN>/getUpdates` in a browser and read
   `"chat":{"id": …}` (group IDs are negative).

```bash
BOT_NOTIFY_TELEGRAM_TOKEN=123456:ABC-DEF...
BOT_NOTIFY_TELEGRAM_CHAT=987654321
```

### Discord

Channel settings → **Integrations → Webhooks → New Webhook** → copy the URL.

```bash
BOT_NOTIFY_DISCORD=https://discord.com/api/webhooks/...
```

### Pushover

1. Log in at <https://pushover.net>; your **user key** is on the dashboard.
2. **Create an Application/API Token**; that is the app token.

```bash
BOT_NOTIFY_PUSHOVER_TOKEN=a...
BOT_NOTIFY_PUSHOVER_USER=u...
```

Halts and errors are sent one priority level higher than routine events, so
they can break through quiet hours.

### Generic webhook

Any URL that accepts a JSON `POST` (Slack incoming webhook, Mattermost, n8n,
Home Assistant, your own script). Write the final `https://` URL: a redirect
counts as a failed delivery.

```bash
BOT_NOTIFY_WEBHOOK=https://example.com/hooks/finance-bot
```

### Apprise

One sink that reaches ~100 services (email, Matrix, ntfy, Gotify, Signal, SMS)
through an [Apprise API](https://github.com/caronc/apprise-api) server.

```yaml
notify:
  apprise_url: "http://apprise:8000/notify/mykey"      # stored configuration
  # or stateless:
  # apprise_url: "http://apprise:8000/notify"
  # apprise_services: "ntfy://my-topic,mailto://user:pass@example.com"
```

---

## Broker capability matrix

| | Sim | Alpaca | Trading 212 | Saxo |
|---|---|---|---|---|
| Region | — | US | EU | EU |
| Paper/demo by default | ✅ | ✅ | ✅ | ✅ |
| Live trading | — | ✅ | ✅ (self-service key) | ✅ (approved app) |
| Fractional shares | ✅ | ✅ | ✅ | ❌ whole shares |
| Real limit orders | marketable only | ✅ | ❌ (sent as market) | ✅ |
| List / cancel working orders | ❌ | ❌ | ✅ | ✅ |
| Modify orders | ❌ | ❌ | ❌ | ✅ |
| Native bracket (OCO) | ❌ | ❌ | ❌ | ✅ |
| Exchange trading calendar | ❌ | ❌ | ❌ | ✅ |
| Asset-class lookup | ❌ | ❌ | ✅ | ✅ |
| Order pacing | — | none | per endpoint | `safety.min_order_interval` |

What is never supported, on any broker: short selling (the bot is long-only),
options, futures, CFDs, margin, and crypto execution.

➡️ Next: **[Technical Indicators](Technical-Indicators)**
