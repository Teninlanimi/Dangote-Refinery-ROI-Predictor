# Pricing a refinery with one profitable half-year: a market-linked scenario model for the Dangote Petroleum Refinery IPO

**Author:** Teninlanimi Faith Olajide

**Code and data:** [github.com/Teninlanimi/Dangote-Refinery-ROI-Predictor](https://github.com/Teninlanimi/Dangote-Refinery-ROI-Predictor)

**Live app:** [dangote-refinery-roi-predictor.vercel.app](https://dangote-refinery-roi-predictor.vercel.app)

*Working paper, December 2026*

## Abstract

The Dangote Petroleum Refinery initial public offering prices 4.1 billion shares at ₦525, valuing the company at about ₦63.1 trillion ($48.1 billion). The refinery has a single profitable half-year behind it, so its value cannot be extrapolated from its own earnings history. This paper builds a transparent scenario model that anchors bull, base and bear cases on the audited FY2025 results of two listed sister companies, Dangote Cement and Dangote Sugar, and on the refinery's H1 2026 results.

The model is then linked to the market through a validated data pipeline. Revenue scales with Brent crude, net margin moves with the 3-2-1 crack spread, and the exit exchange rate starts from the current naira rate.

The offer implies 13.3 times annualised H1 2026 profit, close to Dangote Cement's 13.5 times. On offer-date inputs, the probability-weighted three-year return is +55.4% in naira and +23.3% in US dollars. With market data to 17 November 2026, a crack spread 13.8% below its H1 2026 average cuts the projected net margin by 2.7 percentage points and lowers the expected return to +30.3% in naira and +0.3% in dollars. Code, data and a live implementation are public.

## 1. Introduction

The Dangote Petroleum Refinery offer asks retail investors to price a 650,000 barrel-per-day refinery that lost $1.51 billion in 2024 and $476 million in 2025, then earned $1.8 billion in H1 2026. One profitable half-year is too short a record for trend-based forecasting, and too volatile a business for a single point estimate.

Two features of the setting make a structured alternative possible. First, two other Dangote companies trade on the same exchange under the same management and currency exposure, and their recent results bracket what can go right and wrong: Dangote Cement doubled its profit as it cut debt, while Dangote Sugar lost money as foreign-exchange and finance costs absorbed its margin. Second, the inputs that most move a refinery's earnings, crude and product prices and the exchange rate, are observable daily.

The paper makes three contributions:

1. **An anchored scenario model.** Bull, base and bear cases take their margins and multiples from documented benchmarks rather than from assumption, and report returns in both naira and US dollars.
2. **A market link grounded in refining economics.** Revenue follows Brent, but net margin follows the 3-2-1 crack spread, calibrated only on the refinery's own reported H1 2026 figures. This prevents a rise in crude prices alone from inflating projected profit.
3. **A validated, reproducible data system.** A scheduled pipeline fetches four public series twice a day, applies range, jump and freshness checks before storage, and publishes every run and check alongside the model's output.

Section 2 describes the offer and the benchmarks, Section 3 the data and pipeline, Section 4 the method, and Section 5 the results. Section 6 discusses limitations.

## 2. Background

### 2.1 The offer

The SEC-approved offer comprises 4.1 billion ordinary shares at ₦525, open from 14 September to 27 October 2026, with listing on the Nigerian Exchange expected in November or December 2026 [1–4]. The company has 120.13 billion registered shares. The prospectus quotes the price as $0.40, which implies ₦1,312.5 per dollar; at that rate the offer values the equity at ₦63.1 trillion, or $48.1 billion. A $2.5 billion private placement in July 2026 was priced lower, at $0.35 a share, and the offer allows up to 30% additional shares if oversubscribed [1].

### 2.2 The refinery's record

The refinery reported losses of $1.51 billion in 2024 and $476 million in 2025 during start-up. In H1 2026 it reported $14.4 billion of revenue, $2.6 billion of gross profit and $1.8 billion of net income, a 12.5% net margin, with about $3.65 billion of debt [5]. Annualised, H1 2026 implies $28.8 billion of revenue and $3.6 billion of net income a year.

### 2.3 Sister-company benchmarks

| Company (FY2025) | Revenue | Net result | Net margin | Other | Role |
| --- | --- | --- | --- | --- | --- |
| Dangote Cement [6, 7] | ₦4.31 trillion | ₦1.01 trillion profit | 23.6% | 42.3% return on equity; 13.5× P/E | Bull anchor |
| Dangote Sugar [8–10] | ₦829 billion | ₦64.1 billion loss | −7.7% | ₦175 billion finance costs | Bear anchor |

Cement shows a Dangote company with pricing power and falling debt; Sugar shows how currency and finance costs can erase a Dangote company's margin. Both trade on the same exchange, under the same group, and with the same naira exposure as the refinery will.

### 2.4 Refining economics

A refinery's revenue rises and falls with product prices, which track crude, but its gross margin is the gap between product prices and crude cost. The industry's standard summary of that gap is the 3-2-1 crack spread: the value of two barrels of petrol and one of diesel, less three barrels of crude, per barrel of crude. A model that holds net margin fixed while revenue tracks crude implicitly assumes the spread widens one-for-one with crude, which overstates profit when crude rallies and margins are squeezed.

## 3. Data

### 3.1 Sources

Company and offer figures come from the prospectus-based public record as of 13 October 2026 [1–10] and are kept in one module of the code so every assumption can be audited. Market data come from four public daily series:

| Series | Unit | Source |
| --- | --- | --- |
| Brent crude spot | $ per barrel | US EIA via FRED, DCOILBRENTEU [11] |
| New York Harbor conventional regular petrol | $ per gallon | US EIA via FRED, DGASNYH [12] |
| New York Harbor ultra-low-sulfur No. 2 diesel | $ per gallon | US EIA via FRED, DDFUELNYH [13] |
| Naira per US dollar | ₦ per $ | ExchangeRate-API open access [14] |

Product prices are converted at 42 gallons per barrel. New York Harbor serves as a liquid Atlantic-basin proxy for the product markets the refinery prices against; Section 6 discusses this choice.

### 3.2 Pipeline

A scheduled job runs twice a day. For each series it fetches observations since the last stored date (or from 1 January 2026 on the first run), applies the checks below, writes accepted values to PostgreSQL, and logs the run and every check outcome. Each series is processed in its own transaction, so an outage in one source cannot block or roll back another. The same code runs on SQLite locally, and 35 automated tests cover the checks, parsing, ingestion, the model and the web application.

### 3.3 Data-quality checks

- **Range:** values outside a plausible band are rejected (Brent $10–250 per barrel; petrol and diesel $0.50–8 per gallon; ₦300–5,000 per dollar). This catches unit and currency errors, not market moves.
- **Jump:** a move larger than 15% (Brent), 20% (products) or 10% (naira) from the previous stored value is stored but flagged.
- **Freshness:** the newest observation is flagged if older than 7 days (oil) or 4 days (naira).
- **Fetch:** an unreachable source or an empty response is logged as a failure for that series only.

### 3.4 Dataset

The first run, on 20 November 2026, stored 666 observations: 223 Brent prices, 221 each for petrol and diesel (2 January to 17 November 2026), and the first naira rate (₦1,352.93 per dollar on 20 November). No value was rejected. Two Brent observations were flagged by the jump check: −15.4% on 17 April and +18.0% on 2 October 2026. Both were kept, consistent with the volatile year shown below; the 3-2-1 spread could be computed on 218 days where all three oil prices were published.

![Figure 1: monthly average Brent crude and 3-2-1 crack spread, 2026, with H1 2026 averages](figures/figure1-brent-crack-spread.png)

*Figure 1. US EIA spot prices via FRED (DCOILBRENTEU, DGASNYH, DDFUELNYH), monthly averages of the pipeline's stored daily values, 2 January to 17 November 2026.*

The spread moved largely independently of crude: it peaked in July while Brent sat below its H1 average, and fell sharply in October while Brent reached its 2026 high.

## 4. Method

### 4.1 Valuation

Each scenario *s* sets annual revenue *R*, net margin *m*, earnings growth *g*, exit price-to-earnings multiple *PE* and dividend payout *q*. With *S* = 120.13 billion shares and holding period *h* years, year-one profit, exit value per share and dividends per share (all in dollars) are:

$$
NI_1 = R \, m, \qquad P_h = \frac{NI_1 (1+g)^{h-1} \, PE}{S}, \qquad D_h = \sum_{y=2}^{h} \frac{NI_1 (1+g)^{y-1} \, q}{S}
$$

Dividends start in year two and are paid only out of profit. Because shareholders cannot lose more than they invested, the exit value per share is floored at zero: a scenario whose earnings turn negative ends in a total loss of −100%, not a negative price. The multiple is held constant, so growth rather than re-rating drives value. Exit values convert to naira at a rate that depreciates by *d* a year from a starting rate *X*₀:

$$
X_h = X_0 (1+d)^h, \qquad \mathrm{ROI}_{\mathrm{NGN}} = \frac{(P_h + D_h)\,X_h - 525}{525}, \qquad \mathrm{ROI}_{\mathrm{USD}} = \frac{(P_h + D_h) - 525/1312.5}{525/1312.5}
$$

The entry cost is fixed at ₦525 converted at the offer rate of ₦1,312.5 per dollar. The default depreciation is *d* = 8% a year.

### 4.2 Scenarios

| Scenario | Anchor | Revenue ($bn) | Net margin | Growth | Exit P/E | Payout | Weight |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Bull | Dangote Cement FY2025 | 32.0 | 18% | 18% | 14× | 35% | 25% |
| Base | Refinery H1 2026 run-rate | 28.8 | 12% | 12% | 12× | 25% | 50% |
| Bear | Dangote Sugar FY2025 | 26.0 | 5% | 5% | 8× | 0% | 25% |

The bull margin moves toward Cement's 23.6% and its multiple sits just above Cement's 13.5×. The base case holds the H1 2026 run-rate with a modest discount to Cement's multiple. The bear margin goes halfway from the refinery's 12.5% toward Sugar's −7.7%, with no dividend and a compressed multiple. The expected return is the probability-weighted average across the three scenarios.

$$
\mathbb{E}[\mathrm{ROI}] = 0.25\,\mathrm{ROI}_{\mathrm{bull}} + 0.50\,\mathrm{ROI}_{\mathrm{base}} + 0.25\,\mathrm{ROI}_{\mathrm{bear}}
$$

### 4.3 Market links

When live data are used, three inputs change, each measured against H1 2026, the half-year the run-rate comes from.

**Revenue follows Brent.** With *c* the ratio of the latest Brent price to its H1 2026 average, every scenario's revenue becomes *R* × *c*.

**Net margin follows the crack spread.** Let *ρ* be the ratio of the latest 3-2-1 spread CS (petrol and diesel prices in dollars per gallon, 42 gallons to the barrel) to its H1 2026 average. Using only the refinery's reported H1 2026 figures, annualised (revenue $28.8bn, gross profit $5.2bn, net income $3.6bn), gross profit scales with the spread while the $1.6bn of costs between gross profit and net income stay fixed in dollars:

$$
\begin{aligned}
\mathrm{CS}_t &= \tfrac{1}{3}\left(2 \cdot 42\, p^{\mathrm{petrol}}_t + 42\, p^{\mathrm{diesel}}_t - 3\, p^{\mathrm{Brent}}_t\right), \qquad c = \frac{p^{\mathrm{Brent}}_t}{\overline{p}^{\,\mathrm{Brent}}_{\mathrm{H1}}}, \qquad \rho = \frac{\mathrm{CS}_t}{\overline{\mathrm{CS}}_{\mathrm{H1}}} \\
m_{\mathrm{live}} &= \frac{5.2\,\rho - 1.6}{28.8\,c}, \qquad \Delta m = \max\!\left(-0.10,\ \min\!\left(0.10,\ m_{\mathrm{live}} - 0.125\right)\right)
\end{aligned}
$$

The shift Δ*m*, capped at ±10 percentage points, is added to every scenario's margin. When *c* rises with *ρ* unchanged, the margin falls and profit stays roughly flat; a wider spread raises profit.

**The exchange rate starts today.** The starting rate *X*₀ becomes the latest naira rate instead of ₦1,312.5, while the entry cost stays at the offer rate. Naira weakness since the offer therefore raises naira returns without changing dollar returns.

## 5. Results

### 5.1 What the price implies

At ₦525 the equity is worth $48.1 billion, which is 13.3 times the refinery's annualised H1 2026 net income of $3.6 billion. Dangote Cement traded at 13.5 times earnings in March 2026 [6]. The offer therefore prices the refinery as if its earnings were as durable as Cement's, after one profitable half-year and with $3.65 billion of debt.

### 5.2 Offer-date returns

On offer-date inputs and a three-year hold, the bull case returns +208.0% in naira and +144.5% in dollars, the base case +41.8% and +12.5%, and the bear case −69.9% and −76.1%. The probability-weighted expected return is +55.4% in naira (+15.8% a year) and +23.3% in dollars (+7.2% a year). Over one year, before any dividend and with little earnings growth, the expected return is negative: −2.2% in naira and −9.5% in dollars.

Naira returns exceed dollar returns in every case because the exit value converts at a weaker naira. The dollar figures are the better guide to the business itself.

### 5.3 Market-adjusted returns

With data to 17 November 2026, Brent was $92.94, 1.6% above its H1 2026 average of $91.50 (*c* = 1.016). The 3-2-1 crack spread was $29.55 per barrel against an H1 2026 average of $34.29 (*ρ* = 0.862). The naira traded at ₦1,352.93 per dollar on 20 November, 3.1% weaker than the offer rate.

The narrower spread dominates. It lowers the projected net margin by 2.7 percentage points in every scenario, cutting base-case year-one profit from $3.46 billion to $2.74 billion. The expected three-year return falls to +30.3% in naira and +0.3% in dollars; the base case turns negative in dollars (−11.0%).

![Figure 2: three-year return by scenario, offer-date vs market-adjusted inputs, in naira and US dollars](figures/figure2-returns-by-scenario.png)

*Figure 2. Model output, three-year hold, 8% annual naira depreciation; expected = 25/50/25 weighting of bull, base and bear. Market-adjusted inputs: Brent and products to 17 November 2026, naira to 20 November 2026.*

### 5.4 Sensitivity

Holding revenue at the run-rate, growth at 10% and payout at 25%, the three-year naira return breaks even at roughly a 12% net margin with an exit multiple near 9×, or an 8% margin with a multiple near 13×. At a 4% margin, no multiple up to 16× recovers the offer price. The grid uses offer-date inputs and 8% annual naira depreciation.

![Figure 3: three-year naira return by net margin and exit P/E multiple](figures/figure3-sensitivity.png)

*Figure 3. Model output (sensitivity grid), three-year hold, 8% annual naira depreciation, offer-date inputs.*

## 6. Discussion and limitations

The central finding is that the offer leaves little room for disappointment. At 13.3 times annualised profit, the price assumes a cement-like multiple, and the expected dollar return depends heavily on the bull case. A refining margin modestly below its H1 2026 level, as observed in November 2026, removes most of the expected dollar return. Naira returns look healthier mainly because of assumed currency depreciation, which compensates a naira investor for inflation rather than reflecting the business.

The crack-spread link changes conclusions, not just decimals. Under the naive alternative, where margin is fixed and revenue tracks Brent, the 1.6% rise in Brent would have raised projected profit; the spread-based link instead lowers it, because product prices did not keep pace with crude.

The model has known limits:

- **Proxy prices.** New York Harbor product prices stand in for the markets Dangote sells into, and a 3-2-1 yield is not its product slate, which also includes jet fuel, LPG and polypropylene. Using ratios to an H1 2026 baseline rather than price levels reduces, but does not remove, this mismatch.
- **Margin capture.** Gross profit is assumed to move in proportion to the benchmark spread, with other costs fixed in dollars. Domestic pump-price pressure, crude-supply arrangements with NNPC and naira-denominated crude purchases can change how much of the spread the refinery keeps.
- **Exchange rate.** The free FX series is a market mid-rate with no history before the first run; it does not capture gaps between official and parallel rates.
- **Capital structure.** The greenshoe of up to 30% more shares, dilution when the private-placement lock-up ends, taxes and debt repayment are not modelled.
- **Simplicity.** Scenario weights are judgemental, multiples are held constant, and the margin and multiple grid is linear. The model is a framework for stress-testing the price, not a forecast.

## 7. Conclusion

Anchoring scenarios on listed sister companies gives a disciplined way to value a company with almost no earnings history, and linking margins to the crack spread rather than to crude keeps the model consistent with how refineries earn money. Applied to the Dangote Petroleum Refinery offer, the framework shows a price that already assumes cement-like durability, an expected return of +55.4% in naira and +23.3% in dollars on offer-date inputs, and a sharp fall in the dollar return to +0.3% when the November 2026 refining margin is applied. Extensions include a regional product-price benchmark, a crude-cost term for naira-denominated supply, and back-testing the scenario ranges once listed trading begins.

### Data and code availability

The code, tests, pipeline and deployment configuration are open source at [github.com/Teninlanimi/Dangote-Refinery-ROI-Predictor](https://github.com/Teninlanimi/Dangote-Refinery-ROI-Predictor) [15]. A live implementation at [dangote-refinery-roi-predictor.vercel.app](https://dangote-refinery-roi-predictor.vercel.app) updates the market inputs twice a day, publishes every pipeline run and data check, and offers the full price history as CSV. The market-data results in Section 5.3 use observations up to 17 November 2026 (oil) and 20 November 2026 (naira); re-running the model on later data will give different market-adjusted figures.

### Disclaimer

This is an educational scenario analysis, not investment advice. An offer price is not a fair value, and shares can lose money.

## References

1. Daba Research. Dangote IPO tracker (verified 13 October 2026). [dabafinance.com/en/dangote-ipo](https://dabafinance.com/en/dangote-ipo)
2. Reuters. Nigeria's Dangote refinery IPO to raise between $1.55 and $1.8 billion, sources say (4 September 2026). [reuters.com](https://www.reuters.com/business/energy/nigerias-dangote-refinery-ipo-raise-between-155-18-bln-sources-2026-09-04/)
3. CNBC Africa. Nigeria's Dangote oil refinery signs IPO documents before landmark share sale (8 September 2026). [cnbcafrica.com](https://www.cnbcafrica.com/2026/nigerias-dangote-oil-refinery-signs-ipo-documents-before-landmark-share-sale)
4. Dangote Petroleum Refinery. Public offer page. [ipo.dangote.com](https://ipo.dangote.com/)
5. Nigeria Housing Market. Dangote refinery rebounds from about $2bn of losses to $1.82bn H1 2026 profit (September 2026). [nigeriahousingmarket.com](https://www.nigeriahousingmarket.com/news/dangote-refinery-1-82bn-profit-two-year-loss)
6. Proshare. Dangote Cement FY 2025: debt halved, profit doubled (March 2026). [proshare.co](https://proshare.co/articles/dangote-cement-fy-2025-debt-halved-profit-doubled-as-deleveraging-delivers-nigerias-first-trillion-naira-cement-earnings)
7. Business Insider Africa. Dangote Cement reports record $730m profit in 2025 (March 2026). [africa.businessinsider.com](https://africa.businessinsider.com/local/markets/dangote-cement-reports-record-dollar730m-profit-in-2025-accelerates-pan-african/4ddsn2l)
8. NairaMetrics. Dangote Sugar narrows 2025 losses as 50kg sales hit ₦807 billion (4 March 2026). [nairametrics.com](https://nairametrics.com/2026/03/04/dangote-sugar-narrows-2025-losses-as-50kg-sales-hit-n807-billion-lagos-leads/)
9. Proshare. Dangote Sugar Plc FY 2025: revenue growth, margin recovery and the prolonged journey back to stability. [proshare.co](https://proshare.co/articles/dangote-sugar-plc-fy-2025-revenue-growth-margin-recovery-and-the-prolonged-journey-back-to-stability)
10. Dangote Sugar Refinery Plc. FY 2025 audited accounts (3 March 2026). [sugar.dangote.com](https://sugar.dangote.com/wp-content/uploads/2026/03/DSR-Plc-FY-2025-Accounts.pdf)
11. U.S. Energy Information Administration. Crude Oil Prices: Brent – Europe [DCOILBRENTEU], retrieved from FRED, Federal Reserve Bank of St. Louis. [fred.stlouisfed.org/series/DCOILBRENTEU](https://fred.stlouisfed.org/series/DCOILBRENTEU)
12. U.S. Energy Information Administration. Conventional Gasoline Prices: New York Harbor, Regular [DGASNYH], retrieved from FRED. [fred.stlouisfed.org/series/DGASNYH](https://fred.stlouisfed.org/series/DGASNYH)
13. U.S. Energy Information Administration. Ultra-Low-Sulfur No. 2 Diesel Fuel Prices: New York Harbor [DDFUELNYH], retrieved from FRED. [fred.stlouisfed.org/series/DDFUELNYH](https://fred.stlouisfed.org/series/DDFUELNYH)
14. ExchangeRate-API. Open access endpoint documentation. [exchangerate-api.com/docs/free](https://www.exchangerate-api.com/docs/free)
15. Olajide, T. F. Dangote Refinery ROI Predictor, source code (2026). [github.com/Teninlanimi/Dangote-Refinery-ROI-Predictor](https://github.com/Teninlanimi/Dangote-Refinery-ROI-Predictor)
