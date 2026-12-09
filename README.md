# Infosys Ltd (NSE: INFY) — Intrinsic & Relative Valuation Model

A dynamic, institutional-grade corporate valuation of **Infosys Ltd** built in Microsoft Excel, combining a **10-Year Discounted Cash Flow (DCF)** model, **Comparable Company Analysis (Trading Comps)** across Tier-1 Indian IT peers, and a **3-Step DuPont & Ratio Analysis**.

> **Investment Takeaway:** At a Current Market Price (CMP) of **₹1,154**, Infosys trades at a discount across both intrinsic and peer-multiple methodologies, indicating **11.8% to 97.7% implied upside**.

---

## 📊 Valuation Summary (CMP: ₹1,154)

| Valuation Methodology | Key Benchmark / Assumption | Implied Share Price | Implied Upside | Signal |
| :--- | :--- | :---: | :---: | :---: |
| **DCF — Mid-Year Convention** | WACC: 10.29% \| Terminal Growth: 6.00% | **₹2,281** | +97.7% | Undervalued |
| **DCF — Normal-Year** | WACC: 10.29% \| Terminal Growth: 6.00% | **₹2,247** | +94.7% | Undervalued |
| **Trading Comps — P/E** | Peer Median: 20.83x | **₹1,679** | +45.5% | Undervalued |
| **Trading Comps — EV/EBIT** | Peer Median: 13.18x | **₹1,336** | +15.8% | Undervalued |
| **Trading Comps — EV/EBITDA** | Peer Median: 11.76x | **₹1,307** | +13.3% | Undervalued |
| **Trading Comps — EV/Revenue** | Peer Median: 2.93x | **₹1,290** | +11.8% | Undervalued |

---

## 🔍 Model Highlights & Methodology

* **Discounted Cash Flow (`DCF Model`):**
  * **10-Year FCFF Projection:** Forecasts EBIT, D&A, CapEx, and changes in Net Working Capital (NWC) to derive Free Cash Flow to Firm (₹31,004 Cr in Year 1 growing to ₹67,290 Cr in Year 10).
  * **Cost of Capital (WACC = 10.29%):** Derived via CAPM (`Rf` = 7.46%, `Rm` = 11.22%, Levered Beta = 0.79 → `Ke` = 10.41%) and post-tax Cost of Debt (`Kd` = 3.59% at a 26.4% effective tax rate) across a 98% Equity / 2% Debt capital structure.
  * **Discounting & Sensitivity:** Models both **Normal-Year** and **Mid-Year** discounting conventions alongside two-way sensitivity matrices stress-testing WACC (10.29%–13.29%) against Terminal Growth Rates (6.00%–9.00%).
* **Comparable Company Analysis (`COMP Analysis`):**
  * Benchmarks Infosys against **TCS, HCL Technologies, Wipro, and Tech Mahindra** across EV/Revenue, EV/EBITDA, EV/EBIT, and P/E multiples (evaluating Min, 25th Percentile, Median, Mean, 75th Percentile, and Max).
  * Adjusts Implied Enterprise Value for Net Cash (`Net Debt` of ₹(13,025) Cr) across 406 Cr diluted shares to compute implied equity values per share.
* **Fundamental & Risk Diagnostics:**
  * Includes historical financial statement normalization, common-size vertical analysis, profitability/liquidity/efficiency ratios, **DuPont ROE decomposition**, and regression-based **Beta estimation**.

## 📂 Repository Structure (`Infosys.xlsx`)

| Tab Name | Purpose |
| :--- | :--- |
| `DCF Model` | 10-year FCFF build, WACC, Mid-Year vs. Normal-Year valuation, and sensitivity tables |
| `COMP Analysis` | Indian IT peer benchmarking, percentile multiples, and implied share price chart |
| `BETA Calculation` | Market regression and levered/unlevered beta computation |
| `DuPont Model` | ROE breakdown across Net Profit Margin, Asset Turnover, and Equity Multiplier |
| `Ratios Analysis` | Liquidity, solvency, efficiency, and profitability metrics |
| `Common Size Statement` | Vertical analysis of Income Statement and Balance Sheet line items |
| `Historical Financial Statement` | Normalized multi-year historical financials |
| `Calculation` / `Data Sheet` / `Manual Data` | Supporting schedules, driver assumptions, and raw market inputs |

---

## 🛠 Tools & Skills Demonstrated
`Financial Modeling` • `DCF Valuation` • `Comparable Company Analysis` • `WACC & CAPM` • `Sensitivity Analysis` • `DuPont Analysis` • `Microsoft Excel`
