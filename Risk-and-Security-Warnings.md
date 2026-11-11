# Risk and Security Warnings

> ## ⚠️ Read this page completely before connecting a live account.
>
> **go_finance_bot can lose all the money in the account you connect it to.**
> It is provided **as is, without warranty of any kind**, for educational
> purposes. It is **not financial advice**. The authors and contributors
> accept **no responsibility or liability** for any financial loss, missed
> profit, broker fee, tax consequence or other damage, whether caused by bugs,
> bad signals, market conditions, broker or data-provider failures,
> misconfiguration, or anything else. **You** are responsible for every order
> it places.

**Contents**

1. [Financial risks](#1-financial-risks)
2. [The strategy itself](#2-the-strategy-itself)
3. [Technical and operational risks](#3-technical-and-operational-risks)
4. [Features that need extra care](#4-features-that-need-extra-care)
5. [Security of the installation](#5-security-of-the-installation)
6. [Legal, tax and broker terms](#6-legal-tax-and-broker-terms)
7. [What the safety features do, and what they do not](#7-what-the-safety-features-do-and-what-they-do-not)
8. [Minimum precautions](#8-minimum-precautions)

---

## 1. Financial risks

- **Total loss is possible.** Money limits cap exposure; they do not cap
  losses on what is already invested. A position can fall far beyond its
  stop.
- **Stops are not guarantees.** A market that **gaps** (overnight, on news, at
  the open) fills a stop at the next available price, which can be much worse.
  In a fast market a stop becomes a market order into a falling price.
- **Exits are executed by the bot, not by the broker.** Stop-loss, trailing
  stop, take-profit and max-hold are checked by the running bot every 30
  seconds and sent as market orders when they trigger. **If the bot is down,
  disconnected, halted, or the venue is closed, nothing protects your
  positions.** (Saxo bracket orders placed through the API are the exception:
  their legs rest at the broker.) Consider placing your own protective orders
  at the broker for large positions.
- **Trading off can freeze exits.** When trading is switched off (by you, by a
  protection halt or by the circuit breaker), protective exits are only
  recorded as `dry-run` unless `exits.bypass_trading_halt: true`.
- **Liquidity and spread.** Thinly traded instruments have wide spreads and
  jump. A strategy whose edge is smaller than its round-trip cost loses money
  at every win rate.
- **Currency risk.** Positions in another currency move with the exchange
  rate. Conversions rely on external rate data that can be delayed or
  unavailable.
- **Concentration.** Several positions in correlated names are one bet. The
  portfolio caps are off by default.
- **Percentage limits grow with the account,** including with unrealised
  profits, so a winning streak raises the amount at risk.
- **Deposits and withdrawals** look like profit and loss to the drawdown and
  daily-loss halts. A deposit can hide a day's trading losses from the daily
  limit.

## 2. The strategy itself

- **Technical indicators have no proven edge** in general. The detectors in
  this bot are standard, widely known formulas. Any edge they had in a given
  market is likely competed away.
- **Backtests flatter.** They assume fills at modelled prices, ignore partial
  fills and rejections, and use real share volume where live trading uses tick
  counts. Live results are typically worse.
- **Optimisation overfits.** Searching thousands of configurations on one
  dataset always produces an impressive winner by chance. Only walk-forward
  and out-of-sample tests guard against this, and imperfectly.
- **Markets change.** A configuration fitted to a trending period bleeds in a
  sideways one.
- **The AI detector is a language model guessing from numbers,** not an edge.
  The **ML detector** usually finds nothing; when its skill check silences it,
  that is the correct result.
- **Synthetic data proves nothing** about a strategy.
- **Profiles are starting points,** not recommendations.

## 3. Technical and operational risks

- **Software bugs.** This is hobby-grade open-source software with an
  extensive test suite, but no test suite catches everything. A bug can place
  a wrong order, size one incorrectly, or fail to sell.
- **Broker API changes and outages.** Brokers change their APIs, rate-limit,
  return errors or go down. An order may be rejected, partially filled or
  accepted without confirmation.
- **Unconfirmed orders.** When the broker does not confirm an outcome, the
  bot does not guess: the order is flagged (a `halt` alert), keeps its
  reserved budget, and needs **you** to check the broker and reconcile it.
- **Retries and duplicates.** The Alpaca and Trading 212 adapters send no
  client order ID, so a network timeout after the broker received an order
  can, in rare cases, leave you unsure whether an order exists. Check the
  broker when in doubt.
- **Data problems.** Delayed, missing, stale or wrong prices produce wrong
  decisions. The bot rejects obviously bad ticks and cross-checks the price
  before ordering, but cannot detect every error. A mock feed (no data source
  configured) produces random prices.
- **Symbol mismatch.** The same name trades on several exchanges in different
  currencies. A wrong listing means wrong prices, wrong hours or an
  untradeable instrument. Check `GET /api/orderable` and the Watchlist tags.
- **Exchange calendars.** Market hours are inferred from the symbol suffix;
  holidays and auctions are not modelled (except through Saxo's calendar).
- **Host failures.** Power, network, disk full, clock drift, container
  restarts. Keep the host reliable and monitor `/health`.
- **Restarts.** Positions are persisted, but a restart during a resting limit
  order or right after a fill is the moment most likely to need manual
  reconciliation (Positions → Reconciliation).

## 4. Features that need extra care

| Feature | Risk |
|---|---|
| `engine.trading_enabled: true` | Real orders. Everything else on this page applies. |
| A broker's **live** endpoint | Real money. Keep paper/demo until proven. |
| `autotune` | Rewrites the strategy **without asking**, unattended, from short backtests. |
| `engine.scale_in` | Averaging down: enlarges losing positions. |
| `engine.allow_pyramiding` | Adds to positions repeatedly. |
| `exits.bypass_trading_halt` | Real sells continue while trading is off (often wanted, but know it). |
| `profile: aggressive` | Deeper drawdowns by design; trend gate off. |
| `ai` with a hosted provider | Your symbols and indicator data leave your machine. |
| `test_mode` stop | All following orders go to the **real** broker. |
| Manual orders and brackets | Bypass the trading switch, the circuit breaker and the sector/correlation caps (money limits still apply). |

## 5. Security of the installation

Anyone who can reach the bot's port **without** an auth token, or who has
the token, can place orders, cancel them, change limits and turn live trading
on.

- **Always set `server.auth_token`.** It is empty by default, which means
  **no authentication at all**.
- **Do not expose the port to the internet.** Bind to `127.0.0.1`, reach it
  over a VPN, or put a TLS reverse proxy (with an extra authentication layer)
  in front. See [Initial Setup and Security](Initial-Setup-and-Security#3-secure-access-to-the-web-ui-and-api).
- **The token is all-powerful and never expires.** No user accounts, scopes or
  rate limiting. Use a long random value, keep it secret, rotate it if it may
  have leaked. Prefer the `Authorization` header over the `?token=` query
  parameter, which ends up in logs.
- **Protect secrets.** `config.yaml` can contain broker keys, the auth token
  and alert tokens. Keep it `0600`, prefer environment variables, never commit
  or share it, and keep backups access-controlled.
- **Least-privilege broker keys.** Use the narrowest permissions and an IP
  restriction where the broker offers them. Never give the bot withdrawal
  rights; it needs none.
- **The database** (`finance_bot.db`) contains your full trading history and
  positions. Treat it as private.
- **Supply chain.** Use the official image `kellerman81/go_finance_bot` with a
  pinned version tag, or build from source you have reviewed. Verify release
  archives against `checksums.txt`.
- **The container runs as an unprivileged user** (uid 10001); keep it that way
  and mount only the data directory.
- **Keep it updated.** Fixes, including security fixes, only reach you if you
  update. Read the release notes first; behaviour can change.
- **Alerts can leak.** Notifications contain symbols, quantities and prices.
  Use private channels.
- **Phones and browsers.** "Remember on this device" stores the token in the
  browser. Only use it on devices you control.

## 6. Legal, tax and broker terms

- **Check your broker's terms.** Some brokers restrict or forbid automated
  trading or API use on certain account types. Saxo requires an approved
  application for live automated trading.
- **Regulation.** Depending on your country, automated trading, frequency of
  trading, or managing money for others may be regulated. Use the bot only for
  your own account.
- **Taxes.** Every trade can be a taxable event. Frequent trading creates
  many. Keep records; the trade log (`GET /api/trades`) helps, but it is not
  tax documentation.
- **Pattern-day-trading and similar rules** (e.g. for US margin accounts)
  can restrict accounts that trade often.

## 7. What the safety features do, and what they do not

| Feature | Does | Does not |
|---|---|---|
| Money limits | Clamp or refuse every buy that would exceed a cap; fail closed | Limit losses on positions already held |
| Protective exits | Sell at a stop, trail, target or time limit while the bot runs | Guarantee the price; work while the bot is down or halted (unless bypass is on) |
| Protections | Halt new entries after drawdowns, daily losses, repeated stop-outs | Close positions; clear themselves |
| Circuit breaker | Switch trading off when automated orders exceed a rate | Catch a slow, steady loss |
| Test mode | Rehearse with your real account's numbers, no real orders | Predict how real fills will behave |
| Portfolio caps | Refuse buys that concentrate the book | Apply to manual orders (except per-class slots) |
| Backtests | Measure how a configuration behaved on past data | Predict the future |

## 8. Minimum precautions

Before real money:

- [ ] Auth token set, port not publicly reachable.
- [ ] Secrets in environment variables; config `0600`; backups exist.
- [ ] Money limits sized for an amount you can afford to **lose completely**.
- [ ] Real costs configured; backtests on real data with walk-forward.
- [ ] Weeks of paper or test-mode trading, including a halt you resumed.
- [ ] Protections on and tightened; `safety.max_orders_per_min` low.
- [ ] Alerts for `trade`, `halt` and `error` arrive on your phone.
- [ ] `autotune`, scale-in and pyramiding off unless deliberately tested.
- [ ] You can stop it in seconds (dashboard **Toggle trading**,
      `POST /api/trading`, or stop the container) and you know how to close
      positions directly at your broker.
- [ ] You check it **daily**: trades, errors, positions vs broker.

Start small. Stay small until the bot has earned more trust than a backtest
can give it.
