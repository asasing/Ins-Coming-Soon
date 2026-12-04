# Systematic Strategy Families in Crypto (BTC first): Evidence as of December 2026

> **Read this first: source-quality caveat.** In this session every primary host I tried to open (concretumgroup.com, man.com, quantpedia.com, arxiv.org, research.grayscale.com, bis.org, coinpaprika.com) was blocked by the network allowlist. Every figure below therefore comes from web-search result summaries of those pages, not from my own reading of the papers' tables. Each figure is linked to the page it was attributed to. Treat all numbers as "reported, not table-verified"; the ones I consider most in need of checking are tagged **[verify]**. No figures were filled in from memory.

---

## 1. Trend following / time-series momentum on BTC (MA crossovers, Donchian breakouts, trailing stops)

### Takeaway
This is the family with the deepest and most consistent evidence: several independent studies report that long-or-cash trend rules on BTC cut the maximum drawdown from over 80% to roughly 20-50% while keeping a Sharpe near or above buy-and-hold. The headline numbers (Sharpe ~1.5) come from samples dominated by 2015-2021, single-asset Sharpe is modest per Man AHL, parameter choice is unstable out of sample, and I found no audited evidence for 2025-2026.

### Cited Findings

**Concretum / Zarattini, Pagani, Barbon, "Catching Crypto Trends" (Swiss Finance Institute Research Paper 25-80, 2025)**
- Method: an ensemble of Donchian-channel breakout models with different lookbacks (one summary lists nine lookbacks from 5 to 360 days, equal-weighted into a "Combo"). — [Concretum paper page](https://concretumgroup.com/catching-crypto-trends-a-tactical-approach-for-bitcoin-and-altcoins/); [RePEc listing](https://ideas.repec.org/p/chf/rpseri/rp2580.html)
- Exit: a trailing stop that can only ratchet up, set to the maximum of the previous stop and the Donchian channel mid-line. — [Concretum PDF](https://concretumgroup.com/wp-content/uploads/2026/02/Catching-Crypto-Trends.pdf); [CXO Advisory summary](https://www.cxoadvisory.com/technical-trading/crypto-asset-trend-following-strategies/)
- Sizing: each position resized daily to a 25% annualized volatility target, leverage capped at 200%. — [Concretum PDF](https://concretumgroup.com/wp-content/uploads/2026/02/Catching-Crypto-Trends.pdf)
- Sample: January 2015 to March 2025 (per a secondary summary). — [QuantifiedStrategies summary](https://www.quantifiedstrategies.com/?p=1192563) **[verify]**
- BTC Combo, gross: CAGR 30%, Sharpe 1.58, max drawdown 19%, alpha 14%/yr and beta 0.17 versus BTC. Buy-and-hold BTC drawdown over the same period: more than 80%. — [QuantifiedStrategies summary](https://www.quantifiedstrategies.com/?p=1192563); [tradingstrategy.ai summary](https://tradingstrategy.ai/docs/learn/trend-following.html) **[verify]**
- BTC Combo, net of 10 bps costs with a rebalance threshold: CAGR 30%, Sharpe 1.56, max drawdown 19%. — [QuantifiedStrategies summary](https://www.quantifiedstrategies.com/?p=1192563); [Concretum Substack](https://concretumgroup.substack.com/p/catching-crypto-trends)
- Diversified 20-coin program, net of 10 bps: cumulative return 443%, CAGR 18%, volatility 9%, Sharpe 1.57, Sortino 1.97, max drawdown 11%, alpha 10.8%/yr and beta 0.08 versus BTC. — [QuantifiedStrategies summary](https://www.quantifiedstrategies.com/?p=1192563); [Concretum Substack](https://concretumgroup.substack.com/p/catching-crypto-trends)
- Internal inconsistency flagged by a summariser: the BTC Combo MAR is listed as 0.88, although 30% CAGR over a 19% drawdown is about 1.58; and the Sortino reportedly falls from 2.03 gross to 1.23 at 10 bps while the Sharpe barely moves. — [QuantifiedStrategies summary](https://www.quantifiedstrategies.com/?p=1192563) **[verify against the paper before using MAR or net Sortino]**
- A different independent write-up reports max drawdown 15.9% and Sharpe 1.4 over a nine-year backtest for the same paper, so secondary sources do not agree exactly. — [1nve.st write-up](https://www.1nve.st/p/catching-crypto-trends)

**Man AHL / Man Institute, "In Crypto, We Trend"**
- "The Sharpe ratio of an individual market is positive but small"; diversification across markets is the main lever for risk-adjusted return. — [Man Institute](https://www.man.com/maninstitute/in-crypto-we-trend)
- Peak risk-adjusted return for a crypto trend portfolio occurs at about 10-15 coins, because coins are highly correlated and costs rise in smaller names; their calculation includes costs, shorting constraints and liquidity limits. — [Man Institute](https://www.man.com/maninstitute/in-crypto-we-trend); [QuantSeeker note quoting the article](https://substack.com/@quantseeker/note/c-82199199)
- Bloomberg-sourced report: Man AHL researchers found a proxy long-short trend strategy in both Bitcoin and Ether outperformed buy-and-hold since 2017 when both are scaled to 10% volatility. — [Yahoo Finance / Bloomberg](https://uk.finance.yahoo.com/news/quant-momentum-trade-hot-again-141756696.html) (press report, not the primary paper)

**Rozario, Holt, West, Ng, "A Decade of Evidence of Trend Following Investing in Cryptocurrencies" (arXiv 2009.12155, 2020)**
- Headline: 255% walk-forward annualised returns for BTC trend following. — [arXiv 2009.12155](https://arxiv.org/pdf/2009.12155v1.pdf)
- Counter-finding in the same paper: "no predictable and attractive Sharpe ratios" emerged when parameters were trained on one year and tested on the next. — [arXiv 2009.12155](https://arxiv.org/pdf/2009.12155v1.pdf)

**Grayscale Research, "The Trend Is Your Friend" (Aug 2023)**
- 50-day moving-average rule (long BTC above, cash below): Sharpe 1.9 versus 1.3 for buy-and-hold, January 2012 to July 2023. Long-or-cash only, never short. — [Grayscale Research](https://research.grayscale.com/reports/the-trend-is-your-friend-managing-bitcoins-volatility-with-momentum-signals)

**Quantpedia (Gemini exchange data)**
- 2015-2022 original study: buying BTC at a new 10- to 50-day high (MAX) or low (MIN); combined MIN+MAX reported 98.43% annualized return, 47.75% volatility, -37.67% max drawdown, return/vol 2.06. — [Quantpedia, original](https://quantpedia.com/trend-following-and-mean-reversion-in-bitcoin/)
- 2024 revisit (about 2.5 years of out-of-sample data): the MAX (breakout/trend) leg "retained its effectiveness even during the demanding past 2.5 years" across 10/20/30/40/50-day lookbacks, with 10 days best in both studies. — [Quantpedia, revisit](https://quantpedia.com/revisiting-trend-following-and-mean-reversion-strategies-in-bitcoin/)
- Hourly MACD strategy, analysis starting December 2018: base version 4.6% annual return, Sharpe 0.33, Calmar 0.19, max drawdown -23.9%; adding a daily trend filter lifted Sharpe to 0.80, cut drawdown to -12.4%, annual return 6.6%. — [Quantpedia, multi-timeframe](https://quantpedia.com/how-to-design-a-simple-multi-timeframe-trend-strategy-on-bitcoin/) **[verify window]**

**Other academic work**
- A study cited by a practitioner review puts Sharpe ratios for crypto trend strategies "consistently around the 0.5 to 1.5 range". — [Summitward review](https://summitward.com/learn/crypto-trend-following) (secondary; underlying study not identified in my results)
- arXiv 2602.11708 (Feb 2026), "Systematic Trend-Following with Adaptive Portfolio Construction": reports annualized Sharpe 2.41 and max drawdown -12.7% on 6-hour data. — [arXiv 2602.11708](https://arxiv.org/html/2602.11708v1) (unreviewed preprint; treat a 2.4 Sharpe sceptically)
- A working paper on volatility-scaled TSMOM with monthly rebalancing, daily data January 2018 to March 2026, concludes the approach adds most value in regime-switching conditions after spot-ETF entry. — [Zenodo working paper](https://zenodo.org/records/19671502) (not peer-reviewed)
- Han, Kang, Ryu: time-series momentum evidence in crypto is "strong", but gains are concentrated in bullish markets and among large winners. — [SSRN 4675565](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4675565); [paper PDF](https://acfr.aut.ac.nz/__data/assets/pdf_file/0009/918729/Time_Series_and_Cross_Sectional_Momentum_in_the_Cryptocurrency_Market_with_IA.pdf)

**Market backdrop for 2025-2026 (context, not strategy results)**
- BTC set a record high of $126,173 on 6 October 2025, traded near $63,400 on 17 July 2026, and made a cycle low near $55,100 on 21 November 2026; drawdown estimates range from about 50% to 54%. — [Datawallet BTC statistics](https://www.datawallet.com/crypto/bitcoin-statistics); [CoinPaprika](https://coinpaprika.com/education/why-is-bitcoin-dropping-in-2026-data-driven-reasons-for-the-latest-correction) **[verify; attribution between these two pages is approximate]**

### Inferences
- The best-evidenced design is a long-or-cash, multi-lookback breakout or MA ensemble with volatility-scaled sizing on daily bars. The Concretum result is almost insensitive to 10 bps costs (Sharpe 1.58 to 1.56), which implies low turnover and makes it feasible at $1k-$50k on spot.
- The Sharpe ~1.5 figures are full-sample numbers that include 2015-2017 and 2020-2021. Man AHL's "positive but small" single-market Sharpe and the 0.5-1.5 range are more prudent planning numbers for a BTC-only bot.
- Evidence on decay is thin and mixed: Quantpedia says the breakout leg held up through 2022-2024, but Quantpedia's own December 2018-onward MACD test shows Sharpe 0.33-0.80, well below the full-history figures. I read this as "edge persists mainly as drawdown reduction; return edge versus buy-and-hold is smaller post-2018".
- Rozario et al.'s failure of year-to-year parameter selection argues for an ensemble of lookbacks over one optimised parameter.
- A 2025-2026 market that halved from its high should, in principle, be the kind of regime where long-or-cash trend rules protect capital, but I found no source that measures it.

### Gaps
- Win rate, payoff ratio and trade counts: none of the sources reachable in this session reported them. The commonly quoted 25-40% win rate could not be sourced and is unverified.
- Regime-by-regime returns (2017, 2018, 2020-21, 2022, 2023-26) for any single strategy: not available from summaries; the Concretum PDF probably has yearly tables.
- 4-hour bar evidence: none found apart from the unreviewed 6-hour preprint.
- No source directly reports crypto trend-strategy performance for 2025-2026.
- Man AHL's actual Sharpe values were not surfaced.

---

## 2. Mean reversion (RSI/Bollinger, short-horizon reversal)

### Takeaway
Evidence for mean reversion on BTC at daily horizons is weak and has failed out of sample; reversal effects that academics do find sit at intraday/overnight horizons and are measured in basis points, with no credible evidence that they survive retail costs. I found no credible backtest of RSI or Bollinger rules at all.

### Cited Findings
- Quantpedia's MIN leg (buy BTC at a new 10- to 50-day low) "suffered" in the 2.5 years after the original study, "yielding low or even negative returns"; MIN alone was described as "hazardous with drawdowns over 80%". — [Quantpedia, revisit](https://quantpedia.com/revisiting-trend-following-and-mean-reversion-strategies-in-bitcoin/); [Quantpedia, original](https://quantpedia.com/trend-following-and-mean-reversion-in-bitcoin/)
- Quantpedia's authors say they would "put more faith into the MAX strategy" than MIN. — [Quantpedia, revisit](https://quantpedia.com/revisiting-trend-following-and-mean-reversion-strategies-in-bitcoin/)
- Half-hour-return study: both intraday momentum and intraday reversal exist in Bitcoin; BTC intraday momentum is attributed to liquidity provision. — [Intraday return predictability in the cryptocurrency markets](https://www.researchgate.net/publication/361202793_Intraday_return_predictability_in_the_cryptocurrency_markets_momentum_reversal_or_both)
- 2026 MDPI paper on BTC and ETH daytime versus overnight sessions: reports a Bitcoin night-time reversal contrast of 23.89 basis points per session. — [MDPI JRFM 19(9) 692](https://www.mdpi.com/1911-8074/19/9/692)
- Cross-section: Dong et al. (2022), as summarised by Han et al., find a one-month reversal portfolio earns statistically positive returns while one-to-six-month momentum does not. — [Han, Kang, Ryu PDF](https://acfr.aut.ac.nz/__data/assets/pdf_file/0009/918729/Time_Series_and_Cross_Sectional_Momentum_in_the_Cryptocurrency_Market_with_IA.pdf)
- A study of European crypto ETPs finds some sharp drops reverse quickly while others show little or no recovery. — [arXiv 2608.09576](https://arxiv.org/pdf/2608.09576)

### Inferences
- A 23.89 bp per-session effect is the same order as a round trip of retail taker fees plus spread, so it is unlikely to be harvestable at $1k-$50k without maker execution.
- "Buy the dip" on daily BTC is effectively a long-beta bet that works in bull markets and inherits the full bear-market drawdown, which is what the MIN result shows.
- Mean reversion is not a good first strategy for this bot; at most it is a later, intraday add-on that would need its own cost-aware testing.

### Gaps
- No academic or institutional backtest of RSI or Bollinger Band rules on BTC with fee and liquidity assumptions was found. The absence is itself a signal: popular retail rules lack credible published support.
- No net-of-cost Sharpe for any crypto reversal strategy was found.

---

## 3. Carry / market-neutral: perpetual funding arbitrage and basis trades

### Takeaway
Cash-and-carry was very profitable through early 2024 but has been arbitraged down: reported yields fell from 20-40% annualized in early 2024 to about 4% by mid-2025 and 3-6% in 2026, roughly Treasury-bill level, with funding briefly negative in Q2 2026. The 10 October 2025 auto-deleveraging event showed that the short leg can be forcibly closed, leaving a naked spot position.

### Cited Findings

**Yields**
- BIS Working Paper 1087, "Crypto carry" (Schmeling, Schrimpf, Todorov; April 2023, revised October 2025): crypto futures carry can reach up to 60% p.a. and averages above 10% annually. — [BIS WP 1087](https://bis.org/publ/work1087.htm)
- BIS: carry is driven by trend-chasing smaller investors seeking leveraged upside and by scarce arbitrage capital, not by interest-rate differentials; "arbitrage is risky due to spikes in margins and liquidations amid drawdowns"; high carry predicts future price crashes. — [BIS WP 1087](https://bis.org/publ/work1087.htm)
- A BIS figure cited second-hand puts average annualized carry across exchanges near 7% for 2019-2024. — [MEXC article](https://www.mexc.com/crypto-pulse/article/btc-funding-rate-and-open-interest-explained-162661) **[verify; second-hand]**
- Coin Metrics: BTC perpetual funding and the 30-day futures basis reached roughly 20-40% annualized in early 2024 and have settled near 3-5% in 2026; funding briefly went negative in Q2 2026. — [Coin Metrics, State of the Network](https://coinmetrics.substack.com/p/following-the-funding-the-shift-towards)
- Elm Wealth: Binance BTC perpetual funding for 2024 was about 12.7% annualized, about 13.7% averaged over the period covered, against a T-bill average of about 3.1%. — [Elm Wealth](https://elmwealth.com/perpetual-futures/) (gross funding, before fees)
- BitMEX "State of Crypto Perpetual Swaps 2025": by mid-2025 funding-arbitrage yields had fallen to around 4%, "often underperforming US Treasury bills". — [BitMEX](https://www.bitmex.com/zh-hant/blog/state-of-crypto-perps-2025); [The Defiant summary](https://thedefiant.io/news/cefi/crypto-derivatives-market-reset-after-oct-10-crash-bitmex)
- Live tracker, 3 December 2026: about +6.5% annualized averaged across four exchanges; 30-day simple average across eight exchanges about +5.3%. — [DeFi Rate perps](https://defirate.com/perps/); [DeFi Rate BTC sources](https://defirate.com/perp/bitcoin/sources/)
- Ethena sUSDe (a packaged version of this trade) as a proxy: yield compressed toward 4% in early 2026; 7-day average rose from 3.8% in early July to 5.0% by 30 September 2026. — [Eco.com explainer](https://eco.com/support/en/articles/15254002-ethena-usde-and-susde-2026-delta-neutral-yield); [CryptoSlate](https://cryptoslate.com/ethena-is-targeting-the-120-trillion-wall-street-stocks-market-to-hunt-yields-5x-higher-than-bitcoin/) (low-authority sources; indicative only)
- "Each major bullish period since the launch of BTC ETFs in early 2024 has produced progressively lower returns for delta neutral strategies"; Ethena is diversifying into equity-perp basis and RWAs because BTC basis yields are too low. — [CryptoSlate](https://cryptoslate.com/ethena-is-targeting-the-120-trillion-wall-street-stocks-market-to-hunt-yields-5x-higher-than-bitcoin/); [Blockworks](https://blockworks.com/newsletter/the-breakdown/issue/post_999b16ee-0fe0-4631-a1d0-2aa15a1d18a7)
- A CMU working paper reports in-sample annual Sharpe ratios of 7 to 10 for a crypto carry trade. — [CMU working paper](https://www.andrew.cmu.edu/user/azj/files/CarryTrade.v1.0.pdf) (in-sample, methodology unchecked; not a realistic expectation)

**Risks**
- 10 October 2025: about $19-20 billion of leveraged positions liquidated (CoinShares says the official $19 billion is likely understated). — [The Defiant on BitMEX report](https://thedefiant.io/news/cefi/crypto-derivatives-market-reset-after-oct-10-crash-bitmex); [CoinShares](https://etp.coinshares.com/insights/knowledge/billions-in-liquidations-what-happened/)
- Auto-deleveraging hit hedged traders: "some of the best-hedged shorts found their positions reduced or entirely closed to maintain exchange solvency", turning a hedged book into a naked one. — [FTI Consulting](https://www.fticonsulting.com/insights/articles/crypto-crash-october-2025-leverage-met-liquidity)
- BitMEX: forced liquidation of short hedges "left firms holding naked spot bags in a free-falling market"; market makers then pulled liquidity, producing the thinnest order books since 2022 in Q4 2025. — [CoinMarketCap on BitMEX report](https://coinmarketcap.com/academy/article/october-crypto-crash-left-market-makers-holding-coins-bitmex-reports)
- ADL activates when an exchange's insurance fund cannot absorb losses from bankrupt positions; Binance confirmed its pricing relied on internal spot markets, not external oracles, during the event. — [CoinShares](https://etp.coinshares.com/insights/knowledge/billions-in-liquidations-what-happened/)
- When funding flips negative the short leg pays; sUSDe yield "drops to zero or below for the period". — [Eco.com explainer](https://eco.com/support/en/articles/15254002-ethena-usde-and-susde-2026-delta-neutral-yield)

### Inferences
- At 3-6% gross, a retail carry bot nets little after four legs of fees (enter and exit spot and perp), and does not clearly beat T-bills or stablecoin lending for the added exchange risk. All of the yield figures above are gross of trading fees.
- The trade is pro-cyclical: yield is high only in leveraged bull phases (early 2024) and collapses or goes negative in bear phases (2026). An opportunistic rule, "enter only when funding exceeds a threshold", is the only version with a plausible retail edge.
- The edge has clearly decayed since spot ETFs and Ethena-scale capital arrived in 2024; this is the family with the strongest documented decay.
- Risk is fat-tailed and operational (ADL, exchange failure, margin spikes on the short leg), not market risk. For a $1k-$50k account, concentrating both legs on one venue is a single point of failure.

### Gaps
- No auditable primary series (Kaiko, Glassnode, CF Benchmarks) for annual average BTC funding 2023-2026 was reachable; figures are from Coin Metrics, Elm Wealth, BitMEX and a live tracker.
- No net-of-fee realised return for a retail-size funding-arbitrage strategy was found.
- The BIS paper's Sharpe ratio was not surfaced.
- Nothing was retrieved on FTX-specific losses to carry traders (November 2022); the counterparty-risk point rests on the 2025 ADL evidence only.

---

## 4. Grid bots and DCA bots

### Takeaway
There is almost no rigorous evidence for grid bots, and what exists is unfavourable: a 2025 preprint derives zero expected value for a classic grid, and one unreviewed walk-forward study reports negative mean annual returns. Plain scheduled DCA is an entry-timing method, not an edge: lump sum beats it in most bitcoin simulations, with lower drawdown as DCA's only measured benefit.

### Cited Findings
- arXiv 2506.11921 (2025), "Dynamic Grid Trading Strategy: From Zero Expectation to Market Outperformance": "the expected value of a grid trading strategy with grid size k and a finite number of grid levels is zero" under its assumptions; the authors' proposed dynamic-reset grid outperforms in their own backtests. — [arXiv 2506.11921](https://arxiv.org/abs/2506.11921v1) (preprint, not peer-reviewed)
- Stevens Institute FE800 student project on BTC grid bots on Bybit: machine-learning variants "did not outperform traditional grid bot techniques". — [Stevens FSC](https://fsc.stevens.edu/cryptocurrency-market-making-improving-grid-trading-strategies-in-bitcoin/) (course project)
- May 2026 walk-forward report covering 17 crypto assets over 13 years: mean annual return of -9.7% for one aggregate grid line; measured volatility of the always-on grid 20.97% annualized. — [Yodacom Research Paper No. 1](https://yodacom-site.pages.dev/research/grid-trading-walk-forward-2026) (unreviewed, hosted on a company site, authorship unverified) **[verify]**
- A 2023 peer-reviewed conference paper (ICEMME) backtests BTC grid returns across price bounds and grid counts; headline results were not visible. — [EUDL / ICEMME 2022](https://eudl.eu/doi/10.4108/eai.18-11-2022.2327164)
- Vanguard (stocks and bonds, not bitcoin): lump sum beats cost averaging roughly two-thirds of the time; the documented benefit of cost averaging is behavioural. — cited in [Bitcoin.com DCA guide](https://www.bitcoin.com/buy/dollar-cost-averaging/) **[verify; I could not confirm which result page carried the Vanguard reference]**
- Bitcoin-specific simulations: lump sum beat DCA about 82.5% of the time across 2016-2025 in one backtest; about 73% of dates in a 2019 case study; 58-72% of scenarios in a 2026 study of roughly 400,000 simulations, with DCA winning when BTC is 20-70% below its high. — [bitcoincalculator.tools](https://bitcoincalculator.tools/calculators/lump-sum-vs-dca); [AMDAX on Medium](https://medium.com/amdax-asset-management/lump-sum-or-dollar-cost-averaging-42c8f5bb9938); [Bitget News on the 2026 study](https://www.bitget.com/news/detail/12560605373418) (blogs and exchange content; attribution of the first two figures to specific pages is approximate) **[verify]**
- DCA "consistently lowers maximum drawdowns in bitcoin-only portfolios, while keeping the overall performance equal to that of a lump-sum strategy". — [AMDAX on Medium](https://medium.com/amdax-asset-management/lump-sum-or-dollar-cost-averaging-42c8f5bb9938)

### Inferences
- A grid bot sells into rallies and buys into declines within a fixed range, so its payoff resembles being short volatility/short a strangle: many small gains in ranges, and a large mark-to-market loss (or missed upside) when price trends out of the range. This is my structural reasoning, consistent with the zero-expectation result, but no source I found quantifies it.
- "DCA bots" as sold by bot platforms (averaging down with increasing safety orders) are martingale-style position sizing and share the grid's tail: high win rate, rare large loss. No source was found measuring this.
- Neither family has evidence of a persistent edge; high advertised win rates are a property of the payoff shape, not proof of profitability.
- BTC trading roughly 50% below its October 2025 high in late 2026 falls inside the 20-70% drawdown zone where the 2026 study found DCA entry competitive with lump sum, which is relevant only to how the bot deploys initial capital.

### Gaps
- No peer-reviewed paper quantifying grid-bot short-volatility or crash exposure was found.
- No evidence at all (academic or credible practitioner) on martingale/safety-order DCA bots was found.
- Vendor backtests exist in volume but were excluded as unreliable.

---

## 5. Cross-sectional momentum / rotation among large-cap coins

### Takeaway
The original academic result (Liu, Tsyvinski, Wu) shows a large momentum premium, but later work under realistic assumptions finds cross-sectional momentum weak to non-existent, especially once small, illiquid coins are removed, and subject to severe crashes. Time-series (trend) signals applied per coin are better supported than ranking coins against each other.

### Cited Findings
- Liu, Tsyvinski, Wu, "Common Risk Factors in Cryptocurrency": three factors (market, size, momentum) capture the cross-section of crypto returns. — [Yale Cowles PDF](https://cowles.yale.edu/sites/default/files/2022-10/LiuTsyvinskiWu2019%20COMMON%20RISK%20FACTORS.pdf); [NBER w25882](https://www.nber.org/papers/w25882.pdf)
- Their weekly momentum strategies, 2014-2020 data, documented payoffs of about 3% per week (as summarised by a later paper). — [VU journal paper](https://www.journals.vu.lt/BATP/lt/article/download/44540/42590/138419) (gross; dominated by small coins)
- Another study found no support for crypto momentum using monthly returns 2014-2018. — [VU journal paper](https://www.journals.vu.lt/BATP/lt/article/download/44540/42590/138419)
- Han, Kang, Ryu (SSRN Dec 2023, published 2024): "evidence of time-series momentum is strong, whereas evidence of cross-sectional momentum is weak" / "almost non-existent"; with daily price paths many momentum portfolios are liquidated, and portfolios with significant mean returns "often earn negative profits". — [SSRN 4675565](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4675565); [paper PDF](https://acfr.aut.ac.nz/__data/assets/pdf_file/0009/918729/Time_Series_and_Cross_Sectional_Momentum_in_the_Cryptocurrency_Market_with_IA.pdf)
- Gbadebo (2026): cross-sectional momentum shows only weak evidence once smaller and illiquid coins are excluded. — [Springer, Financial Markets and Portfolio Management](https://link.springer.com/article/10.1007/s11408-025-00474-9) **[verify; attribution of this finding to this URL is my best match]**
- Crash risk: one paper reports crypto momentum suffered a drawdown of -255.23% in December 2020 (long-short, so losses can exceed 100%). — [JFQA, "A Trend Factor for the Cross Section of Cryptocurrency Returns"](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/S0022109024000747) **[verify source attribution]**
- A study of eight major cryptocurrencies found time-series momentum outperformed cross-sectional momentum across the sample. — [VU journal paper](https://www.journals.vu.lt/BATP/en/article/download/44540/42590/138419)
- Trend applied across a basket does work: Concretum's 20-coin trend portfolio net Sharpe 1.57, max drawdown 11%; Man AHL's optimum is 10-15 coins. — [Concretum Substack](https://concretumgroup.substack.com/p/catching-crypto-trends); [Man Institute](https://www.man.com/maninstitute/in-crypto-we-trend)
- Blog claim of +117% over 4.4 years for dual momentum on top-20 futures. — [Backtests Not Signals Substack](https://backtestsnotsignals.substack.com/p/117-in-4-years-dual-momentum-on-crypto) (single-author, unverified)

### Inferences
- For a large-cap-only universe (the retail-relevant one), relative-strength rotation has no reliable documented edge; the published premium lives in small illiquid coins that a retail bot cannot trade cheaply or short.
- The useful multi-asset extension is "run the same trend rule independently on 5-15 liquid coins and size by volatility", not "rank coins and hold the winners".
- Diversification benefit is limited because altcoins are highly correlated with BTC; expect a Sharpe improvement, not a transformation.

### Gaps
- No study measuring post-publication or 2022-2026 decay of cross-sectional crypto momentum was found.
- No large-cap-only (top 10-20) rotation result with costs from a credible source.

---

## 6. Comparison with buy-and-hold BTC and buy-and-hold with a trend filter (200-day MA)

### Takeaway
Trend filters reliably improve risk-adjusted terms mainly by cutting drawdown, not by adding return: reported drawdowns fall from over 80% to roughly 19-51%, and Sharpe rises by about 0.3-0.6. A single 200-day MA rule is whipsaw-prone and trailed buy-and-hold in most bull years, so shorter or blended lookbacks have better support than the 200-day line alone.

### Cited Findings
- Buy-and-hold BTC max drawdown exceeded 80% over 2015-2025, versus 19% for the Concretum BTC ensemble. — [QuantifiedStrategies summary](https://www.quantifiedstrategies.com/?p=1192563)
- Grayscale: 50-day MA long-or-cash Sharpe 1.9 versus buy-and-hold 1.3, January 2012 to July 2023. — [Grayscale Research](https://research.grayscale.com/reports/the-trend-is-your-friend-managing-bitcoins-volatility-with-momentum-signals)
- CoinPaprika 200-day MA backtest: in 25 of 36 crossings price fell back below the line within 30 days; the rule trailed buy-and-hold in 2019-2021 and 2023-2025 and was ahead in 2015, 2018, 2022 and 2026; tested with 0.1% cost per switch; conclusion that the crossover signal alone is weak. — [CoinPaprika](https://coinpaprika.com/education/bitcoin-200-day-moving-average-backtest) (exchange-data-site research, not peer-reviewed) **[verify]**
- Blog backtest, EMA20 entry with SMA50 filter: max drawdown 50.9% versus 83.4% for buy-and-hold; Sharpe 1.18 versus 0.86. — [Mohit Sharma blog](https://mohit-sharma-website.pages.dev/blogs/btc-ema20-sma50-strategy) (single author, little methodology detail)
- Quantpedia hourly MACD plus daily trend filter, from December 2018: Sharpe 0.80, max drawdown -12.4%, annual return 6.6%. — [Quantpedia, multi-timeframe](https://quantpedia.com/how-to-design-a-simple-multi-timeframe-trend-strategy-on-bitcoin/)

**Summary table (figures as reported above; sample periods differ, so rows are not directly comparable)**

| Approach | Sample | Sharpe | Max drawdown | Costs | Source quality |
|---|---|---|---|---|---|
| Buy-and-hold BTC | 2012-Jul 2023 | 1.3 | >80% (2015-2025) | n/a | Grayscale; Concretum summary |
| 50-day MA long-or-cash | 2012-Jul 2023 | 1.9 | not surfaced | not surfaced | Institutional (Grayscale) |
| Donchian ensemble, vol-targeted, long-only | Jan 2015-Mar 2025 | 1.56 net | 19% | 10 bps | Academic working paper, via summaries |
| 20-coin trend portfolio | Jan 2015-Mar 2025 | 1.57 net | 11% | 10 bps | Same |
| EMA20/SMA50 | not stated | 1.18 (vs 0.86 B&H) | 50.9% (vs 83.4%) | not stated | Blog |
| Hourly MACD + daily filter | Dec 2018 onward | 0.80 | 12.4% | not surfaced | Quant blog |
| 200-day MA rule | 2015-2026 by year | not surfaced | not surfaced | 0.1%/switch | Data-site study |
| Funding carry | 2026 | not surfaced | n/a (tail: ADL) | gross 3-6%/yr | Coin Metrics, BitMEX |
| Classic grid | theory / 13 yr | EV zero; -9.7%/yr in one study | not surfaced | varies | Preprint; unreviewed |

### Inferences
- The pattern across sources: trend filter beats buy-and-hold in bear years (2018, 2022, 2026) and lags in strong bull years (2019-2021, 2023-2025). The filter is drawdown insurance paid for with bull-market lag.
- Much of the Concretum Sharpe (1.56) versus simple MA rules comes from volatility targeting and blending lookbacks, not from a better entry signal; both are easy to implement in a bot.
- The buy-and-hold Sharpe of 1.3 for 2012-2023 is inflated by early-era returns that will not repeat; any strategy's forward edge over buy-and-hold should be judged on drawdown and behaviourally survivable risk.

### Gaps
- Sharpe and max drawdown of the plain 200-day rule were not surfaced.
- No single source compares all families on one common sample; the table mixes periods.
- No 2025-2026 comparison beyond CoinPaprika's "ahead in 2026".

---

## 7. Long-only vs long/short in BTC trend systems

### Takeaway
The evidence is split and thin: Man AHL (via Bloomberg) and Concretum's appendix report that long-short trend beat or enhanced the long-only result, but Concretum itself warns short-cost modelling makes long-short backtests "less informative for practical deployment", and investable crypto trend products have chosen long/flat. For a retail bot, long-or-cash is the better-supported default.

### Cited Findings
- Man AHL proxy long-short trend strategy on Bitcoin and Ether outperformed buy-and-hold since 2017 at 10% volatility scaling. — [Yahoo Finance / Bloomberg](https://uk.finance.yahoo.com/news/quant-momentum-trade-hot-again-141756696.html)
- Concretum examines a long-short implementation "where excess returns relative to a static Bitcoin exposure are even more pronounced", with details in the paper's appendix. — [Concretum Substack](https://concretumgroup.substack.com/p/catching-crypto-trends)
- Concretum's caveat: "the estimation of short-selling costs, particularly for less liquid tokens, remains highly uncertain, rendering long-short backtests sensitive to modeling assumptions and less informative for practical deployment." — [Concretum PDF](https://concretumgroup.com/wp-content/uploads/2026/02/Catching-Crypto-Trends.pdf)
- Practitioner review: crypto's upward drift, expensive borrow and violent squeezes make shorting costly, and "every buyable product chose long/flat". — [Summitward review](https://summitward.com/learn/crypto-trend-following)
- Grayscale's trend research uses return-to-cash on bearish signals, not shorts. — [Grayscale Research](https://research.grayscale.com/reports/the-trend-is-your-friend-managing-bitcoins-volatility-with-momentum-signals)
- Man AHL's Sharpe modelling explicitly includes shorting constraints. — [Man Institute](https://www.man.com/maninstitute/in-crypto-we-trend)
- Shorts are exposed to exchange mechanics: profitable shorts were force-closed by ADL on 10 October 2025. — [FTI Consulting](https://www.fticonsulting.com/insights/articles/crypto-crash-october-2025-leverage-met-liquidity)

### Inferences
- "Excess return versus static BTC is more pronounced" for long-short is a statement about beta-adjusted alpha, not necessarily a higher Sharpe or lower drawdown; the short leg mainly adds return in 2018, 2022 and 2026-type bear markets and costs money in the long bull phases.
- On BTC perps the short leg is cheap to finance when funding is positive (shorts receive funding), so the Concretum warning applies mostly to altcoins. BTC-only shorting is implementable, but adds liquidation and ADL risk that spot long-or-cash does not have.
- Sensible sequencing: build long-or-cash on spot first; treat a small, volatility-scaled short sleeve on BTC perps as an optional phase-two experiment.

### Gaps
- No table-level Sharpe or drawdown comparison of long-only versus long-short on BTC alone was retrieved (Concretum's appendix has it).
- No source isolates the short leg's standalone P&L by regime.

---

## Overall ranking for the reader's decision (inference, built on the sections above)

### Takeaway
On the evidence found, a long-or-cash, multi-lookback trend-following system on daily BTC bars with volatility-scaled sizing is the one family with repeated, independent, cost-robust support; opportunistic funding carry is the only credible second candidate, and only as a threshold-triggered add-on at 2026 yield levels.

### Cited Findings
- Trend: net Sharpe 1.56 and 19% max drawdown at 10 bps on BTC, 2015-2025. — [QuantifiedStrategies summary of Concretum](https://www.quantifiedstrategies.com/?p=1192563)
- Trend breakout leg held up out of sample 2022-2024; mean-reversion leg did not. — [Quantpedia, revisit](https://quantpedia.com/revisiting-trend-following-and-mean-reversion-strategies-in-bitcoin/)
- Carry yields near 3-5% in 2026, around 4% by mid-2025. — [Coin Metrics](https://coinmetrics.substack.com/p/following-the-funding-the-shift-towards); [BitMEX](https://www.bitmex.com/zh-hant/blog/state-of-crypto-perps-2025)
- Classic grid has zero expected value under stated assumptions. — [arXiv 2506.11921](https://arxiv.org/abs/2506.11921v1)
- Cross-sectional momentum weak under realistic assumptions. — [SSRN 4675565](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4675565)

### Inferences
- Ranking by strength of evidence for a persistent net edge at retail scale: (1) long-or-cash trend ensemble on BTC, then extended to ETH and 5-15 large caps; (2) threshold-gated funding carry; (3) cross-sectional rotation; (4) daily mean reversion; (5) grid and martingale-DCA bots.
- Realistic planning expectation for (1): Sharpe somewhere in 0.5-1.0 going forward, drawdowns of 20-40%, long flat periods, and underperformance of buy-and-hold in strong bull years. The 1.5 figure should be treated as an upper bound from a favourable sample.

### Gaps
- All of the above depends on secondary summaries; the single highest-value follow-up is to read the Concretum PDF (yearly returns, trade statistics, long-short appendix) and the Man Institute article directly once those hosts are reachable.
