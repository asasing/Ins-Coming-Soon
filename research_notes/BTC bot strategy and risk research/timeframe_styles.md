# Trading Timeframe Styles for a Retail Automated Crypto Bot (scalping vs intraday vs swing vs multi-day trend) — evidence as of Dec 2026

> Method note for the report writer: page fetching was blocked in this session (arxiv.org, drops.dagstuhl.de, man.com, ideas.repec.org, bloomberg.com were all unreachable). Every figure below comes from search-result excerpts of the cited pages (abstracts, press releases, summaries), not from full-text reads. Figures from abstracts and regulator press releases are reliable as headline numbers; table-level detail (per-frequency Sharpe, drawdowns) could not be verified and is listed under Gaps. All break-even arithmetic is my own calculation and sits under Inferences.

## 1. What do academic studies and regulator disclosures say about retail day-trader / leveraged-trader profitability?

### Takeaway
Across every large-sample dataset found (Taiwan equities, Brazil futures, EU/UK/France CFDs, on-chain perps), a large majority of retail short-horizon and leveraged traders lose money net of costs, and the share with persistent, predictable profit is around 1% or less. The one crypto-specific microstructure study (Hyperliquid, 2025 data) shows the same direction: manual retail-type traders lose, market makers gain.

### Cited Findings

**Brazil (equity-index futures day traders, 2013-2015 cohort; working paper 2019-2020 — older, not crypto)**
- Chague, De-Losso and Giovannetti studied all individuals who began day trading in the Brazilian equity futures market between 2013 and 2015. — [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3423101)
- 97% of individuals who persisted for more than 300 days lost money. The 97% applies to that persistent subset, not to all day traders. — [EconPapers / FGV EESP TD 525](https://econpapers.repec.org/RePEc:fgv:eesptd:525)
- Only 1.1% earned more than the Brazilian minimum wage and only 0.5% earned more than a bank teller's starting salary, "all with great risk." — [EconPapers](https://econpapers.repec.org/paper/spawpaper/2019wpecon47.htm)
- The authors find no evidence of learning by day trading. — [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3423101)
- Follow-up (Brazilian Review of Finance, 2025): the pandemic produced an abrupt rise in day trading in Brazil, to around 100,000 active participants per day. — [Brazilian Review of Finance](https://periodicos.fgv.br/rbfin/article/view/94291)

**Taiwan (equity day traders; Barber, Lee, Liu, Odean; published 2014 — older, not crypto)**
- Less than 1% of the day-trader population predictably and reliably earns positive abnormal returns net of fees. — [Journal of Financial Markets 2014, vol. 18](https://econpapers.repec.org/RePEc:eee:finmar:v:18:y:2014:i:c:p:1-24)
- The 500 top-ranked day traders go on to earn 61.3 bps/day before fees and 37.9 bps/day after fees; bottom-ranked traders earn -11.5 bps/day before fees and -28.9 bps/day after fees. Fees therefore take roughly 17-23 bps/day of the day's capital in that market. — [IDEAS/RePEc abstract](https://ideas.repec.org/a/eee/finmar/v18y2014icp1-24.html)
- Versions of the paper differ on the absolute count of skilled traders (500 top-ranked in the published abstract, about 1,000 per year in one draft, 4,000 in an earlier draft), but "less than 1%" is consistent across versions. — [Haas draft](https://faculty.haas.berkeley.edu/odean/papers/day%20traders/Day%20Trading%20Skill%20110523.pdf)
- The companion learning paper reports the vast majority of day traders are unprofitable, and unprofitable traders do not quit at a higher rate than profitable ones. — [Haas draft, "day trading and learning"](https://faculty.haas.berkeley.edu/odean/papers/day%20traders/day%20trading%20and%20learning%20110217.pdf)

**EU / UK / France leveraged CFD disclosures (2014-2018 data — older, not crypto-specific)**
- ESMA (March 2018): national regulators' analyses found 74-89% of retail accounts typically lose money on CFDs, with average losses per client of EUR 1,600 to EUR 29,000. — [ESMA press release](https://www.esma.europa.eu/node/84933)
- FCA: an analysis of a representative sample of CFD client accounts found 82% of clients lost money; a separate FCA figure is 76% of retail customers losing from July 2015 to June 2016. — [FCA press release](https://www.fca.org.uk/news/press-releases/fca-proposes-stricter-rules-contract-difference-products); [FCA CP16/40](https://www.fca.org.uk/publication/consultation/cp16-40.pdf)
- AMF France (2014 study): 89% of individuals trading CFDs and forex lost money. — [cited in FCA CP16/40](https://www.fca.org.uk/publication/consultation/cp16-40.pdf)
- BaFin study of German turbo certificates, 2019-2023: 74.2% of traders lost money, aggregate losses above EUR 3.4bn (different product, more recent). — reported via [Finance Magnates](https://www.financemagnates.com/forex/regulation/cfds-account-for-35-of-eu-retail-complex-product-trades-esma-finds/)
- Broker-reported forex CFD loss rates ranged 60-80% depending on broker (2020 compilation, blog). — [Wolf Street](https://wolfstreet.com/2020/07/28/60-80-of-retail-traders-lost-money-with-forex-cfds-which-are-illegal-in-the-us-but-not-in-the-eu-uk-australia-other-countries/)

**Crypto-specific**
- FCA banned sale of crypto derivatives and ETNs to retail from 6 January 2021 (PS20/10), calling retail consumers at "high risk of suffering losses"; it estimated the ban would save consumers about GBP 53m per year (revised down from up to GBP 234m at consultation). The published rationale is qualitative; no crypto-CFD loss-rate percentage was found. — [FCA press release](https://fca.org.uk/news/press-releases/fca-bans-sale-crypto-derivatives-retail-consumers); [LBC](https://www.lbc.co.uk/article/bcb34e6ab05044d4a607201cae00d8a2-DWyjSX_2/)
- The FCA has since been consulting on lifting the ban for crypto ETNs to retail. Current status not verified. — [FCA PS20/10 page](https://www.fca.org.uk/publications/policy-statements/ps20-10-prohibiting-sale-retail-clients-investment-products-reference-cryptoassets)
- "Who Loses and Why? Market Microstructure of Perpetual Futures" (Jia, Moallemi, Wang, Zeng; extended abstract accepted to AFT 2026), using Hyperliquid's on-chain order/trade record: on a trade-by-trade measure (each trade valued at the midprice two hours later, minus fees), front-end traders lose $1.11 billion, market makers gain $208 million, and algorithmic takers approximately break even. — [Dagstuhl LIPIcs AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.36)
- Same paper: immediacy (paying to cross the spread), forced exits and fees are the principal channels of wealth transfer; forced liquidations cost front-end traders about $344 million, of which auto-deleveraging returned $118 million; front-end traders account for 96.0% of liquidation volume among the three groups studied. — [Dagstuhl LIPIcs AFT 2026 PDF](https://drops.dagstuhl.de/storage/00lipics/lipics-vol395-aft2026/LIPIcs.AFT.2026.36/LIPIcs.AFT.2026.36.pdf)
- Industry data (Coinglass via Yahoo Finance, not peer-reviewed): more than $154 billion in forced liquidations recorded across perpetual futures markets by end of 2025. — [Yahoo Finance](https://finance.yahoo.com/news/3-crypto-futures-trading-mistakes-170000293.html)
- On Hyperliquid on 10 October 2025, auto-deleveraging closed $2.1 billion of positions in 12 minutes. — [arXiv 2512.01112](https://arxiv.org/abs/2512.01112)
- BIS Bulletin 69 (Feb 2023; data Aug 2015-Dec 2022): a majority of crypto app users in nearly all economies likely lost money on bitcoin; the underlying working paper estimates over 75% under the assumption each new user bought $100 in the download month and each month after; about 73% downloaded their app when BTC was above $20,000. This concerns buy-timing of spot investors, not day trading, and is a simulation from app downloads, not account data. — [BIS Bulletin 69](https://www.bis.org/publ/bisbull69.htm); [BIS Working Paper 1049](https://www.bis.org/publ/work1049.pdf)
- A "70% to 97% of day traders lose" figure circulates in crypto news pieces attributed to unnamed research; it could not be traced to a specific paper and should not be cited as an academic finding. — [CryptoBriefing](https://cryptobriefing.com/us-day-traders-crypto-perpetual-futures/)

### Inferences
- The non-crypto studies are old (2014-2020) and concern discretionary humans, but they come from markets with lower volatility and comparable or lower costs than retail crypto perps. Nothing found suggests crypto retail fares better; the Hyperliquid result suggests the same mechanism (paying for immediacy plus leverage-driven forced exits) operates there.
- In the Hyperliquid study "algorithmic takers approximately break even" is the closest available proxy for a retail API bot that crosses the spread: automation removes the worst losses but does not by itself create profit.
- The Barber et al. gross-vs-net gap shows that even the skilled 1% give up roughly 40% of gross daily return to fees (61.3 to 37.9 bps), and that the bottom group's loss is mostly cost-driven (-11.5 gross to -28.9 net).

### Gaps
- No peer-reviewed, account-level study of retail profitability on a centralized crypto perp venue (Binance/OKX/Bybit) was found. Exchanges do not publish loss-rate disclosures of the ESMA type.
- No study was found that splits retail crypto outcomes by holding period (scalp vs intraday vs swing) on the same account data. The comparison across styles therefore rests on cost arithmetic and strategy backtests, not on observed retail outcomes.
- The Hyperliquid paper's exact data window is uncertain: one excerpt says 27 March to 30 June 2025, while another mentions excluding the 10 October 2025 episode. The definition of "front-end trader" as retail and the sensitivity to the 2-hour mark-out horizon need a full-text check (drops.dagstuhl.de was unreachable).
- No CFTC quarterly retail-forex profitability series was located in search.
- No evidence was found on the share of retail users of automated bots (grid, DCA, copy trading) who are profitable.

## 2. How do transaction costs scale with trade frequency, and what gross edge per trade is needed to break even?

### Takeaway
At the default retail tier (about 0.02% maker / 0.05-0.055% taker on perps), a taker round trip costs about 0.10-0.11% before spread and slippage. That is a large fraction of a scalper's typical per-trade move and a small fraction of a multi-day swing move, so cost drag scales almost linearly with trade count while expected move size scales with holding period.

### Cited Findings
- Bybit VIP 0 perpetual/futures: 0.0550% taker, 0.0200% maker. — [Bybit help center](https://www.bybit.com/en/help-center/article/Trading-Fee-Structure)
- Binance USDT-margined futures regular tier: 0.020% maker, 0.050% taker; paying in BNB cuts futures fees by a further 10%. First VIP discount described as needing 5 BNB plus $5 million 30-day futures volume. — [crypto.news comparison, 2026](https://crypto.news/maker-and-taker-fees-compared-across-8-crypto-exchanges/)
- OKX regular-user USDT-settled contracts: 0.02% maker, 0.05% taker (OKX's own comparison page; treat cross-exchange claims on it as marketing). — [OKX Learn](https://www.okx.com/en-br/learn/crypto-futures-fees-compared)
- Bybit has advertised maker rebates of up to -0.0125% on futures and -0.0075% on spot for market-maker programme participants (rates change often). — [The Block](https://www.theblock.co/post/267317/a-need-for-speed-how-major-traders-and-venues-think-about-latency-in-todays-crypto-market)
- Perp funding defaults to a base interest rate of 0.01% per 8 hours when perp and spot are close; early-era bull markets saw BTC funding above 0.2% per 8 hours (over 200% annualised). — [BitMEX Q3 2025 derivatives report](https://blog.bitmex.com/2025q3-derivatives-report)
- Global average BTC perp funding hit a record 66% annualised in early January 2024. — [FXStreet](https://www.fxstreet.com/cryptocurrencies/news/bitcoin-bullish-bets-costlier-than-ever-as-funding-rates-hit-record-66-202401020718)
- 2026 point-in-time snapshots show BTC funding averaging roughly +3.2% to +5.5% annualised across tracked exchanges (aggregator site; dates not independently confirmed). — [DeFi Rate](https://defirate.com/perps/bitcoin/sources/)
- Retail execution through broker/app-style venues is far more expensive than exchange headline fees: a 2026 academic study (NYU Stern Microstructure Meeting programme paper) reports retail crypto execution costs of 253 to 835 basis points on the venues studied, and that displayed prices or itemised fees give an incomplete account of costs. — [Stern Microstructure Meeting 2026 paper](https://pages.stern.nyu.edu/~jhasbrou/SternMicroMtg/SternMicroMtg2026/Program%20Papers%20SMC%202026/9%20retail%20crypto%20trades.pdf)
- Frankfurt School study: spreads, often not disclosed separately, significantly affect actual retail crypto cost. — [Frankfurt School](https://www.frankfurt-school.de/en/knowledge/research/total-costs-in-crypto-trading)
- Blog-level claims (not peer reviewed): all-in cost per trade "often 0.3-0.5%" including spread, slippage and funding; a strategy trading 10 times a day at 0.2% per trade needs about 1,460% a year just to cover costs; with roughly 0.1% taker fees a strategy targeting 1% moves needs about a 56% win rate instead of 50%. — [botter.dev](https://botter-dev.pages.dev/articles/cost-of-trading); [TradingView post](https://my.tradingview.com/chart/BTCPERP/D3CuGUK2-Beating-the-rake-Know-your-trading-fees)
- Mroziewicz and Slepaczuk (arXiv 2602.10785, Feb 2026 preprint): an EMA-crossover BTC strategy at six intraday frequencies (1 to 60 minutes) with 0.1% per transaction assumed; cost sensitivity analysis put the break-even at around 0.4% per transaction. — [arXiv 2602.10785](https://arxiv.org/abs/2602.10785v1)
- Annals of Operations Research (2021) study of about 15,000 technical rules on daily crypto data: break-even transaction costs for the majority of rules are substantially higher than actual crypto market costs. — [Springer](https://link.springer.com/article/10.1007/s10479-019-03357-1)

### Inferences
(All figures below are my arithmetic from the cited fee schedules. Slippage/spread of about 0.01-0.02% per round trip on BTC perps at $1k-$50k size is an assumption, not a sourced figure.)

- Round-trip fee cost: taker/taker 0.10% (Binance/OKX) or 0.11% (Bybit); maker/taker 0.07%; maker/maker 0.04%. At the upper end of the brief's range (0.10% per side, typical of spot at default tiers) a round trip is 0.20%.
- Annual cost drag on traded notional by style, at 0.10% per round trip plus about 0.01% slippage (0.11%):

| Style | Assumed round trips | Annual cost on notional |
|---|---|---|
| Scalping | 10 per day (3,650/yr) | about 400% |
| Intraday | 1 per day (365/yr) | about 40% |
| 4H swing | 2 per week (about 100/yr) | about 11% |
| Daily trend / position | 10-20 per year | about 1-2% |

- Cost as a share of the target move: a scalp aiming for a 0.2% move loses about half of the gross move to a 0.10% taker round trip; an intraday trade aiming for 1% loses about 10%; a 4H/daily swing aiming for 3-5% loses about 2-3%.
- Break-even win rate with a symmetric target and stop (target = stop = X, round-trip cost c): win rate = (X + c) / 2X. At c = 0.10%: X = 0.2% needs 75%; X = 0.5% needs 60%; X = 1% needs 55%; X = 3% needs 51.7%. With maker/maker at c = 0.04% and X = 0.2% it is still 60%, and maker entries carry adverse selection (see Q3).
- Funding is the cost that grows with holding period instead of trade count. At the 0.01%/8h base rate a continuously held long perp pays about 10.95% a year on notional; a trend system long only part of the time pays a fraction of that, and a short position usually receives it. A scalper flat at funding timestamps pays none. Funding is regime dependent: the 66% annualised peak in January 2024 versus low single digits in 2026 snapshots. Spot positions pay no funding, which favours spot for long-only daily trend systems.
- Leverage multiplies all of these on account equity: 5x leverage with 10 round trips a day is about 5.5% of equity per day in fees.
- The 0.4% per-transaction break-even reported for the intraday EMA strategy implies real but thin headroom over a 0.1% assumed cost; it does not show that 1-minute signals are as robust as 60-minute ones (per-frequency detail unverified).

### Gaps
- No sourced figure for typical BTC perp spread and slippage at $1k-$50k order size on Binance/OKX/Bybit was found; the 0.01-0.02% used above is an assumption.
- No sourced long-run (2020-2026) average BTC funding rate was found, only base-rate, peak and point-in-time figures.
- Official Binance and OKX fee pages were not reached; their figures come from a third-party comparison and OKX's marketing page. Fee schedules change, so verify before use.
- No Robot Wealth or QuantPedia article on crypto cost break-evens surfaced in search.

## 3. Who actually profits from scalping/HFT in crypto, and what structural disadvantages does a retail bot have?

### Takeaway
The only quantified evidence found shows market makers as the net winners at short horizons and manual retail takers as the net payers. Retail bots face worse fees (no rebates), worse latency and queue position, and an adverse-selection problem when they try to be makers.

### Cited Findings
- On Hyperliquid, market makers gain $208 million while front-end traders lose $1.11 billion and algorithmic takers roughly break even, on a 2-hour mark-out net of fees. — [Dagstuhl LIPIcs AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.36)
- "The Market Maker's Dilemma" (arXiv 2502.18625): maker fill likelihood is negatively correlated with post-fill returns, meaning the orders most likely to fill tend to be the ones that lose money afterwards. — [arXiv 2502.18625](https://arxiv.org/html/2502.18625v2)
- Queue position matters on price-time priority books; small improvements in timestamp and cancel latency can materially change realised P&L (practitioner guide, not peer reviewed). — [CryptoSlate market-maker checklist](https://cryptoslate.com/guides/the-market-makers-exchange-checklist-liquidity-latency-and-risk-controls/)
- Exchanges run market-maker programmes with tiered maker rebates based on 30-day volume and offer low-latency access from infrastructure co-located with the matching engine (example: WhiteBIT on AWS). — [WhiteBIT docs](https://docs.whitebit.com/guides/market-maker-overview)
- Colocation offers less of a latency-arbitrage edge in crypto than in equities because exchanges are geographically dispersed (2019 analysis — older). — [The Block, 2019](https://www.theblock.co/news/ecosystems/2019-08-08-high-frequency-crypto-traders-could-get-the-same-perks-as-equity-traders-but-without-the-drawbacks-34222)
- Major traders and venues describe latency as a live competitive dimension in crypto markets. — [The Block](https://www.theblock.co/post/267317/a-need-for-speed-how-major-traders-and-venues-think-about-latency-in-todays-crypto-market)
- First fee discount on Binance futures needs about $5 million 30-day volume plus 5 BNB; Bybit's first VIP tier is described as needing $100,000 in assets. — [crypto.news](https://crypto.news/maker-and-taker-fees-compared-across-8-crypto-exchanges/)
- Market-neutral crypto hedge funds gained 14.11% in 2025 while directional funds lost 10.1% (hedge-fund index data reported in trade press). — [The Block, "The Funding"](https://www.theblock.co/post/403128/the-funding-how-crypto-hedge-funds-are-navigating-weak-markets)

### Inferences
- Fee asymmetry alone is decisive at scalping frequency: a programme market maker earning up to -0.0125% per side versus a retail taker paying 0.05-0.055% is a gap of about 0.065% per side, or roughly 0.13% per round trip, which is the size of a typical scalp target.
- A $1k-$50k account cannot reach volume tiers ($5 million a month would require turning a $50k account over 100 times), so the retail fee tier is effectively fixed.
- A retail bot posting passive orders sits behind faster participants in the queue and is filled mainly when price is about to move through its level; the negative fill/post-fill-return correlation means the apparent 0.04% maker round trip understates true cost.
- The 2019 point that crypto colocation matters less than in equities is dated; by 2025-2026 exchanges were selling co-located access, so the latency gap has likely widened, though no measurement was found.

### Gaps
- No public data on the latency distribution of retail API users versus co-located firms on Binance/OKX/Bybit, and no profitability breakdown of HFT firms on centralised venues.
- Most sources on latency, rebates and queue position are exchange documentation or practitioner commentary, not peer-reviewed measurement.
- No evidence was found of retail-scale bots earning persistent scalping or market-making profits on BTC majors; absence of evidence is not proof, but no credible counterexample surfaced.

## 4. Is there evidence that lower-frequency systematic styles (4H/daily trend, swing) are more robust for retail than high-frequency ones? Any counter-evidence?

### Takeaway
Net-of-cost evidence for daily-signal crypto trend following is the strongest available for any style (peer-reviewed factor work plus practitioner backtests with explicit fees), but it is backtest evidence, heavily dependent on the 2015-2024 bull regime, and 2025 was a poor live year for crypto trend strategies. No study was found that directly compares retail outcomes across timeframes.

### Cited Findings

**Supporting lower frequency**
- Zarattini, Pagani and Barbon, "Catching Crypto Trends" (Swiss Finance Institute Research Paper 25-80, April 2025; working paper by a practitioner firm): an ensemble of Donchian-channel trend models on daily data, applied to BTC and then to a survivorship-bias-free universe since 2015; the top-20 rotational portfolio achieved net-of-fees Sharpe above 1.5 and annualised alpha of 10.8% versus Bitcoin. — [Concretum](https://concretumgroup.com/catching-crypto-trends-a-tactical-approach-for-bitcoin-and-altcoins/); [author page](https://abarbon.com/papers/catching-crypto-trends)
- Secondary summary of the same paper: long-only ensemble on up to 20 liquid coins, daily breakout signals, 25% volatility target, earned 18% net CAGR and 11% annualised net alpha over BTC buy-and-hold, January 2015 to mid-March 2025; cost assumption appears to be 0.10% (snippet truncated). — [CXO Advisory](https://www.cxoadvisory.com/technical-trading/crypto-asset-trend-following-strategies/)
- Journal of Financial and Quantitative Analysis (peer reviewed): a cryptocurrency trend factor survives transaction costs, with abnormal returns significant over holding periods up to 4 weeks (cross-sectional factor, not a BTC-only system). — [Cambridge / JFQA](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/S0022109024000747)
- Grayscale research note (Aug 2023, practitioner, daily signals): a simple BTC/cash trend strategy produced 126% annualised return and Sharpe 1.9 over 2012-2023. — [Grayscale Research](https://research.grayscale.com/reports/the-trend-is-your-friend-managing-bitcoins-volatility-with-momentum-signals)
- Man AHL: risk-adjusted returns of a momentum strategy in crypto, "regardless of the speed," have historically beaten buy-and-hold; risk-adjusted returns of a crypto trend portfolio peak at around 10-15 coins. — [Bloomberg, Apr 2024](https://www.bloomberg.com/news/articles/2024-04-03/quant-momentum-trade-is-hot-again-in-crypto-amid-sharp-reversal); [Man Group, "In Crypto We Trend"](https://www.man.com/insights/in-crypto-we-trend)
- Monash Centre for Financial Studies (2023): trend-following strategies broadly outperformed a constant BTC/ETH position, with shorter lookback periods more profitable than longer ones. — [Monash](https://www.monash.edu/business/mcfs/our-research/all-projects/investment-strategy/trend-following-strategies-for-crypto-investors)
- Detzel et al. (2018), as summarised in later work: 5- to 100-day moving-average rules had predictive power for Bitcoin both in- and out-of-sample (older). — [Springer, Annals of Operations Research](https://link.springer.com/article/10.1007/s10479-019-03357-1)

**Counter-evidence and cautions**
- Bloomberg (Feb 2026): choppy crypto markets punished trend-following funds in 2025, with violent swings erasing months of positioning; the early-2026 selloff offered a reprieve. — [Bloomberg](https://www.bloomberg.com/news/articles/2026-02-27/crypto-trend-following-trade-finds-relief-after-sharp-selloff)
- Directional crypto hedge funds lost 10.1% in 2025 and were down 5.4% into 2026 at the time of reporting, versus +14.11% and +2.15% for market-neutral. Other reports give different 2025 figures for directional funds (about -2.5% through November per Hedgeweek, and -23% in a less authoritative source), so the exact number is unresolved. — [The Block](https://www.theblock.co/post/403128/the-funding-how-crypto-hedge-funds-are-navigating-weak-markets); [InvestmentNews/Bloomberg](https://www.investmentnews.com/alternatives/crypto-chaos-jolts-hedge-funds-in-worst-year-since-2022-crash/263643)
- A Bitcoin trend ETF (BITC, rotating BTC/Treasuries) was among the worst-performing ETFs of 2025 in a year when BTC itself fell only about 6.5%. — [ETF.com](https://www.etf.com/sections/features/20-worst-performing-etfs-2025)
- Annals of Operations Research (2021): across about 15,000 daily technical rules, no predictability for Bitcoin in the out-of-sample period, although predictability remained in other cryptocurrencies. — [Springer](https://link.springer.com/article/10.1007/s10479-019-03357-1)
- Glasgow PhD thesis: most rules beat buy-and-hold, but the profitability may reflect data-snooping bias. — [Glasgow thesis](https://theses.gla.ac.uk/82986/1/2021WeiMingzhePhD.pdf)
- Rozario et al., "A Decade of Evidence of Trend Following Investing in Cryptocurrencies" (2020): 255% walk-forward annualised return, but with negligible fees, spread, slippage and impact assumed — not a net-of-cost result. — [arXiv 2009.12155](https://arxiv.org/pdf/2009.12155v1.pdf)
- Counter-evidence favouring higher frequency: an Erasmus University student thesis testing 3,312 rules on 5-minute BTC/USD data (2013-2017) found numerous significantly profitable strategies after data-snooping adjustment and transaction costs (unreviewed, old sample, out-of-sample treatment unknown). — [Erasmus thesis](https://thesis.eur.nl/pub/41546/Bakker.pdf)
- Intraday counterpoint: Mroziewicz and Slepaczuk (2026 preprint) find an intraday EMA-crossover BTC strategy (1-60 minute bars, 0.1% cost) performed similarly to buy-and-hold with lower drawdown and higher information ratio; results were highly dependent on walk-forward window size; combining it with buy-and-hold cut drawdown by 50%. — [arXiv 2602.10785](https://arxiv.org/abs/2602.10785v1)
- Concretum has published on seasonality in Bitcoin intraday trend trading (content not retrieved). — [Concretum](https://concretumgroup.com/seasonality-in-bitcoin-intraday-trend-trading/)

### Inferences
- The case for lower frequency rests on three legs of differing strength: (a) cost arithmetic (strong, mechanical); (b) the absence of any structural handicap at daily horizons, where latency and queue position are irrelevant (strong); (c) backtested net-of-cost trend returns (moderate, regime-dependent, mostly long-biased in a rising asset).
- Much of the reported trend "edge" in crypto is drawdown reduction relative to buy-and-hold, not higher raw return. Several sources frame the benefit that way (Man AHL risk-adjusted, Mroziewicz/Slepaczuk similar return with lower drawdown).
- The 2025 experience shows the main failure mode of trend following: whipsaw in range-bound, V-shaped markets. A retail bot on 4H/daily trend should expect multi-month losing stretches.
- The Annals result (no BTC out-of-sample predictability from daily rules) versus Detzel and the Concretum/Grayscale results is a real conflict. BTC is the most efficient crypto asset; the multi-coin results may not transfer to a BTC-only bot.
- The intraday evidence is not uniformly negative: the 2026 preprint survives a 0.1% cost. But its parameter sensitivity is a robustness warning, and bar frequencies of 15-60 minutes are closer to "intraday/swing" than to scalping.

### Gaps
- No head-to-head study of the same signal family at 1m/5m/1h/4h/1d on BTC with realistic retail costs was verified at table level; per-frequency results of arXiv 2602.10785 could not be read.
- No live, audited track record of a retail-scale 4H/daily BTC trend bot was found. All positive evidence is backtest or institutional.
- No AQR crypto-specific trend research surfaced. Man Group's article could only be read via search excerpts, so its Sharpe figures and cost assumptions are unverified.
- Sharpe and drawdown for the BTC-only leg of "Catching Crypto Trends" were not retrieved.
- No crypto trend-following index return for 2025 or 2026 was found.

## 5. Typical realistic return / drawdown / Sharpe ranges by style in crypto, net of costs

### Takeaway
Credible net-of-cost numbers exist only for daily-signal trend following (backtest Sharpe roughly 1.5-1.9 over 2012-2025 samples, with a weak 2025 live year). For retail scalping and retail intraday trading in crypto no credible positive net performance figures were found; the population evidence points to negative expected returns.

### Cited Findings
- Daily trend, multi-coin, net of fees: Sharpe above 1.5, 10.8% annualised alpha over BTC, 18% net CAGR at a 25% volatility target, 2015 to March 2025 (backtest). — [Concretum](https://concretumgroup.com/catching-crypto-trends-a-tactical-approach-for-bitcoin-and-altcoins/); [CXO Advisory](https://www.cxoadvisory.com/technical-trading/crypto-asset-trend-following-strategies/)
- Daily trend, BTC/cash: 126% annualised, Sharpe 1.9, 2012-2023 (practitioner backtest; includes the very early high-return years). — [Grayscale Research](https://research.grayscale.com/reports/the-trend-is-your-friend-managing-bitcoins-volatility-with-momentum-signals)
- 6-hour-bar multi-asset trend ("AdaptiveTrend", 150+ pairs, 2022-2024 out-of-sample backtest): Sharpe 2.41 (unreviewed 2026 preprint; treat with caution). — [arXiv 2602.11708](https://arxiv.org/html/2602.11708v1)
- Intraday EMA crossover on BTC (1-60 minute bars, 0.1% cost): return similar to buy-and-hold, lower drawdown, higher information ratio; a blend with buy-and-hold halved drawdown. — [arXiv 2602.10785](https://arxiv.org/abs/2602.10785v1)
- Live institutional proxies for 2025: directional crypto funds -10.1%, market-neutral +14.11%. — [The Block](https://www.theblock.co/post/403128/the-funding-how-crypto-hedge-funds-are-navigating-weak-markets)
- Short-horizon retail outcomes: front-end perp traders net -$1.11 billion against market makers +$208 million on Hyperliquid. — [Dagstuhl LIPIcs AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.36)
- Skilled day traders in the best-documented sample (Taiwan equities, old) net 37.9 bps/day after fees for the top 500, while fewer than 1% are predictably profitable. — [Journal of Financial Markets 2014](https://econpapers.repec.org/RePEc:eee:finmar:v:18:y:2014:i:c:p:1-24)

### Inferences
- Summary comparison (synthesis of the cited evidence plus the cost arithmetic in section 2; ranges are judgement, not measured):

| Style | Fee drag at retail tier | Who wins | Net evidence for retail |
|---|---|---|---|
| Scalping (seconds-minutes) | Roughly 100%+ of notional per year; costs about half of a typical target move | Rebate-earning, co-located market makers | None positive found; structurally negative for takers |
| Intraday (minutes-hours, flat daily) | Roughly 20-40% of notional per year | A sub-1% skilled minority in analogous markets | Population loss rates of 74-97% in analogues; one preprint shows buy-and-hold-like returns with lower drawdown |
| Swing (4H, days) | Roughly 5-15% of notional per year plus funding | No structural winner; signal quality decides | Little direct research at 4H; 6H preprint Sharpe 2.41 unreviewed |
| Daily trend / position (days-weeks) | Roughly 1-2% per year plus funding (zero funding on spot) | Systematic trend followers in trending regimes | Best supported: backtest Sharpe about 1.5-1.9 net; poor in 2025 |

- Backtested Sharpe figures should be haircut for live trading. The 2012-2023 samples include extraordinary early BTC returns that will not repeat; a forward expectation well below the backtested Sharpe is prudent, and the 2025 results show negative years occur.
- Lower-frequency trend drawdowns are still large in absolute terms because the underlying is volatile; the documented benefit is roughly halving buy-and-hold drawdown, not eliminating it.

### Gaps
- No verified maximum-drawdown figures for any of the trend studies were retrieved.
- No credible, independently audited net return/Sharpe range exists for retail crypto scalping or grid bots; vendor claims were deliberately excluded.
- No 4H-specific BTC study with net-of-cost Sharpe was found; 4H falls between the 1-60 minute and daily studies and must be interpolated.
- Hosts that must be allowed in the session network settings to verify full texts: arxiv.org, drops.dagstuhl.de, www.man.com, ideas.repec.org, www.bloomberg.com.
