# Configuration Reference

Every setting of go_finance_bot lives in one YAML file. This page explains
how the file is read and saved, and links to one page per area that lists
**every key**, its built-in default and what it does.

| Page | Sections |
|---|---|
| **[General, Data and Brokers](Configuration-Reference-General)** | `profile`, `server`, `feed`, `binance_base_url`, `finnhub`, `broker`, `alpaca`, `saxo`, `trading212`, `watchlist`, `storage` |
| **[Strategy](Configuration-Reference-Strategy)** | `strategy`, `strategy_overrides` |
| **[Money Limits and Sizing](Configuration-Reference-Money-Limits-and-Sizing)** | `limits`, sizing keys of `engine`, `portfolio`, `sectors`, `asset_classes`, `costs` |
| **[Engine, Exits and Protections](Configuration-Reference-Engine-Exits-and-Protections)** | `engine` (timing, execution, entries, market hours), `exits`, `protections`, `safety` |
| **[Screener](Configuration-Reference-Screener)** | `screener` incl. per-asset-class profiles and the probe |
| **[Automation and Services](Configuration-Reference-Automation-and-Services)** | `autotune`, `test_mode`, `notify`, `ai`, `ml` |

The annotated reference file is
[`data/config.example.yaml`](https://github.com/Kellerman81/go_finance_bot/blob/main/data/config.example.yaml);
it is also what the bot writes as `data/config.yaml` on first start.

---

## Where the file is

| How you run it | Path |
|---|---|
| Binary / `go run` | `data/config.yaml` relative to the working directory, or `-config <path>` |
| Docker image | `/app/data/config.yaml` (mount a host directory on `/app/data`) |

If the file does not exist, the bot creates it from the annotated example
(mode `0600`). If it cannot be created (for example the directory is not
writable), the bot stops with a config error. Every key has a built-in
default, so a file only needs the keys you want to change.

## How settings are loaded

In this order, each layer overriding the previous one:

1. **Built-in defaults** (listed on each reference page).
2. **Profile**, if `profile:` or `BOT_PROFILE` names one.
3. **The YAML file.** Only keys you write override; everything else keeps
   the layer below.
4. **`strategy_overrides`**, per symbol, on top of `strategy:`.
5. **Environment variables.**
6. **Validation.** An invalid value stops the bot at startup with a message
   naming the key, rather than being silently ignored.

> **Defaults vs the example file.** A key you omit gets the **built-in
> default**, which is not always the value shown in `config.example.yaml`.
> Notable differences: `test_mode.enabled` defaults to **true** (48h) when the
> `test_mode:` block is absent; `storage.path` defaults to `finance_bot.db`
> (the example uses `data/finance_bot.db`); `confirm_buy`/`confirm_sell`
> default to 1 and `keep_interval` to 0 (the example uses 2/2/2h);
> `exits.atr_period` defaults to 0. When in doubt, write the key out.

## How settings are saved from the UI

Saving a form in the [Web UI](Web-UI#settings) (or a `PUT` on the
[API](API-Reference#settings-sections)) applies the change at once and edits
the file in place:

- Only the scalars you changed are replaced. Comments, key order, blank
  lines, commented-out blocks and keys the UI does not know are kept.
- A value equal to what the file already loads to (via defaults or the
  profile) is not written, so it keeps following the profile.
- The patched file is re-read and checked before it replaces the old one,
  atomically (temporary file + rename), keeping the file's permissions.
- A failed write never reverts the live change: you see *"applied, but not
  saved"*.
- A section written with a YAML alias or merge key (`<<: *base`) cannot be
  saved from the UI.
- Values that came from environment variables are never written into the
  file.
- `sectors:` and `asset_classes:` are rewritten as whole blocks (comments
  inside them are not kept).

## Conventions

| Kind | Format | Example |
|---|---|---|
| Fractions / percentages | decimal fraction | `0.05` = 5%. Writing `5` where a fraction is expected is refused for the money limits and allocation caps. |
| Durations | Go duration | `30s`, `15m`, `2h`, `72h`, `1h30m`. No `d` unit: write `240h` for 10 days. |
| Money | account currency | `500` |
| Symbols | Yahoo style | `AAPL`, `SAP.DE`, `IWDA.AS`, `BTCUSDT` (upper-cased automatically) |
| Lists | YAML list | `[a, b]` or one item per line |
| `0` | usually "off" or "use the default" | stated per key |

## Profiles

`profile:` (or `BOT_PROFILE`) seeds a coherent set of strategy, exit, sizing
and protection settings **before** your file is applied, so anything you
write explicitly still wins. An unknown name stops the bot at startup.

| Setting | `conservative` | `balanced` | `aggressive` |
|---|---|---|---|
| `strategy.detectors` | trend, ema_cross, macd, adx | ema_cross, rsi, macd, trend | ema_cross, rsi, macd, bollinger, vwap, supertrend, donchian |
| `strategy.combine` / `combine_sell` | unanimous / majority | majority / – | weighted / – |
| `strategy.min_strength` / `min_strength_sell` | 0.45 / 0.15 | 0.25 / same | 0.12 / 0.10 |
| `strategy.trend_gate` | on | on | **off** |
| `engine.confirm_buy` / `confirm_sell` | 3 / 2 | 2 / 2 | 1 / 1 |
| `engine.keep_interval` | 4h | 2h | 30m |
| `engine.min_positions` | 10 | 5 | 3 |
| `exits.stop_loss_pct` / `trailing_stop_pct` / `take_profit_pct` | 0.04 / 0.05 / 0.12 | 0.05 / 0.08 / 0.20 | 0.08 / 0.12 / 0.30 |
| `exits.atr_stop_mult` | 2 | – | – |
| `protections.cooldown_after_loss` | 2h | 30m | 15m |
| `protections.stop_guard_trades` / lookback / lock | 3 / 12h / 12h | 4 / 24h / 4h | 6 / 24h / 2h |
| `protections.max_drawdown_pct` / `max_daily_loss_pct` | 0.10 / 0.03 | 0.20 / 0.08 | 0.30 / 0.12 |

Every profile keeps exits and protections on. A profile is a starting point
to tune from, not a recommendation, and never a substitute for backtesting.

## Environment variables

Environment variables override the file. Booleans accept `true`/`false`,
`on`/`off`, `yes`/`no`; anything else stops the bot at startup.

| Variable | Overrides | Notes |
|---|---|---|
| `BOT_PROFILE` | `profile` | applied under the file, like `profile:` |
| `BOT_SERVER_ADDR` | `server.addr` | |
| `BOT_AUTH_TOKEN` | `server.auth_token` | **secret** |
| `BOT_TRADING_ENABLED` | `engine.trading_enabled` | the master switch |
| `BOT_BROKER` | `broker` | |
| `BOT_WATCHLIST` | `watchlist` | comma-separated, e.g. `AAPL,MSFT,SAP.DE` |
| `BOT_STORAGE_PATH` | `storage.path` | |
| `FINNHUB_API_KEY` | `finnhub.api_key` | **secret** |
| `ALPACA_KEY_ID` | `alpaca.key_id` | **secret** |
| `ALPACA_SECRET_KEY` | `alpaca.secret_key` | **secret** |
| `ALPACA_BASE_URL` | `alpaca.base_url` | |
| `ALPACA_USE_SIM` | `alpaca.use_sim` | |
| `SAXO_TOKEN` | `saxo.token` | **secret** |
| `SAXO_BASE_URL` | `saxo.base_url` | |
| `SAXO_APP_SECRET` | `saxo.app_secret` | **secret** |
| `SAXO_CERT_PASSWORD` | `saxo.cert_password` | **secret** |
| `T212_API_KEY` | `trading212.api_key` | **secret** |
| `T212_SECRET` | `trading212.secret` | **secret** |
| `T212_BASE_URL` | `trading212.base_url` | |
| `BOT_AI_ENABLED` | `ai.enabled` | |
| `BOT_AI_PROVIDER` | `ai.provider` | |
| `BOT_AI_BASE_URL` | `ai.base_url` | |
| `BOT_AI_MODEL` | `ai.model` | |
| `BOT_AI_API_KEY` | `ai.api_key` | **secret** |
| `BOT_NOTIFY_WEBHOOK` | `notify.webhook` | **secret** |
| `BOT_NOTIFY_DISCORD` | `notify.discord_webhook` | **secret** |
| `BOT_NOTIFY_TELEGRAM_TOKEN` | `notify.telegram_token` | **secret** |
| `BOT_NOTIFY_TELEGRAM_CHAT` | `notify.telegram_chat_id` | |
| `BOT_NOTIFY_PUSHOVER_TOKEN` | `notify.pushover_token` | **secret** |
| `BOT_NOTIFY_PUSHOVER_USER` | `notify.pushover_user` | **secret** |
| `BOT_NOTIFY_APPRISE_URL` | `notify.apprise_url` | may contain credentials |

## Which settings need a restart

**Editing the file by hand always needs a restart**: the bot reads the file
once at startup and has no hot reload.

Settings changed through the UI or API apply immediately, with these
exceptions that are saved but only take effect at the next start:

- `screener.interval`
- `autotune.interval` and `autotune.bars`
- `test_mode` (it only decides what happens at startup; start or stop a
  window from the dashboard)

Settings the UI does not offer (`server`, `feed`, `finnhub`, `broker` and its
credentials, `storage`, `engine.eval_interval`, `engine.bar_interval`,
`watchlist` as written in the file, `strategy_overrides`) are file-only.

## Top-level keys at a glance

| Key | Page |
|---|---|
| `profile` | [General](Configuration-Reference-General#profile) |
| `server` | [General](Configuration-Reference-General#server) |
| `feed`, `binance_base_url`, `finnhub` | [General](Configuration-Reference-General#market-data) |
| `broker`, `alpaca`, `saxo`, `trading212` | [General](Configuration-Reference-General#broker) |
| `watchlist` | [General](Configuration-Reference-General#watchlist) |
| `storage` | [General](Configuration-Reference-General#storage) |
| `strategy`, `strategy_overrides` | [Strategy](Configuration-Reference-Strategy) |
| `limits` | [Money Limits and Sizing](Configuration-Reference-Money-Limits-and-Sizing#limits) |
| `costs` | [Money Limits and Sizing](Configuration-Reference-Money-Limits-and-Sizing#costs) |
| `portfolio`, `sectors`, `asset_classes` | [Money Limits and Sizing](Configuration-Reference-Money-Limits-and-Sizing#portfolio) |
| `engine` | [Engine, Exits and Protections](Configuration-Reference-Engine-Exits-and-Protections#engine) (sizing keys: [Money Limits and Sizing](Configuration-Reference-Money-Limits-and-Sizing#position-sizing-engine)) |
| `exits` | [Engine, Exits and Protections](Configuration-Reference-Engine-Exits-and-Protections#exits) |
| `protections` | [Engine, Exits and Protections](Configuration-Reference-Engine-Exits-and-Protections#protections) |
| `safety` | [Engine, Exits and Protections](Configuration-Reference-Engine-Exits-and-Protections#safety) |
| `screener` | [Screener](Configuration-Reference-Screener) |
| `autotune`, `test_mode`, `notify`, `ai`, `ml` | [Automation and Services](Configuration-Reference-Automation-and-Services) |
