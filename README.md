# Estimating Bitcoin's Cycle Bottom: A Multi-Model On-Chain and Price-Structure Analysis

**Report date:** 11 December 2026
**Asset:** Bitcoin (BTC/USD)
**Spot at time of writing:** ~$46,680
**Data sources:** Checkonchain, CryptoQuant, TradingView (screenshots captured 10–11 December 2026)

---

## Executive Summary

My estimate for Bitcoin's cycle bottom is **$36,000–$41,000**, and my best single point is **about $38,000**. I put roughly **60–65% probability** on the final low landing inside that zone.

Here is how I got there. I ran seven separate methods for estimating where Bitcoin's cycle bottom sits. They draw on different data: realised-price valuation, True Market Mean deviation, structural floor models, drawdown history, and the shape of past bottoms. All seven land within about ±8% of $38,000.

The more important finding is a **split between two kinds of indicators**:

- **Valuation indicators say Bitcoin is already cheap at historic extremes.** These are Adjusted MVRV, Bitcoin Price Temperature, Sharpe Ratio, and price versus its 4-Year Moving Average.
- **Capitulation indicators say the final flush has not happened yet.** These are NUPL, the Bull-Bear Cycle indicator, and the SOPR Ratio. All three are still above the levels that marked the 2015, 2018 and 2022 bottoms.

In both 2018 and 2022 this kind of split was resolved by a second leg down, 10–15% below the first crash low. So I think it is more likely than not that the recent **~$41,000 wick is retested and broken** before the cycle bottom is in. I put only about 30% on that wick being the final low.

![Summary of all seven methods](images/00_method_summary.png)
*Figure 0. Each method's implied bottom range (blue line) and central estimate (dot). The shaded band is the zone where most methods overlap.*

### Scenario table

| Scenario | Final low | My probability |
|---|---|---|
| A — The low is already in | ~$41,000 (the recent wick) | ~30% |
| B — Retest, then final low (base case) | $36,000–$40,000 | ~35% |
| C — Deeper capitulation flush | $31,000–$36,000 | ~25% |
| D — On-chain models fail this cycle | Below $31,000 | ~10% |

Scenarios A and B together make up the 60–65% I place inside the $36k–$41k zone.

---

## 1. Market Context

Bitcoin set its all-time high of about **$125,000 in October 2025**. Since then it has fallen in stages. The latest leg went from about $87,000 in October 2026 to a daily wick near **$41,000**, and price now trades around $46,700. That puts the drawdown from the high at **−63% at spot and −67% at the wick**.

![BTC weekly chart](images/01_btc_weekly.png)
*Figure 1. BTC/USD weekly, log scale. The current candle shows a low of $45,849, and the cycle high sits near $125,000.*

![BTC daily chart](images/02_btc_daily.png)
*Figure 2. BTC/USD daily, log scale. The latest leg cut through the $57,000–$60,000 lows of November 2025 and February–March 2026, then wicked to roughly $41,000.*

Timing also matters. The 2018 and 2022 bottoms both came about **12 months after the cycle high**. Counting 12 months from October 2025 puts the window at **October–December 2026**, which is where we are now. That alone does not set a price. But it does tell me I am in the part of the cycle where bottoms have historically formed, not in the middle of the decline.

---

## 2. Methodology

The charts I used do not publish their exact current values, so I read them off the screenshots:

1. **Reading the axes.** For each chart I matched pixel rows to the printed log-scale price labels and fitted a log-linear scale. The fit error was under 0.1% wherever I checked it.
2. **Reading the levels.** I measured where each band or indicator line sits at the most recent date and converted that pixel position into a price.
3. **Accuracy.** One pixel is about 1.8% of price on these charts. Allowing for line thickness, I treat every level in this report as **±3%**.
4. **Comparing with history.** For each indicator I found its value at the 2015, 2018–19, 2020 and 2022 bottoms. I then asked what Bitcoin's price would be if the indicator returned to those levels.
5. **Combining.** I take the median of the seven methods' central estimates and report the range where they overlap. I do not use a weighted average, because I have no good way to set the weights.

I attach a confidence rating to each method: high, medium-high, medium, low-medium or low.

---

## 3. Realised Price Models

Realised Price is the average price at which every bitcoin last moved on-chain. In practice it is the market's aggregate cost basis. Three separate charts put it at **$52,400–$54,100**, so I use **$53,800**.

### 3.1 Realised Price Quantile Regression

![Realised price quantile regression](images/03_realised_price_quantiles.png)
*Figure 3. Price relative to Realised Price, with historical quantile bands. The current reading is the 10.5th percentile.*

| Band | Level |
|---|---|
| Q25 | ~$70,800 |
| Realised Price | ~$53,800 |
| Q10 | ~$51,000 |
| Q5 | ~$46,000 |

Price is now trading at the Q5 band. Price has spent only 5% of its history below that line, but Q5 is not a floor: in true capitulations price has closed below it. I treat it as a sign of an extreme reading, not as the bottom itself. **Confidence: medium.**

### 3.2 MVRV Z-Score and MVRV Pricing Bands

![MVRV Z-Score](images/04_mvrv_zscore.png)
*Figure 4. MVRV Z-Score. It is now near −1.7; past cycle lows reached about −1.9 to −2.0.*

![MVRV pricing bands](images/05_mvrv_pricing_bands.png)
*Figure 5. MVRV pricing bands. Price is below Realised Price ($53,800) and testing the −1.0 standard deviation band (~$48,900).*

MVRV is price divided by Realised Price.

- **Current:** $46,680 ÷ $53,800 = **0.87**
- **At the $41,000 wick:** **0.76**, close to the 2022 bear-market low
- **Past cycle lows:** about 0.70 (2018), 0.80 (March 2020) and 0.75 (2022)

One more adjustment is needed. Realised Price itself usually **drops 5–10% during capitulation**, as coins bought at higher prices are sold at a loss. Assuming a 5% drop, the implied bottom is:

> Bottom = $53,800 × 0.95 × MVRV floor
> → **$40,900** (0.80) / **$38,300** (0.75) / **$35,800** (0.70)

**Confidence: medium-high.** MVRV has the longest and most consistent record of marking bottoms of any indicator here.

### 3.3 Net Unrealised Profit/Loss (NUPL)

![NUPL](images/06_nupl.png)
*Figure 6. NUPL by CryptoQuant. The recent spike reached about −0.21. The red "Capitulation" line sits at −0.3.*

NUPL measures how far holders as a whole are in profit or loss. Price can be worked out from it using Price = Realised Price ÷ (1 − NUPL).

As a cross-check: −0.21 at a daily close of about $44,000 implies a Realised Price of $53,500, which matches the $53,800 from Checkonchain. That gives me confidence the two data sources line up.

- NUPL at **−0.30** (the capitulation line, near the 2022 low) → **$41,200**
- NUPL at **−0.45** (the 2018 spike) → **$36,900**

What stands out: **NUPL has not reached the capitulation line yet.** It touched −0.3 at both of the last two bottoms. **Confidence: medium.**

---

## 4. True Market Mean and AVIV Models

The True Market Mean is an alternative cost-basis model. It weights coins by how actively they are used, so dormant and lost coins carry less weight. The AVIV ratio is price divided by the True Market Mean.

![True Market Mean quantile regression](images/07_tmm_quantiles.png)
*Figure 7. True Market Mean quantile regression. The True Market Mean is about $78,000, Q10 about $50,600 and Q5 about $45,900. The current reading is the 12.2nd percentile.*

![True Market Mean and AVIV bands](images/08_tmm_aviv_bands.png)
*Figure 8. AVIV bands. The −1.0 standard deviation band (bottom 20%) is about $59,400, and the −1.5 standard deviation band (bottom 5%) is about $42,300.*

![AVIV ratio](images/09_aviv_ratio.png)
*Figure 9. AVIV ratio by CryptoQuant. It is now about 0.60. Past lows were about 0.45 (2015), 0.50 (2019) and 0.57 (2022).*

The $41,000 wick already went through the bottom-5% band at about $42,300. Scaling price to where AVIV bottomed before (Price = $44,000 × target AVIV ÷ 0.60):

- AVIV **0.57** (2022 analog) → **$40,500**
- AVIV **0.50** (2019 analog) → **$35,500**

**Confidence: medium.**

---

## 5. Structural Floor Models

### 5.1 CryptoQuant Floor and Ceiling Price

![Floor and ceiling price](images/10_floor_ceiling_price.png)
*Figure 10. Floor Price (green) and Ceiling Price (red). Price is now touching the floor at about $41,100, and the floor is edging lower.*

To me this is the most persuasive single chart in the set. The Floor Price caught the 2015, 2018–19 and 2022 bottoms, and each time price undershot it briefly by **5–10%** before recovering.

> Bottom = $41,100 × (0.90 to 0.95) → **$37,000–$39,000**

**Confidence: medium-high.**

### 5.2 4-Year Moving Average and Bitcoin Price Temperature

![4-year MA and BPT](images/11_four_year_ma_bpt.png)
*Figure 11. 4-Year MA (blue), now about $66,800. Bitcoin Price Temperature (BPT) is now about −0.75, deeper than any earlier low on the chart.*

I measured the ratio of price to the 4-Year MA at each past bottom:

| Bottom | Price | 4-Year MA | Ratio |
|---|---|---|---|
| Dec 2018 | $3,227 | $5,563 | **0.58** |
| Mar 2020 | $5,073 | $6,308 | 0.80 |
| Nov 2022 | $15,724 | $23,314 | **0.67** |
| Now (close) | $44,073 | $67,008 | **0.66** |

Bitcoin is already cheaper against its 4-Year MA than it was at the 2022 low. If it falls to the 2018 ratio: 0.58 × $66,800 = **$38,700**. BPT, which measures how far price sits from the 4-Year MA relative to normal volatility, also confirms this is an extreme reading. **Confidence: medium.**

### 5.3 CVDD: excluded, because it appears broken

![CVDD](images/12_cvdd.png)
*Figure 12. CVDD (the lowest solid blue line) is about $51,000. Price wicked to roughly $41,600, about 18% below it.*

CVDD (Cumulative Value Days Destroyed) has historically acted as Bitcoin's absolute floor. Price touched it at every major bottom and never closed meaningfully below it. This cycle price has gone **about 18% below it**.

I **leave CVDD out** of the estimate. It is also a warning sign for the other on-chain models. A likely cause is that ETF custody and exchange coin movements are distorting the coin-days data. **Confidence that CVDD still works: low.**

---

## 6. Mean Reversion Models

![Mean Reversion Index](images/13_mean_reversion_index.png)
*Figure 13. Bitcoin Mean Reversion Index, now at the 6th percentile.*

![Mean Reversion bands](images/14_mean_reversion_bands.png)
*Figure 14. Mean Reversion price bands. Q50 is about $90,000, Q10 about $57,700 and Q5 about $50,000.*

The Mean Reversion Index combines several cost-basis and moving-average models into one score. At the 6th percentile, price is already below its Q5 band (~$50,000). This supports the view that Bitcoin is in the extreme-value zone. It does not give an independent price target, so I use it as confirmation only.

---

## 7. Timing Indicators: Have Sellers Given Up Yet?

These charts do not translate directly into a price. They tell me where we are in the bottoming process.

![Adjusted MVRV](images/15_adjusted_mvrv.png)
*Figure 15. Adjusted MVRV, now about 0.02, the same historic-extreme reading seen at the 2015, 2019 and 2023 bottoms.*

![Sharpe ratio](images/16_sharpe_ratio.png)
*Figure 16. Sharpe Ratio, about −18 and inside the "Low Risk" zone. Earlier bottoms reached about −21 (2015, 2019) and −25 (2022).*

![Bull-Bear cycle indicator](images/17_bull_bear_cycle.png)
*Figure 17. Bull-Bear Market Cycle indicator, now about −1.6. Earlier bottoms reached about −2.3 (2018) and −2.0 (2022).*

![SOPR ratio](images/18_sopr_ratio.png)
*Figure 18. SOPR Ratio, now 0.70. The red alert bars fired at about 0.50–0.55 at every major bottom since 2015 and have not fired yet.*

### Scorecard

(per 11 December 2026)

| Indicator | Current | Bottom-level reading | At a bottom reading? |
|---|---|---|---|
| Adjusted MVRV | ~0.02 | ~0.00–0.03 | ✅ Yes |
| Bitcoin Price Temperature | ~−0.75 | −0.4 to −0.6 | ✅ Yes (past it) |
| Price ÷ 4-Year MA | 0.66 | 0.58–0.67 | ✅ Yes |
| Sharpe Ratio | ~−18 | −21 to −25 | 🟡 Close |
| NUPL | ~−0.21 | ≤ −0.30 | ❌ Not yet |
| Bull-Bear Cycle | ~−1.6 | −2.0 to −2.3 | ❌ Not yet |
| SOPR Ratio | 0.70 | 0.50–0.55 (alert) | ❌ Not yet |

**My reading:** Bitcoin is cheap enough to be in the bottom zone, but holders have not yet sold at a loss in the volume that marked past bottoms. Looking only at these indicators, I would expect at least one more washout before the cycle low is set.

---

## 8. Price-Structure Methods

Since CVDD broke this cycle, I want estimates that do not rely on on-chain data at all. These two come from price history alone.

### 8.1 Drawdown from the high

Past bear markets fell **−85% (2015), −84% (2018) and −77% (2022)** from their highs. Each one is a little shallower than the last. Extending that trend gives about **−70%** for this cycle:

> Bottom = $125,000 × (1 − 0.70) = **$37,500** (range from −67% to −73%: $41,200 to $33,800)

**Confidence: medium.**

### 8.2 Two-leg bottom pattern

In 2018 and 2022 the first crash low was not the final low. Price came back and made a final low **10–15% below the first one**. The March 2020 crash was the exception, bottoming in a single wick.

> Bottom = $41,000 × (0.85 to 0.90) = **$34,900–$36,900**

**Confidence: low-medium.** This rests on only two past examples.

---

## 9. Putting It Together

| # | Method | Central | Range | Confidence |
|---|---|---|---|---|
| 1 | Floor Price, 5–10% undershoot | $38,000 | $37,000–$39,000 | Medium-high |
| 2 | 4-Year MA ratio (2018 analog) | $38,700 | $38,700–$45,000 | Medium |
| 3 | NUPL capitulation | $39,000 | $36,900–$41,200 | Medium |
| 4 | AVIV floor | $38,000 | $35,500–$40,500 | Medium |
| 5 | MVRV floor, Realised Price drift-adjusted | $38,300 | $35,800–$40,900 | Medium-high |
| 6 | Drawdown from high | $37,500 | $33,800–$41,200 | Medium |
| 7 | Two-leg bottom pattern | $35,900 | $34,900–$36,900 | Low-medium |
| | **Median / overlap zone** | **$38,000** | **$36,000–$41,000** | |

**Two caveats on how strong this agreement is:**

- Methods 1, 3 and 5 are all built from Realised Price, so they are not fully independent. The agreement looks stronger than it really is.
- The CVDD failure suggests on-chain models may be less reliable this cycle. That is why I give the two price-only methods (6 and 7) as much weight as the on-chain ones.

---

## 10. What Would Change My View

**Signals that the bottom is in:**
- The **SOPR Ratio alert** fires, with readings near 0.50–0.55, while **NUPL reaches −0.30**. If both happen inside the $36k–$41k zone, I would treat that as the highest-conviction bottom signal on these charts.
- Price **closes back above Realised Price (~$53,800) on a weekly basis** and stays there. That would make Scenario A (the low is already in) much more likely.

**Signals that the bottom is lower:**
- A **weekly close below $36,000 without the SOPR alert firing**. That would push me toward Scenario C ($31k–$36k).
- **Floor Price breaking down** at the same time as CVDD. That would point to on-chain models failing more broadly, which is Scenario D.

---

## 11. Risk Management for My Leveraged Position

### 11.1 How my position is built

I don't hold any perpetual futures. My leverage comes from a single loop using **Hyperliquid's native lending** (manual borrows):

1. I supply **BTC and HYPE as collateral**.
2. I borrow **USDC** against them.
3. I use the USDC to buy **more BTC and HYPE**.
4. I resupply what I bought as extra collateral.

I do this loop **once only**, never repeatedly. As a result:

- Every dollar of the loan is backed by BTC or HYPE, and the coins I bought are themselves collateral.
- Exposure rises to about **1.4x** if I borrow 40% of my starting collateral: (1 + 0.40) ÷ 1.
- What matters is the **health factor** of the whole basket, not a single liquidation price.

(I used the HYPE/BTC chart only as a reference while working on this. It is not part of the position.)

### 11.2 Hyperliquid's parameters and the health factor

Hyperliquid sets two different numbers for each collateral asset:

- **LTV** decides how much I can **borrow**.
- **Liquidation threshold** decides when I get **liquidated**.

The health factor uses the liquidation threshold, not the LTV.

| Collateral | LTV (borrowing limit) | Partial liquidation threshold | Full liquidation threshold |
|---|---|---|---|
| BTC | 50% | 75% | ~83.3% |
| HYPE | 65% | 82.5% | ~88.3% |

*Source: Hyperliquid documentation and launch coverage (manual borrows went live on 18 September 2026). The full liquidation threshold is LTV + ⅔ × (1 − LTV). These parameters can change, so I check the app before acting.*

> Health factor (HF) = (BTC collateral value × 0.75 + HYPE collateral value × 0.825) ÷ USDC debt
> **Partial liquidation** starts when HF falls below 1.0.

Unlike many lending markets, Hyperliquid gives **HYPE the higher LTV and the higher threshold**: it treats HYPE as the safer collateral of the two. The debt is in USDC, so it does not shrink when prices fall. Every drop in BTC or HYPE pushes HF straight down.

### 11.3 Worked example (illustrative balances)

The balances below are examples; the thresholds are Hyperliquid's real ones. Before acting I swap in my actual balances.

- **Starting collateral:** $10,000, split 50/50 between BTC and HYPE. That gives a borrowing limit of $5,000 × 0.50 + $5,000 × 0.65 = **$5,750**.
- **Loan:** $4,000 USDC (40% of starting collateral, inside the $5,750 limit), spent 50/50 on BTC and HYPE and resupplied
- **After the loop:** $14,000 of collateral ($7,000 BTC + $7,000 HYPE) against $4,000 of debt
- **HF today:** (7,000 × 0.75 + 7,000 × 0.825) ÷ 4,000 = **2.76**

I stress-tested this against my scenarios. For HYPE I used two paths:

- **Beta path:** HYPE follows BTC with a beta of about **0.75**, the ratio seen in the latest sell-off.
- **HYPE-specific crash:** HYPE repeats its own past −65% to −73% drawdowns from its ~$97.7 high, which lands at **$26–34** regardless of BTC.

| Stress case | BTC | HYPE | Collateral value | Health factor |
|---|---|---|---|---|
| Today | $46,680 | $59.29 | $14,000 | **2.76** |
| Central bottom (beta path) | $38,000 | $50.8 | $11,697 | **2.31** |
| Bottom of zone (beta path) | $36,000 | $48.8 | $11,159 | **2.20** |
| Scenario C tail (beta path) | $33,000 | $45.7 | $10,345 | **2.04** |
| Scenario C tail + HYPE-specific crash | $33,000 | $26.4 | $8,065 | **1.57** |

What it would take to trigger partial liquidation with these numbers:

- **Both coins falling by the same percentage:** a 64% drop, to about **BTC $16,900 / HYPE $21.5**.
- **HYPE following BTC on the beta path:** BTC would need to reach about **$14,400**, with HYPE near $24.5.

Full liquidation would need prices to fall further still. Measured against the full thresholds, the worst case above sits at HF 1.72.

### 11.4 My rules

- **Keep HF at 1.5 or higher in the worst case.** The worst case here is BTC at $33,000 with HYPE crashing to $26.4. With Hyperliquid's thresholds, that limits the single loop to borrowing **about 43% of my starting collateral**. My example borrows 40% and ends at HF 1.57. Borrowing about 81% would be the point where HF hits exactly 1.0 in that stress, but the borrowing limit stops me well before that ($5,750, or 57.5%, for a 50/50 start).
- **HYPE is still the weak link, but because of its tail, not its threshold.** Hyperliquid treats HYPE more generously than BTC. The danger is HYPE's history of −65% to −73% drawdowns. In the worst row of the table, HYPE does most of the damage. Tilting the loop's purchases fully toward BTC (buying $4,000 of BTC instead of splitting it) lifts that worst case from HF 1.57 to **1.65**.
- **Defend by repaying, not by adding collateral.** If HF falls toward **1.6**, I repay part of the USDC loan. Adding more BTC or HYPE as collateral would only add more of the same asset that is already falling.
- **No second loop near the bottom.** The loop stays a single loop. If I want to buy at **$41,000, $38,000 and $36,000**, I use spare cash and supply it as new collateral. That raises HF instead of lowering it.
- **Borrowing cost.** Hyperliquid's USDC borrow rate depends on how much of the pool is borrowed, and it can jump during market stress. If the loop's interest cost rises above what I expect from holding the position, I unwind part of it.

---

## 12. Limitations

- **Accuracy:** every level I read from a screenshot is ±3%.
- **Data timing:** the Checkonchain and CryptoQuant series update daily and may be a day behind the TradingView prices. Some readings (for example, the "current quantile") do not quite match spot.
- **Fit to the past:** the quantile and standard-deviation bands are fitted to the history they describe. "Q5" describes the past and does not promise a floor.
- **Few cycles:** Bitcoin has had only 3–4 comparable bear markets, so every historical comparison here rests on a very small sample.
- **Regime change:** ETFs, corporate treasuries and custodial concentration may change how on-chain cost-basis models behave. CVDD already appears to be affected.
- **Not financial advice.** This report is my own analysis for my own trading.

---

## Appendix A: Levels Read from the Charts

| Chart | Measured level |
|---|---|
| Spot price | $46,680 |
| Recent wick low | ~$41,000 |
| Cycle high | ~$125,000 (Oct 2025) |
| Realised Price | $52,400–$54,100 (I use $53,800) |
| Realised Price Q5 / Q10 / Q25 | $46,000 / $51,000 / $70,800 |
| MVRV −1.0 standard deviation band | $48,900 |
| True Market Mean | ~$76,000–$78,000 |
| True Market Mean Q5 / Q10 | $45,900 / $50,600 |
| AVIV −1.0 / −1.5 standard deviation bands | $59,400 / $42,300 |
| Mean Reversion Q5 / Q10 / Q50 | $50,000 / $57,700 / $90,000 |
| Floor Price | ~$41,100 |
| CVDD | ~$51,000 |
| 4-Year MA | ~$66,800 |

## Appendix B: Formulas

- MVRV = Price ÷ Realised Price
- NUPL = 1 − Realised Price ÷ Price, so Price = Realised Price ÷ (1 − NUPL)
- AVIV = Price ÷ True Market Mean
- MVRV-floor bottom = Realised Price × (1 − drift) × historical MVRV low
- Drawdown bottom = cycle high × (1 − drawdown)
- Health factor = Σ(collateral value × liquidation threshold) ÷ USDC debt; partial liquidation when HF < 1
- Hyperliquid thresholds: partial = LTV + ½ × (1 − LTV) → BTC 75%, HYPE 82.5%; full = LTV + ⅔ × (1 − LTV) → BTC ~83.3%, HYPE ~88.3%
- Borrowing limit = Σ(collateral value × LTV), with LTV of 50% for BTC and 65% for HYPE
- Single-loop exposure = (starting collateral + loan) ÷ starting collateral
- Maximum loan for a target HF under stress = X ÷ (target HF − X) × starting collateral, where X = Σ(weight × LT × stressed price ÷ today’s price)
- HYPE beta path: HYPE price = 59.29 × (BTC price ÷ 46,680)<sup>0.75</sup>

## Appendix C: Figure Sources

| Figure | Chart | Source |
|---|---|---|
| 1–2 | BTC/USD weekly and daily | TradingView |
| 3, 7 | Realised Price and True Market Mean quantile regressions | Checkonchain |
| 4–5 | MVRV Z-Score, MVRV pricing bands | Checkonchain |
| 8 | True Market Mean and AVIV ratio bands | Checkonchain |
| 13–14 | Mean Reversion Index and bands | Checkonchain |
| 6, 9–12, 15–18 | NUPL, AVIV, Floor/Ceiling, 4-Year MA/BPT, CVDD, Adjusted MVRV, Sharpe Ratio, Bull-Bear Cycle, SOPR Ratio | CryptoQuant |
| 0 | Method summary | My own analysis |
| Section 11 | Hyperliquid lending parameters (LTV and liquidation thresholds) | Hyperliquid documentation (hyperliquid.gitbook.io) |
