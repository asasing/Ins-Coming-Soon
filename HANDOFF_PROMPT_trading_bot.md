# Handoff: personal AI-assisted trading bot (research done, design not yet approved)

I'm continuing a project from another chat. Please read all of this before replying. We've finished the **research phase** and are in the **design/brainstorming phase**: no code has been written yet, and nothing should be built until I approve a written design. Use the superpowers skills (brainstorming → writing-plans). Keep grilling me with one question at a time where my answers would change what gets built.

## 1. What I want

A **personal-use AI-assisted automated trading bot** with a web dashboard. The trigger was a Facebook post by someone else showing their OKX BTC/USDT bot:
- Their dashboard showed: a live TradingView-style BTC chart (4H), bot status, trend, latest signal, position, and BTC price cards. It had a controls panel (risk % per trade, max position notional, live/demo mode, Save Settings, Test OKX API, Evaluate Now, Place Demo Test Order, START/STOP BOT), API-credential status badges, an activity log, an orders and positions panel, a "volume pressure and exhaustion" panel, current setup (trend state, two indicators, distance), alert settings, and a full-history BTC 4H backtester.
- The backtest they posted claimed $1,000 → $204,676 (+20,367%) from 17 Aug 2017 to 4 Dec 2026: 491 trades, 23.6% win rate, profit factor 1.43, max drawdown 43.8%, 2% risk per trade, best trade +$76,538, worst trade −$4,304.

**My top priority is capital preservation**: "retain the capital as much as possible", with stop-losses always on and losses kept minimal. I'd like to use **TradingView** connected to a broker or exchange. I'm based in the **Philippines** (assumed from context; confirm with me).

**UI/stack preferences:** where it helps UX without much performance cost, use Tailwind + shadcn/ui; GSAP + Motion (motion.dev) for UI animation; Spline + three.js for 3D or gradient backgrounds.

## 2. Research conclusions so far

Caveat: the network blocked primary sources, so nearly all figures come from search-result summaries, not full-text reads. Treat the numbers as indicative and verify the key ones. Nothing here is legal or tax advice.

### Trading style
- **Scalping and day trading are structurally negative for retail.** At default fees (about 0.02% maker / 0.05% taker on perps, about 0.10% spot), costs eat a small target. Market makers win; in one 2025 Hyperliquid study, manual retail traders lost about $1.11bn net and algorithmic takers roughly broke even. Old studies of retail day traders (Brazil, Taiwan) show 97–99% lose.
- **Slow trend following has the best evidence.** That means daily bars (4H at the fastest, with a daily filter), long-or-cash (hold or sit in cash, no shorting), an ensemble of several lookbacks, and volatility-scaled sizing.
  - A 2025 Concretum study (2015 to Mar 2025) reports about 30% CAGR on BTC, Sharpe about 1.5, and about 19% max drawdown net of costs. This figure is from secondary summaries that disagree with each other.
  - **Plan on a forward Sharpe of about 0.5–1.0, not 1.5.** 2025 was a poor live year for trend strategies.
- **Weaker strategy families:** mean reversion is weak. Funding-rate carry has decayed to about 3–6% a year. Grid and DCA bots show no edge. Cross-sectional coin momentum doesn't survive realistic costs.
- **Win rate:** trend systems win only about 25–40% of trades. A low win rate is normal; profit comes from winners being several times larger than losers. Don't filter out trades just because the win rate is low.

### The shared backtest is not trustworthy
- Buy-and-hold BTC over the same window turns $1,000 into about $14,100 (about $4,330 → about $61,200).
- One trade is about 38% of all net profit; without it the profit factor drops to about 1.27.
- In a Monte Carlo simulation using its own stats, the 204x result appears in only about 1% of paths. The median is 9–15x, and the median max drawdown is about 52%.
- Expect a longest losing streak of about 19 trades at that win rate.
- Its fees, slippage, and number of parameter trials are undisclosed.

### Risk management (capital preservation)

The drawdown column is the 1-in-20 worst case from our simulation.

| Risk per trade | 95th-percentile max drawdown | Rough return/year if edge is real |
|---|---|---|
| 0.25% | 14–21% | about 4% |
| 0.5% | 27–39% | about 8% |
| 1% | 47–63% | higher |
| 2% | 74–88% | not capital-preserving |

Proposed rules (my assistant's recommendation; not yet confirmed by me):
- 0.25% risk per trade.
- Spot only, no leverage.
- Stop-loss always resting at the exchange or broker, attached at entry; budget for 2–3R gap losses.
- Daily and weekly loss limits; reduce size during drawdowns.
- Hard kill switch at 15% below the equity peak, requiring a manual restart.
- Keep only working capital on the venue. API keys are trade-only (no withdrawals), IP-allowlisted to a static-IP VPS, and run on a sub-account.
- Backtests barely predict live results (in a Quantopian study of 888 strategies, R² < 0.025). Use walk-forward and Monte Carlo testing, and paper or demo trade before going live.

### What role AI should play
- **AI must not make buy/sell decisions.** In Nof1's Alpha Arena live crypto season (ended Nov 2025), 4 of 6 LLMs lost money, and academic benchmarks show LLM "alpha" vanishing once you account for training cutoffs and costs. Classical ML price prediction loses its edge after costs.
- **Design rule:** AI may **block, shrink, annotate and alert**, but never open or enlarge a position. Useful roles are:
  - a news/sentiment veto or size reducer
  - anomaly and risk monitoring
  - trade journaling and plain-English explanations
  - code and test generation

### Which market
- No market is reliably "predictable" by AI. The durable edge is trend following diversified across many markets: about 0.4 Sharpe for a single market versus about 0.76 for a portfolio.
- Ranking for a $1k–$20k capital-preserving bot:
  1. **US-listed multi-asset ETFs** (US and international stocks, Treasuries, gold, commodities): long-or-cash on a blended 3/6/12-month trend signal, rebalanced monthly, no leverage. Expect 10–20% drawdowns and possibly flat years.
  2. Micro futures, only at about $25k+ (one MES contract is about $30k of exposure).
  3. **BTC/ETH spot long-or-cash** as a 5–10% satellite.
  4. Forex/CFD bots: poor fit. 68–89% of retail accounts lose (ESMA/ASIC), and there is gap tail risk (CHF 2015).
  5. Active PSE trading: about 0.7–1.2% round-trip costs, and no retail trading API.

### TradingView
- **Pine strategies cannot auto-trade.** The built-in broker connections are manual only, so automation has to go alert → webhook → an executor we run.
- **Premium plan** (about $60–70/month) is needed for an unattended bot: alerts on cheaper plans reportedly expire after 2 months. Essential is the cheapest plan with webhooks.
- **Webhook constraints:**
  - requests come from 4 TradingView IPs (52.89.214.238, 34.212.75.30, 54.218.53.128, 52.32.178.7)
  - ports 80/443 only; 2FA required on the account
  - no custom headers, so the secret goes in the JSON body
  - delivery can be delayed up to about 1 minute, and alerts can duplicate
  - use "once per bar close", and dedupe on the server
- Hosted bridges (TradersPost, PineConnector, 3Commas, WunderTrading, etc.) cost about $20–300/month. **None was found supporting Coins.ph**, so we'd self-host a small receiver: verify the secret → reject stale or duplicate signals → risk gate and kill switch → place the order with an exchange-side stop → reconcile against actual positions.
- Keep Pine as signals and charts only; do sizing and risk on the server. Pine's strategy tester defaults to zero commission and slippage, and you need to watch for repainting and lookahead.

### Philippine access (as of the latest info found, around Oct 2026; verify)
- **OKX, Bybit, Kraken, Bitget, KuCoin, MEXC and others** were named unauthorized by the PH SEC in Aug 2025 and ISP-blocked. This includes OKX, which the screenshots used.
- **Binance:** still blocked; it is trying to return via the BlockShoals SEC sandbox.
- **Coins.ph:** BSP-licensed, with a public REST/WebSocket API, Python connector, CCXT support, and TradingView charts. Its fees conflict between two official pages (0.10%/0.15% vs 0.25%/0.30%), and its SEC crypto-provider (CASP) registration is unconfirmed.
- **PDAX:** BSP-licensed, but its API appears to be institutional only.
- **Interactive Brokers:** PH SEC advisory in Jan 2026, and PLDT blocked access around Dec 2025. Sources disagree on whether it still onboards Filipinos.
- **Other stock brokers:** Saxo is reportedly available. Webull isn't. Moomoo's 2026 country list leaves out the Philippines. Alpaca individual accounts are unconfirmed.
- **Forex:** XM got a cease-and-desist (Dec 2025); Exness, HFM, FBS and eToro got advisories. Pepperstone, IC Markets and OANDA reportedly accept Filipinos but aren't PH-licensed.
- No source says an individual commits an offence by using an unlicensed foreign platform, but the SEC warns funds may not be recoverable.
- **Taxes (verify with BIR or a professional):**
  - US dividend withholding is reportedly 25% with a W-8BEN.
  - Crypto tax treatment is unsettled; assume graduated rates.
  - CARF crypto data sharing starts in 2028.

## 3. Options on the table (I haven't picked yet)

| | A. Crypto bot on Coins.ph (assistant's pick) | B. ETF core plus crypto satellite | C. Bot on an unlicensed exchange like OKX |
|---|---|---|---|
| Trades | BTC spot, daily trend, long-or-cash | US ETFs monthly (alert → I click), plus A as a 5–10% slice | BTC/perps via TradingView webhooks |
| PH legal status | BSP-licensed | ETF part is a grey area (the IBKR advisory) | SEC-flagged and ISP-blocked |
| Evidence | Weaker (single market) | Strongest | Same as A, plus venue risk |
| Build | Server bot and dashboard like the screenshots | A plus a monthly ETF signal page | Simplest |

The assistant recommends **starting with A** on a small amount: it's the only fully legal, fully automated route. Add B's ETF signal later once a broker is confirmed. Drop C.

Tooling leaning (not yet decided):
- Freqtrade for research and dry-run, or a thin custom executor on CCXT / the official Coins.ph connector.
- Python backend (e.g. FastAPI) hosted on a static-IP VPS.
- Telegram alerts.
- A Next.js + Tailwind + shadcn dashboard modelled on the screenshot.

## 4. Open questions to resolve with me first
1. Option A, B, or something else?
2. Is a **15% kill switch** right, or should it be tighter or looser? Is 0.25% risk per trade OK?
3. Am I OK with roughly **4–8%/year** expected returns in exchange for that safety? I was originally impressed by the screenshot's numbers.
4. Confirm I'm in the Philippines, and which exchange or broker accounts I already have verified and funded.
5. How much capital will I start with, and will I demo/paper trade first? (Recommended: yes, for several weeks.)
6. Where will it run: VPS or home PC? Do I want Telegram alerts?

## 5. Things to verify directly before real money moves
- Coins.ph actual fees and SEC CASP status.
- Whether IBKR, Saxo or Alpaca will lawfully open a PH-resident account.
- Tax treatment of foreign ETF gains and crypto for a PH resident.
- The Concretum paper's actual yearly tables.
- OKX, Bybit and Binance PH status after Sept 2026.

The full reports and notes are on GitHub, in repo `asasing/Ins-Coming-Soon`, branch `ccr-e3b3cb87-hnezsx`:
- `reports/BTC bot strategy and risk research.md`
- `reports/Asset class and TradingView automation.md`
- `research_notes/` (source-level notes with citations)

Copy them into the new project if useful.

**Start by asking me question 1 (or confirming my answers if I've given them above), then continue the brainstorming → design doc → plan flow.**
