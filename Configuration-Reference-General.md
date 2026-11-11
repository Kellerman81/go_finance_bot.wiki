# Configuration Reference: General, Data and Brokers

← [Configuration Reference](Configuration-Reference)

Defaults are the **built-in** values used when a key is absent.

**Contents:** [profile](#profile) · [server](#server) · [market data](#market-data) · [broker](#broker) · [alpaca](#alpaca) · [saxo](#saxo) · [trading212](#trading212) · [watchlist](#watchlist) · [storage](#storage)

---

## profile

| Key | Default | Description |
|---|---|---|
| `profile` | `""` | `conservative`, `balanced` or `aggressive` seeds a coherent set of strategy, exit, sizing and protection values before the file is applied. Empty = none. Unknown names stop the bot. Env: `BOT_PROFILE`. See [Profiles](Configuration-Reference#profiles). |

## server

| Key | Default | Description |
|---|---|---|
| `server.addr` | `:8080` | Listen address of the web UI and API. `:8080` listens on **every** interface; use `127.0.0.1:8080` unless the network is private. Env: `BOT_SERVER_ADDR`. |
| `server.auth_token` | `""` | Shared bearer token required on every `/api` request and UI screen. **Empty disables authentication entirely.** Accepted as `Authorization: Bearer …` or `?token=…`. Env: `BOT_AUTH_TOKEN`. |

```yaml
server:
  addr: "127.0.0.1:8080"
  auth_token: ""          # set BOT_AUTH_TOKEN instead
```

See [Initial Setup and Security](Initial-Setup-and-Security#3-secure-access-to-the-web-ui-and-api).

## Market data

| Key | Default | Description |
|---|---|---|
| `feed` | `""` | Live price source. `""` = Finnhub when `finnhub.api_key` is set, otherwise the offline **mock** feed. `"binance"` = Binance public crypto prices (polled every 5 s, no key, **read-only**: crypto is never ordered at a broker). |
| `binance_base_url` | `""` | Override the Binance host, e.g. `https://api.binance.us` where `api.binance.com` is geo-blocked. |
| `finnhub.api_key` | `""` | Enables Finnhub's live WebSocket stream for stocks and ETFs. Env: `FINNHUB_API_KEY`. |
| `finnhub.rest_base` | `https://finnhub.io/api/v1` | Finnhub REST endpoint. |
| `finnhub.ws_base` | `wss://ws.finnhub.io` | Finnhub WebSocket endpoint. |

History for warmup, the screener and backtests always comes from Yahoo
Finance (no key, cached and paced), independent of `feed`.

## broker

| Key | Default | Description |
|---|---|---|
| `broker` | `sim` | Execution venue: `sim` (built-in paper broker), `alpaca`, `saxo`, `trading212`. Env: `BOT_BROKER`. With `engine.trading_enabled: true` and a real broker, missing credentials stop the bot at startup. |

The broker is independent of the data feed. Every adapter starts on its
paper/demo environment. How to obtain credentials:
[Broker and API Keys](Broker-and-API-Keys).

## alpaca

| Key | Default | Description |
|---|---|---|
| `alpaca.key_id` | `""` | API key ID. Env: `ALPACA_KEY_ID`. |
| `alpaca.secret_key` | `""` | API secret. Env: `ALPACA_SECRET_KEY`. |
| `alpaca.base_url` | `https://paper-api.alpaca.markets` | Paper endpoint. Live: `https://api.alpaca.markets`. Env: `ALPACA_BASE_URL`. |
| `alpaca.paper` | `true` | Must agree with `base_url`; `paper: true` with a live URL is refused at load. |
| `alpaca.use_sim` | `true` | Only with `broker: sim`/unset: use the internal simulator. Ignored (with a startup warning) when `broker: alpaca`. Env: `ALPACA_USE_SIM`. |
| `alpaca.sim_cash` | `100000` | Starting cash of the **built-in simulator** (`broker: sim`). |
| `alpaca.preferred_currency` | `""` | Report positions and balances converted to this currency (e.g. `EUR`). Empty = the account's own currency. |

## saxo

| Key | Default | Description |
|---|---|---|
| `saxo.auth_mode` | `""` (= `token`) | `token`: a static bearer token (24-hour SIM token). `certificate`: unattended live auth with a Saxo certificate and automatic refresh. Case-sensitive. |
| `saxo.token` | `""` | Bearer token for `auth_mode: token`. Env: `SAXO_TOKEN`. |
| `saxo.base_url` | `https://gateway.saxobank.com/sim/openapi` | Simulation gateway. Live: `https://gateway.saxobank.com/openapi`. **Must match the token's environment.** Env: `SAXO_BASE_URL`. |
| `saxo.account_key` | `""` | Account to trade; empty = the first account. |
| `saxo.asset_types` | `Stock,Etf` | Instrument-search scope when mapping symbols to Saxo instruments. |
| `saxo.preferred_currency` | `""` | Report values converted to this currency; empty = each instrument's own currency. |
| `saxo.app_key` | `""` | Live application client ID (certificate mode). |
| `saxo.app_secret` | `""` | Live application client secret. Env: `SAXO_APP_SECRET`. |
| `saxo.app_url` | `""` | Registered application URL (JWT `spurl` claim). |
| `saxo.user_id` | `""` | User the certificate is issued for (JWT `sub` claim). |
| `saxo.auth_url` | `""` | OAuth host; empty = derived from `base_url` (sim or live logon host). |
| `saxo.cert_path` | `""` | `.p12`/`.pfx`, or PEM with certificate and RSA key. |
| `saxo.cert_password` | `""` | Certificate password. Env: `SAXO_CERT_PASSWORD`. |

Saxo trades whole shares only (fractions are rounded down) and is paced by
`safety.min_order_interval`.

## trading212

| Key | Default | Description |
|---|---|---|
| `trading212.api_key` | `""` | API key. Env: `T212_API_KEY`. |
| `trading212.secret` | `""` | API secret (sent as HTTP Basic auth with the key). Env: `T212_SECRET`. |
| `trading212.base_url` | `https://demo.trading212.com/api/v0` | Demo endpoint. Live: `https://live.trading212.com/api/v0`. **Must match the key's environment.** Env: `T212_BASE_URL`. |
| `trading212.preferred_currency` | `""` (example: `EUR`) | Picks this currency's listing when an instrument has several. |
| `trading212.isins` | `{}` | Map of watchlist symbol → ISIN for instruments the ticker lookup cannot resolve, e.g. `CSPXJ.SW: "IE00B52MJY50"`. |

Trading 212 has strict rate limits: set `engine.sync_interval: 60s` or more.
It places market orders only (a `limit` execution type is sent as market).

## watchlist

| Key | Default | Description |
|---|---|---|
| `watchlist` | `[]` | Symbols to track and trade, in Yahoo notation (`AAPL`, `SAP.DE`, `IWDA.AS`, `BTCUSDT`). Upper-cased and de-duplicated. These are **pinned**: with `screener.keep_manual: true` the screener never drops them. Env: `BOT_WATCHLIST` (comma-separated). |

```yaml
watchlist:
  - AAPL
  - SAP.DE
  - IWDA.AS
```

Symbols added in the UI are stored in the database and restored at startup
alongside the file's list. Keep the file's list in block style (one symbol
per line): `protections.drop_after_losses` comments dropped symbols out of
it, which is impossible in the flow style `[A, B]`.

Exchange suffixes also decide market hours: the bot holds orders outside the
venue's session (see `engine.market_hours_check`). Common suffixes: none (US),
`.DE` Xetra, `.F` Frankfurt, `.AS` Amsterdam, `.PA` Paris, `.MI` Milan,
`.L` London, `.SW` Swiss, `.ST` Stockholm, `.VI` Vienna. A suffix the bot
does not know is treated as always open (so an exit can never be stranded),
except that new **entries** on an unknown venue are refused at weekends.

## storage

| Key | Default | Description |
|---|---|---|
| `storage.driver` | `sqlite` | `sqlite` persists trades, the watchlist, daily spend, open positions, learned labels and protection state; `none` keeps everything in memory (lost on restart). |
| `storage.path` | `finance_bot.db` (example: `data/finance_bot.db`) | Database file, relative to the working directory. Env: `BOT_STORAGE_PATH`. |

Open positions are written **immediately** on every fill, so a crash or
restart does not lose track of what the bot holds, including trailing-stop
peaks and scale-out progress. Back up this file together with the config.
