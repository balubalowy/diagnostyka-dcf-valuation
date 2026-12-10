# Equity valuation and 3-statement modeling: Diagnostyka S.A. (XWAR:DIA)

Methodological showcase and chart gallery from a full 3-statement DCF and relative valuation model built for **Diagnostyka S.A.** (Warsaw Stock Exchange: `DIA`), maintained within the student-run equity fund **Hossa ProCapital** at Wroclaw University of Economics and Business.

Because operating assumptions and market inputs evolve with every quarterly earnings release, this repository focuses on **model architecture, valuation methodology, sensitivity design, and visual reporting** using an illustrative snapshot (3Q26 update). The raw working Excel file is maintained internally for fund portfolio rebalancing.

> **Disclaimer:** Educational and analytical research project prepared within the non-profit student association Hossa ProCapital. Nothing in this repository constitutes investment advice, a financial recommendation, or a solicitation to buy or sell any securities.

<p align="center">
  <img src="assets/01_model_cover.png" width="880" alt="Model cover sheet showing the 9-tab architecture and formatting conventions">
</p>

## Model architecture

The workbook follows a strict 9-tab separation between inputs, financial statements, cost of capital, valuation engines, and presentation outputs, paired with standard institutional color coding (**Blue** for hardcoded inputs, **Black** for in-sheet formulas, **Green** for cross-sheet links, **Red** for integrity checks and warnings).

| Tab | Role in the model |
| :--- | :--- |
| **1. Cover (`Strona tytulowa`)** | Valuation date, author metadata, interactive sheet index, color-coding legend, and legal disclaimer |
| **2. Assumptions (`Zalozenia`)** | Bottom-up operating drivers: B2B and B2C test volumes, ARPU trajectories, labor/material/service cost ratios, organic CAPEX, and NWC days |
| **3. Financial statements (`Sprawozdania finansowe`)** | Integrated 3-statement forecast (Income Statement, Balance Sheet, Cash Flow Statement) across historical actuals (`2022R-2025R`) and explicit projection (`2026P-2035P`), including quarterly seasonality (`1Q25R-4Q26P`) |
| **4. WACC (`WACC`)** | CAPM cost of equity, after-tax cost of debt, capital structure weights, and constant WACC benchmark used for discounting and ROIC spread checks |
| **5. DCF model (`Model DCF`)** | Unlevered FCFF schedule (`4Q26-2035P`), Gordon Growth terminal value, present value discounting, and EV-to-Equity bridge (cash, tax assets, gross debt, and non-controlling interests) |
| **6. Peer multiples (`Wycena porownawcza`)** | Comparable companies multiple valuation cross-checked against analyst consensus (Koyfin) |
| **7. Sensitivity analysis (`Analiza wrazliwosci`)** | Two-layer stress testing: valuation parameter sensitivity (`WACC`, `g`, `FCFF`, net debt) and bottom-up operational driver tornado (`labor`, `materials`, `services`, `CAPEX`, `ARPU`, `volume`) |
| **8. Valuation summary (`Podsumowanie wyceny`)** | Blended 90/10 valuation (90% DCF / 10% peer multiples), football field comparison, and full target-price revision log across quarterly updates |
| **9. Charts (`Wykresy`)** | Standardized visual output layer formatted in a unified monochrome-green research palette |

```mermaid
graph LR
    A["Operating drivers<br/>(B2B/B2C volumes, ARPU, costs)"] --> B["Integrated 3-statement model<br/>(P&L, Balance Sheet, Cash Flow)"]
    B --> C["Unlevered FCFF<br/>(4Q26 - 2035P + TV)"]
    D["WACC & Capital Structure"] --> C
    C --> E["EV -> Equity Bridge<br/>(Cash, Gross Debt, NCI)"]
    F["Peer Multiples"] --> G["Blended Valuation (90/10)<br/>& Revision Tracking"]
    E --> G
    E --> H["Dual Tornado Sensitivity<br/>(DCF & Operational Drivers)"]
```

## Valuation methodology and key outputs

### 1. EV-to-Equity bridge and valuation ranges (football field)

Enterprise Value is derived by discounting explicit FCFF (`4Q26-2035P`) and terminal value, then bridged to implied equity value per share by adding cash and tax assets and deducting gross debt and minority interests (NCI). The football field cross-checks the DCF sensitivity band (`WACC +/-0.75 pp`, `g +/-0.50 pp`) against peer multiples, analyst consensus, the 52-week GPW trading range, and the blended 90/10 valuation.

<p align="center">
  <img src="assets/02_ev_to_equity_bridge.png" width="48%" alt="EV to DCF share price bridge">
  <img src="assets/03_valuation_football_field.png" width="48%" alt="Valuation football field comparison">
</p>

### 2. Dual-layer sensitivity (parameter vs operational tornado)

Instead of stopping at a standard `WACC x g` table, the model runs two separate tornado charts: one isolating macro and valuation parameters (`WACC`, `g`, `FCFF path`, `net debt`) and a second tracing direct operational risk from the income statement (labor costs, materials and energy, external services, organic CAPEX, B2B/B2C ARPU, and total test volume) straight to implied share price.

<p align="center">
  <img src="assets/04_dcf_parameter_sensitivity.png" width="48%" alt="DCF parameter sensitivity tornado">
  <img src="assets/05_operational_tornado.png" width="48%" alt="Operational driver tornado sensitivity">
</p>

### 3. Living model tracking and revision audit trail

Every quarterly update is logged against the live market price (`DIA.WA`) to preserve accountability across model iterations - from the initial base report (`02.2026`) through annual, 2Q26, one-pager, full report, and 3Q26 updates (`12.2026`).

<p align="center">
  <img src="assets/06_price_vs_model_history.png" width="48%" alt="DIA.WA share price vs rolling model valuation">
  <img src="assets/07_target_price_revisions.png" width="48%" alt="History of fund model target prices vs GPW price">
</p>

### 4. Capital efficiency, cash generation, and profitability

Terminal value plausibility is verified through the economic profit spread (**ROIC vs WACC**), cash conversion (**CFO vs organic CAPEX vs FCFF**), multi-year margin trajectories (**EBITDA, EBIT, Net Margin**), and P&L unit economics (how 100 PLN of revenue flows down to net income).

<p align="center">
  <img src="assets/08_roic_vs_wacc_spread.png" width="48%" alt="ROIC vs constant WACC value creation spread">
  <img src="assets/09_cash_generation_fcff.png" width="48%" alt="Cash generation: CFO, organic CAPEX, and FCFF">
</p>
<p align="center">
  <img src="assets/10_profitability_margins.png" width="48%" alt="EBITDA, EBIT, and net margin trajectory">
  <img src="assets/12_unit_economics_100pln.png" width="48%" alt="Revenue breakdown per 100 PLN in 2025R">
</p>

<details>
<summary>Additional analytical charts (channel drivers, seasonality, market share, ownership)</summary>

<br/>

<p align="center">
  <img src="assets/13_revenue_mix_b2b_b2c.png" width="48%" alt="Revenue mix B2B vs B2C">
  <img src="assets/14_arpu_b2b_b2c.png" width="48%" alt="Average revenue per test B2B vs B2C">
</p>
<p align="center">
  <img src="assets/11_quarterly_ebitda_margin.png" width="48%" alt="Quarterly reported EBITDA margin seasonality">
  <img src="assets/15_market_share_poland.png" width="48%" alt="Private laboratory diagnostics market share in Poland">
</p>
<p align="center">
  <img src="assets/16_shareholder_structure.png" width="52%" alt="Diagnostyka shareholder structure 3Q26">
</p>

</details>

## Author

- **Bartosz Drobisz** - Economic Analytics student (Wroclaw University of Economics and Business), Investment Committee Member & Financial Analyst at Hossa ProCapital.
- GitHub: [github.com/balubalowy](https://github.com/balubalowy) | LinkedIn: [linkedin.com/in/bartoszdrobisz](https://www.linkedin.com/in/bartoszdrobisz) | ORCID: [0009-0008-2296-9791](https://orcid.org/0009-0008-2296-9791)
