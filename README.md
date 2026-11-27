# Hindustan Unilever Ltd. – Financial Analysis & Valuation

## Project Overview

This project presents a fundamental financial analysis and valuation of **Hindustan Unilever Limited (HUL)** using historical financial statements, financial ratio analysis, Discounted Cash Flow (DCF) valuation and Trading Comparables.

The objective is to understand the company's financial performance, evaluate its profitability and financial position, estimate its intrinsic value and compare the valuation with selected FMCG industry peers.

The analysis is prepared in Microsoft Excel and uses historical financial information, market data and clearly stated valuation assumptions.

## Objectives

- Analyse HUL's financial performance over five financial years (FY2021–FY2025).
- Evaluate profitability, liquidity, solvency and operating efficiency.
- Prepare historical and forecast financial statements.
- Estimate the cost of equity using CAPM.
- Calculate the Weighted Average Cost of Capital (WACC).
- Estimate the company's beta using historical stock and market returns.
- Determine intrinsic value using the DCF method.
- Compare HUL with selected FMCG companies using trading multiples.
- Perform sensitivity analysis using WACC and terminal growth assumptions.

## Company and Peer Selection

**Company under valuation:** Hindustan Unilever Limited

**Selected comparable companies:**
- Dabur India Limited
- Nestlé India Limited
- Marico Limited

These companies were selected as FMCG industry peers for relative valuation and comparison.

## Workbook Structure

The Excel workbook contains the following sheets:

| Sheet | Purpose |
|---|---|
| Raw Data | Historical financial and market data |
| Sources | Data sources and valuation assumptions |
| Assumptions | Historical and forecast operating assumptions |
| Financial Statements | Historical and projected financial statements |
| Key Financial Ratios | Profitability, liquidity, solvency and efficiency ratios |
| PPE Schedule | Property, plant and equipment and depreciation forecast |
| WACC | Capital structure and cost of capital calculation |
| Beta | Historical return analysis and regression output |
| DCF | Discounted cash flow valuation and sensitivity analysis |
| Comps Table | Peer comparison and relative valuation |

## Methodology

### 1. Historical Financial Analysis

Historical financial information for FY2021–FY2025 is used to evaluate the company's financial performance.

The analysis includes:

- Gross Profit Margin
- EBITDA Margin
- EBIT Margin
- Net Profit Margin
- Return on Equity (ROE)
- Return on Assets (ROA)
- Return on Capital Employed (ROCE)
- Current Ratio and Quick Ratio
- Debt-to-Equity Ratio
- Interest Coverage Ratio
- Asset Turnover
- Inventory Turnover
- Days Inventory Outstanding (DIO)
- Days Sales Outstanding (DSO)
- Days Payable Outstanding (DPO)
- Cash Conversion Cycle

### 2. Financial Forecasting

Historical financial performance is used as the basis for forecasting future financial results.

Key assumptions include:

- Revenue growth
- Cost of goods sold as a percentage of revenue
- Employee expenses
- Other operating expenses
- Finance costs
- Tax rate
- Working capital requirements
- Capital expenditure
- Depreciation

A five-year explicit forecast period from FY2026 to FY2030 is used in the DCF valuation.

### 3. Beta Estimation

Beta is estimated using historical weekly stock returns of Hindustan Unilever Limited and weekly returns of the BSE Sensex.

The analysis uses:
- Historical period: 1 April 2021 to 31 March 2025
- Return frequency: Weekly
- Return calculation: Logarithmic returns
- Method: Linear regression

Regression model:

Beta = Covariance (HUL Returns, Market Returns) / Variance (Market Returns)

**Estimated Beta: 0.6558**

The regression has an R-squared of approximately 0.1706, based on 207 matched weekly observations.

### 4. Cost of Equity – CAPM

The Capital Asset Pricing Model is used to estimate the cost of equity.

**Formula:**

Cost of Equity = Risk-Free Rate + Beta × Market Risk Premium

Key inputs:
- Risk-free rate: 6.70%
- Beta: 0.6558
- Market risk premium: 6.85%

**Estimated Cost of Equity: 11.19%**

### 5. Weighted Average Cost of Capital (WACC)

WACC is calculated using the market value of equity and the debt value used in the model.

**Formula:**

WACC = (Equity Weight × Cost of Equity) + (Debt Weight × After-Tax Cost of Debt)

Key outputs:
- Debt weight: 0.315%
- Equity weight: 99.685%
- Pre-tax cost of debt: 23.97%
- Tax rate: 25.20%
- After-tax cost of debt: 17.93%

**Estimated WACC: 11.21%**

### 6. Discounted Cash Flow (DCF) Valuation

The DCF model estimates the intrinsic value of HUL by discounting projected free cash flows and terminal value to the valuation date.

**Free Cash Flow calculation:**

FCF = NOPAT + Depreciation − Capital Expenditure + Working Capital Cash Flow Impact

**Terminal Value calculation:**

Terminal Value = Final Year FCF × (1 + Terminal Growth Rate) / (WACC − Terminal Growth Rate)

The valuation uses:
- WACC: 11.21%
- Terminal growth rate: 4.50%
- Tax rate: 25.20%
- Explicit forecast period: FY2026–FY2030

### 7. Trading Comparables Valuation

Relative valuation is performed using three selected FMCG peers.

The analysis considers:
- Price-to-Earnings (P/E)
- Enterprise Value to EBITDA (EV/EBITDA)
- Enterprise Value to EBIT (EV/EBIT)

Median peer multiples are applied to HUL's financial metrics to estimate implied share prices.

## Key Valuation Results

### DCF Valuation

| Particulars | Value |
|---|---:|
| Current Market Price | ₹2,222.45 |
| Estimated WACC | 11.21% |
| Terminal Growth Rate | 4.50% |
| DCF Enterprise Value | ₹180,072.58 Cr |
| DCF Equity Value | ₹184,495.58 Cr |
| Intrinsic Value per Share | ₹785.09 |
| Upside / Downside | -64.67% |

Based on the DCF assumptions, the estimated intrinsic value is below the market price used in the model.

### Trading Comparables

| Valuation Method | Implied Share Price |
|---|---:|
| Median P/E | ₹2,233.01 |
| Median EV/EBITDA | ₹2,331.46 |
| Median EV/EBIT | ₹2,367.02 |

The relative valuation results are higher than the DCF estimate, indicating a significant difference between the intrinsic valuation and peer-multiple valuation.

## Sensitivity Analysis

A two-variable sensitivity analysis is included in the DCF sheet.

The analysis evaluates how changes in:
- Weighted Average Cost of Capital (WACC)
- Perpetual Growth Rate

affect the estimated intrinsic value of HUL.

This helps understand the sensitivity of the valuation to changes in discount rates and long-term growth assumptions.

## Data Sources

The project uses the following sources, as referenced in the workbook:

- Capitaline – Historical financial statement data
- Hindustan Unilever Investor Relations – Annual reports
- BSE India – Historical market price information
- Yahoo Finance – Historical stock and market index data used for beta estimation
- Macrotrends – Indian 10-year government bond yield reference
- IBEF – Indian FMCG industry information
- Incwert – Equity risk premium reference
- World Bank – India GDP growth information
- Moneycontrol and Smart Investing – Peer financial and valuation information

## Key Assumptions and Limitations

1. Historical financial information is based on the data available in the workbook and the referenced sources.
2. Revenue growth of 7% is assumed for the forecast period, considering the company's established market position and FMCG industry outlook.
3. A terminal growth rate of 4.5% is used for the DCF valuation.
4. The risk-free rate and market risk premium are based on external reference sources and are treated as valuation assumptions.
5. The cost of debt is estimated using total finance cost divided by closing debt. Total finance cost may include components other than interest on borrowings; therefore, this estimate should be interpreted with caution.
6. Peer valuation depends on the selected companies, available financial information and market data. Differences in business mix, growth and profitability can affect comparability.
7. DCF and trading comparables use different valuation approaches and assumptions. Their results may differ significantly.
8. The valuation is based on the stated valuation date and market price assumptions; it is not a live market valuation.

## Conclusion

This project combines historical financial analysis, financial forecasting, cost of capital estimation, DCF valuation and relative valuation to assess Hindustan Unilever Limited.

The DCF model indicates an intrinsic value of approximately ₹785 per share, while the trading comparables methods indicate implied values between approximately ₹2,233 and ₹2,367 per share.

The difference highlights how valuation outcomes depend on assumptions, expected cash flows, discount rates and peer-company multiples.

The project demonstrates the application of financial modelling and valuation techniques in analysing a publicly listed FMCG company.

## Disclaimer

This project has been prepared for academic and learning purposes only. The valuation results are based on assumptions, historical information and estimates available at the time of analysis. They should not be considered investment advice or a recommendation to buy or sell any security.
