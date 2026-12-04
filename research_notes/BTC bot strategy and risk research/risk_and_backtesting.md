# Risk Management and Backtest Validation for a Capital-Preservation BTC Trading Bot (as of 4 Dec 2026)

Research-method notes for the report writer:
- Several pages could not be opened from this session (fortune.com, aljazeera.com, quantpedia.com, quantopian-archive.netlify.app were blocked by the network allowlist). Facts attributed to those and most other sources below come from search-result summaries of the pages, not from reading the full text. Treat exact figures as "as reported in search summaries".
- Everything labelled "computed" is my own arithmetic or Monte Carlo simulation (20,000-40,000 paths, numpy), not a published figure. The simulation model is stated where used. Scripts: /tmp/claude-0/s/792415130000/scratchpad/mc.py and /tmp/claude-0/s/792415130000/scratchpad/mc2.py (scratch, not durable).

## Motivating example: what the "$1,000 -> $204,676" BTC 4H backtest statistics imply

### Takeaway
The claim is a 204.7x result versus roughly 14.1x for buy-and-hold BTC over the same window, i.e. about 14.5x better than holding the asset, on a single instrument, with one trade supplying about 38% of all net profit and a 43.8% drawdown. The published statistics are internally hard to reconcile with a plain "2% risk, 23.6% win rate, PF 1.43" system (that model's median outcome is about 9-15x, not 204x), so the result should be treated as unverified until the full trade list, fee/slippage assumptions and number of parameter variants tried are disclosed.

### Cited Findings
- BTC closed at about $4,331.69 on 17 Aug 2017 (day range about $4,243.71-$4,484.70, open $4,384.44) per CoinMarketCap/StatMuse — [CoinMarketCap historical snapshot 17 Aug 2017](https://coinmarketcap.com/historical/20170817/); [StatMuse](https://statmuse.com/money/ask/bitcoin-price-on-aug-17-2017). A CME-reference-rate based source lists $4,460.35 for the same day (different price source/closing time) — [FA-mag/FintekNews](https://www.fa-mag.com/news/big-jump-4-bitcoin-new-highs-gold-ready-to-explode-up-48035.html).
- Latest BTC price found: $61,216.47 at 7:15 a.m. ET on 1 Dec 2026 — [Fortune price tracker](https://fortune.com/article/price-of-bitcoin-12-01-2026/) (page not opened; figure from search summary). BTC reached $61,105 on Bitstamp the same day after an overnight low near $57,800 — [Cointelegraph](https://cointelegraph.com/markets/bitcoin-price-rebounds-biggest-monthly-loss-june-2022); [Cryptonomist](https://en.cryptonomist.ch/2026/12/01/bitcoin-price-rebound-2/).
- November 2026 was BTC's worst month since June 2022: about -23% to -24%, with a reported record $6.2bn of US spot-ETF outflows — [The Block](https://theblock.co/news/markets/2026-12-01-bitcoin-flirts-with-60000-after-worst-month-since-june-2022-448213); [Bloomberg Government](https://news.bgov.com/capital-markets/bitcoin-holds-above-60-000-as-tech-shares-rally-on-ai-trade).
- For reference, BTC was about $93,000 on 4 Dec 2025, so BTC is roughly a third lower year-on-year — [Investing.com](https://za.investing.com/news/cryptocurrency-news/bitcoin-price-today-steadies-near-93k-after-sharp-rebound-fed-cut-bets-in-focus-4012154).

### Inferences
All items below are computed from the claim's own numbers plus the prices above.

Buy-and-hold comparison (17 Aug 2017 -> 1 Dec 2026, about 9.29 years):
- $4,331.69 -> $61,216.47 = 14.13x. $1,000 held in BTC -> about $14,130 (+1,313%), CAGR about 33.0%.
- Sensitivity: using the $57,800 overnight low gives 13.3x ($13,340); using the $4,460.35 start price gives 13.7x ($13,725). Any reasonable choice gives 13-14x.
- Claimed bot: 204.68x, CAGR about 77.3%/yr for 9.3 years. That is 14.5x the buy-and-hold terminal wealth. A long/flat or long/short system on one asset beating that asset by 14.5x over 9 years, after costs, is an extraordinary claim.

Trade-level decomposition:
- Net profit $203,676 and PF 1.43 imply gross profit about $677,341 and gross loss about $473,665 (GP - GL = net; GP/GL = 1.43).
- 23.6% of 491 = about 116 winners and 375 losers. Average win about $5,839; average loss about $1,263; payoff ratio about 4.62.
- Best trade $76,538 = 37.6% of total net profit, 11.3% of gross profit, about 13x the average win. Remove that one trade and net profit falls to about $127,138 and PF to about 1.27. The result depends heavily on a handful of outliers; this is normal for trend following but means the "edge" is estimated from very few independent events.
- Worst trade -$4,304. At a strict 2% risk this implies equity of about $215,200 at entry, i.e. the account peaked above its $204,676 end value (or the loss exceeded planned risk through a gap/slippage). Dollar statistics are dominated by the last part of the test when the account was large.

Losing streaks at a 23.6% win rate (computed exactly with a Markov chain, independent trades):
- Chance of at least one losing streak of N or more in 491 trades: N=10: ~100%; 12: 99.4%; 15: 88%; 18: 60%; 20: 41%; 25: 12.5%; 30: 3.4%; 35: 0.9%.
- Per 100 trades: N=10: 84%; 12: 62%; 15: 33%; 18: 15%; 20: 9%.
- Expected longest losing streak in 491 trades: about 19 (simulation mean 19.4, median 19, 5th-95th percentile 13-28). Rule of thumb: ln(n x p)/-ln(1-p) = about 17.7.
- A streak of k full 2% losses costs 1 - 0.98^k: 10 -> 18.3%; 18 -> 30.5%; 20 -> 33.2%; 25 -> 39.7%; 29 -> 44.3%. The reported 43.8% drawdown equals roughly 28-29 net consecutive 2% losses.

Compounding / consistency check (model: independent trades, losers = -1R at 2% of current equity, win probability 23.6%):
- With wins fixed at 4.63R (the dollar payoff ratio), median terminal wealth after 491 trades is about 14.8x; with fat-tailed (lognormal, sigma 0.9) wins of the same mean it is about 9.0x. Probability of reaching 204.7x or more: about 0.6% and 1.4% respectively.
- To make 204.7x the median outcome, the average win must be about 5.9R (R-multiple profit factor about 1.82, not 1.43).
- Possible explanations, none verifiable without the trade list: (a) the edge in R terms was much stronger early (2017, 2020-21) when the account was small, and weaker later when dollar sizes were large, which drags the dollar PF down to 1.43; (b) the result is a lucky path; (c) average losses were smaller than 1R; (d) sizing was not actually a constant 2%. Explanation (a) would mean the recent edge is weaker than the headline suggests.
- Under the same model at 2% risk and PF 1.43, a 43.8% drawdown is not a worst case: the median maximum drawdown is about 52%, the 95th percentile about 74%, and the chance of a 50%+ drawdown about 56%. The live drawdown should be expected to exceed the backtest's.

Survivability of a 43.8% drawdown:
- Recovery requires +77.9% (1/(1-0.438) - 1).
- On a $10,000 account it is a $4,380 paper loss; on the claimed peak equity (about $215k+) it is about $94,000.
- It is incompatible with a "capital remains intact" objective by any ordinary reading.

Statistical significance (computed): per-trade expectancy about +0.33R; standard deviation about 2.4R (fixed wins) to 3.5R (fat-tailed wins); t-statistic over 491 trades about 2.1 to 3.05 as a single test, before any correction for the number of variants tried (see backtest-validity section, where Harvey & Liu show a t of 3.0 can deflate to 2.0).

### Gaps
- No BTC quote for 4 Dec 2026 itself was found; the newest is 1 Dec 2026 ($61,216). The comparison should be re-run with a live price.
- The original backtest post was not available to me: fee, slippage, funding, leverage, long/short mix, order-fill and position-sizing assumptions are unknown, as is the number of parameter sets tested.
- Buy-and-hold BTC drawdowns over the window (roughly -84% in 2017-18, -77% in 2021-22, and more than -50% from the Oct 2025 high to late Nov 2026) are from my background knowledge and were not sourced in this session; verify before quoting.

## Position sizing: fixed-fractional, Kelly / fractional Kelly, volatility targeting, and what risk-per-trade produces what drawdown

### Takeaway
For a roughly 24%-win-rate trend system, risk per trade is the main determinant of drawdown: about 0.25% keeps the 95th-percentile drawdown near 15-20%, 0.5% near 27-39%, 1% near 47-63% and 2% near 74-88%, depending on how much the real edge has decayed from the backtest. Full Kelly computed from the backtest is about 7% per trade but drops to about 2% if the profit factor decays from 1.43 to 1.1, so 2% is close to full Kelly for a realistically degraded edge.

### Cited Findings
- Thorp-style result: a full-Kelly bettor has a 50% chance of a 50% drawdown; at half Kelly that chance falls to 12.5% while long-run growth falls only about 25% — [PMC article citing Thorp's GBM result](https://pmc.ncbi.nlm.nih.gov/articles/PMC9955835).
- Fractional Kelly gives smaller drawdowns at the cost of lower growth; drawdown risk can be constrained explicitly — [Busseti, Ryu, Boyd, "Risk-Constrained Kelly Gambling"](https://arxiv.org/pdf/1603.06183); [Wikipedia: Kelly criterion](https://en.wikipedia.org/wiki/Kelly_criterion).
- Robert Carver's rule (Systematic Trading), as summarised by a reading-notes site: optimal Kelly volatility target is about equal to the Sharpe ratio; mark the backtested Sharpe down (example: 1.0 -> 0.75) and then use half Kelly (-> about 37% annual volatility target as a ceiling). Carver himself reported using a 25% target, and considers full Kelly far too aggressive — [7 Circles notes on Systematic Trading ch. 4](https://the7circles.uk/?p=24214). Secondary source; verify against the book.
- Carver is reported to advise assuming your Sharpe estimate is too high (optimism, look-ahead) and that realistic Sharpe ratios rarely exceed 1.0 — [CXO Advisory notes on Systematic Trading](https://www.cxoadvisory.com/big-ideas/a-few-notes-on-systematic-trading).
- Volatility-managed portfolios: Moreira & Muir found that scaling exposure down when recent volatility is high produced large alphas and higher Sharpe ratios — [NBER w22208](https://www.nber.org/papers/w22208.pdf).
- Critiques: Cederburg et al. tested 103 equity strategies and found volatility-managed versions do not systematically beat unmanaged ones in real-time (out-of-sample) comparisons — [Cederburg, O'Doherty, Wang, Yan](https://www.lehigh.edu/~xuy219/research/COWY.pdf); [Alpha Architect summary](https://alphaarchitect.com/?p=59058). DeMiguel et al. note prior findings that the strategies fail out-of-sample and do not survive transaction costs, and that the original scaling parameter used full-sample volatility (a look-ahead element) — [DeMiguel, Martin-Utrera, Uppal, Journal of Finance 2024](https://lbsresearch.london.edu/id/eprint/3716/1/The%20Journal%20of%20Finance%20-%202024%20-%20DeMIGUEL%20-%20A%20Multifactor%20Perspective%20on%20Volatility%E2%80%90Managed%20Portfolios.pdf).

### Inferences
Formulas:
- Fixed-fractional: position size = (equity x risk%) / (entry - stop). With an ATR stop: units = (equity x risk%) / (k x ATR). This already is a form of volatility targeting, because wider volatility -> wider stop -> smaller position.
- Kelly for a two-outcome system: f* = p - (1-p)/R, where R = average win / average loss. For the example (p = 0.236, R = 4.63): f* = 7.1%; half Kelly 3.5%; quarter Kelly 1.8%.
- Kelly is very sensitive to edge decay (same win rate, lower profit factor): PF 1.2 -> f* = 3.9%; PF 1.1 -> f* = 2.2%; PF 1.0 -> 0. So 2% risk is about 0.28 Kelly on backtest numbers, about half Kelly if PF is really 1.2, and about full Kelly if PF is really 1.1.
- Volatility target: position notional = equity x (target annual vol / forecast annual vol of BTC). With BTC annualised volatility of 50-60%, a 10% portfolio volatility target means holding only about 17-20% of equity in BTC (computed; BTC volatility range is my assumption, not sourced here).

Simulated drawdown and outcome table (computed; 491 independent trades, 23.6% win rate, losers -1R, winners lognormal with sigma 0.9 and mean set by the profit factor; drawdown measured peak-to-trough on closed-trade equity):

| Risk/trade | True PF | Median max DD | 95th pct max DD | P(DD > 20%) | P(DD > 30%) | P(DD > 50%) | Median end multiple | 5th pct end multiple | P(end below start) |
|---|---|---|---|---|---|---|---|---|---|
| 0.25% | 1.43 | 8% | 14% | 0.4% | 0% | 0% | 1.46x | 1.09x | 1.5% |
| 0.5% | 1.43 | 16% | 27% | 23% | 2% | 0% | 2.06x | 1.17x | 1.5% |
| 1% | 1.43 | 30% | 47% | 94% | 48% | 3% | 3.75x | 1.25x | 2.1% |
| 2% | 1.43 | 52% | 74% | 100% | 99% | 56% | 9.1x | 1.15x | 3.9% |
| 3% | 1.43 | 68% | 88% | 100% | 100% | 94% | 15.7x | 0.82x | 6.2% |
| 0.25% | 1.2 | 10% | 19% | 3% | 0% | 0% | 1.18x | 0.92x | 14% |
| 0.5% | 1.2 | 19% | 34% | 46% | 10% | 0% | 1.37x | 0.84x | 15% |
| 1% | 1.2 | 35% | 57% | 98% | 72% | 12% | 1.71x | 0.67x | 18% |
| 2% | 1.2 | 61% | 84% | 100% | 100% | 79% | 2.07x | 0.35x | 26% |
| 0.25% | 1.1 | 12% | 21% | 7% | 0.1% | 0% | 1.08x | 0.86x | 30% |
| 0.5% | 1.1 | 22% | 39% | 61% | 20% | 0.3% | 1.14x | 0.72x | 33% |
| 1% | 1.1 | 40% | 63% | 99% | 83% | 23% | 1.21x | 0.51x | 37% |
| 2% | 1.1 | 67% | 88% | 100% | 100% | 87% | 1.09x | 0.20x | 47% |
| 0.25% | 1.0 (no edge) | 14% | 25% | 16% | 0.8% | 0% | 0.99x | 0.80x | 54% |
| 0.5% | 1.0 | 26% | 44% | 75% | 35% | 1% | 0.96x | 0.63x | 56% |
| 1% | 1.0 | 47% | 69% | 100% | 92% | 41% | 0.85x | 0.38x | 62% |
| 2% | 1.0 | 74% | 92% | 100% | 100% | 95% | 0.56x | 0.11x | 72% |

Reading the table:
- Drawdown scales roughly in proportion to risk per trade at small sizes; halving risk roughly halves drawdown.
- "Risk of ruin" in the literal sense (equity to zero) is near zero for any fixed-fractional scheme because bets shrink with equity; the practical measure is the probability of a drawdown you would abandon the system at. If the abandonment point is 20%, only about 0.25% risk per trade keeps that probability low (0.4-16% across edge scenarios); at 1% it is 94-100%.
- Streak-only drawdown from k consecutive full losses: 0.25% risk: 18 losses -> 4.4%, 30 -> 7.2%; 0.5%: 8.6% / 14.0%; 1%: 16.5% / 26.0%; 2%: 30.5% / 45.5%.
- The Thorp 50%/12.5% figures refer to wealth ever falling to half of its starting level in a continuous model. Peak-to-trough drawdown over hundreds of trades is considerably more likely than that, because the reference point resets at every new high; the simulation above measures the latter.
- The table ignores fees, slippage, gaps through stops and correlation between trades, all of which make real outcomes worse.

### Gaps
- No published table of drawdown versus risk-per-trade specific to low-win-rate crypto trend systems was found; the numbers above are my simulation under stated assumptions.
- Van Tharp and Ralph Vince primary sources (position-sizing, optimal f, risk-of-ruin formulas) were not retrieved; a forum post attributes "cut leverage as equity falls" to Vince but that is not a primary citation.
- Harvey et al., "The Impact of Volatility Targeting" (Man Group) and Man AHL/AQR trend-following papers were searched for but not found in results.
- No evidence was found specifically comparing ATR-based sizing with fixed-fraction sizing on BTC.

## Drawdown controls: portfolio limits, daily/weekly loss limits, circuit breakers, kill switches, size reduction in drawdown

### Takeaway
I found no rigorous evidence that equity-curve filters or drawdown-triggered pauses improve expected returns; the available (low-quality) tests say they add nothing when trade outcomes are independent and help only if losses cluster. Their defensible role is as a hard cap on damage from a broken strategy or a software fault, and proportional size reduction in drawdown is better supported by reasoning than on/off switching.

### Cited Findings
- A simulation of a 20-trade moving-average filter on a strategy's own equity curve found skipped trades averaged +0.125R, identical to taken trades: with independent trade outcomes the curve's position says nothing about the next trade. The author's suggestion is to cut lot size in deep drawdown instead of filtering trades — [MQL5 blog](https://www.mql5.com/en/blogs/post/782705). Blog-quality evidence.
- A practitioner forum test reported that an equity-curve overlay did not improve expected return or return-to-drawdown — [EliteTrader thread](https://www.elitetrader.com/et/threads/trading-the-equity-curve-doesnt-seem-to-work.295776). Anecdotal.
- Equity-curve throttling can help only if performance is persistent (losing periods tend to continue) — [LuxAlgo concept note](https://www.luxalgo.com/library/concept/equity-curve-based-throttling.md). Vendor documentation, a conditional claim rather than a test.
- A critique argues generic drawdown-exit rules (example: exit after a 10% drop) cause missed recoveries — [Medium, S. Varma](https://medium.com/@samirvarma/the-stop-loss-that-stops-gains-why-your-drawdown-rules-are-probably-hurting-you-4caff337916f). Opinion piece.
- Kaminski & Lo's result is the closest academic analogue: a stop rule applied to a return stream with no serial dependence lowers expected return; it helps only when returns show momentum — [Kaminski & Lo, MIT DSpace](https://dspace.mit.edu/handle/1721.1/114876).
- Size positions from the distribution of reshuffled trade sequences so that even the 5th-percentile drawdown is tolerable, rather than from the single historical equity curve — [Paragon Signals](https://buttondown.com/Paragon-Signals/archive/your-backtest-is-one-lucky-life/). Newsletter.

### Inferences
- Fixed-fractional sizing is itself a drawdown control: risk in dollars falls automatically as equity falls.
- A concrete layered design consistent with the evidence (my synthesis, not a tested recipe):
  - Risk per trade 0.25-0.5% of equity.
  - Daily loss limit about 2-3 trade-risks (0.5-1.5% of equity), weekly about 5-6 trade-risks: these mainly catch software faults such as duplicate orders, since a correct bot rarely takes that many losses in a day on 4H bars.
  - Scale risk down linearly in drawdown (for example full size at 0-5% drawdown, half size at 10%, zero new entries at 15-20%).
  - Hard kill switch at a pre-committed maximum drawdown set from the Monte Carlo 95th percentile (for 0.25% risk that is about 15-25%). A drawdown beyond the 95th-99th percentile of the simulated distribution is evidence the live edge differs from the backtest, which is a reason to stop and review rather than a signal to resume automatically.
- The cost of drawdown controls is slower recovery (smaller size during the rebound) and missed trades; for a system with a 23.6% win rate and outlier-dependent profits, a pause that skips one of the few large winners can remove most of a year's return (in the example one trade was 38% of all net profit).
- A kill switch also needs a defined re-entry rule; otherwise the decision to restart is discretionary and made at the point of maximum loss.

### Gaps
- No peer-reviewed study testing daily/weekly loss limits or drawdown kill switches for retail systematic strategies was found. Evidence here is blogs, forums and vendor notes.
- Carver's own position on trading the equity curve was searched for and not found.
- Grossman-Zhou / CPPI-style drawdown-constrained sizing literature was not retrieved.

## Stop-losses: do they improve risk-adjusted returns; ATR vs fixed percent; gap, slippage and wick risk

### Takeaway
Theory and evidence agree that stops do not add return when prices follow a random walk and can add value when returns trend; empirical gains are modest and threshold-dependent. For a trend system the stop is primarily the device that defines "1R" for sizing and caps single-trade loss, and in crypto it is not a guarantee, as October 2025 showed.

### Cited Findings
- Kaminski & Lo: under a random walk, simple stop-loss rules always reduce expected return; with momentum (positive serial correlation) they can add value. Using monthly US data 1950-2004, certain stop-loss rules added 50-100 basis points per month during stop-out periods (switching stocks -> bonds), and at longer sampling frequencies some stop policies increased expected return while substantially reducing volatility — [Kaminski & Lo, "When Do Stop-Loss Rules Stop Losses?", J. Financial Markets 18 (2014) 234-254](https://dspace.mit.edu/handle/1721.1/114876); [earlier working paper](https://ideas.repec.org/p/hhs/sifrwp/0063.html).
- Han, Zhou & Zhu, "Taming Momentum Crashes": a stop-loss on stock momentum aims to cut crash losses; one review notes a 10% stop gave a similar average return to plain momentum (1.27% vs 1.24% per month) and a 15% stop was worse, and that results were gross of costs — [CXO Advisory review](https://www.cxoadvisory.com/technical-trading/stop-losses-to-avoid-stock-momentum-crashes/); [Alpha Architect, "Taming the momentum roller coaster: fact or fiction"](https://alphaarchitect.com/2016/08/taming-the-momentum-roller-coaster-fact-or-fiction/).
- Clare, Seaton, Smith & Thomas examine stop-losses within trend following on the S&P 500 ("Breaking into the Blackbox") — [City University repository](https://openaccess.city.ac.uk/id/eprint/17842/8/BLACKBOX%20%20%20SSRN-id2126476.pdf). Specific results were not retrieved.
- 10-11 Oct 2025: about $19.15bn of leveraged crypto positions liquidated ($16.69bn longs, $2.46bn shorts), reported as the largest such event; more than 1.5 million traders liquidated; BTC fell from $122,574 to as low as $104,783 (more than -14%) within the 10-11 Oct window — [KuCoin news](https://www.kucoin.com/news/flash/crypto-market-sees-19-15b-liquidation-event-on-october-10-2025); [The Block](https://www.theblock.co/post/374266); [FTI Consulting](https://www.fticonsulting.com/en/canada/insights/articles/crypto-crash-october-2025-leverage-met-liquidity); [CoinGecko explainer](https://www.coingecko.com/learn/october-10-crypto-crash-explained).
- During that event Binance reported "systems under heavy load" and "intermittent delays" and the Lighter venue admitted a "serious outage" — [FTI Consulting](https://www.fticonsulting.com/en/canada/insights/articles/crypto-crash-october-2025-leverage-met-liquidity). Binance later paid about $283m in compensation related to the crash and asset de-pegging — [Yahoo Finance](https://finance.yahoo.com/news/binance-reimburses-283m-market-crash-150103057.html).

### Inferences
- A trend system by construction bets on serial correlation, the condition under which Kaminski & Lo find stops can help. If the trend signal is in fact noise, the stop only adds costs.
- A stop-market order in a cascade fills at the next available price, and an exchange under load may not accept or trigger it promptly. The planned 1R loss is a typical case, not a maximum. Budget for occasional losses of 2-3R (the example's worst trade, $4,304, is 3.4x its average loss of about $1,263).
- ATR-multiple stops adapt stop distance to current volatility and, combined with fixed-fractional sizing, keep dollar risk constant; fixed-percent stops become too tight in volatile regimes (more stop-outs by noise) and too loose in quiet ones. This is reasoning; no comparative study was found.
- Wick/stop-hunt mitigation that follows from the mechanics (not sourced): trigger on mark/index price rather than last-traded price where the exchange offers it; avoid stops at obvious round numbers; keep stops resting on the exchange (server-side) so they survive a bot crash; a close-based exit avoids wicks but leaves the position unprotected intra-bar, so pair it with a wider server-side disaster stop.
- Spot BTC has no weekend closure, so classic exchange-gap risk is small on BTC itself; the equivalent risks are liquidation cascades, exchange outages and thin books during stress.

### Gaps
- No study was found that tests stop-loss rules or ATR vs fixed-percent stops on BTC specifically.
- No reliable evidence was found quantifying "stop hunting" in crypto; it remains practitioner lore here.
- Typical slippage figures for retail-size BTC stop orders on major exchanges were not researched.
- An unverified TradingView post claims large drawdown reductions from stops citing Clare et al. and Levine & Pedersen; I could not confirm those figures and excluded them.

## Leverage and liquidation: why spot or <=1-2x matters; retail perp outcomes

### Takeaway
Leverage converts ordinary BTC swings into account-ending events: a single 14% intraday move (Oct 2025) liquidates anything above roughly 7x, and aggregate data show manual retail perp traders as large net losers. Spot has no liquidation price; leverage of 1-2x on perps leaves liquidation 50-100% away.

### Cited Findings
- Hyperliquid on-chain study (March 2025-June 2026, ten most active perp contracts): traders using the manual front end (predominantly retail) lost $1.11bn net of fees; market makers gained $208m; algorithmic takers roughly broke even — [AFT 2026 paper, LIPIcs](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.36).
- A CFTC staff paper on retail futures traders (futures generally, not crypto perps) finds retail traders lose money — [CFTC, Retail Traders in Futures Markets](https://WWW.cftc.gov/sites/default/files/2024-02/Retail_Traders_Futures_V2_website_ada.pdf).
- 10-11 Oct 2025: $19.15bn liquidated, more than 1.5 million accounts, on a BTC move of just over 14% peak to trough — [The Block](https://www.theblock.co/post/374266); [KuCoin news](https://www.kucoin.com/news/flash/crypto-market-sees-19-15b-liquidation-event-on-october-10-2025). CoinShares called it about nine times larger than the February 2025 crash and said true losses may have been higher (an estimate) — [CoinShares](https://coinshares.com/be/insights/knowledge/billions-in-liquidations-what-happened).
- Press estimates put 2025 forced-liquidation losses above $150bn and describe a meaningful share of retail traders using 50-100x — [BeInCrypto](https://beincrypto.com/crypto-futures-trading-mistakes-2025). Industry-press estimate, not a measured statistic.
- The often-quoted "70-97% of day traders lose money" is a general day-trading claim with unclear sourcing, not a crypto-perp study — [CryptoBriefing](https://cryptobriefing.com/us-day-traders-crypto-perpetual-futures/).

### Inferences
- Approximate liquidation distance for an isolated long is 1/leverage minus the maintenance margin: 2x about -50%, 3x about -33%, 5x about -20%, 10x about -10%, 20x about -5% (before maintenance margin and fees, which bring it closer). A 14% intraday drop wipes out positions at roughly 7x and above.
- Leverage and risk-per-trade are separate: a 0.5% risk trade with a 5% stop needs only 10% of equity as notional. Leverage is needed only when the stop is tighter than the risk fraction (for example 0.5% risk with a 0.4% stop). For 4H trend systems with ATR stops of several percent, spot or 1x is sufficient for risk of 0.25-1% per trade.
- With perps, keeping only margin on the exchange reduces counterparty exposure but raises liquidation risk on that sub-balance; funding payments are an additional cost that a spot backtest does not include.
- The algorithmic takers in the Hyperliquid data broke even rather than profited, which is a useful prior for a retail bot: automation removes some behavioural errors but does not by itself produce an edge.

### Gaps
- No study was found giving the percentage of retail crypto perp accounts that lose money or get liquidated; only aggregate dollar figures are well sourced.
- Exchange-specific maintenance-margin tiers and funding-rate averages were not researched.

## Non-market risks: exchange/counterparty, API-key security, bot operational failures

### Takeaway
The largest single threat to "capital remains intact" over 2022-2026 was not strategy loss but venue failure and key compromise: FTX (2022), Bybit ($1.4bn, Feb 2025), Bitget (about $350-390m, Sept 2026) and Binance (about $6.3bn, Oct 2026, with withdrawals restricted for about four weeks). Customers were made whole in the 2025-26 hacks, but only at the exchange's discretion and capacity.

### Cited Findings
Exchange incidents:
- Binance, 29 Oct 2026: about $6.3bn ($6.34bn per Binance's statement) drained from hot wallets, described as the largest crypto heist on record — [Al Jazeera](https://aljazeera.com/economy/2026/10/30/binance-says-2-54bn-in-crypto-funds-frozen-amid-potential-security-issue); [Khaleej Times ranking](https://khaleejtimes.com/business/cryptocurrency/binance-hack-october-2026-biggest-crypto-heists-in-history).
- Binance halted withdrawals; phased resumption began around 1 Nov 2026 and the suspension was fully lifted on 26 Nov 2026 — [Daily Sabah](https://www.dailysabah.com/business/tech/binance-says-it-resumed-customer-withdrawals-after-major-hack/amp); [Latin Times](https://www.latintimes.com/binance-lifts-withdrawal-suspension-after-record-hack-601958); [Khaleej Times](https://www.khaleejtimes.com/business/binance-resumes-bitcoin-ether-withdrawals-after-covering-bulk-of-stolen-63-billion).
- Binance said it replaced about 90-95% and then effectively all affected assets from corporate reserves, drawing partly on SAFU and the futures insurance fund, with no cyber insurance; it pledged to rebuild SAFU to about $1bn — [Khaleej Times](https://www.khaleejtimes.com/business/binance-replenish-90-percent-assets-stolen-63-billion-hack); [CryptoBriefing](https://cryptobriefing.com/binance-safu-futures-fund-6-3b-hack/).
- Reported entry path: a compromised DevOps engineer's laptop gave access to a service container used to submit unauthorised withdrawals; the FBI attributed the theft to North Korea's TraderTraitor group (North Korea denied it) — sources as above; details are early-stage and may change.
- Bitget, 24 Sept 2026: about $351.6m (other reports: $387.5m) taken from hot and warm wallets — [InvestingLive](https://investinglive.com/cryptocurrency/hackers-drain-351-6-million-from-bitget-in-possibly-2026-s-biggest-crypto-heist/).
- Bybit, Feb 2025: about 401,000 ETH, roughly $1.4bn, stolen — [TechCrunch](https://techcrunch.com/2025/02/21/crypto-exchange-bybit-says-it-was-hacked-and-lost-around-1-4-billion).
- Totals: more than $2.7bn stolen in 2025 — [TechCrunch](https://techcrunch.com/2025/12/23/hackers-stole-over-2-7-billion-in-crypto-in-2025-data-shows/); about $8.82bn across 365 incidents in 2026 to 22 Nov — [DefiLlama hacks dashboard](https://defillama.com/hacks?time=90d) (figure from search summary).

API keys:
- 3Commas confirmed in Dec 2022 that about 100,000 users' API keys, secrets and passphrases had been leaked; Binance's CEO told users to disable any key ever entered into 3Commas — [The Block](https://www.theblock.co/news/ecosystems/2022-12-28-binance-warns-about-3commas-api-leak-says-users-should-disable-keys-198295); [Cointelegraph](https://cointelegraph.com/news/3commas-ceo-confirms-api-key-leak-following-warning-from-cz).
- Trade-only keys were still abused: attackers used them to trade victims' balances into illiquid markets against their own orders, so disabling withdrawal permission alone is not sufficient — [Bitsgap analysis](https://bitsgap.com/blog/is-it-safe-to-connect-your-exchange-api-to-a-trading-bot); [CCXT API-key security checklist](https://docs.ccxt.com/blog/api-key-security).
- Binance guidance: IP-whitelist every key regardless of permissions; Ed25519/RSA key pairs are supported as stronger alternatives to HMAC secrets; since Dec 2022 Binance auto-deletes keys that are not IP-restricted and inactive for 30 days — [Binance blog, "How to use an API key securely: 5 tips"](https://www.binance.com/bg/blog/security/how-to-use-an-api-key-securely-5-tips-from-binance-8638066848800196896).
- OKX: keys with trade or withdraw permission that are not IP-bound are deleted automatically after 14 days of inactivity; only IP-bound or read-only keys do not expire — [OKX API FAQ](https://www.okx.com/help/api-faq).
- Bybit is reported to revoke non-IP-whitelisted keys after 90 days — [fxnx.com guide](https://fxnx.com/en/blog/ip-allow-lists-crypto-api-keys-setup-common-mistakes). Third-party source; not confirmed in Bybit documentation.

Operational:
- Exchange degradation coincides with the moments stops matter most: Binance delays and a venue outage were reported during the Oct 2025 cascade — [FTI Consulting](https://www.fticonsulting.com/en/canada/insights/articles/crypto-crash-october-2025-leverage-met-liquidity).

### Inferences
- Counterparty exposure equals the balance left on the exchange. A bot risking 0.25-1% per trade on spot still exposes 100% of on-exchange funds to venue failure. Mitigations that follow directly: keep on the exchange only what the bot needs; split larger sums across two venues or keep the reserve in self-custody; treat a multi-week withdrawal freeze (Binance, 29 Oct-26 Nov 2026) as a scenario to plan for.
- The Binance freeze coincided with BTC's worst month since June 2022 (about -23%), so positions and collateral could be traded but not withdrawn during a sharp decline; the causal link between the two was not established in the sources I saw.
- Key checklist consistent with the sources: trade-only permission, withdrawals disabled; IP whitelist to a static server address; one key per bot and per exchange; restrict tradable pairs to BTC (or use a sub-account holding only bot capital) to blunt the illiquid-pair attack; prefer Ed25519/RSA keys where offered; secrets in an environment/secret store, never in the repository or logs; rotate on any suspicion; avoid giving keys to third-party SaaS bots.
- Operational safeguards for a self-run bot (engineering reasoning, not sourced): idempotent client order IDs so retries cannot duplicate orders; reconcile positions and open orders against the exchange on every cycle and at startup; refuse to trade on stale candles (timestamp check against exchange time); maximum order size and maximum position caps enforced in code independent of the strategy; server-side stop orders so protection survives a crash; heartbeat/dead-man alert; handle rate limits and partial fills explicitly; log every decision.

### Gaps
- FTX (Nov 2022 collapse, customer funds frozen and later largely repaid through bankruptcy) is included from background knowledge only; no source was retrieved in this session.
- The Oct 2026 Binance details come from news summaries a few weeks old; the root cause and final customer outcome may be revised. Several pages (Al Jazeera) could not be opened directly.
- No official Bybit API-key documentation was retrieved.
- No statistics were found on the frequency of retail bot failures (duplicate orders, stale data).

## Backtest validity: overfitting, multiple testing, biases, walk-forward, Monte Carlo, minimum trade counts, paper trading

### Takeaway
A backtest's headline numbers have almost no predictive value on their own (Quantopian: R-squared below 0.025 across 888 strategies), and the more variants were tried, the worse the live shortfall. A trustworthy backtest discloses the number of trials, survives multiple-testing haircuts, uses realistic costs, holds up on untouched out-of-sample data and under trade resampling, and is then confirmed by paper and small-size live trading.

### Cited Findings
- Quantopian study (Wiecki, Campbell, Lent, Stauth): 888 algorithms with at least 6 months of true out-of-sample data, backtested 2010-2015. Backtest Sharpe and similar metrics had little value for predicting out-of-sample performance (R-squared < 0.025); the more backtests a developer ran, the larger the gap between backtest and out-of-sample results; a nonlinear ML model on many backtest features reached R-squared 0.17 on hold-out data — [paper PDF](https://c.mql5.com/forextsd/forum/208/All%20that%20Glitters%20Is%20Not%20Gold%20-%20Comparing%20Backtest%20and%20Out-of-Sample%20Performance%20on%20a%20Large%20Cohort%20o.pdf); [Quantpedia summary](https://quantpedia.com/quantopians-academic-paper-about-in-vs-out-of-sample-performance-of-trading-alg/).
- Deflated Sharpe Ratio (Bailey & Lopez de Prado): corrects an observed Sharpe ratio for selection bias under multiple testing (via the expected maximum Sharpe across N trials under the null) and for non-normal returns (skew, kurtosis) and sample length — [SSRN 2460551](https://papers.ssrn.com/abstract=2460551).
- Minimum Backtest Length: MinBTL is approximately 2 ln(N) / E[max_N]^2 years, where N is the number of independent trials and E[max_N] the in-sample Sharpe one is trying to rule out as noise — [reproduction of the theorem, U. Washington](https://sites.math.washington.edu/~morrow/336_18/papers17/akshay.pdf). Minimum Track Record Length is a separate measure: the track length needed for an observed Sharpe to be statistically above a threshold — same sources.
- Probability of Backtest Overfitting (Bailey, Borwein, Lopez de Prado, Zhu, J. Computational Finance 2017): estimates via combinatorially symmetric cross-validation how often the in-sample best configuration ranks below median out-of-sample — [SSRN 2326253](https://papers.ssrn.com/abstract=2326253).
- Harvey & Liu, "Backtesting" (J. Portfolio Management 2015): with multiple tests, a t-ratio of 3.0 can correspond to an adjusted p-value of 0.05 and adjusted t-ratio of 2.0; the appropriate Sharpe haircut is nonlinear (very high Sharpe strategies deserve less than the customary 50% haircut, marginal ones much more) and depends on the assumed number of prior tests — [Duke PDF](https://people.duke.edu/~charvey/Research/Published_Papers/P120_Backtesting.PDF); [CFA Institute digest](https://rpc.cfainstitute.org/research/cfa-digest/2016/03/backtesting-digest-summary); [Man Institute](https://www.man.com/maninstitute/backtesting).
- Look-ahead bias appears even in published research: the original volatility-managed-portfolio result calibrated a parameter on full-sample volatility — [DeMiguel et al.](https://lbsresearch.london.edu/id/eprint/3716/1/The%20Journal%20of%20Finance%20-%202024%20-%20DeMIGUEL%20-%20A%20Multifactor%20Perspective%20on%20Volatility%E2%80%90Managed%20Portfolios.pdf).
- Gross-of-cost results can reverse conclusions: the stop-loss momentum results were reported before fees and transaction costs — [Alpha Architect](https://alphaarchitect.com/2016/08/taming-the-momentum-roller-coaster-fact-or-fiction/).

### Inferences
Applying these to the example (computed):
- MinBTL: with about 9.3 years of data, 2 ln(N) = 9.3 gives N of about 105. Trying on the order of 100 independent parameter/rule combinations on this history is enough to expect an in-sample annualised Sharpe of about 1 from pure noise. Indicator-based 4H strategies are commonly tuned over thousands of combinations.
- Significance: t-statistic of the per-trade expectancy is about 2.1-3.05 before multiple-testing correction; by Harvey & Liu's example a t of 3 can deflate to about 2, so the example is at best marginal once selection is considered.
- Sample composition: 491 trades but only about 116 winners, and profits concentrated in a few of them (one trade = 38% of net). The effective sample for the "edge" is a few dozen large trend trades spanning perhaps 3-4 distinct bull phases (2017, 2020-21, 2023-25).
- Minimum trade count is edge-dependent: to reach t = 3 for a low-win-rate system needs n of about (3 x SD / mean)^2. For mean 0.33R, SD 2.4R: about 480 trades; for mean 0.15R (PF 1.2), SD 2.1R: about 1,650 trades. The common "30 trades" or "100 trades" rules of thumb are far too low for a 24%-win-rate system.

Checklist for telling a trustworthy backtest from an overfit one (synthesis):
1. Number of trials disclosed; DSR/PBO or at least a Harvey-Liu style haircut applied.
2. Few parameters; performance stable across neighbouring parameter values (a plateau, not a spike).
3. Signals computed on closed bars only; entries at the next bar's open or later; no indicator repainting; stop and target inside the same bar resolved pessimistically.
4. Fees, spread, slippage and (for perps) funding included; results re-run with costs doubled.
5. Data from the exchange actually traded, starting when that market existed and was liquid (many "Aug 2017" series are Binance BTCUSDT from its first listed day).
6. Final out-of-sample segment touched once; walk-forward (optimise on window, trade the next, roll) reported as the stitched out-of-sample curve.
7. Monte Carlo on the trade list: reshuffle/bootstrap trade order for a drawdown distribution, and remove the top 1-5 trades to test outlier dependence. Bootstrap assumes independent trades, so it understates drawdowns if losses cluster.
8. Results by sub-period and by long/short side; an edge present in only one regime is weaker evidence.
9. Works, at least directionally, on related instruments (ETH, other timeframes) without re-tuning.
10. Benchmarked against buy-and-hold and against a trivial rule (for example a single moving-average filter) on return, drawdown and exposure time.
11. Paper/demo trading for long enough to check that live signals and fills match the backtest on the same bars (for a system making about 53 trades a year, 3 months gives only about 13 trades: enough to validate plumbing, not edge), then live at minimum size.

Survivorship and selection in publicly shared backtests: a backtest posted publicly is itself a selected sample (people share the best of many runs), and choosing BTC because it went up 14x is a form of asset-selection hindsight. This is reasoning, not a sourced statistic.

### Gaps
- The DSR and PBO formulas were not retrieved in full (search extraction was garbled); only their definitions and the MinBTL approximation are cited. Use the SSRN originals for exact expressions.
- No authoritative source was retrieved for walk-forward window conventions, Monte Carlo trade-resampling standards, or a recommended paper-trading duration; the guidance above is my synthesis.
- Realistic fee and slippage figures for BTC spot/perps on OKX, Binance and Bybit at retail size were not researched.
- Ernie Chan and Lopez de Prado book material on backtest pitfalls was not retrieved.

## Realistic expectations: how much do live results degrade versus backtests

### Takeaway
There is no reliable fixed discount: evidence shows backtest performance barely predicts live performance at all for selected strategies, practitioners haircut Sharpe by roughly 25-50% and then halve position size again, and marginal strategies deserve far larger haircuts than strong ones. Planning should assume the profit factor falls toward 1.1-1.2 and that live drawdown exceeds the backtest's.

### Cited Findings
- Across 888 Quantopian strategies, backtest Sharpe explained under 2.5% of the variance in out-of-sample results, and heavier backtesting was associated with a larger backtest-to-live gap — [Wiecki et al. paper PDF](https://c.mql5.com/forextsd/forum/208/All%20that%20Glitters%20Is%20Not%20Gold%20-%20Comparing%20Backtest%20and%20Out-of-Sample%20Performance%20on%20a%20Large%20Cohort%20o.pdf).
- A 50% Sharpe haircut is the common industry convention; Harvey & Liu argue it is the wrong shape, too harsh for very strong results and too lenient for marginal ones — [Duke PDF](https://people.duke.edu/~charvey/Research/Published_Papers/P120_Backtesting.PDF); [CFA Institute digest](https://rpc.cfainstitute.org/research/cfa-digest/2016/03/backtesting-digest-summary).
- Carver (as summarised): discount backtested Sharpe (example 1.0 -> 0.75), then run at half Kelly; realistic Sharpe ratios rarely exceed 1.0 — [7 Circles](https://the7circles.uk/?p=24214); [CXO Advisory](https://www.cxoadvisory.com/big-ideas/a-few-notes-on-systematic-trading).
- Published, peer-reviewed strategies also decay out-of-sample and after costs (volatility-managed portfolios: no systematic real-time outperformance across 103 strategies) — [Cederburg et al.](https://www.lehigh.edu/~xuy219/research/COWY.pdf).
- Real-money benchmark: over March 2025-June 2026 algorithmic takers on Hyperliquid roughly broke even net of fees while manual retail traders lost $1.11bn — [AFT 2026 paper](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.36).

### Inferences
- Applied to the example (computed, same simulation as above): if the true profit factor is 1.2 instead of 1.43, the median 491-trade outcome at 2% risk is about 2.1x (not 204x) with a 26% chance of ending below the start and a median max drawdown of about 61%; at PF 1.1 the median is about 1.1x with a 47% chance of a net loss. At 0.5% risk the same scenarios give medians of 1.37x and 1.14x with 95th-percentile drawdowns of 34% and 39%.
- Over the same horizon (about 9 years), expected growth at capital-preserving risk levels is modest even if the backtest edge is fully real: at 0.25% risk the median is about 1.46x (about 4% a year) and at 0.5% about 2.06x (about 8% a year), before costs. A capital-preservation mandate and the 20,000% headline are not the same strategy.
- A reasonable planning convention drawn from the sources: halve the backtest's edge, size at no more than a quarter to a half of the Kelly fraction of that reduced edge (for PF 1.2: Kelly 3.9%, so about 1% is a ceiling, and a 20% drawdown tolerance pushes it to 0.25-0.5%), and expect live maximum drawdown of 1.5-2x the backtest figure (the simulated median drawdown at the example's own parameters, 52%, already exceeds its reported 43.8%).

### Gaps
- No study quantifying backtest-to-live degradation specifically for retail crypto bots was found.
- Published estimates of average post-publication decay in academic anomalies (for example McLean & Pontiff) were not retrieved in this session.
- Fortune.com, aljazeera.com, quantpedia.com and quantopian-archive.netlify.app must be added to the session's network allowlist if the report writer needs those pages verified directly.
