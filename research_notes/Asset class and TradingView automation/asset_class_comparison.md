# Asset Class Comparison for a Capital-Preserving Retail Systematic Trading Bot (as of 2026-12-04)

> Method note: Web pages could not be fetched in this session. Every host tried (fairmodel.econ.yale.edu, cxoadvisory.com, toptradersunplugged.com) was blocked by the session's network allowlist. **All figures below come from search-engine summaries of the cited pages, not from reading the primary documents.** Treat numbers as "search-summary-sourced" and check them against the primary PDF or table before you put them in a final report. Items drawn from background knowledge rather than a search hit are labelled **[unverified, background knowledge]**.

## 1. Which asset classes show the strongest and most persistent trend / time-series momentum (TSMOM) premia, and how has trend done in 2022-2026?

### Takeaway
Time-series momentum is documented across all four major futures asset classes: equity indices, bonds, currencies and commodities. The evidence is strongest for a **diversified multi-asset portfolio**, not for any single class. Hurst, Ooi & Pedersen's century-long study reports a net Sharpe of about 0.76 before fees. AQR itself suggests a forward-looking net Sharpe nearer 0.4. Trend had a banner year in 2022 (SG Trend about +27%), then went through a lean 2023-2025 that included a roughly -9% drawdown in early 2025. Reported 2026 YTD is about +16%, but that figure is provisional.

### Cited Findings
- Moskowitz, Ooi & Pedersen (2012, JFE 104(2):228-250) study 58 liquid equity-index, currency, commodity and bond futures. The signal is the past 12-month excess return. The effect persists for about a year and then partly reverses. 12-month TSMOM profits were positive "for every asset contract we examine." The diversified portfolio earns substantial abnormal returns, has little exposure to standard factors, and does best in extreme markets. Factor data run from Jan 1985 to Dec 2009. — [AQR TSMOM data page](https://www.aqr.com/insights/datasets/time-series-momentum-original-paper-data); [SSRN](https://papers.ssrn.com/abstract=2089463); [RePEc](https://econpapers.repec.org/RePEc:eee:jfinec:v:104:y:2012:i:2:p:228-250)
- Hurst, Ooi & Pedersen, "A Century of Evidence on Trend-Following Investing" (AQR, 2017; JPM), cover 67 markets across four asset classes (29 commodities, 11 equity indices, 15 bond markets, plus currencies), with a sample starting in 1880. They report positive returns and low correlation to traditional assets in every decade. Performance is strongest in extreme up or down equity years (the "smile"). One summary says trend did well in 8 of the 10 largest 60/40 drawdowns. — [AQR](https://www.aqr.com/insights/research/journal-article/a-century-of-evidence-on-trend-following-investing); [Alpha Architect summary](https://alphaarchitect.com/2018/02/time-series-momentum-aka-trend-following-the-historical-evidence/)
- Reported figures for 1880-2016: about 18.0% gross, 11.0% after transaction costs, and 7.3% after a simulated 2-and-20 fee, with a net Sharpe of about 0.76. **Secondary source (GitHub review); not checked against the paper's tables.** — [GitHub review of the paper](https://github.com/8W9aG/open-familyoffice/pull/655)
- Per-market average Sharpe is about 0.4, versus a combined portfolio net Sharpe of about 0.76. This is the core diversification result. — [Alpha Architect](https://alphaarchitect.com/2018/02/time-series-momentum-aka-trend-following-the-historical-evidence/)
- The authors expect future Sharpe ratios may be lower than history and use **0.4 net of fees and costs** as a conservative assumption. — [Hurst et al. PDF copy](https://static.twentyoverten.com/593e8a9e7299b471eaecf644/SkLoGL67M/A-Century-of-Evidence-on-Trend-Following-Investing.pdf) (via search summary)
- An independent replication finds trend following across two centuries of data in several asset classes. — [Lempérière et al., "Two centuries of trend following," arXiv 1404.3274](https://arxiv.org/pdf/1404.3274)
- SG Trend Index annual returns as listed by a fund database: 2022 about +27.35%, 2023 about -4.16%, 2024 about +2.64%, 2025 about +2.39%, 2026 YTD about +15.81%. Column dates are ambiguous, so treat 2026 as provisional. — [Fundmonitors](https://fundmonitors.com/performance_analysis.php?AccCode=&fundid=3775&isajax=1&usecache=true)
- In EUR terms, Curvo lists 2022 as the SG Trend Index's best year (+35.2%) and 2008 second (+27.9%). — [Curvo backtest](https://curvo.eu/backtest/en/market-index/sg-trend?currency=eur)
- Meketa (Dec 2025): the SG Trend Index has returned about 4.9% annualized since Jan 2000. — [Meketa trend-following paper](https://meketa.com/wp-content/uploads/2025/12/MEKETA_Trend-Following.pdf)
- 2025 path: the SG Trend Index was down about 9.3% YTD through April 2025, while the SG Short-Term Traders Index was down only about 0.9%. The SG CTA Index was down more than 8% by late May. Trend then recovered to finish slightly positive. The Barclay CTA Index was provisionally +3.16% for 2025 and its systematic sub-index +1.66%. BTOP50 was +2.81%. — [AlternativesWatch](https://www.alternativeswatch.com/2025/06/02/trend-following-hedge-funds-endure-more-pain-societe-generale-indices/); [TheFullFX](https://thefullfx.com/ctas-end-2025-on-a-positive-note/); [Top Traders Unplugged](https://www.toptradersunplugged.com/?p=20381)
- CTA return dispersion is large. Managers following "the same" trend style produced very different outcomes. — [CFM blog](https://www.cfm.com/steady-trends-the-reality-of-cta-return-dispersion/); [LPL "A Tale of Two CTAs"](https://www.lpl.com/research/blog/a-tale-of-two-ctas.html)
- Carry: the BIS describes August 2024 as a carry-trade unwind. A sharp yen rally forced leveraged FX carry positions to unwind, amplifying short bursts of extreme equity and FX volatility. The BIS judged the moves "large but not outsize compared with past carry trade crashes." — [BIS Bulletin 90](https://www.bis.org/publ/bisbull90.pdf); [BIS Quarterly Review Sept 2024](https://bis.org/publ/qtrpdf/r_qt2409a.htm)
- Brunnermeier, Nagel & Pedersen (2008), "Carry Trades and Currency Crashes": carry returns are negatively skewed, with sudden crashes when funding currencies such as the JPY appreciate. **[unverified, background knowledge; not surfaced by search]**

### Inferences
- No single asset class "owns" the trend premium. The robust finding is about diversification across many uncorrelated markets: per-market Sharpe of about 0.4 rises to about 0.7-0.8 at portfolio level.
- Long-run SG Trend returns (about 4.9%/yr since 2000) are modest and very lumpy: one big year (2022, 2008) followed by several flat or negative years. A retail bot copying trend should expect multi-year flat periods and 10-20% drawdowns.
- Pure FX carry is a "picking up nickels" strategy with crash risk (2008, 2015 CHF, 2024 JPY). That makes it a poor fit for a capital-preservation goal.

### Gaps
- Per-asset-class Sharpe ratios from Moskowitz et al. (2012) and Hurst et al. (2017) Tables 1-2 could not be retrieved because fetch was blocked.
- The official Société Générale 2025 and 2026 YTD index values were not verified.
- No primary source surfaced for the Brunnermeier-Nagel-Pedersen numbers.

## 2. Does a diversified multi-asset trend system beat single-market systems on Sharpe and drawdown?

### Takeaway
Yes, in both theory and simulation. The Sharpe ratio grows roughly with the square root of the number of uncorrelated markets, then plateaus around 50 markets (Graham). Correlations rise in crises, so the benefit shrinks when it is needed most. A retail account can realistically reach about 5-10 ETFs or micro futures, which captures part of the benefit but not institutional-level diversification.

### Cited Findings
- Graham Capital (2017) simulation: the Sharpe of an expanding trend portfolio rises as markets are added, up to about 50 markets, then plateaus. Correlations spike in stress periods. — [Graham Capital, Market Diversification](https://www.grahamcapital.com/blog/market-diversification)
- Theory: if markets are perfectly correlated, extra markets add nothing. If they are uncorrelated, expected Sharpe scales with sqrt(N). — [Graham Capital global macro paper](https://www.grahamcapital.com/wp-content/uploads/2023/07/Global-Macro-Market-Diversification-CTA-Performance_Graham-Research_August-2017.pdf)
- Example from CME/KeyQuant: adding a weakly correlated strategy cut portfolio drawdown from 18% to 9%. — [CME Group](https://cmegroup.com/education/files/unfortunately-my-cta-was-diversified.pdf)
- Clare et al. (York): multi-asset trend allocation produced higher Sharpe and lower drawdowns than buy-and-hold (abstract-level summary). — [York discussion paper 12/25](https://www.york.ac.uk/media/economics/documents/discussionpapers/2012/1225.pdf)
- A Swansea thesis finds trend's risk reduction holds over 1-10 year horizons, but the Sharpe advantage is less consistent. — [Swansea thesis](https://cronfa.swan.ac.uk/Record/cronfa59921/Download/59921__23930__db975bcf1e454c79a7d176a6c5631a5d.pdf)
- A Beyond Passive blog found that adding trend to a risk-premia core raised Sharpe and cut the worst drawdown from 17% to 13%, and that the benefit has weakened recently. — [Beyond Passive (blog, lower rigor)](https://beyondpassive.substack.com/p/what-trend-following-actually-adds)

### Inferences
- For a $1k-$20k account, the practical route to diversification is a handful of liquid ETFs (US equity, international equity, Treasuries, gold, commodities, possibly REITs) traded monthly. Micro futures are too lumpy in notional size for an account this small to hold 8+ markets at sane risk.
- A single-market bot, such as one FX pair or BTC only, gives up most of the documented diversification benefit. It is structurally riskier.

### Gaps
- No rigorous retail-scale (5-10 ETF) study with live post-cost numbers was found beyond the Faber and GEM literature below.

## 3. US equities/ETFs: simple systematic rules (Faber 10-month SMA, Antonacci dual momentum) and how they did after publication; retail costs

### Takeaway
Simple trend-filtered ETF rules have survived some out-of-sample testing, mainly by cutting drawdowns rather than raising returns. They are fragile to parameter choice and period. Faber's 2018 update and Concretum's 2006-2025 extension exist, but their exact numbers could not be retrieved here. Execution costs at commission-free or IBKR brokers are close to zero for monthly ETF rebalancing.

### Cited Findings
- Faber's "A Quantitative Approach to Tactical Asset Allocation" was revisited 10 years later in the Journal of Portfolio Management (2018). The update examines in-sample 1972-2005 plus about 11 years out of sample, across US and foreign stocks, bonds, REITs and commodities. — [Search summary of Faber update; Swedroe/ETF.com](https://www.etf.com/sections/index-investor-corner/swedroe-why-financial-trends-persist); [Quantpedia asset-class trend following](https://quantpedia.com/strategies/asset-class-trend-following)
- Concretum Group (2025) extended GTAA-style timing out of sample from Jan 2006 to Mar 2025 with no in-sample tuning, using a 200-day SMA monthly signal, automated via Python and IBKR. — [Concretum Substack](https://concretumgroup.substack.com/p/global-tactical-asset-allocation)
- Alpha Architect (2014): a simple TAA rule worked well in 2004-2013, but out of sample in 1927-1977 it "is not robust." Results were mixed in earlier periods. — [Alpha Architect](https://alphaarchitect.com/are-uber-simple-asset-allocation-systems-robust/)
- Antonacci's GEM (dual momentum): Resolve's 2019 analysis judged out-of-sample windows 1950-1973 and 2012-2018 "good." It also found the original 12-month lookback was a "lucky" in-sample choice, and out-of-sample results regressed to the median of specifications. — [Advisor Perspectives, "GEM: A Craftsman's Perspective"](https://files.advisorperspectives.com/articles/2019/05/06/global-equity-momentum-a-craftsmans-perspective)
- An academic replication (UCT dissertation) finds significant alpha for the core GEM rule, but variations show "a vast range in underperformance." — [UCT dissertation](https://open.uct.ac.za/server/api/core/bitstreams/edf34055-a6af-4ea5-b880-2151ea6aaa9a/content)
- Cost: IBKR equity commissions are on its stock commission page. US commission-free brokers charge $0 commission. Costs are then mainly the bid-ask spread on liquid ETFs (typically about 1 cent on SPY/IEF-class funds) plus small regulatory fees. — [IBKR stock commissions](https://www.interactivebrokers.com/en/pricing/commissions-stocks.php) (the spread figure is **[unverified, background knowledge]**)

### Inferences
- For capital preservation, the value of 10-month/200-day timing is drawdown truncation (avoiding most of 2008-type losses). Expect whipsaw costs in V-shaped recoveries (2020) and choppy years. Returns roughly match buy-and-hold with lower volatility, not "beat the market."
- Post-publication evidence warns against optimizing lookbacks. Use ensembles of lookbacks (e.g. 3/6/12 months) rather than one "best" parameter.

### Gaps
- Exact out-of-sample CAGR, max drawdown and Sharpe for Faber 2006-2017 and Concretum 2006-2025 could not be read because of the fetch block.
- GEM live performance for 2019-2026 (including the 2022 bond-stock joint decline) was not found.

## 4. Forex: retail FX bot profitability, carry crashes, spreads and swaps, regulator loss-rate disclosures (ESMA/FCA/ASIC)

### Takeaway
Retail FX/CFD is the worst-documented venue for retail outcomes. Regulators found 74-89% of EU retail CFD accounts lose money (ESMA 2018). Current broker disclosures cluster around 70-80% in the UK/EU. ASIC's January 2026 report found 68% of Australian retail CFD clients lost money in FY24 (A$458m net losses). FX also carries discrete gap and broker-failure tail risk (CHF 2015, JPY 2024). The FX trend premium exists only as part of a diversified futures portfolio. There is no rigorous evidence that retail FX bots are profitable.

### Cited Findings
- ESMA's product-intervention basis (2018): national authorities found 74-89% of retail CFD accounts typically lose money, with average losses per client of about €1,600 up to €29,000 depending on broker. — [CMS law summary of ESMA/FCA measures](https://cms.law/en/gbr/regulatory-news/esma-fca-measures-on-the-provision-of-contracts-for-differences-and-binary-options-to-retail-investors-in-the-eu); [ESMA decision (Consob copy)](https://www.consob.it/documents/1912911/1970971/esma35_43_1000.pdf/6dc9bc30-c528-09dc-9430-398c8df4c3af)
- A review of 49 EU/FCA brokers found an average of 71.1% of retail CFD/FX accounts losing money, ranging from 51% (eToro) to 82% (Plus500). Examples: 68% at CMC UK, 68% at IG UK, 71% at IG International. **These are aggregator figures that change quarterly.** — [BrokerRank retail loss rates](https://brokerrank.net/research/retail-loss-rates); [Hyperdash blog](https://hyperdash.com/blog/why-cfd-traders-lose-money-is-the-game-rigged)
- UK: Plus500's disclosed loss rate rose to about 76%, and Swissquote's exceeded 81%. The FCA requires these percentages to be displayed. — [Pound Sterling Live](https://www.poundsterlinglive.com/news/23132-even-at-major-uk-brokers-most-cfd-accounts-lost-money-report-finds)
- FCA: 76% of retail customers who bought CFDs on an advisory or discretionary basis lost money. In an earlier probe, 82% of spread-betting users lost money. — [FCA press release](https://www.fca.org.uk/news/press-releases/fca-warns-investors-cfds-risk-losing-out-protections); [IBTimes](https://www.ibtimes.co.uk/fca-crack-down-spread-betting-market-probe-finds-82-users-lose-money-1595081)
- ASIC REP 828 (published 20 Jan 2026): in FY2023-24, 68% of retail CFD clients lost money. 133,674 retail clients had net losses over A$458m, including A$73m in fees. 70% of wholesale clients lost A$738m. 72% of retail options-CFD traders lost money (another source says 85%). ASIC secured about A$40m in refunds after finding over half of the sector fell short of the rules. — [ASIC REP 828](https://download.asic.gov.au/media/tq0he35c/rep828-published-20-january-2026.pdf); [ASIC media release 26-004MR](https://www.asic.gov.au/about-asic/news-centre/find-a-media-release/2026-releases/26-004mr-asic-secures-nearly-40-million-in-refunds-to-investors-and-drives-change-after-cfd-sector-falls-short/); [Investment Executive](https://www.investmentexecutive.com/from-the-regulators/asic-review-flags-compliance-issues-in-cfd-sector/)
- ESMA data: CFDs account for about 35% of EU retail complex-product trades, and CFD market share has fallen to about 6.7% as crypto and equities grew. — [Finance Magnates (35%)](https://www.financemagnates.com/forex/regulation/cfds-account-for-35-of-eu-retail-complex-product-trades-esma-finds/); [Finance Magnates (6.7%)](https://www.financemagnates.com/forex/cfd-market-share-slumps-to-67-in-europe-overtaken-by-crypto-and-equities-esma/)
- Counterpoint: the percent of accounts losing ignores the size of losses and wins, and broker mix matters. — [Finance Magnates analysis](https://www.financemagnates.com/forex/brokers/analysis-esmas-loss-making-numbers-are-misleading/)
- SNB, 15 Jan 2015: the CHF jumped about 30% after the EUR/CHF floor was removed. Liquidity providers stopped pricing. FXCM clients ended up with about $225m of negative balances. Leucadia injected $300m. Alpari UK became insolvent and Global Brokers NZ closed. Negative balance protection then became near-universal. — [Finance Magnates](https://www.financemagnates.com/forex/brokers/fxcm-announces-massive-hit-due-chf-volatility/); [Swissinfo](https://www.swissinfo.ch/eng/fxcm-faces-losses-as-swiss-shock-leaves-alpari-uk-insolvent/41219974); [GlobeNewswire FXCM statement](https://www.globenewswire.com/news-release/2015/01/16/697841/33730/en/fxcm-comments-on-swiss-franc-movement.html)
- OANDA EUR/USD costs: spread-only pricing averages about 1.4-1.69 pips (BestBrokers; ForexBrokers, Aug 2025). Core pricing is about 0.1-0.4 pips plus about $5 per side per 100k. OANDA's own worked example for a 100k EUR/USD core trade gives a total of about $10.42. Overnight financing (swap) rates are published daily and vary by pair and direction. No EUR/USD swap figure was found. — [OANDA pricing](https://www.oanda.com/sg-en/trading/our-pricing); [OANDA help: core spreads + commission](https://help.oanda.com/ca/en/faqs/spreads-commission.htm); [ForexBrokers OANDA review](https://forexbrokers.com/reviews/oanda)
- Retail day trading outcomes, a general base rate that is not FX-specific: in Brazil (equity futures, 2013-2015), 97% of individuals who day-traded for 300+ days lost money (Chague, De-Losso & Giovannetti). In Taiwan (1992-2006), aggregate day-trader performance net of fees was negative every year, and only about 15-20% profited in a given year (Barber, Lee, Liu & Odean). — [SSRN "Day Trading for a Living?"](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3423101); [Odean, Haas](https://faculty.haas.berkeley.edu/odean/papers/day%20traders/Day%20Trading%20Skill%20110523.pdf)

### Inferences
- Retail spot FX via CFD has a structural cost and leverage disadvantage. Spreads plus swap accrue against the trader, the broker is often the counterparty, and leverage up to 30:1 (EU) or 50:1 (US) is offered. Loss rates of about 70% are the observed outcome, not bad luck.
- A low-frequency FX trend bot at 1:1-3:1 leverage is not ruled out, but there is no published evidence that such a retail bot persistently profits. Institutional FX trend returns are small and noisy as a stand-alone sleeve.
- Most retail "FX bots" (EAs) are high-frequency or grid/martingale designs, which are the opposite of capital preservation. **[inference; no rigorous study of EA marketplaces found]**

### Gaps
- No rigorous academic study of retail automated FX (MT4/MT5 EA) profitability was found.
- No EUR/USD daily swap rates for 2026 were found.
- The direct ESMA 2025/2026 aggregate loss figure was not found. The most recent ESMA-level figure remains the 2018 range of 74-89%.

## 5. Crypto vs others: volatility, 24/7 gap behavior, counterparty risk, and evidence for trend in crypto

### Takeaway
Crypto shows strong time-series momentum in several studies, mostly long-only and concentrated in bull markets, but results are highly sensitive to parameters and period. Its tail risks are the most severe of any class examined. The 10-11 Oct 2025 crash liquidated about $19B in 24 hours. Order books "appeared empty." A stablecoin (USDe) depegged to $0.65 on Binance. Exchange and counterparty risk adds to market risk.

### Cited Findings
- Han, Kang & Ryu (JFQA / AUT working paper): under realistic trading assumptions, evidence of crypto time-series momentum is strong and cross-sectional momentum is weak. The effect is concentrated in bull markets, and shorting falling markets generally loses money. — [AUT/ACFR PDF](https://acfr.aut.ac.nz/__data/assets/pdf_file/0009/918729/Time_Series_and_Cross_Sectional_Momentum_in_the_Cryptocurrency_Market_with_IA.pdf); [Cambridge/JFQA](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/S0022109024000747)
- Liu & Tsyvinski (NBER w24877): significant daily and weekly time-series momentum for BTC, ETH and XRP, with ETH weaker. — [NBER w24877](https://www.nber.org/system/files/working_papers/w24877/w24877.pdf)
- "A Decade of Evidence of Trend Following Investing in Cryptocurrencies" (arXiv 2009.12155): v1 concluded "no predictable and attractive Sharpe ratios" with 1-year training data, while a later version reports very high walk-forward returns. The versions conflict, which is itself a red flag for overfitting. — [arXiv v1](https://arxiv.org/pdf/2009.12155v1.pdf); [ar5iv](https://ar5iv.labs.arxiv.org/html/2009.12155)
- October 10-11, 2025: about $19.1-19.5B liquidated in 24 hours (CoinGlass), about $16.7B of it longs, roughly 9x any prior event. Most liquidations were on Hyperliquid, Bybit and Binance. BTC fell from about $122k to about $104-105k (-14%) at the worst point, with long-tail tokens hit far harder. Market makers withdrew and order books "appeared empty" (Kaiko). USDe fell to $0.65 on Binance. — [CoinGecko explainer](https://www.coingecko.com/learn/october-10-crypto-crash-explained); [Nasdaq](https://www.nasdaq.com/articles/crypto-just-had-flash-crash-heres-what-you-need-know); [Insights4VC](https://insights4vc.substack.com/p/inside-the-19b-flash-crash); [CryptoSlate](https://cryptoslate.com/weekend-crypto-black-friday-liquidation-cascade-what-actually-happened/)
- Annualized volatility of BTC is typically about 50-80%, versus about 15-20% for the S&P 500. FTX's 2022 collapse froze customer assets. **[unverified, background knowledge; not surfaced by search in this session]**

### Inferences
- Crypto trades 24/7, which means no weekend gap in the exchange price. However, gaps occur intra-session through liquidity vacuums, and stops can fill far away or fail when venues degrade (Oct 2025). Stop-loss reliability is therefore worse, not better, than for exchange-listed equities.
- A long/flat BTC/ETH trend filter on an unleveraged spot position (or a spot ETF in a brokerage account) avoids liquidation risk and most exchange counterparty risk. That is the only crypto structure consistent with capital preservation. Even so, expect 30-50% position drawdowns before a slow trend signal exits.
- Crypto can be a small satellite sleeve in a multi-asset trend portfolio, not the core.

### Gaps
- No authoritative bitcoin-only trend Sharpe benchmark was found. Results vary widely by study.
- Post-2024 performance of crypto trend rules after spot ETF approval was not found.

## 6. "Predictability" by rules/ML across asset classes (Gu, Kelly & Xiu; FX; crypto)

### Takeaway
No market is "predictable" in a simple sense. The best ML evidence (Gu, Kelly & Xiu 2020) shows monthly stock-level out-of-sample R² of well under 1%. This is economically meaningful only when diversified across thousands of stocks and traded cheaply, and replications often get less. The dominant signals ML finds are the familiar ones: momentum, liquidity, volatility. For a retail bot, the realistic "edge" is a slow, diversified, well-known risk premium (trend, equity premium), not a prediction engine.

### Cited Findings
- Gu, Kelly & Xiu, "Empirical Asset Pricing via Machine Learning" (RFS 2020; NBER w25398): trees and neural nets give the best out-of-sample prediction, attributed to nonlinear interactions. All methods agree on a small set of dominant predictors: variations of momentum, liquidity and volatility. — [NBER w25398](https://www.nber.org/papers/w25398); [SSRN](https://papers.ssrn.com/abstract=3159577)
- The paper's best monthly stock-level out-of-sample R² is about 0.4%. **[background-knowledge figure; search did not return the table value; verify against Table 1]**
- An independent replication (Erasmus thesis) could not reproduce the performance. Its best XGBoost R² was "a lot smaller" than Gu et al. — [Erasmus thesis](https://thesis.eur.nl/pub/59944/513098rh-thesis.pdf)
- In crypto, published trend Sharpes swing from "no attractive Sharpe" to extreme figures depending on version and specification (see section 5). This is a sign of low signal-to-noise and overfitting risk. — [arXiv 2009.12155v1](https://arxiv.org/pdf/2009.12155v1.pdf)
- Momentum partly reverses after about 12 months (Moskowitz et al.). Edges are horizon-specific and decay. — [AQR TSMOM data](https://www.aqr.com/insights/datasets/time-series-momentum-original-paper-data)

### Inferences
- Signal-to-noise is low everywhere. Monthly or weekly trend signals on diversified liquid assets are the most replicated "predictability," and they work as risk management (exiting long bear trends) more than as forecasting.
- Intraday ML or price-pattern bots on a single FX pair or coin face the lowest signal-to-noise and the highest cost per unit of edge.

### Gaps
- No rigorous comparative study ranking ML predictability across equities, FX and crypto on a common basis was found.

## 7. Trading costs, tail/gap and leverage risk, and Philippine stocks (PSE)

### Takeaway
For small accounts, US-listed ETFs at a low-cost broker are the cheapest and structurally safest. Micro futures are cheap per trade (about $0.45-0.60 per side at IBKR), but a single MES contract carries about $30k+ notional against about $2.8k overnight margin, which is roughly 1.5x-30x leverage on a $1k-$20k account. That leverage is too lumpy for capital preservation below about $20k. PSE costs are high for active trading: about 0.25% commission plus VAT, fees, and a 0.6% sales tax on sells, so roughly 1.2% round trip.

### Cited Findings
- IBKR micro futures: MES commission is $0.10-0.25 per contract (tiered) or $0.25 (fixed), plus about $0.353 CME exchange and regulatory fees per side. — [IBKR micro futures](https://www.interactivebrokers.com/en/trading/micro-futures-comparison.php); [IBKR CME fees](https://investors.interactivebrokers.com/en/accounts/fees/CME.php)
- MES margin: TradeZero lists about $2,862.88 initial/overnight and NinjaTrader about $2,756 overnight, with $50 day margin. These figures change over time. — [TradeZero MES specs](https://tradezero.com/en-us/support/questions/what-are-the-contract-specifications-for-the-micro-e-mini-s-and-p-500-mes-tradezero-america); [NinjaTrader MES margin](https://ninjatrader.com/margin-details/?symbol=MES)
- MES = $5 x S&P 500. At an index of about 6,000-7,000 that is about $30k-35k notional. **[contract multiplier: background knowledge; index level approximate]**
- PSE retail costs: online commission 0.25% (minimum ₱20) plus 12% VAT on commission, PSE fee 0.005% (12% VAT also applies since 4 Sep 2025), SCCP 0.01%, and 0.6% stock-transaction tax on sells. Broker-assisted commission is 0.5-0.75%; GCash offline is 1.5%. — [COL Financial charges](https://colfinancial.freshdesk.com/support/solutions/articles/6000073098/thumbs_up); [First Metro PSE fee](https://help.firstmetrosec.com.ph/hc/en-us/articles/900000252303-How-do-I-compute-for-the-PSE-transaction-fee); [GCash GStocks fees](https://help.gcash.com/hc/en-us/articles/17542731035289)
- FX CFD costs: see section 4 (OANDA spread 0.1-1.7 pips, plus about $10 per 100k round trip on core, plus daily swap).
- Weekend and announcement gap examples: CHF 2015 (+30% in minutes, stops unfilled), JPY carry unwind Aug 2024, crypto Oct 2025 (liquidity vacuum). — [Finance Magnates CHF](https://www.financemagnates.com/forex/brokers/fxcm-announces-massive-hit-due-chf-volatility/); [BIS](https://www.bis.org/publ/bisbull90.pdf); [CoinGecko](https://www.coingecko.com/learn/october-10-crypto-crash-explained)

### Inferences
- Cost ranking for a monthly-rebalanced bot, cheapest first: US ETFs (about $0 commission plus about 1-2 bp spread) < micro futures (cheap per trade, but roll costs and lumpy sizing) < FX CFDs (spread plus daily swap; cheap per trade but financing bleeds on long holds) < crypto spot (exchange fees typically 0.1-0.5% at retail tiers **[background knowledge]**) < PSE (about 1.2% round trip, plus thin liquidity outside the PSEi blue chips).
- PSE also lacks a short-selling mechanism, has thin liquidity, and has no exchange-traded futures for hedging, which rules out multi-asset trend inside the PSE. **[background knowledge; not verified this session]** A Philippine resident is better served by a PSEi index fund or ETF (e.g. FMETF) held long, plus offshore US ETFs for the systematic sleeve.
- Unleveraged ETFs held in a cash account cannot produce a margin call or negative balance. The worst case is an overnight gap on a stop order, bounded by the position size. No other asset class here offers that hard floor.

### Gaps
- PSE board-lot rules and their effect on minimum position sizing were not found.
- Crypto exchange fee schedules and current IBKR MES margin were not verified from primary pages.
- No study was found of PSE-specific trend or momentum premia after costs.

## 8. Concrete conclusion: best asset class(es) for a $1k-$20k capital-preserving systematic bot

### Takeaway
The best-supported choice is **a small diversified basket of liquid, unleveraged US-listed ETFs** covering US equity, international equity, intermediate and long Treasuries, gold, and broad commodities, with optional small BTC/ETH spot-ETF exposure. It should be traded monthly with a trend filter (10-month/200-day SMA or a blend of 3/6/12-month absolute momentum) at a commission-free or IBKR-type broker. Micro futures are the next step up, at roughly $25k+ for a multi-market portfolio. Leveraged FX/CFD bots, leveraged crypto, and active PSE trading are the worst fits for capital preservation.

### Cited Findings
- The diversified trend premium is the most persistent systematic edge across a century and 67 markets. Per-market Sharpe is about 0.4, rising to about 0.76 for the portfolio, with a conservative forward estimate of about 0.4 net. — [AQR Century](https://www.aqr.com/insights/research/journal-article/a-century-of-evidence-on-trend-following-investing); [Alpha Architect](https://alphaarchitect.com/2018/02/time-series-momentum-aka-trend-following-the-historical-evidence/)
- Simple ETF trend rules have mixed but generally drawdown-reducing out-of-sample records, and parameter luck matters. — [Alpha Architect](https://alphaarchitect.com/are-uber-simple-asset-allocation-systems-robust/); [Advisor Perspectives (GEM)](https://files.advisorperspectives.com/articles/2019/05/06/global-equity-momentum-a-craftsmans-perspective); [Concretum](https://concretumgroup.substack.com/p/global-tactical-asset-allocation)
- 68-80% of retail CFD/FX accounts lose money (ASIC FY24: 68%; UK/EU brokers about 51-82%; ESMA 2018: 74-89%). — [ASIC REP 828](https://download.asic.gov.au/media/tq0he35c/rep828-published-20-january-2026.pdf); [BrokerRank](https://brokerrank.net/research/retail-loss-rates); [CMS/ESMA](https://cms.law/en/gbr/regulatory-news/esma-fca-measures-on-the-provision-of-contracts-for-differences-and-binary-options-to-retail-investors-in-the-eu)
- Crypto tail event: $19B liquidated in a day in Oct 2025. — [CoinGecko](https://www.coingecko.com/learn/october-10-crypto-crash-explained)
- Professional trend benchmarks show multi-year flat stretches (SG Trend: 2023 -4%, 2024 +3%, 2025 +2%) and about 4.9%/yr since 2000. — [Fundmonitors](https://fundmonitors.com/performance_analysis.php?AccCode=&fundid=3775&isajax=1&usecache=true); [Meketa](https://meketa.com/wp-content/uploads/2025/12/MEKETA_Trend-Following.pdf)

### Inferences
Ranking for "slow, steady, capital-preserving" bot use, best first:
  1. **US-listed multi-asset ETFs, long/flat trend filter, no leverage.** Near-zero costs, no margin calls, exchange-regulated, and a diversified trend plus equity-risk-premium plus bond-premium mix. The main risk is whipsaw and multi-year underperformance versus buy-and-hold.
  2. **Micro futures (MES, MNQ, MGC, MCL, micro Treasuries, micro FX), diversified, low leverage.** Closest to the institutional evidence base and cheap per trade, but notional lumpiness means accounts under about $20k-25k cannot diversify at sane risk. It needs strict position sizing and roll handling. Weekend gaps are possible.
  3. **Crypto (BTC/ETH) spot long/flat trend filter as a small satellite, about 5-10% of capital.** Strong but unstable momentum evidence, with extreme volatility, liquidity-vacuum crashes, and exchange counterparty risk. Never leveraged perps for this goal.
  4. **Spot FX/FX CFDs.** The trend and carry premia exist institutionally, but retail CFD structure (spreads, swaps, broker counterparty, leverage) and 68-82% loss rates make it a poor fit. Only plausible as low-leverage, diversified, daily-bar trend with negative balance protection, and there is no rigorous evidence of retail success.
  5. **PSE stocks for an active bot.** About 1.2% round-trip cost, thin liquidity, and no shorting or futures. Best used for passive long-term holding of PSEi or blue chips, not automated trading.

Realistic expectations to state plainly: diversified trend has historically delivered roughly a 0.4-0.7 Sharpe after costs, with 10-20% drawdowns and possible multi-year flat periods. "Slow and steady" means low-single to high-single-digit annual returns with lower drawdowns than equities, not consistent monthly gains.

### Gaps
- No single rigorous study benchmarks the exact recommended retail ETF basket out of sample through 2026. A walk-forward backtest with realistic costs is recommended before deployment.
- Tax treatment (US 1256 contracts for futures, wash-sale rules, Philippine withholding on US dividends) was not researched and could change rankings for a Philippine resident.
- Broker access for Philippine residents (IBKR, US ETF eligibility under PRIIPs/KID-type restrictions) was not researched.
