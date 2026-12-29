# Inefficient corners: what the academic literature says (Dec 2026)

Scope: skip the big efficient arenas (US large caps, G10 FX, BTC/ETH spot).
Look for markets where **structure** (rules, retail dominance, forced flows,
access barriers) keeps a documented edge alive, and pull out the
implementation details that papers mention in passing and most readers miss.

Evidence grades: **A** = peer-reviewed + replicated or large-sample recent;
**B** = solid single study or a mixed replication record; **C** = thin, conflicting or
mostly practitioner evidence. "Testable here" = data reachable from this
cloud container today (checked: Treasury fiscal-data API, TreasuryDirect,
FRED, Kalshi API, Polymarket API, CFTC public reporting API; Yahoo, Binance,
SSRN and stooq are blocked).

Caveat: findings below come from paper abstracts and excerpts surfaced by
search, not full readings of every paper. Figures marked *(verify)* came
from secondary coverage.

---

## Ranked shortlist

| # | Edge | Market | Grade | Why it survives | Testable here |
|---|---|---|---|---|---|
| 1 | Favorite-longshot bias, **as a maker** | Kalshi / Polymarket | A | Retail takers buy longshots; fees + capital lock-up deter arbs | ✅ APIs |
| 2 | Index-rebalance flows on the effective date | MSCI EM / Asia-Pacific | A– | Trackers rebalance at the last minute; size of passive AUM | ❌ need EM tick data |
| 3 | Momentum + term-structure premia | Chinese commodity futures | B+ | Retail-dominated, position limits, time-varying margins, access barriers | ❌ |
| 4 | Overnight-negative / open-reversal (T+1) | China A-shares | B+ | T+1 rule + pre-open auction mechanics; retail | ❌ |
| 5 | Treasury auction price pressure | US Treasuries | A– (but shrinking) | Dealer balance-sheet limits around scheduled supply | ✅ FRED + auction API |
| 6 | Basis-momentum / relative basis | Commodity futures | A | Speculator/intermediary capacity constraints | ⚠️ need futures curves; CFTC spreading data ✅ |
| 7 | Front-running index rolls | Commodity futures (GSCI/BCOM roll windows) | B | Published mechanical roll schedules | ⚠️ need curves |
| 8 | Value/momentum in frontier stocks | 20+ frontier markets | B | Segmentation, low institutional coverage | ❌ |
| 9 | Option selling vs. retail flow | India (NSE index options) | B | ~90% of retail loses; premium concentrated on expiry | ❌ (and FPI access needed) |
| 10 | Closed-end fund discount reversion + activism | US CEFs, UK investment trusts | B– | Noise-trader risk; activists force convergence | ⚠️ |

Weak or dead (skip unless new evidence): pre-FOMC drift, Ramadan returns,
EU power forward premium, EUA "inefficiency", VIX contango harvesting,
fixed-calendar commodity seasonality. See bottom.

---

## 1. Prediction markets: favorite-longshot bias (Kalshi, Polymarket) — **A**

**Finding.** Bürgi, Deng & Whelan (UCD / CESifo / VoxEU, 2025) study 300k+
Kalshi contracts. Cheap contracts (longshots) are systematically overpriced,
and favorites slightly underpriced. Average return across contracts is about
**−20% before fees and −22% after**. **Takers lose about 32% on average, makers
about 10%**, and takers lose far more on longshots. A 2026 arXiv calibration
study (292M trades, 327k contracts, both platforms) finds the same shape: a
contract at 70¢ one month out resolves YES about 75% of the time.

**Details people miss**
- **The edge belongs to the maker, not the direction.** Most write-ups say
  "buy favorites". The data says the bigger gap is between makers and takers.
  Resting limit orders that *sell* longshots (buy NO) is the trade. Crossing
  the spread gives most of it back.
- **Fees are nonlinear in price.** Kalshi charges takers roughly ∝ p(1−p) per
  contract, peaking near 50¢ (check the current schedule). Mispricing is
  largest at the tails, where the fee per contract is smallest.
- **Capital is locked until resolution.** A 3¢ edge on a 97¢ favorite is a
  3% return. Over a year-long contract that's only about 3% annualized;
  resolving next week, it's over 100% annualized. Rank opportunities by
  **edge / days-to-resolution**, not edge alone.
- **The bias is shrinking over time** (same authors). It's an edge that is
  closing. The political-market effect on Kalshi does **not** replicate on
  Polymarket, which points to microstructure rather than psychology.
- **Tail risk is resolution and rules risk.** Disputed resolutions (UMA
  oracle on Polymarket), rule ambiguity and "multivariate/parlay" combo
  markets (Kalshi `KXMVE…` tickers) price very differently from plain
  binaries. Analyze them separately.

**Testable here:** yes. Both APIs answer from this container. A proper
replication needs the **price N hours before close** (Kalshi trade or
candlestick history) rather than the settlement price, plus a maker/taker
split. The API rate-limits hard, so it needs a throttled downloader.

Sources: [VoxEU column](https://cepr.org/index%2ephp/voxeu/columns/economics-kalshi-prediction-market) ·
[UCD WP2025/19](https://www.ucd.ie/economics/t4media/WP2025_19.pdf) ·
[CESifo WP 12122](https://www.ifo.de/DocDL/cesifo1_wp12122.pdf) ·
[arXiv 2602.19520](https://arxiv.org/pdf/2602.19520v1) ·
[arXiv 2609.12878 (Polymarket)](https://arxiv.org/pdf/2609.12878)

## 2. MSCI index reconstitutions in EM / Asia-Pacific — **A–**

**Finding.** NTU study (2025) of 3,500+ MSCI additions/deletions in 56
markets, 2006–2023. Price and volume distortions spike around the
**effective date, especially the day before**, because index trackers delay
rebalancing to the last minute ("tracking rigidity"). **Distortions and
arbitrage gains are larger in Asia-Pacific and EM than in North America.**
Country reclassifications are larger still: MSCI country indices rose about
15–23% between announcement and effective date in classic samples.

**Details people miss**
- The money is in **supplying liquidity to the close on the effective date**
  (selling additions to the trackers at the closing auction, buying
  deletions), not in buying on the announcement.
- Deletions often **recover after** the effective date (UCT thesis on MSCI
  EM 2016–2020). The post-event reversal is a trade in its own right.
- MSCI publishes the methodology, so additions can be **forecast before
  the announcement**. Most of the announcement-day jump goes to forecasters.
- MSCI turnover in 2023 was below its five-year average. Fewer events, so
  size per event matters.
- Indonesia/Malaysia evidence shows little announcement-day return but a
  volume spike. Market-by-market behavior differs a lot.

Sources: [NTU summary](https://www.ntu.edu.sg/business/research/nbs-knowledge-lab/nbs-research-blog/index-tracking-rigidity-and-arbitrage-opportunities-in-msci-index-reconstitutions) ·
[NTU news](https://www.ntu.edu.sg/business/news-events/news/story-detail/timing-is-everything-how-index-investors-create-arbitrage-opportunities) ·
[NBER w23557](https://nber.org/system/files/working_papers/w23557/w23557.pdf) ·
[Wurgler et al., MSCI changes](https://pages.stern.nyu.edu/%7Ejwurgler/papers/MSCI_CHANGES_ALL_v8_P.pdf) ·
[UCT thesis](https://open.uct.ac.za/items/b6627141-e4e2-4ac6-b9b6-82ad43d68aeb)

## 3. Chinese commodity futures: momentum and carry — **B+**

**Finding.** Fan & Zhang (2020, *J. Futures Markets*): **term-structure
(carry) and momentum premia persist in China**, which the authors tie to
retail dominance and barriers to entry. Hedging, skewness, volatility and
liquidity premia are **distorted by time-varying margins and position
limits**. Cho, Ham, Kim & Ryu (2019) find time-series momentum works but
**decays faster than in the US** (more speculators), so lookbacks should
be shorter. Li, Liu & Zhao (2023) build augmented factors to deal with
momentum crashes.

**Details people miss**
- **The front month is not the liquid contract.** Liquidity sits in the
  "dominant" contract (typically the 01/05/09 cycle for many contracts). A
  backtest that rolls the front month is fiction. The AUT working paper
  shows results change with the roll and weighting scheme.
- **Night sessions** (21:00–23:00/01:00/02:30) cover overseas price moves.
  The daily bar definition matters.
- **Exchanges change margins and limits mid-trend** to cool speculation.
  This truncates momentum payoffs and is the main crash risk.
- **Access for foreigners** is through "internationalized" contracts only
  (e.g. INE crude, DCE iron ore, ZCE PTA, and others) or QFII. Check which
  contracts your broker actually offers.

Sources: [Fan & Zhang 2020](https://ideas.repec.org/a/wly/jfutmk/v40y2020i4p671-706.html) ·
[AUT practical look](https://acfr.aut.ac.nz/__data/assets/pdf_file/0010/265375/A-Practical-Look-at-Commodity-Risk-Factors-in-China.pdf) ·
[TSMOM in China](https://law-journals-books.vlex.com/vid/timeseries-momentum-in-china-855605658) ·
[Momentum & reversal (XJTLU)](https://scholar.xjtlu.edu.cn/en/publications/momentum-and-reversal-strategies-in-chinese-commodity-futures-mar/fingerprints)

## 4. China A-shares: negative overnight returns and the T+1 rule — **B+**

**Finding.** The average overnight return in A-shares is **negative**
(Qiao & Dam 2020, *J. Financial Markets*), and the **overnight return
negatively predicts the first half-hour return** (Zhang, Zhang & Xue 2025,
*Applied Economics*). Both are attributed to the **pre-open call auction
plus the T+1 rule**. Zhang & Zhu (2024) model T+1 as a "marketability put"
that drives the short-term contrarian effect. Lin, Chang & Chou (2023)
find more anomalies pay **overnight** in China than intraday.

**Details people miss**
- **T+1 means you can't buy and sell the same day.** The workaround is
  "T+0 via inventory": hold a base position, sell at the open and rebuy at
  the close. Any backtest that ignores this is untradeable.
- **The 9:15–9:25 call auction can be cancelled until 9:20.** Indicative
  prices before 9:20 are partly fake. Use 9:20–9:25 data.
- **Costs:** sell-side stamp duty was halved to 0.05% in Aug 2023. Many
  older backtests use 0.1%.
- **±10% daily limits** (±20% on STAR/ChiNext, ±5% on ST stocks) cap
  overnight gaps and create limit-hitting "magnet" behavior.
- **Foreign access** is through Stock Connect, Northbound, which has
  holiday mismatches with Hong Kong.

Sources: [Zhang, Zhang & Xue 2025](https://ideas.repec.org/a/taf/applec/v57y2025i43p6933-6947.html) ·
[Zhang & Zhu 2024](https://ideas.repec.org/a/eee/reveco/v96y2024ipbs1059056024006452.html) ·
[Lin, Chang & Chou 2023](https://ideas.repec.org/a/eee/pacfin/v79y2023ics0927538x23000732.html)

## 5. Treasury auction cycle — **A– but shrinking**

**Finding.** Lou, Yan & Zhang: Treasury prices **fall in the 5–10 days
before an auction and recover over the 5–10 days after**. Example: 8.89bp
average 5-day return on the on-the-run 2-year ahead of its auction
(t = 2.93). The cause is dealers' limited balance sheets. NY Fed Staff Report
1188 (Fleming, Liu & Nguyen, 2026) confirms it **intraday**: yields rise in the
hours before the auction and reverse after. The effect is stronger when
dealers are constrained and weaker when end-investor demand is elastic.
**It has not grown recently**, because non-dealers now absorb more supply.

**Details people miss**
- Condition on **dealer constraints**: quarter-ends, large auction sizes,
  weak recent bid-to-cover, high dealer takedown. The unconditional effect
  is small.
- Trade it in **futures (TU/FV/TY) or on-the-run cash, not constant-maturity
  yields**. FRED CMT yields are interpolated and blur the specific bond.
- Most of the move is **in the hours before** the auction, so a daily close-to-close
  test understates timing precision.

**Testable here:** yes, at daily frequency. Auction dates and results come
from the fiscaldata / TreasuryDirect APIs and yields from FRED (DGS2/5/10/30).

Sources: [Lou, Yan & Zhang (FMG DP684)](https://www.fmg.ac.uk/sites/default/files/publications/DP684.pdf) ·
[NY Fed SR1188](https://www.newyorkfed.org/research/staff_reports/sr1188.html) ·
[Somogyi, Wallen & Xu 2025](https://finance.darden.virginia.edu/wp-content/uploads/2025/12/Somogyi_Wallen_Xu_2025_What_Treasury_Auctions_Reveal_About_Investor_Demand.pdf)

## 6. Commodity basis-momentum and relative basis — **A**

**Finding.** Boons & Prado (2019, *J. Finance*): **basis-momentum** (front
contract's momentum minus second contract's momentum) beats basis/carry and
plain momentum at predicting commodity spot and term premia. It's robust to
hedging pressure and inventory controls. The authors attribute it to
**supply/demand imbalances when speculators' and intermediaries'
market-clearing capacity is impaired**. It's stronger when speculators hold
many **spreading** positions. Gu, Kang, Lou & Tang (2024): **relative basis**
tracks physical inventory changes and dominates traditional basis. Spreading
pressure *negatively* predicts returns beyond basis-momentum.

**Details people miss**
- Built from the **first two contracts**: you need the curve, not a
  continuous front-month series.
- CFTC's disaggregated COT reports include **spreading positions**. That's a
  free conditioning variable, and the CFTC public reporting API is reachable
  here.
- This is a cross-sectional long/short across about 20+ commodities, so
  the breadth of the universe matters.

Sources: [Boons & Prado JF 2019](https://ideas.repec.org/a/bla/jfinan/v74y2019i1p239-279.html) ·
[Tilburg page](https://research.tilburguniversity.edu/en/publications/basis-momentum/) ·
[NBER conf. paper](https://conference.nber.org/conf_papers/f89296/f89296.pdf) ·
[AEA 2025 session](https://www.aeaweb.org/conference/2025/program/paper/yzD5hdsG)

## 7. Front-running commodity index rolls — **B**

**Finding.** Mou (Columbia, 2010/11): the S&P GSCI roll (5th–9th business
day) has a significant price impact. It cost index investors about **3.6% a
year**, and front-running the spread a few days early was highly profitable.
Wikipedia cites a Sharpe of up to 4.4 for 2000–2010 *(verify)*.

**Details people miss**
- **Pushback:** Two Sigma (2017) argues the persistent negative roll return
  is mostly the cost of rolling (contango), not exploitable impact. Peterson
  ties it to index calculation procedures. Taylor (2016) still finds
  inefficiencies in common roll schedules.
- The **opportunity has moved.** Many products now use enhanced or
  staggered rolls, and index AUM shrank after 2011. Re-measure on recent
  data before believing 2000s Sharpe ratios.

Sources: [SSRN abstract](https://papers.ssrn.com/abstract=1716841) ·
[Two Sigma note](https://www.twosigma.com/wp-content/uploads/SV_10_17.pdf) ·
[farmdoc](https://farmdoc.illinois.edu/publications/sources-of-roll-related-returns-in-the-sp-gsci-excess-return-index) ·
[Bristol rollover paper](https://research-information.bris.ac.uk/ws/files/57045347/Rollover_v2.pdf)

## 8. Frontier-market factor premia — **B**

**Finding.** de Groot, Pang & Swinkels (survivorship-free, 1,400+ stocks,
1997–2008): value, momentum and local size work out of sample. Zaremba et
al. replicate 160+ anomalies across 23 frontier markets. Carhart's four
factors explain them best, and **local factors beat global ones**
(segmentation). Czapkiewicz, Zaremba & Szczygielski (2019): anomaly
profitability **rises as markets develop**, and a selection strategy beats
naive. Jacobs & Müller (2020): international anomalies **don't** show the
post-publication decay seen in the US.

**Details people miss:** liquidity, capital controls, settlement and
custody dominate the economics. Use local factors, not global ones.

Sources: [Erasmus WP](https://repub.eur.nl/pub/37284/ERS-2012-012-F&A.pdf) ·
[Czapkiewicz et al.](https://informahealthcare.com/doi/abs/10.1080/1331677X.2019.1653782) ·
[Alpha Architect summary](https://alphaarchitect.com/factor-investing-in-frontier-stock-markets/) ·
[Quantpedia summary](https://quantpedia.com/equity-factor-strategies-in-frontier-markets/)

## 9. India index options: the other side of retail — **B**

**Finding (regulator data, not an academic paper).** SEBI's FY26 study:
**87.7% of individual F&O traders lost money**, about ₹91,685 crore in total,
with options making up 92% of losses. Option *sellers* had the lowest share of
loss-makers (44% vs ~90% for buyers) but larger losses when they lost. About
**59% of index-option turnover happens on expiry day**. Per secondary
coverage, about 99% of the profits went to algo/prop/foreign entities *(verify)*.

**Details people miss:** SEBI reforms since late 2024 (bigger lots, fewer
weekly expiries, upfront premium collection) shrank the retail pool, so the
counterparty flow is getting smaller. Foreign access requires FPI
registration. The losses show where the flow is but don't prove a
risk-adjusted edge after tail losses.

Sources: [SEBI FY26 study (PDF)](https://www.sebi.gov.in/sebi_data/attachdocs/aug-2026/1787233601328.pdf) ·
[Business Today FY26](https://www.businesstoday.in/markets/story/rs91685-cr-lost-88-of-individual-traders-lost-money-in-fy26-options-drove-92-of-losses-550474-2026-08-21) ·
[NISM summary](https://www.nism.ac.in/blog/equity-linked-exchange-traded-derivative-contracts-the-retail-rush-and-regulatory-measures/)

## 10. Closed-end fund discounts and activism — **B–**

**Finding.** Sorting funds by discount gives excess returns not explained by
Fama-French factors (Flynn), which is compensation for noise-trader risk.
Bradley, Brav, Goldstein & Jiang: activists who force open-ending narrow
discounts. In 1999 and 2002, about 30% of sample funds were targeted. The
evidence is old (1988–2009). The modern version is the activist campaigns
against wide-discount UK investment trusts in 2024–25. Recent academic
evidence is thin.

Sources: [Activist arbitrage (HLS forum)](https://corpgov.law.harvard.edu/2009/03/13/activist-arbitrage) ·
[Flynn](https://www.cirje.e.u-tokyo.ac.jp/research/workshops/micro/documents/flynn.pdf) ·
[PSU: lifeboats](https://pure.psu.edu/en/publications/activist-arbitrage-lifeboats-and-closed-end-funds/)

---

## Weak, dead or conflicting (don't spend time here)

- **Pre-FOMC drift.** After 2011 it survived only at press-conference meetings
  (about 40bp), and since 2016 it has substantially weakened (Kurov, Wolfe &
  Gilbert). BIS: shifted earlier and shrank to about 22bp.
  [Liberty Street](https://libertystreeteconomics.newyorkfed.org/2018/11/the-pre-fomc-announcement-drift-more-recent-evidence.html) ·
  [Kurov et al.](https://www.skidmore.edu/economics/documents/KurovWolfeGilbert-TheDisappearingPre-FOMC-Announce-Drift-200914.pdf) ·
  [BIS WP1079](https://www.bis.org/publ/work1079.pdf)
- **Ramadan effect.** Lower volatility is the consistent finding. The
  sign of the return effect varies by country and period.
  [Dundee AAM](https://discovery.dundee.ac.uk/ws/files/27538904/Author_Accepted_Manuscript.pdf)
- **EU power forward premium.** Its sign flips by market and period.
  [Bonaldo, Caporin & Fontini](https://www.research.unipd.it/retrieve/4f754401-0717-4266-bf44-94fdb5c7abb7/2022_BonaldoCaporinFontini_ENEECO_preprint.pdf)
- **EUA carbon inefficiency.** Short-run predictability and price
  clustering appear in transaction data, but the futures-efficiency literature
  conflicts. [arXiv 2510.22341](https://arxiv.org/html/2510.22341v1)
- **Short VIX contango.** Long-run profitable but Sharpe < 0.5, with
  catastrophic tails (Avellaneda & Papanicolaou).
  [SSRN 3028910](https://math.nyu.edu/inmemoriam/avellaneda/SSRN-id3028910.pdf)
- **Commodity seasonality.** Natural gas tends to peak in June (Glasgow), but
  seasonality is stochastic (Bank of England). One out-of-sample test
  (2016–2024) claims exploitable signals; unverified.
  [Glasgow](https://eprints.gla.ac.uk/281581/1/281581.pdf) ·
  [BoE WP](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2016/risk-premia-and-seasonality-in-commodity-futures.pdf) ·
  [arXiv 2609.12227](https://arxiv.org/pdf/2609.12227)

---

## Suggested next steps (testable from this container today)
1. **Kalshi/Polymarket calibration and maker-edge replication.** Build a
   throttled downloader for settled markets plus trade history. Measure
   realized vs. implied probability by price bucket, days-to-resolution and
   category. Then simulate a resting-NO-on-longshots maker strategy with
   the actual fee schedule. This is the highest expected value.
2. **Treasury auction-cycle test.** Join auction dates and sizes from the
   fiscaldata API with daily FRED yields. Measure the pre/post-auction yield
   path by tenor and condition on auction size and quarter-end.
3. **Basis-momentum conditioning data.** Pull CFTC spreading positions now.
   This needs a source of futures curves (e.g. your IBKR connector) to
   finish.
