# Configuration Reference: Automation and Services

← [Configuration Reference](Configuration-Reference)

**Contents:** [autotune](#autotune) · [test_mode](#test_mode) · [notify](#notify) · [ai — LLM advisor](#ai--llm-advisor) · [ml — learned classifier](#ml--learned-classifier)

---

## autotune

> ⚠️ **The only feature that rewrites your trading configuration without
> asking.** It is off by default. Leave it off until the manual per-symbol
> optimizer on the Strategy screen has produced proposals you agreed with for
> weeks.

On each pass autotune runs the per-symbol optimizer on every eligible
watchlist symbol and **writes a winning configuration into
`strategy_overrides` and the live engine**, with no confirmation. A proposal
is applied only if it passes **all** of:

1. `min_trades`: it traded enough in the backtest;
2. it is the best by `objective`;
3. its own backtested return is at least `min_return_pct`;
4. it beats **both** an isolated full-capital backtest of the current config
   **and** the symbol's real track record since autotune last changed it (on
   win rate and expectancy).

| Key | Default | Description |
|---|---|---|
| `autotune.enabled` | `false` | Master switch. Off = no automatic writes, ever (also for `on_loss`). |
| `autotune.interval` | `24h` | Time between scheduled passes (`0` = 24h). Restart needed to change. |
| `autotune.bars` | `1440` | Candle window per symbol per run (1440 one-minute bars ≈ one calendar day). Symbols with fewer cached bars are skipped. Restart needed. |
| `autotune.min_trades` | `10` | Reject a proposal that traded fewer times (`0` = 10). |
| `autotune.objective` | `blend` | What "better" means: `blend`, `return`, `winrate`, `sharpe`, `sortino`, `calmar`, `profitfactor`, `expectancy`. An unknown value falls back to `blend`. |
| `autotune.min_return_pct` | `0` | Floor on the proposal's own backtested return. `0` rejects any loss. |
| `autotune.run_only_for_symbols` | `[]` | Allow-list; empty = every watchlist symbol. |
| `autotune.exclude_symbols` | `[]` | Never tune these (applied after the allow-list). |
| `autotune.on_loss.enabled` | `false` | Also re-tune a symbol **immediately** after a losing streak (still requires `autotune.enabled`). |
| `autotune.on_loss.after_losses` | `0` (= `3`) | Consecutive losing closes that trigger a re-tune; it fires again every further N in a row. Only a winning or breakeven close resets the count (a re-tune does not). Below 2 is not recommended. |
| `autotune.on_loss.cooldown` | `0s` (example: `6h`) | Minimum time between two re-tunes of the same symbol. `0` = no cooldown. |

Notes:

- Only one search runs at a time across the bot (shared with the manual
  optimizer and the screener probe). A busy slot is retried after 5 minutes.
- If you save the strategy while a search runs, that search's result is
  discarded (it was computed against the old base).
- Per-symbol exclusion and allow-listing are one click on the Watchlist
  screen; a pass can be started from Settings or with `POST /api/autotune/run`.
- Every change is announced as an `audit` notification and is visible in
  `strategy_overrides` in your file.
- `protections.drop_after_losses` reads the same loss counter and wins when
  both trigger; set it well above `after_losses` ("re-tune a few times, give
  up if that did not help").

---

## test_mode

A **simulated training window over real data**. While active, the engine
reads live prices and runs the full strategy, sizing, limits and exits, but
every order goes to an in-memory simulator **seeded from your real account's
cash and positions**. After `duration` it reverts to the real broker by
itself.

| Key | Default | Description |
|---|---|---|
| `test_mode.enabled` | **`true`** (when the block is absent; the example file sets `false`) | Open a window automatically **at every start**. Does not affect starting or stopping a window from the dashboard. |
| `test_mode.duration` | `48h` | Window length (`0` = 48h). Also the default for a window started from the dashboard. |

Properties:

- Fills use your cost model (commission, spread, slippage).
- Trades are marked `Simulated` in the trade log and **nothing simulated is
  saved** to the database: not positions, not daily spend.
- The real position book is set aside when the window opens and restored when
  it closes.
- It refuses to start while a protection **halt** is active, or while a real
  limit order is resting.
- It ends early if the order-rate circuit breaker trips.

Because the built-in default is `enabled: true`, a config without a
`test_mode:` block starts every run in test mode. Write the block out with
the value you want.

---

## notify

Alerts are queued and sent by a background worker; a slow or broken sink
never slows trading (the queue drops events when full). Every configured sink
receives every subscribed event. Credentials: [Broker and API Keys →
Notification services](Broker-and-API-Keys#notification-services).

| Key | Default | Description |
|---|---|---|
| `notify.enabled` | `false` | Master switch. |
| `notify.events` | `[]` (= `trade, halt, error, audit`) | Event kinds to send. An explicit list **replaces** the default. Unknown kinds are refused. |
| `notify.min_notional` | `0` | Suppress fill alerts for orders smaller than this value. |
| `notify.timeout` | `10s` | Per-delivery timeout. |
| `notify.webhook` | `""` | Any URL receiving the event as a JSON `POST`. Env: `BOT_NOTIFY_WEBHOOK`. |
| `notify.discord_webhook` | `""` | Discord channel webhook URL. Env: `BOT_NOTIFY_DISCORD`. |
| `notify.telegram_token` | `""` | Telegram bot token. Env: `BOT_NOTIFY_TELEGRAM_TOKEN`. |
| `notify.telegram_chat_id` | `""` | Target chat ID. Env: `BOT_NOTIFY_TELEGRAM_CHAT`. |
| `notify.pushover_token` | `""` | Pushover application token. Env: `BOT_NOTIFY_PUSHOVER_TOKEN`. |
| `notify.pushover_user` | `""` | Pushover user or group key. Env: `BOT_NOTIFY_PUSHOVER_USER`. |
| `notify.pushover_device` | `""` | Send to one device only. |
| `notify.pushover_priority` | `0` | Base priority for routine events (−2 silent … 1 high). Halts and errors go one level higher (max 1). Emergency priority 2 is deliberately not reachable. |
| `notify.apprise_url` | `""` | Apprise API endpoint (stored config `…/notify/<key>`, or stateless `…/notify`). Env: `BOT_NOTIFY_APPRISE_URL`. |
| `notify.apprise_services` | `""` | Stateless mode: comma-separated Apprise service URLs. |
| `notify.apprise_tag` | `""` | Stored-config mode: which tagged entries to notify. |

Event kinds:

| Kind | Sent when |
|---|---|
| `trade` | an order filled |
| `halt` | a protection or the circuit breaker stopped trading, or the broker never confirmed an order — **must not be missed** |
| `error` | an order failed (with the broker's message), an upstream API failed, or the broker refuses an instrument |
| `audit` | the bot changed itself: an autotune apply, a screener pass changing the watchlist, an order cancelled, modified or submitted as a bracket |
| `blocked` | a limit or protection refused an order (noisy; off by default) |

A sink needing two values (Telegram, Pushover) stays inactive until both are
set. A halt that meets HTTP 429 or 5xx is retried up to 3 times honouring
`Retry-After`; routine events are not retried. A webhook that answers with a
redirect counts as failed: configure the final URL. Delivery counters are on
the Diagnostics screen and at `GET /api/notify`.

---

## ai — LLM advisor

Turns an LLM's opinion into one detector vote. **No account, position or
balance data is ever sent**, only normalised indicator readings. Add `ai` to
`strategy.detectors` to use it. See
[Technical Indicators → ai](Technical-Indicators#ai--llm-advisor).

| Key | Default | Description |
|---|---|---|
| `ai.enabled` | `false` | Master switch; off = the `ai` detector always votes HOLD. Env: `BOT_AI_ENABLED`. |
| `ai.provider` | `ollama` | `ollama` (native API) or `openai` (any OpenAI-compatible `/v1/chat/completions`: OpenAI, OpenRouter, LM Studio, vLLM, llama.cpp). Env: `BOT_AI_PROVIDER`. |
| `ai.base_url` | `http://localhost:11434` | Endpoint. Env: `BOT_AI_BASE_URL`. |
| `ai.model` | `llama3.2` | Model name. Env: `BOT_AI_MODEL`. |
| `ai.api_key` | `""` | Bearer token for `openai`. Env: `BOT_AI_API_KEY`. |
| `ai.timeout` | `20s` | Per-request deadline. |
| `ai.refresh_interval` | `15m` | Minimum time between calls for the same symbol (and only when its readings changed). |
| `ai.max_age` | `1h` | Verdicts older than this are ignored. Must not be shorter than `refresh_interval`. |
| `ai.blocking` | `false` | `true` waits for the model instead of using the cache. **Only** for deliberate (very slow) backtests; never for live trading. |
| `ai.temperature` | `0` | Sampling temperature; 0 = as reproducible as the model allows. |
| `ai.max_concurrent` | `2` | Requests in flight (protects a single local GPU). |
| `ai.min_confidence` | `0.15` | Below this the model's answer is demoted to HOLD. |
| `ai.max_strength` | `1.0` | Cap on the strength it contributes (0…1). Lower it (e.g. `0.3`) so the LLM can tilt but not carry a decision. |
| `ai.system_prompt` | `""` | Replaces the built-in instruction prompt. |

Every failure (unreachable, timeout, unparseable, stale, low confidence)
becomes HOLD and is listed on the Diagnostics screen under source `ai`. With a
hosted provider, your symbols' indicator snapshots leave your machine.

---

## ml — learned classifier

A per-symbol logistic regression on the same 16 normalised indicator
features, predicting whether the price `horizon` bars ahead is at least
`threshold` higher. Add `ml` to `strategy.detectors` to use it. See
[Technical Indicators → ml](Technical-Indicators#ml--learned-classifier).

| Key | Default | Description |
|---|---|---|
| `ml.enabled` | `false` | Master switch; off = the `ml` detector always votes HOLD. |
| `ml.horizon` | `10` | Bars ahead the label looks. |
| `ml.threshold` | `0.005` | Forward return that counts as "up" (0.5%). `0` asks "did it tick up", which after costs is not tradeable. |
| `ml.train_bars` | `1500` | Rolling training window, in bars. |
| `ml.retrain_every` | `250` | Refit cadence, in bars (so backtest and live agree). |
| `ml.min_samples` | `200` | Fewest labelled rows needed to fit at all. |
| `ml.buy_prob` | `0.58` | Vote BUY when p(up) is `buy_prob − 0.5` above the window's base rally rate. |
| `ml.sell_prob` | `0.42` | Vote SELL when p(up) is `0.5 − sell_prob` below the base rate. With rare rallies the SELL line can fall below zero, and the model then never sells. |
| `ml.min_skill` | `0.02` | How much the model's held-out votes must beat chance before it may vote at all. Measured out of sample: a twin fitted on the older 3/4 of the window votes on the newest 1/4; fewer than 20 held-out votes = no skill. `0` = no check. |
| `ml.max_strength` | `0.5` | Cap on the strength it contributes (0…1). `0` means the default (not "mute"); outside 0…1 is refused. |
| `ml.epochs` | `300` | Training iterations (full-batch gradient descent, deterministic). |
| `ml.learning_rate` | `0.05` | Step size. |
| `ml.l2` | `0.01` | Regularisation; the main brake on overfitting the window. |

Expect the skill check to silence it most of the time ("skill … below
min_skill"): bar-to-bar direction is close to unpredictable from indicators
alone. That is the honest answer, not a malfunction. Status, models trained
and mean skill: Diagnostics screen and `GET /api/ml`.
