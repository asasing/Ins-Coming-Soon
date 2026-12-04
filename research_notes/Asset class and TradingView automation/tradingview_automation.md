# TradingView to Broker/Exchange Automation (state as of 2026-12-04)

> **Method and source caveat (read first):** This session's network blocked direct page fetches of tradingview.com, traderspost.io, crosstrade.io and pickmytrade.io (DNS failures in the sandbox). **Every figure below comes from web-search result summaries**, not from reading the pages in full. Where a summary quotes TradingView's own help center or Pine docs, that is noted as "(TV official, via search summary)". Most other sources are vendor blogs that sell competing bridges, so treat their numbers as indicative. Re-check prices and limits on the official pages before buying anything.

## 1. TradingView native broker integrations (Trading Panel): which brokers, and can Pine auto-trade through them?

### Takeaway
TradingView's integrated brokers (IBKR, Tradovate, OANDA, several crypto exchanges, and others) support **manual** trading from the chart only. As of late 2026, TradingView's help center still says Pine strategies run in backtest mode only, and no source showed native auto-execution of Pine strategies at a connected broker. Any automation has to go through alerts, a webhook, and an external executor.

### Cited Findings
- TradingView help center: "strategy trading is limited to the backtesting mode only" and "automated strategy trading with a brokerage account is not available on TradingView yet". The page is undated. — [TradingView: How to autotrade using Pine Script strategies](https://in.tradingview.com/support/solutions/43000481026) (TV official, via search summary)
- No 2026 TradingView announcement of native strategy-to-broker automation turned up. A 2026 PineConnector article quotes the same "not yet available" wording, and says Pine strategies simulate fills in TradingView's broker emulator while integrated brokers support manual chart trading. — [PineConnector: Can TradingView trade automatically at your broker? (2026)](https://www.pineconnector.com/blogs/pico-blog/can-tradingview-trade-automatically-at-your-broker); [QuantVPS](https://www.quantvps.com/blog/tradingview-automated-trading)
- **Interactive Brokers:** bracket and OCO orders work from TradingView's order panel. Advanced IBKR algos (SMART routing options, TWAP, VWAP) still need TWS. One source cites IBKR saying Pine Script cannot place trades through the native IBKR connection. This conflicts with a review that describes alert-driven IBKR automation, which in practice means a third-party bridge. — [NexusFi Academy](https://nexusfi.com/a/platforms/tradingview-broker-integration); [FinancialTechWiz IBKR vs TradingView](https://www.financialtechwiz.com/post/interactive-brokers-vs-tradingview/)
- **Tradovate** (futures) is a native integration. Supported order types: market, limit, stop, stop-limit, bracket and OCO. Brackets can only be attached to entries placed from the order panel, not to the chart's quick buy/sell buttons. — [ForTraders: Connect Tradovate to TradingView (2026)](https://fortraders.com/blog/how-to-connect-tradovate-to-tradingview); [TradingView broker page: Tradovate](https://in.tradingview.com/broker/Tradovate)
- **OANDA:** forex-focused, 70+ pairs through the Trading Panel, with market, limit, stop and trailing-stop orders. — [FXRecap best brokers for TradingView 2026](https://fxrecap.com/forex-brokers/best-brokers-for-tradingview)
- **Crypto:** Binance, Coinbase Advanced, Bybit, OKX, Phemex and HTX are listed among TradingView-connected crypto brokers with DOM support. — [FinancialTechWiz: TradingView DOM](https://www.financialtechwiz.com/post/tradingview-order-book-dom/)
- Broker availability on TradingView varies by country. Third-party "best broker" lists for 2026 (FXCentrum, PrimeXBT, Fusion Markets, etc.) are review or affiliate rankings, not an authoritative integration list. — [FXStreet best TradingView brokers 2026](https://www.fxstreet.com/brokers/best/tradingview-brokers); [BrokerChooser (data updated Aug 2026)](https://brokerchooser.com/best-brokers/best-brokers-for-tradingview-in-canada)

### Inferences
- If you want the convenience of trading on the chart, a TradingView-integrated broker is useful for **manual override and monitoring** (for example, flattening a position from the chart if the bot misbehaves). It is not an automation path.
- Bitget and other exchanges not covered here need checking against TradingView's live broker list for your country.

### Gaps
- Could not read TradingView's official broker list (https://www.tradingview.com/brokers/) because the host was blocked. There is no authoritative, complete late-2026 list here. Bitget's status as an integrated TradingView broker is unverified.
- Exact OKX and Binance order-type support inside TradingView's panel is not confirmed.

## 2. Webhook alerts: plans, pricing, limits, message format, latency, reliability

### Takeaway
Webhooks need a paid plan; Essential is the cheapest that includes them. Premium is the realistic minimum for a bot that has to keep running, because its alerts don't expire. TradingView sends POSTs from 4 published IPs, only to ports 80/443, and requires 2FA on the account. Delivery is best-effort: expect delays from seconds up to about a minute on illiquid bars, possible duplicates, and intrabar false signals unless you use "Once Per Bar Close".

### Cited Findings
**Plans and pricing (late 2026, third-party summaries; sources conflict):**
- Sept 2026 comparison, monthly / annual-equivalent per month: Essential $14.95 / $12.95, Plus $34.95 / $29.95, Premium $69.95 / $59.95, Ultimate $239.95 / $199.95. A June 2026 article gives the same monthly prices. Older April 2026 posts show lower prices, for example Premium at $49.95 per month billed annually, which are probably stale. — [Tickerly best TradingView plan 2026](https://tickerly.net/best-tradingview-plan/); [supa.is Essential vs Plus vs Premium 2026](https://supa.is/article/tradingview-essential-vs-plus-vs-premium-which-plan-2026); [friendofthetrend plan comparison](https://friendofthetrend.com/tradingview/plan-comparison/)
- Free Basic plan: no webhook notifications and no indicator or strategy alerts. Essential is the lowest tier with webhooks. — [crosstrade: which plan for webhooks](https://crosstrade.io/blog/tradingview-plan-for-webhook-alerts); [PickMyTrade plan guide](https://blog.pickmytrade.trade/tradingview-plan-you-need-for-webhook-automated-trading/)
- Conflict: one TradersPost doc says webhooks need "Plus or higher". — [TradersPost docs](https://docs.traderspost.io/docs/learn/tradingview); most 2026 sources say Essential is enough — [Tickerly](https://tickerly.net/best-tradingview-plan/)

**Alert limits per plan (majority view of 2026 sources):**
- Basic: 3 price alerts, 0 technical. Essential: 20 price + 20 technical. Plus: 100 + 100. Premium: 400 + 400. Ultimate: 1,000 + 1,000. Price and technical alerts are separate pools. — [chartwisehub alert limits 2026](https://chartwisehub.com/tradingview-alert-limits/); [stockalarm](https://pro.stockalarm.io/blog/tradingview-alert-limits); [LuxAlgo](https://www.luxalgo.com/compare/tradingview/alerts-limit/)
- Outliers: one Aug 2026 source lists Premium at 800 active (400 + 400) and Ultimate at 2,000. An older source says Ultimate is unlimited. — [ClearEdge](https://www.clearedge.trading/post/tradingview-alert-limits-plan-restrictions); [puravidaedge](https://puravidaedge.com/blog/tradingview-free-vs-premium-alerts)
- **Expiry:** Basic alerts last 1 month, Essential and Plus 2 months, Premium and Ultimate have no expiry (checked against the pricing page 2026-10-18 per one source). — [takeprofitapp alerts guide 2026](https://takeprofitapp.com/en/learn/tradingview-alerts-setup); [doneroad](https://doneroad.com/blog/tradingview-free-plan-alert-limits-in-2026-and-how-to-get-past-them)

**Webhook transport facts (TV official, via search summary):**
- Source IPs to allowlist: **52.89.214.238, 34.212.75.30, 54.218.53.128, 52.32.178.7**. — [TradingView: About webhooks](https://www.tradingview.com/support/solutions/43000529348)
- Only URLs on ports **80 and 443** are accepted. — [TradingView: About webhooks (IN)](https://in.tradingview.com/support/solutions/43000529348)
- Webhook alerts require **2-factor authentication** on the TradingView account. — [TradingView: How to configure webhook alerts](https://www.tradingview.com/support/solutions/43000529348-webhooks)
- Content-Type is `application/json` if the message body is valid JSON, otherwise `text/plain`. You can't set custom headers, so authentication has to go in the body or the URL. — [TradingView webhooks](https://www.tradingview.com/support/solutions/43000529348-how-to-configure-webhook-alerts/)
- Unverified third-party claims: a roughly 3-second response timeout and AWS us-west-2 hosting are not in TradingView's docs. — [PickMyTrade IP allowlist](https://blog.pickmytrade.io/how-to-allowlist-tradingviews-4-webhook-ips/); [tv-hub webhook IPs](https://www.tv-hub.org/docs/webhook-urls-and-ip/)

**Message format:**
- Placeholders such as `{{ticker}}`, `{{close}}`, `{{timenow}}`, `{{strategy.order.action}}` and `{{strategy.order.alert_message}}` are substituted before the POST. The usual strategy pattern is the "Order fills" alert with `{{strategy.order.alert_message}}` in the message box, and placeholders can sit inside JSON string values. — [TradingView: variable value in alert](https://www.tradingview.com/support/solutions/43000531021); [crosstrade: Pine variables in alerts](https://crosstrade.io/blog/using-pine-script-variables)
- Placeholders are reportedly **not** parsed inside `alert()` messages. Build dynamic strings in Pine with `str.tostring()` instead. TradingView also strips newlines from the Message field on save. (Third-party claims.) — [tv-hub placeholders](https://www.tv-hub.org/docs/pine-script/pine-placeholders/); [tv-hub alert message format](https://www.tv-hub.org/docs/pine-script/alert-message-format/)

**Latency and reliability:**
- TV official: OncePerBarClose alerts wait for the **first trade of the new bar** to confirm the close, so thin instruments can be several seconds late. If no trades occur (for example after the session closes), the server auto-closes the bar **1 minute** after its formal close. — [TradingView: Delays in OncePerBarClose alerts](https://ru.tradingview.com/support/solutions/43000773948/)
- Pine FAQ (official): an alert that fires on an open bar may not match the condition's final state once the bar closes. Use "Once Per Bar Close" to avoid this. — [Pine Script docs FAQ: Alerts](https://www.tradingview.com/pine-script-docs/faq/alerts/)
- Duplicates: "Once per bar" can fire repeatedly during a bar, and a common cause is two alerts created on the same condition. One vendor claims at-least-once delivery with retries, which TradingView has not confirmed. — [simplealgo duplicate alerts](https://simplealgo.io/blog/tradingview-duplicate-alerts); [PickMyTrade duplicates 2026](https://blog.pickmytrade.trade/duplicate-webhook-alerts-why-your-bot-double-orders-2026/); [tradingviewcopier ghost trades](https://www.tradingviewcopier.com/blog/ghost-trades-webhooks-fix.html)
- Vendor claim, unverified: TradingView stops an alert that triggers more than about 15 times in 3 minutes. — [PickMyTrade webhooks FAQ](https://pickmytrade.trade/tradingview-webhooks-faq/)

### Inferences
- For a bot that has to run unattended, Premium (~$60-70/month) or above avoids the 2-month expiry that silently stops Essential and Plus alerts. On Essential or Plus you would need a calendar reminder to re-create alerts.
- Because custom headers aren't possible, put the shared secret in the JSON body (or a hard-to-guess URL path), and combine it with the IP allowlist.
- Design for no delivery guarantee: idempotency keys, deduplication, and reconciliation against broker positions are required, not optional.

### Gaps
- Could not confirm the official timeout, the retry policy, or the exact alert-frequency throttle from TradingView's docs.
- Official current prices not verified directly (pricing page blocked).

## 3. Third-party bridges and exchange-native signal bots

### Takeaway
Pick by market. MetaTrader goes through PineConnector; US stocks, options and futures through TradersPost or SignalStack; crypto through 3Commas, WunderTrading, Alertatron or Cornix, or the free native OKX/Bybit signal bots. Every hosted bridge either holds your broker or exchange API keys or adds a dependency that can fail, at about $20-300 per month.

### Cited Findings
- **TradersPost:** $49 / $99 / $199 / $299 per month for 1 / 2 / 3 / 6 live accounts, plus $10 per extra account. Sources include TradingView, TrendSpider, QuantConnect and custom code. Covers stocks, options, futures and crypto. Starting price conflicts across sources. — [PickMyTrade platform comparisons](https://pickmytrade.io/faq/platform-comparisons); [nyria TradingView automation tools 2026](https://nyria.io/alternatives/tradingview-automation-tools)
- TradersPost broker constraints: the Bybit connection supports market, limit and stop-limit, but not plain stop. No crypto-only broker (Bybit, Kraken) supports OCO or OTO through TradersPost. — [TradersPost broker comparison](https://blog.traderspost.io/article/traderspost-broker-comparison)
- **PineConnector** (TradingView to MT4/MT5): from $59 per month including one hosted MetaTrader instance, with $129 and $199 tiers for 3 and 5 connections. Free trial removed 17 Sep 2026. — [PickMyTrade comparisons](https://pickmytrade.io/faq/platform-comparisons)
- **3Commas** (crypto): $20 / $50 / $140 per month ($15 / $38 / $105 annual). A conflicting source cites $39.99 per month per live exchange. The v1 platform was reportedly replaced on 11 Sep 2026, so older reviews describe a product that no longer exists. — [nyria](https://nyria.io/alternatives/tradingview-automation-tools); [finestel guide](https://finestel.com/blog/auto-trading-in-tradingview-guide/)
- **WunderTrading** (crypto): free tier, then about $19 / $49 / $99 per month. Other sources give $17 / $42. — [nyria](https://nyria.io/alternatives/tradingview-automation-tools); [WunderTrading PineConnector alternatives (2025, dated)](https://wundertrading.com/journal/en/reviews/article/best-pineconnector-alternatives)
- **SignalStack:** free for 5 live signals per month, $27 per month for 50 signals, up to about $340 per month. Unlimited paper signals. Covers stocks, options, futures, forex, CFDs and crypto. — [nyria](https://nyria.io/alternatives/tradingview-automation-tools); [journalplus](https://journalplus.co/best/trading-automation-platforms/)
- **Alertatron** (crypto only): free tier of 5 alerts per day; Starter $59, Pro Trader $99, Ultra Trader $199 per month. Starter allowance is 150 or 300 alerts per day depending on the source. — [finestel Alertatron review 2026](https://finestel.com/blog/alertatron-review/); [nyria Alertatron alternatives](https://nyria.io/alternatives/alertatron)
- **Cornix** (crypto, about 12 exchanges): Advanced $32.99 per month billed annually ($49.90 monthly), Premium $52.99 ($79.90 monthly). — [tv-hub best bots](https://www.tv-hub.org/blog/best-tradingview-bots/)
- **Capitalise.ai:** status conflicts. Some 2026 lists say it's free at supported brokers. Another says it was removed after Kraken acquired it in 2025 and that its IBKR connection ended in March 2026. — [PickMyTrade: PineConnector vs Capitalise.ai vs Alertatron](https://blog.pickmytrade.io/pineconnector-vs-capitalise-ai-vs-alertatron/); [tradingbotexperts 2026](https://www.tradingbotexperts.com/blog/best-trading-bots-for-tradingview-alerts-2026)
- **OKX Signal Bot:** native TradingView webhook support with a dedicated URL and signal token, and **no exchange API key** needed. Reportedly perpetual swaps only, not spot. — [supa.is OKX signal bot 2026](https://supa.is/article/okx-signal-bot-tradingview-setup-no-code-2026); [akeyx OKX JSON builder](https://akeyx.com/okx-signal-bot-json-builder/)
- **Bybit** has a native signal bot. One Oct 2026 comparison says the Bybit and OKX bots are one-way only. **Binance** is disputed: one source says it covers USDⓈ-M futures only, capped at 100 signals with manual TP/SL, while TV-Hub says Binance has no native TradingView auto-trading. **Bitget:** no native bot found; third-party or open-source bridges only. — [tv-hub best crypto exchanges](https://www.tv-hub.org/compare/best-crypto-exchanges); [tradingbotexperts](https://www.tradingbotexperts.com/blog/best-trading-bots-for-tradingview-alerts-2026)
- Open-source crypto bridges exist, for example `whook` (Binance, Kucoin, Bitget, Coinex, OKX, Bybit, BingX, Kraken and Phemex USDT perpetuals) and `ESS-projects/tradingview-futures-bot`. — [GitHub whook](https://github.com/germangar/whook); [GitHub ESS-projects](https://github.com/ESS-projects/tradingview-futures-bot)
- **PineconeX** says it runs Pine v6 strategies directly and places orders at Saxo, Alpaca and Lightspeed without webhooks. This is a vendor claim. — [pineconex.com](https://pineconex.com/)

### Inferences
- Security: hosted bridges (TradersPost, 3Commas, WunderTrading, Alertatron, Cornix) hold trading-enabled API keys. Minimum hygiene is trade-only keys with **withdrawals disabled**, IP-restricted keys where the exchange allows it, and subaccounts with limited capital. OKX's token-based signal bot avoids handing out API keys at all.
- Each hop (TradingView, then the bridge, then the broker) adds a separate point of failure, so stops must live at the broker (see section 6).
- Pricing pages change often, and several figures come from competitor-written comparisons.

### Gaps
- No independent uptime or latency statistics were found for any bridge. Reliability claims are all marketing.
- Exchange help pages for the OKX, Bybit and Binance signal bots were not read directly.

## 4. Self-hosted bridge: architecture and broker APIs

### Takeaway
A small FastAPI or Node service on 443 behind TLS can do the job cheaply. It should allowlist TradingView's 4 IPs, check a body-embedded secret, dedupe, run risk checks, and place **broker-native bracket orders**. For IBKR retail, the realistic routes are ib_async through IB Gateway, or the Client Portal Gateway (needs re-authentication about daily). OANDA v20 and Alpaca have clean REST APIs with server-side SL/TP.

### Cited Findings
- Constraints the receiver must meet (TV official): ports 80/443 only, the 4 source IPs, 2FA on the account, and a JSON or text body with no custom headers. — [TradingView: About webhooks](https://www.tradingview.com/support/solutions/43000529348)
- **IBKR:** retail clients are only approved for the Web API through the **Client Portal Gateway**. OAuth is limited to organizational accounts. — [IBKR Campus: Launching and authenticating the gateway](https://www.interactivebrokers.com/campus/trading-lessons/launching-and-authenticating-the-gateway/); [IBKR API home](https://www.interactivebrokers.com/campus/ibkr-api-page/getting-started/)
- The Client Portal Gateway is a local Java process that needs a browser login with 2FA about every 24 hours. IBeam automates gateway authentication and IBind is a Python REST/WebSocket client. ib_insync and ib_async wrap the **TWS API** (through TWS or IB Gateway), not the Web API, and are recommended where you need broad order types and higher request rates. — [fintegrationfs IBKR API comparison](https://www.fintegrationfs.com/post/ibkr-api-comparison); [IBKR OAuth notes](https://marchenko1985.github.io/ibkr-api-oauth/)
- **OANDA v20:** stop-loss, take-profit and trailing-stop orders can be attached "on fill" to a market order, and can be created, replaced or cancelled on an existing trade through the Trade endpoint. These are server-side dependent orders. — [OANDA v20 Trade endpoint](https://developer.oanda.com/rest-live-v20/trade-ep/); [oandapyV20 PyPI](https://pypi.org/project/oandapyV20/0.6.0/); [oandapyV20 contrib.requests](https://oanda-api-v20.readthedocs.io/en/0.2.2-alpha/oandapyV20.contrib.requests.orders.html)
- Caution: backtrader OANDA wrappers simulate bracket orders internally (on the client), so those brackets give no protection if the bot is down. — [btoandav20](https://github.com/happydasch/btoandav20)
- **Alpaca:** `POST /v2/orders` with `order_class=bracket`, a `take_profit.limit_price` and a `stop_loss.stop_price`. Adding `stop_loss.limit_price` makes the stop leg a stop-limit. `order_class` also accepts `oco` and `oto`. alpaca-py has `StopLossRequest` and `TakeProfitRequest`. A forum thread reports a stop leg displaying as "Stop @ -", so verify the legs after submitting. — [Alpaca: Working with /orders](https://docs.alpaca.markets/docs/working-with-orders); [Alpaca bracket orders blog](https://alpaca.markets/blog/bracket-orders/); [Alpaca OCO/OTO](https://alpaca.markets/blog/oco-oto); [alpaca-py bracket example](https://forum.alpaca.markets/t/bracket-order-code-example-with-alpaca-py-library/12110); [forum: stop loss not working](https://forum.alpaca.markets/t/stop-loss-not-working/17146)
- Practical takeaway from vendor guides: have the endpoint dedupe and log timestamps. — [Pine FAQ alerts](https://www.tradingview.com/pine-script-docs/faq/alerts/); [simplealgo](https://simplealgo.io/blog/tradingview-duplicate-alerts)

### Inferences
- Suggested receiver pipeline, synthesized from the constraints above:
  1. TLS on 443 through a reverse proxy (Caddy or nginx), with the 4 TradingView IPs allowlisted at the firewall or proxy.
  2. Parse the JSON body; check the secret with a constant-time compare; reject requests with stale `{{timenow}}` (for example older than 60-120 s).
  3. Idempotency key (strategy id + bar time + action, or a Pine-generated id) stored in SQLite or Redis; drop repeats.
  4. Risk gate: max position size or notional, max orders per day, max daily realized and unrealized loss from broker account data, symbol allowlist, trading-hours window, and a kill-switch flag (file, env or DB) that blocks entries but always allows exits.
  5. Place a broker-native bracket (entry + SL + TP), then read back the order and position state to confirm the legs exist.
  6. Return 200 quickly and do the broker calls asynchronously, since TradingView's timeout is undocumented and reportedly short.
  7. A reconciliation loop that compares intended state with broker positions every N seconds and alerts you (Telegram or e-mail) on mismatch or on missing heartbeats.
- Hosting: a small VPS is enough. IBKR adds the burden of keeping IB Gateway or the CP Gateway logged in, which makes OANDA or Alpaca operationally simpler for a solo developer.

### Gaps
- **CCXT** unified `stopLoss` / `takeProfit` params for `createOrder` were not verified (no results returned). Check the CCXT manual, and check per exchange, because support varies.
- IBKR's late-2026 retail OAuth status is uncertain: sources conflict on OAuth 1.0a vs 2.0.

## 5. Strategy logic in Pine vs server-side

### Takeaway
Pine is quick to prototype, but its strategy tester defaults (zero commission and slippage) and its repainting and lookahead pitfalls make results optimistic. Running a Pine strategy live through alerts also makes TradingView's alert delivery a single point of failure. For capital preservation, the more robust pattern is either Pine generating simple, bar-close-confirmed signals with all sizing and risk handled server-side, or the full logic server-side with Pine kept for visuals and cross-checks.

### Cited Findings
- The strategy tester's default commission and slippage are **zero**. A suggested ES baseline is 1-2 ticks of slippage per side and $4-5 per round-trip commission. — [NexusFi: Pine strategy backtesting](https://nexusfi.com/a/platforms/pine-script-strategy-backtesting)
- Bar Magnifier uses lower-timeframe OHLC, not a real order book. It changes intrabar fill assumptions, not signal timing, so it doesn't fix repainting. — [Tickerly: strategy tester limitations](https://tickerly.net/pine-script-strategy-tester-limitations/); [pinetester repainting](https://pinetester.io/blog/repainting-and-lookahead-in-backtests)
- Official Pine docs: to avoid repainting with HTF data, use `lookahead = barmerge.lookahead_on` **together with** a one-bar `[1]` offset on the expression. Using `lookahead_on` without the offset, or for intrabar data, repaints and leaks future data. — [Pine docs: Other timeframes and data](https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/)
- Without the offset, every historical 4h bar sees the daily bar's final value hours before it was known. — [crosstrade: Pine repainting](https://crosstrade.io/blog/pine-script-repainting)
- `request.security()` defaults to `lookahead_off` per one guide, but guides advise setting it explicitly. — [PineGen v6 guide 2026](https://www.pinegen.ai/resources/pinegen-ai-blogs/tradingview-pine-script-complete-v6-guide-2026)
- Recurring checklist: non-zero commission and slippage, audit every `request.security()` call, gate signals with `barstate.isconfirmed`, check in Bar Replay that signals don't move, and test out of sample. — [horizontrading repainting](https://www.horizontrading.ai/learn/why-your-pine-script-repaints-and-how-to-fix-it); [NexusFi](https://nexusfi.com/a/platforms/pine-script-strategy-backtesting)
- Open-bar alerts may not reflect the final condition, so use Once Per Bar Close. — [Pine docs FAQ: Alerts](https://www.tradingview.com/pine-script-docs/faq/alerts/)

### Inferences
- **Pine-side logic.** Pros: fast iteration, visual verification, no market-data plumbing. Cons: the strategy's position state lives in TradingView's broker emulator and can drift from the real broker (missed alerts, partial fills, rejections); alert limits and expiry; no access to the real account state (equity, margin) for sizing; and vendor lock-in.
- **Server-side logic.** Pros: one source of truth for position state, sizing from the live account balance, a proper event-driven backtest with your own cost model, and no dependency on TradingView uptime. Cons: you need your own market-data feed and a backtest framework, which is more work.
- Middle ground for a solo developer: Pine sends "intent" signals only (for example `{"action":"enter_long","signal_id":...,"bar_time":...}`), and the server decides size, SL distance and whether to act, after reconciling against broker positions.

### Gaps
- No quantitative study comparing Pine-tester results with live fills was found.

## 6. Capital-preservation architecture: where stops live, failure modes

### Takeaway
Stops must be **broker-side**: a bracket or OCO attached at entry, or an "on fill" SL as on OANDA. That way, a crash of TradingView, the bridge, or your VPS leaves the position protected. Bot-side and client-simulated stops fail exactly when they're needed.

### Cited Findings
- OANDA stop-loss, take-profit and trailing-stop orders are dependent orders on the trade, created on fill or managed through the Trade endpoint (server-side). — [OANDA v20 Trade](https://developer.oanda.com/rest-live-v20/trade-ep/)
- Alpaca brackets, OCO and OTO are native order classes. — [Alpaca orders docs](https://docs.alpaca.markets/docs/working-with-orders)
- IBKR and Tradovate support bracket and OCO orders from TradingView's panel, which shows the brokers hold them natively. — [NexusFi](https://nexusfi.com/a/platforms/tradingview-broker-integration); [ForTraders Tradovate](https://fortraders.com/blog/how-to-connect-tradovate-to-tradingview)
- Client-side "bracket" simulation exists in some libraries (backtrader OANDA), which is a trap. — [btoandav20](https://github.com/happydasch/btoandav20)
- Bybit through TradersPost doesn't support plain stop orders, and crypto-only brokers there lack OCO/OTO. The Binance signal bot reportedly needs manual TP/SL. So crypto stop handling has to be checked per exchange. — [TradersPost broker comparison](https://blog.traderspost.io/article/traderspost-broker-comparison); [tradingbotexperts](https://www.tradingbotexperts.com/blog/best-trading-bots-for-tradingview-alerts-2026)
- TradingView can delay close-confirmed alerts by up to about 1 minute on illiquid bars. — [TradingView OncePerBarClose delays](https://ru.tradingview.com/support/solutions/43000773948/)

### Inferences
- **Failure matrix:**
  - TradingView down or alert lost: no new entries. Exit signals are also lost, so the broker-side SL/TP still has to bound the risk. Use a time-based exit or max-holding check in the server too.
  - Bridge or server down: broker-side brackets protect open positions. Entries that arrive while you're down are lost. On restart, reconcile and never "catch up" stale signals (reject by timestamp).
  - Broker API down: the risk gate should halt and alert. Manual flattening through the broker app or the TradingView panel is the fallback.
  - Duplicate alerts: handled by the idempotency key and a position-aware check (don't add to an existing position unless explicitly allowed).
- Extra safeguards: the broker's own account-level limits where available; a small dedicated subaccount; withdrawal-disabled, IP-restricted API keys; a kill switch that cancels all entries and optionally flattens; daily-loss lockout; and a dead-man heartbeat (alert if no heartbeat or reconciliation for N minutes).
- For a small account: OANDA (forex) or Alpaca (US equities) via REST with native brackets is the simplest robust path. IBKR is more capable but has more moving parts (gateway sessions). For crypto, prefer exchanges and markets where native TP/SL is attached to the position (verify per exchange), with withdrawal-disabled keys.

### Gaps
- No primary source found that documents broker behavior during the bot's own outages. The "stops survive a bot outage" conclusion is inferred from stops being stored at the broker.
- CCXT and per-exchange attached TP/SL semantics (Binance, Bybit, OKX, Bitget) not verified.
