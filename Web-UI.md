# Web UI

The bot serves its own browser interface at **`http://<host>:8080/v2/`**
(the root `/` redirects there). It needs no build step, no Node and no
external assets: pages are rendered on the server and a ~240-line script
swaps them in.

**Contents**

- [Logging in](#logging-in)
- [The header: status pills](#the-header-status-pills)
- Screens: [Dashboard](#dashboard) · [Chart](#chart) · [Positions](#positions) · [Trades](#trades) · [Watchlist](#watchlist) · [Strategy](#strategy) · [Settings](#settings) · [Diagnostics](#diagnostics)
- [Language and theme](#language-and-theme)
- [Security of the UI](#security-of-the-ui)

---

## Logging in

If `server.auth_token` is set, the UI asks for it once:

- By default the token is kept in the tab's `sessionStorage` and forgotten
  when the tab closes.
- **Remember on this device** keeps it in the browser's local storage. Only
  use that on a device you control: anyone with the token controls the bot.
- **Lock** (top right) forgets the token in this browser.

If no token is configured, a red banner reads **"This API is
unauthenticated."** It stays until you set one. See
[Initial Setup and Security](Initial-Setup-and-Security#3-secure-access-to-the-web-ui-and-api).

## The header: status pills

Always visible at the top:

| Pill | Meaning |
|---|---|
| **trading ON / trading OFF** | Whether automated orders are placed. OFF = dry run. |
| **TEST MODE** | A simulated window is active; hover for when it ends. |
| **HALTED** | A protection (drawdown, daily loss) or the circuit breaker stopped trading. Resume on Diagnostics. |
| **broker: …** | The active broker adapter (`sim`, `alpaca`, `trading212`, `saxo`). |
| **cash … / equity …** | Account cash and total equity (cash + holdings). |
| **live / reconnecting…** | The live event stream. While reconnecting, data still refreshes by polling. |

**↻ Refresh** reloads the current screen.

---

## Dashboard

The operational overview.

- **Tiles:** equity, cash, open positions, symbols tracked, orders placed,
  spent today (against `max_daily_spend`), evaluations run, time of the last
  evaluation.
- **Toggle trading:** switches automated trading on or off (asks for
  confirmation before turning it on). Switching on is refused unless the money
  limits are valid for trading. This is the fastest kill switch.
- **Start / Stop test mode:** opens or ends a simulated window seeded from the
  real account. Stopping asks for confirmation, because all following orders go
  to the real broker again.
- **Equity curve:** equity since the page was opened.
- **Signals:** the latest BUY/SELL/HOLD per symbol with its strength and the
  full reason string.
- **Open positions:** what the bot opened and still manages, with quantity,
  entry and current value.
- **Activity:** a live stream of signal changes and trades as they happen.
- **Live engine:** runtime metrics (ticks ingested, bars completed, evaluation
  cycles, open orders).

## Chart

A candlestick chart of one watchlist symbol with **this bot's own
decisions** marked on it.

- Pick the **symbol**, the **resolution** (1, 5, 15, 60 minutes, daily) and the
  number of **bars**.
- Green ▲ = buys, red ▼ = sells. **Filled** markers are real fills; **hollow**
  markers are dry-run or blocked decisions.
- Volume bars below the price. Zero-volume bars are filled intervals where
  nothing traded.
- Hover a candle or marker for its values. With too many bars to draw bodies,
  the chart switches to a close-price line.

## Positions

Three views of what you hold, and the tools to fix disagreements.

- **Bot records:** positions the bot opened and manages, with entry price and
  time, trailing peak, scale-out progress. These drive the exits, the
  `max_hold` barrier and realised P&L.
- **Broker holdings:** what the broker says you own.
- **Reconciliation:** symbols where the two disagree, with actions:
  - **Adopt:** the broker holds something the bot has no record of (bought
    by hand, or before a restart). Adopting creates the record so that
    scale-out, `max_hold` and P&L work for it. Places no order. Refused while
    an order for the symbol is still in flight. The bot also adopts such
    holdings automatically after `limit_timeout + 1 minute`.
  - **Forget:** the bot has a record but you already sold the position
    yourself. Drops the record. Places no order, books no P&L.
  - **Sell:** a manual market sell (asks for confirmation).
- **Allocation by asset class:** value, share of equity, cap, remaining
  headroom and an *at cap* marker per class, measured exactly the way
  `portfolio.max_pct_per_asset_class` measures it.

## Trades

- **Realised performance:** closed round trips for the last week, month or
  all time: number, wins, losses, win rate, total and average P&L.
- **Decision log:** every decision the bot made: `filled`, `dry-run`,
  `blocked` (a limit or protection refused it, with the reason), `error`
  (the broker refused it), `halted`, `cancelled`, `modified`. Filter by symbol,
  side and status. Closing sells carry their realised P&L, and every entry
  keeps the indicator snapshot and the strategy configuration in force at the
  time. Simulated (test-mode) trades are marked as such.

## Watchlist

Manage what the bot tracks.

- **Add** symbols by ticker, or **search by company name** (e.g. "Lanxess").
  Results show ticker, company, exchange and whether **your broker can
  trade that listing** (`tradeable` / `not at your broker`). Tradeable
  listings are listed first. Search needs no API key.
- Each row shows the current price, company name, **asset class**, **sector**,
  and tags:
  - **auto**: found by the screener; a later pass may drop it. Add it by hand
    to keep it.
  - **not tradeable**: the broker refuses orders for it; the bot stopped
    trying.
  - **n/m losses**: the consecutive-loss streak toward `autotune.on_loss`.
  - **autotune excluded / autotune: only this**: the symbol's autotune scope.
- Per-symbol buttons: **Remove**, **Exclude from / Include in autotune**,
  **Restrict autotune to only this** (an allow-list, so it asks first).
- **Screener verdicts:** why each candidate of the last screening pass was
  kept or dropped: asset class, sector, resolution judged on, trend R², own
  drawdown, cost multiple, spread estimate and probe result.
  **Re-screen now** runs a pass immediately.

## Strategy

- **Strategy form:** the detector sets for buying and selling, combine
  modes, minimum strengths and every indicator period. Saving applies it live
  and writes it to `config.yaml`. A strategy whose warmup could never
  complete is refused.
- **Detector matrix:** every detector's current call for every symbol,
  including detectors that are not active (• marks the active set). Useful to
  see what a detector *would* add before you enable it.
- **Per-symbol overrides:** symbols trading on their own parameters
  (`strategy_overrides`), highlighting what differs from the shared config.
  Read-only here; edit `config.yaml` or let autotune write them.
- **Symbol health:** realised track record and current protection lock per
  traded symbol, with an **Optimize** shortcut.
- **Field optimizer:** backtests the candidate values of **one** setting
  against a symbol's cached history, holding everything else fixed, and shows
  return, win rate, drawdown, Sharpe and trade count per value. **Apply**
  sets the winning value; for a shared engine or exit setting it points you
  to the Settings tab instead.
- **Per-symbol optimizer:** runs a bounded guided search plus a refinement
  pass on one symbol's own cached history and proposes a
  `strategy_overrides` entry. It shows the proposal next to the symbol's
  current config, both as a full-capital "what if" and as its real track
  record, and explains why a proposal was or was not accepted. **Nothing is
  applied automatically**: copy the proposal into `config.yaml` yourself.
  Only one search runs at a time across the whole bot.

## Settings

Every live-editable block as a form. Saving a form **applies it immediately
and writes the changed values back to `config.yaml`**, keeping comments and
formatting. If the file cannot be written, you see *"applied, but not saved"*.
Sections marked as dangerous are highlighted.

| Section | What it controls |
|---|---|
| Money limits | `limits.*` (refused if it would leave trading enabled without the required limits) |
| Position sizing | `engine.min_positions`, `max_risk_size_usd`, `min_order_size_usd` |
| Holding & confirmation | `engine.keep_interval`, `confirm_buy`, `confirm_sell` |
| Exits | stop-loss, trailing, take-profit, ATR stops, ROI ladder, `max_hold`, scale-out |
| Entries ⚠ | pyramiding, `skip_full_slots`, the scale-in ladder |
| Protections | cooldowns, guards, drawdown and daily-loss halts, `drop_after_losses` |
| Costs | commission, spread, slippage, `measure_spread` |
| Portfolio | sector, correlation and asset-class caps; hand-written sector and asset-class maps |
| Screener | the screener's filters, ranking and limits (per-class profiles are config-file only) |
| Autotune ⚠ | the unsupervised auto-optimizer and its loss trigger |
| Test mode ⚠ | whether a simulated window opens at startup, and its length |
| Notifications | sinks, subscribed events, thresholds |
| AI advisor | LLM provider, model, timing, confidence and strength caps |
| ML detector | label, training window, probabilities, skill floor |

Details worth knowing:

- **Secrets** (alert tokens, webhook URLs, the LLM key) show as `********`.
  Saving the form with the mask unchanged keeps the stored secret.
- Durations are written like in the file: `30m`, `2h`, `0s`.
- Editing protections keeps an active halt and existing symbol locks.
- The screener and autotune **intervals** need a restart; the form says so.

## Diagnostics

- **Protections:** state (running / HALTED and why), drawdown, equity peak,
  locked symbols with the reason. **Resume trading** clears a halt and
  re-bases the drawdown peak to current equity (it asks first). **Unlock**
  releases one symbol's cooldown or stop-guard lock.
- **API errors:** the last 300 failures from the data feed, broker, history
  provider, AI and alert services, grouped by source. Also notices such as
  "limit orders fall back to market on this broker" or "Yahoo substituted
  hourly bars".
- **AI and ML detectors:** provider and model, call and error counts, cached
  verdicts, last error; models trained and mean skill above the base rate.
- **Alert delivery:** configured sinks and sent / failed / dropped counters.

Orders whose fill the broker never confirmed are not shown as a panel; they
are raised as a `halt` alert and listed by `GET /api/unconfirmed`. Check your
broker, then clear each one with `DELETE /api/unconfirmed/:id` (see
[API Reference](API-Reference#unconfirmed-orders)).

## Language and theme

- **English** and **German**, chosen by the `?lang=` parameter, a cookie, or
  the browser's `Accept-Language`.
- A **Theme** switch for light and dark.

## Security of the UI

- All data screens require the token when one is set. Only the page shell,
  the stylesheet, the script and the login form are public; they contain no
  data.
- A strict Content-Security-Policy without inline script, `X-Content-Type-Options:
  nosniff`, `Referrer-Policy: no-referrer` and `X-Frame-Options: DENY`.
- The token travels in an `Authorization` header, never in a URL; the live
  stream is read with `fetch` so it can carry the header too.
- Forms and actions refuse requests from other sites (checked through
  `Origin` / `Sec-Fetch-Site`), so a malicious page cannot post to the bot.
- Destructive actions (enable trading, sell, resume, forget, run autotune)
  ask for confirmation.

➡️ Next: **[API Reference](API-Reference)**
