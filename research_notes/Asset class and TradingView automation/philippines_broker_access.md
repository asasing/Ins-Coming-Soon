# Philippines-Resident Broker/Exchange Access for Automated (API / TradingView) Trading — as of 2026-12-04

**Method note (read first):** In this session, direct page fetches were blocked by the network (newswav.com, mb.com.ph and alpaca.markets all failed DNS resolution). **Every finding below comes from web-search result summaries, not from full-page reads.** Treat figures as "search-summary only" and verify on the primary page. Where a fact is from 2025 or earlier, the date is flagged. This is not legal or tax advice. Confirm regulatory points with SEC PH / BSP and tax points with the BIR or a Philippine CPA/tax lawyer.

**Big-picture regulatory context (2025-2026):** The Philippine SEC has been escalating enforcement against foreign platforms that solicit Filipinos without a PH license. This now covers crypto exchanges (Aug 2025), FX/CFD brokers (XM CDO Dec 2025; Exness/HFM Jan 2026) and even Interactive Brokers (Jan 2026 advisory, ISP blocking reported Dec 2025). The SEC's position is that the *platforms* are unlicensed. None of the sources found say an individual Filipino commits an offence by holding an account. Even so, the SEC warns that funds sent abroad to unlicensed entities may not be recoverable, and that local promoters and influencers face criminal liability. This is the central "grey area" for every offshore venue below.

---

## 1. US stocks/ETFs and futures (IBKR, Alpaca, Tastytrade, Saxo, moomoo/Webull/eToro)

### Takeaway
No major US-market broker is licensed by the Philippine SEC. IBKR, the default choice for API and futures automation, was named in an SEC PH advisory in January 2026, and ISP-level blocking of its platform was reported from December 2025. Sources disagree on whether IBKR still onboards new PH residents, so it is usable but legally grey and practically fragile. Webull does not serve PH. Moomoo's PH availability is unconfirmed. Alpaca's eligibility for individual PH accounts is unconfirmed, though Alpaca does operate in PH B2B via GoTyme. Saxo is reported as available.

### Cited Findings
**Interactive Brokers (IBKR)**
- SEC PH issued an advisory against IBKR. It says IBKR lacks a license to operate as a broker, dealer or exchange in the PH, and that IBKR promoted its services to Filipinos via social media and its mobile app, letting local users open accounts, deposit and trade derivatives. Date reported variously as 19 Jan 2026 (most sources), 22 Jan 2026 or 26 Jan 2026 — [BitPinas](https://bitpinas.com/regulation/sec-advisory-ibkr/); [law.asia](https://law.asia/sec-local-capital-market-investment/); [Chambers](https://chambers.com/articles/sec-you-ll-be-safe-here); [InsuranceNewsNet](https://insurancenewsnet.com/oarticle/interactive-brokers-faces-sec-scrutiny-yet-gains-institutional-support-and-strong-trading-momentum) (search summary only; exact SEC text and date not verified on sec.gov.ph)
- The advisory reportedly warns that anyone promoting IBKR locally (influencers, endorsers) may face criminal liability — [BitPinas](https://bitpinas.com/regulation/sec-advisory-ibkr/) (search summary)
- PLDT confirmed it restricted access to IBKR following NTC and SEC directives (reported around Dec 2025). The NTC's primary statement did not explicitly name IBKR, and BitPinas noted that no official SEC/NTC web advisory specifically "banning" IBKR existed at that point — [BitPinas: NTC orders blocking of 50 platforms; clarifies amid IBKR issue](https://bitpinas.com/regulation/ntc-bsp-block/); [BitPinas: Filipino investors report IBKR blocked](https://bitpinas.com/fintech/ibkr-block-ph/) (search summary)
- IBKR suspended stablecoin deposits for clients residing in the Philippines, and such deposits "will not be credited" — [BitPinas](https://bitpinas.com/feature/ibkr-stablecoin/) (search summary; date not confirmed)
- Conflicting third-party reviews on onboarding: BrokerChooser (Apr/May 2026 localized pages) says IBKR does *not* accept Philippine clients — [BrokerChooser](https://brokerchooser.com/es/broker-reviews/interactive-brokers-review/interactive-brokers-philippines). Investing in the Web says IBKR accepts PH residents through overseas entities (US SEC/FINRA, UK FCA), with no PH investor protection — [investingintheweb](https://investingintheweb.com/?p=41479); Forexbrokers.com lists IBKR as accepting PH residents — [forexbrokers.com](https://forexbrokers.com/guides/philippines)
- A blog claim that the app or a VPN still works despite DNS blocks was reported but is unverified and anecdotal — [search summary of BitPinas/blog coverage](https://bitpinas.com/fintech/ibkr-block-ph/)

**Alpaca**
- Alpaca's Broker API "Funding Wallets" country list includes the Philippines. That is a B2B, international-wire product — [Alpaca support](https://alpaca.markets/support/funding-wallets-for-broker-api-2) (search summary)
- GoTyme Bank (PH) launched crypto trading for Philippine customers powered by Alpaca's Broker API (Dec 2025) — [Alpaca blog](https://alpaca.markets/blog/gotyme-bank-launches-crypto-trading-in-the-philippines-in-partnership-with-alpaca/); [BusinessWire](https://www.businesswire.com/news/home/20251207383870/en/GoTyme-Bank-Launches-Crypto-Trading-in-the-Philippines-in-Partnership-with-Alpaca)
- Alpaca international individual accounts: an older invite-only beta offered live trading to non-US residents funded by international wire only. Country eligibility varies; for example, Indonesia was unsupported per a forum post — [Alpaca blog (dated)](https://alpaca.markets/blog/non-us-live-trading-beta); [Alpaca forum](https://forum.alpaca.markets/t/country-of-tax-residence-indonesia/11836)
- Alpaca local-currency transfer (CurrencyCloud) fee: 1.5% (max $40). The international wire alternative is noted; PH was not visible in the snippet's country list — [Alpaca support](https://alpaca.markets/support/currencycloud-transfer-questions) (search summary)
- Alpaca has a TradingView trading integration — [Alpaca blog](https://alpaca.markets/blog/tradingview-api-integration)

**Webull / moomoo / Saxo / Tastytrade / eToro**
- Webull is not available to Filipinos. Its clearing firm Apex stopped supporting PH accounts in Aug 2021, there is no announced return, and KYC defeats VPN use — [BrokerChooser](https://brokerchooser.com/broker-reviews/webull-review/webull-philippines); [investingintheweb](https://investingintheweb.com/investment-apps/webull-philippines/)
- Moomoo's official 2026 markets list names US, Canada, Singapore, Australia, Japan, Malaysia and NZ. The Philippines is not named — [moomoo](https://www.moomoo.com/us/learn/moomoo-available-countries)
- Saxo is described as operating for PH clients and removed its Classic-tier minimum deposit in 2024 — [investingintheweb](https://investingintheweb.com/top-platforms/best-stock-trading-apps-in-the-philippines) (search summary)
- eToro (with XM) was the subject of an SEC PH advisory for unlicensed investment operations — [BitPinas](https://bitpinas.com/regulation/sec-etoro-xm/); [FX News Group](https://fxnewsgroup.com/forex-news/regulatory/philippines-sec-issues-warnings-against-cfds-brokers-etoro-and-xm/)
- Tastytrade: no search results addressed PH availability.

### Inferences
- For a capital-preserving US-equity/futures bot, IBKR remains the most capable venue technically (see Gaps for the unverified feature list). For a PH resident in late 2026, however, it carries live regulatory and access risk: ISP blocking (which also affects API and TWS connectivity unless the bot is hosted on an overseas VPS), possible future onboarding refusal or account restrictions, and no PH investor protection. The enforcement targets IBKR's solicitation, not individual clients, but this should be confirmed with SEC PH.
- Hosting the bot on a non-PH cloud server would likely sidestep ISP-level DNS blocks. This is an inference only: it does not change the regulatory status, and the user should weigh whether it is consistent with the SEC's intent.
- For US equities/futures via TradingView, Alpaca (equities) and TradeStation (equities/futures) are the common TradingView-integrated brokers. Individual PH eligibility for both is unconfirmed.

### Gaps
- Not verified this session (based on background knowledge; must be checked on IBKR's site): which IBKR entity onboards PH residents (historically IB LLC; IB Singapore is possible), IBKR's TWS/IB Gateway, Client Portal Web API and FIX availability, the IBKR TradingView integration, the $0 minimum, US stock commissions (~$0.0035/share Pro tiered, $0.005 fixed, $1 min), micro futures (MES/MNQ) at ~$0.25-0.85/contract plus exchange fees, and the PH-relevant funding currency.
- Whether IBKR closed or restricted *existing* PH accounts after Jan 2026: nothing found.
- Alpaca individual account eligibility for PH residents in 2026: the country page could not be fetched (alpaca.markets blocked).
- Tastytrade and Saxo API/TradingView specifics for PH clients: not found.
- TradeStation PH availability: not searched.

---

## 2. Philippine stocks (PSE) — API / TradingView / algo rules

### Takeaway
No evidence was found of any PSE broker (COL, BDO Securities, First Metro, Philstocks, AAA Equities, etc.) offering a public retail trading API or TradingView order-routing integration. COL only adopted TradingView *charting* (Oct 2023). Automated PSE trading by a retail individual is therefore practically unavailable through official channels.

### Cited Findings
- COL Financial switched its in-platform charting tool to TradingView effective 1 Oct 2023. This is charting only, not broker execution — [COL Financial support](https://colfinancial.freshdesk.com/support/solutions/articles/6000268712-announcement-new-charting-tool-tradingview-to-start-on-october-1-2023)
- The search found no evidence of a COL public trading API or TradingView broker integration. TradingView's broker-integration program requires the broker to build a REST API to TradingView's spec — [TradingView broker API docs](https://www.tradingview.com/broker-api-docs/) (search summary)
- GCash's GStocks PH product exists, and its help center covers dividend taxes on PH stocks — [GCash help](https://help.gcash.com/hc/en-us/articles/31219798745625-GStocks-PH-cash-or-property-dividend-taxes)
- CMEPA (RA 12214, 2025) restructured investment taxes. Listed shares face a stock transaction tax, and unlisted shares (domestic and foreign) are subject to a 15% final CGT for individuals — [KPMG](https://assets.kpmg.com/content/dam/kpmgsites/xx/pdf/2025/08/fa25-150.pdf.coredownload.pdf); [PwC PH](https://www.pwc.com/ph/en/tax/tax-publications/taxwise-or-otherwise/2025/cmepa-a-new-era-for-investment-taxation.html) (search summary)

### Inferences
- Bots for PSE stocks would require unofficial screen-scraping or browser automation of broker web UIs. That likely breaches broker terms of service and is not suitable for a capital-preserving bot.
- A practical workaround is TradingView alerts as *signals* with manual execution on COL and similar platforms.

### Gaps
- PSE/SEC PH algorithmic-trading rules for retail (e.g., DMA/algo restrictions, PSE trading rules on automated orders): no sources found.
- API status of BDO Securities, First Metro, Philstocks and AAA Equities: no results found. Ask the brokers directly.
- Current stock transaction tax rate on listed PSE shares after CMEPA: not confirmed in this session (it was reportedly cut to 0.1%; verify).

---

## 3. Forex/CFDs — SEC/BSP stance and offshore brokers

### Takeaway
The SEC PH treats offshore FX/CFD brokers soliciting Filipinos as unregistered sellers of securities. It issued advisories against eToro and XM (with a CDO against XM in Dec 2025) and against Exness, HFM and FBS (Jan 2026), and it has long urged the public not to engage in FX trading with unlicensed platforms (2018). Pepperstone, IC Markets and OANDA reportedly accept PH residents under foreign regulators (ASIC/CySEC/FSA etc.) and support MT4/MT5/cTrader and TradingView. None is PH-licensed, so this is a legal grey area with no local recourse.

### Cited Findings
- SEC PH issued a cease-and-desist order against XM in December 2025, following an earlier advisory in March 2024 — [Manila Bulletin](https://mb.com.ph/2025/12/12/sec-issues-cease-and-desist-order-against-brokerage-firm-xm); [Finance Magnates](https://www.financemagnates.com/forex/philippines-flags-xm-for-offering-unauthorized-securities/) (search summary)
- Jan 2026: SEC advisories against Exness and HFM. The SEC said neither is a registered PH corporation nor licensed to sell securities, and that both let users trade unregistered investment products (CFDs) — [Manila Bulletin 2026-01-08](https://mb.com.ph/2026/01/08/exness-hfm-flagged-by-sec-for-unlicensed-trading); [BitPinas](https://bitpinas.com/regulation/sec-exness/); [fintechnews.ph](https://fintechnews.ph/69554/trading/sec-philippines-advisory-warning-exness-hfm-markets/); [context.ph](https://context.ph/2026/01/08/sec-flags-unregistered-online-platforms-selling-perilous-cfds/)
- FBS Markets was also flagged in Jan 2026 (search summary) — [Tribune](https://tribune.net.ph/2026/01/08/exness-hfm-flagged-for-illegal-trading-2)
- SEC advisory against eToro and XM — [FX News Group](https://fxnewsgroup.com/forex-news/regulatory/philippines-sec-issues-warnings-against-cfds-brokers-etoro-and-xm/); [BitPinas](https://bitpinas.com/regulation/sec-etoro-xm/)
- The SEC warns that if an unlicensed entity is based abroad, investors "run the risk of not getting your money back" once funds leave the PH — [Inquirer](https://business.inquirer.net/330678/sec-warns-public-vs-unlicensed-foreign-firms) (search summary)
- 2018: "SEC urges public to stop engaging in FX trading" (dated) — [Philstar](https://www.philstar.com/business/2018/11/05/1865871/sec-urges-public-stop-engaging-fx-trading)
- IC Markets reportedly accepts Filipino traders. Search summaries report a $200 minimum deposit, MT4/MT5/cTrader and TradingView, under ASIC/CySEC/FSA regulation — [fxleaders](https://fxleaders.com/forex-brokers/forex-brokers-by-country/forex-brokers-philippines/) (affiliate/comparison site)
- Pepperstone is reportedly available to PH with MT4/MT5/cTrader/TradingView and a $0 minimum. Sources conflict on MetaTrader support — [comparebroker.io](https://comparebroker.io/best-brokers/best-top-tier-regulated-brokers-philippines); [Finance Magnates 2026](https://www.financemagnates.com/forex/best-brokers-philippines-2026-iux-pepperstone-xtb/)
- OANDA is reportedly available with a $0 minimum, TradingView and MT4 (2025 source) — [Finance Magnates 2025](https://www.financemagnates.com/forex/best-brokers-in-the-philippines-in-2025/)
- IC Markets, Vantage and Pepperstone are listed as offering TradingView-connected accounts to PH traders (updated Mar 2026) — [brokeranalysis](https://brokeranalysis.com/best-forex-brokers-by-feature/tradingview-philippines/)

### Inferences
- Exness, HFM, XM, eToro and FBS are explicitly named by SEC PH and are the worst choices for a capital-preserving bot (risk of blocks, CDO-related disruptions and payment-rail cutoffs). Pepperstone, IC Markets and OANDA have not been found named in an SEC PH advisory in this search, but the SEC's logic (unregistered foreign seller of CFDs) applies equally to them.
- For automation, MT5 Expert Advisors, the cTrader Open API/cAlgo and TradingView broker integration are the standard routes. All are available via these offshore brokers per comparison sites. Verify on the broker's site for its specific offshore entity.
- Leveraged CFDs are structurally at odds with "capital preservation".

### Gaps
- Whether Pepperstone, IC Markets or OANDA have themselves been named in any SEC PH advisory: not found (absence is not confirmation).
- The exact offshore entity each broker uses for PH clients (e.g., Bahamas SCB, Seychelles FSA, Mauritius) and leverage caps: not verified.
- The BSP's specific stance on retail FX margin trading: no 2026 source found.
- Any SEC advisory after Jan 2026 on FX brokers: none surfaced.

---

## 4. Crypto — CASP rules, offshore exchanges, local exchanges, APIs

### Takeaway
The SEC CASP rules (MC 4 and 5, s.2025, effective 5 Jul 2025) require a PH-registered corporation, ₱100M paid-up capital and a local office. In Aug 2025 the SEC named OKX, Bybit, MEXC, KuCoin, Bitget, Phemex, CoinEx, BitMart, Poloniex and Kraken as unauthorized, and PLDT/Smart blocked them. Binance has been blocked since 2024 and is attempting re-entry via BlockShoals' SEC sandbox (Notice to Proceed Apr 2026; final sandbox approval Jul 2026). Neither Binance nor BlockShoals had a BSP VASP license per reports. BSP-licensed local VASPs Coins.ph and PDAX are the compliant options. Coins.ph has a documented public REST API and TradingView charts; PDAX's API (PDAX Connect) appears institutional-only.

### Cited Findings
- CASP rules: SEC MC No. 04 and 05, Series of 2025, effective 5 July 2025. They require an SEC-registered corporation with CASP as its primary purpose, ≥₱100M paid-up capital (excluding crypto) and a staffed PH office. They apply to local and foreign entities serving PH users — [Baker McKenzie](https://insightplus.bakermckenzie.com/bm/financial-institutions_1/philippines-sec-issues-rules-and-guidelines-on-crypto-asset-service-providers-casp); [CryptoSlate](https://cryptoslate.com/crypto-laws/philippines-sec-casp-rules-guidelines-2025/)
- Aug 2025 SEC advisory naming OKX, Bybit, MEXC, KuCoin, Bitget, Phemex, CoinEx, BitMart, Poloniex and Kraken; "this list is not exhaustive" — [Cointelegraph](https://cointelegraph.com/news/philippines-sec-warns-okx-bybit-kucoin-kraken-unregistered); [Manila Bulletin 2025-08-07](https://mb.com.ph/2025/08/07/sec-lists-unlicensed-crypto-asset-service-providers)
- PLDT/Smart restricted access to the 10 exchanges after SEC/NTC directives — [CoinGeek](https://coingeek.com/ph-telcos-block-unregistered-crypto-platforms-on-sec-order)
- The SEC says crypto trading itself is not banned, but platforms need registration (Aug 2025) — [Inquirer](https://business.inquirer.net/541900/sec-crypto-trading-still-allowed-in-ph); [BusinessWorld](https://www.bworldonline.com/?p=692095)
- April 2026: the SEC flagged dYdX and six other platforms as unauthorized — [Cointelegraph](https://cointelegraph.com/news/philippines-sec-warns-dydx-crypto-platforms-investor-alert) (search summary)
- Dec 2025: the NTC ordered ISPs to block 50 platforms that the BSP identified as unlicensed VASPs (basis: MORNBFI §902-N as updated by BSP Circular 1206 s.2024) — [BitPinas](https://bitpinas.com/regulation/ntc-bsp-block/); [Tribune](https://tribune.net.ph/2025/12/22/50-online-trading-platforms-face-shutdown)
- Binance/BlockShoals: in-principle approval Nov 2025 (date reported as the 12th or 21st), Notice to Proceed Apr 2026, and final sandbox approval around Jul 2026. Binance is named as global CASP partner, and the sandbox runs ≥2 years from H2 2026. The SEC said sandbox entry does not guarantee approval (Aug 2026). Binance was still blocked under the 2024 directive as of late May 2026 — [Inquirer Tech](https://technology.inquirer.net/146969/binance-enters-sec-framework-through-blockshoal-partnership); [Manila Bulletin 2026-08-25](https://mb.com.ph/2026/08/25/sec-tests-binance-linked-crypto-platform-but-says-approval-not-guaranteed); [Manila Bulletin 2026-06-11](https://mb.com.ph/2026/06/11/sec-puts-brakes-on-binances-new-philippine-crypto-partner); [Finance Magnates](https://www.financemagnates.com/cryptocurrency/binance-re-enters-philippines-as-regulator-clears-blockshoals-sandbox/); [Cointelegraph](https://cointelegraph.com/news/blockshoals-binance-regulatory-status-philippines)
- The BSP clarified that neither Binance nor BlockShoals holds a VASP license, and BlockShoals' legal head said neither had applied — [Cointelegraph](https://cointelegraph.com/news/blockshoals-binance-regulatory-status-philippines) (search summary)
- Oct 2026: Binance/BlockShoals promoted a "regulated crypto ecosystem" at Philippine Blockchain Week, where SEC officials described the CASP framework. This is the latest dated item found (post-Sept 2026) — [Tribune 2026-10-02](https://tribune.net.ph/2026/10/02/binance-blockshoals-push-regulated-crypto-ecosystem)
- Coins.ph and PDAX are BSP-licensed VASPs (Coins.ph Sept 2017; PDAX Sept 2018). The SEC has pointed users to regulated exchanges such as Coins.ph, PDAX and Maya — [MEXC news (2026)](https://www.mexc.com/news/652073); [Tekedia](https://www.tekedia.com/philippines-sec-cracks-down-on-unregistered-offshore-crypto-exchanges/) (search summary)
- Coins.ph: public REST API (HMAC-signed), official connectors in Python/Java/JS/Go, rate limits of 120 req/min per IP and 180 per UID, and supported in CCXT. Sources conflict on whether a testnet exists. Coins Pro has TradingView *charts* — [Coins.ph API docs](https://coins-docs.github.io/rest-api); [CCXT comparison](https://docs.ccxt.com/docs/comparisons/ccxt-vs-coinsph-api); [Coins Pro](https://www.coins.ph/pro) (search summary)
- PDAX: "PDAX Connect" API is positioned for institutions. Its engine powers GCrypto in GCash. No public retail API docs were found — [search summary citing SourceForge/BeInCrypto](https://beincrypto.com/learn/top-crypto-trading-platforms-philippines/)
- GoTyme Bank offers crypto trading via Alpaca (Dec 2025) — [BusinessWire](https://www.businesswire.com/news/home/20251207383870/en/GoTyme-Bank-Launches-Crypto-Trading-in-the-Philippines-in-Partnership-with-Alpaca)

### Inferences
- The best legal fit for a PH crypto bot is Coins.ph (Pro) via its REST API/CCXT, with TradingView alerts relayed by webhook to the user's own code. There is no native TradingView order routing.
- OKX and Bybit offer excellent APIs and TradingView integrations, but both are SEC-flagged and ISP-blocked. Using them carries regulatory and access risk and offers no local recourse.
- The Binance-via-BlockShoals route is still sandbox-stage as of Oct 2026. Don't plan a bot around it yet.

### Gaps
- No official SEC list of *registered* CASPs was found. Whether Coins.ph or PDAX hold SEC CASP registration (as distinct from BSP VASP) is unconfirmed, and the transition deadline is unknown.
- No SEC CASP license grants dated Oct-Nov 2026 were found.
- Coins.ph/PDAX trading fees, minimums and API eligibility for retail accounts were not verified.

---

## 5. Taxes (foreign stock gains/dividends, crypto, forex)

### Takeaway
US-source dividends paid to a PH resident who files a W-8BEN are reportedly withheld at the treaty rate of 25% (vs the 30% statutory rate). This comes from secondary sources and should be confirmed in the IRS treaty table. Resident citizens are taxed in the PH on worldwide income, but foreign-stock CGT treatment for individuals was not definitively sourced. CMEPA makes gains on unlisted foreign shares subject to a 15% final tax. Crypto has no specific BIR regulation, and the safest assumption is graduated ordinary income tax (0% up to ₱250k, then 15-35%). No source was found on forex gains.

### Cited Findings
- US–PH treaty: portfolio dividends 25%, parent-company dividends 20% (archived treaty / 1976 technical explanation; dated) — [IRS treaty archive](https://webarchive.library.unt.edu/eot2008/20090115092305/http://www.irs.gov/pub/irs-trty/philip.pdf); [IRS technical explanation 1976](https://www.irs.gov/pub/irs-trty/phillippines-technical-explanation-1976.pdf); [TaxesForExpats](https://www.taxesforexpats.com/country-guides/philippines/us-philippines-tax-treaty-guide.html)
- Claiming the treaty rate requires a W-8BEN with the foreign TIN (the BIR TIN can be obtained via ORUS or the RDO) — [TaxesForExpats](https://www.taxesforexpats.com/country-guides/philippines/us-philippines-tax-treaty-guide.html); [lilachbullock (secondary)](https://www.lilachbullock.com/w8ben-form-for-philippines/)
- CMEPA (RA 12214): unlisted foreign shares are subject to a 15% final CGT for individuals, the same as unlisted domestic shares, and listed shares are subject to a stock transaction tax — [KPMG Aug 2025](https://assets.kpmg.com/content/dam/kpmgsites/xx/pdf/2025/08/fa25-150.pdf.coredownload.pdf); [PwC PH](https://www.pwc.com/ph/en/tax/tax-publications/taxwise-or-otherwise/2025/cmepa-a-new-era-for-investment-taxation.html); [Grant Thornton](https://www.grantthornton.com.ph/insights/articles-and-updates1/lets-talk-tax/cmepa-from-law-to-implementation/)
- 2026 BIR implementing circulars exist (RMC 36-2026 and 37-2026); content not retrieved — [PwC Tax Alert 19](https://www.pwc.com/ph/en/tax/tax-publications/tax-alerts/2026/tax-alert-19.html)
- Crypto: no BIR regulation classifies it, so it is safest to treat gains as ordinary income at graduated rates. Whether the 15% CGT applies to crypto is unsettled as of 2026 — [Kryptos guide](https://kryptos.io/guides/philippines-crypto-tax-guide); [lawyer-philippines.com](https://www.lawyer-philippines.com/articles/crypto-capital-gains-tax-in-the-philippines) (secondary; low reliability)
- Crypto VAT: reportedly not subject to VAT per BIR Ruling 101-2020 (unverified secondary claim) — [search summary](https://kryptos.io/guides/philippines-crypto-tax-guide)
- The PH will begin automatic crypto tax data exchange under OECD CARF in 2028 — [Manila Bulletin 2026-06-09](https://mb.com.ph/2026/06/09/philippines-to-begin-automatic-crypto-tax-data-exchanges-in-2028oecd)

### Inferences
- With a 25% US withholding vs the PH tax on foreign dividends, a foreign tax credit may be available to resident citizens, so there is a risk of near-full double taxation only if credits are mishandled. Verify with a CPA.
- An active bot with frequent trades could make the BIR view the activity as "trading/business income" rather than passive investment. Get professional advice before scaling.

### Gaps
- PH tax on foreign-listed (e.g., NYSE) stock gains for resident citizens post-CMEPA (whether 15% final or ordinary income): not definitively sourced.
- PH tax on foreign dividends received by resident citizens (rate and credit mechanics): not found.
- Forex/CFD gains for individuals: no source found.
- BIR forms (1701/1701A, 1707) and reporting mechanics for offshore accounts: not researched in depth.

---

## 6. Money movement (wire, Wise, BSP rules, GCash/Maya)

### Takeaway
Wise PH supports PHP→USD conversion, capped at US$10,000 per conversion and US$50,000 per month (plus a ₱490,000 per-transfer cap). This is ample for a $1k-$20k account. Bank telegraphic transfers are the other route. BSP rules require prior approval only for outward investments above a high per-investor annual threshold (US$60M in the more recent manual excerpt). Registration with the BSP matters only if repatriation is to be funded with onshore-purchased FX. No evidence was found of GCash/Maya funding of foreign brokers.

### Cited Findings
- Wise PH limits: PHP→other currency capped at US$10,000 per conversion/transfer and US$50,000 per calendar month. Separately, up to ₱490,000 per transfer can be added, received or sent — [Wise help: limits PH](https://wise.com/help/articles/51HbmhqTgSPFGKqYfjuqOg/limits-for-your-wise-account-in-philippines); [Wise help: PHP transfers](https://wise.com/help/articles/2932333/php-transfers)
- Wise fee example: ~₱244.79 on a ₱50,000 conversion (varies by snapshot), plus 12% VAT on fees — [Wise PH](https://wise.com/ph/send-money) (search summary)
- BSP: outward investments by residents above US$60M per investor per year (funded with FX bought from banks) need prior BSP approval. The older 2007 limit was US$12M — [BSP Manual (WTO-hosted, 2016)](https://www.importlicensing.wto.org/sites/default/files/members/117/Bangko%20Sentral%20ng%20Pilipinas%20%28BSP%29%20Manual%20of%20Regulation%20on%20FE%20transactions_13.09.2016.pdf); [BSP Circular 1171 (2023)](https://www.bsp.gov.ph/Regulations/Issuances/2023/1171.pdf); [PwC on streamlined BSP FX rules](https://pwc.com/ph/en/tax/tax-publications/taxwise-or-otherwise/2023/whats-next-for-forex-in-streamlined-bsp-regulations.html)
- BSP registration of foreign investments is needed only if FX for repatriation/dividends is to be sourced from onshore pesos — [search summary of BSP FX FAQ](https://bernepe.dfa.gov.ph/images/faqfxreg.pdf)
- Alpaca: international wire or local-currency transfer at 1.5% (max $40) — [Alpaca support](https://alpaca.markets/support/currencycloud-transfer-questions)

### Inferences
- For a $1k-$20k account, Wise (PHP→USD to a broker's USD account, if the broker accepts Wise transfers) is likely cheaper than a bank TT. Confirm the broker accepts third-party/Wise-originated funds in the client's name.
- The BSP threshold is irrelevant at retail size. Brokers that are SEC-flagged risk having PH payment rails cut, as IBKR stablecoin deposits already have been.

### Gaps
- Typical PH bank outward TT fees (BDO/BPI/Metrobank): not researched.
- Whether IBKR, Pepperstone and others accept Wise-originated USD from PH, and whether PH banks have started blocking transfers to SEC-flagged brokers: not found.
- Whether GCash/Maya can fund any foreign broker: no evidence found.
- Exact current BSP threshold: the US$60M figure comes from an undated manual excerpt; verify against the current MORFXT.
