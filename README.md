# 📈 Fama-French Factor Modeling & Volatility Forecasting — Nifty 50 Analysis

This project applies the Fama-French 3-Factor Model to Indian equity markets using Nifty 50 data. It involves constructing SMB and HML factors, regressing stock excess returns, and analyzing the unexplained residuals using both rolling variance and advanced volatility models like GARCH and EGARCH.

---

## 📌 Objective

To analyze how well the Fama-French 3-Factor Model explains the returns of large Indian stocks (e.g., RELIANCE.NS), and to model the time-varying volatility of the unexplained component (residuals) using econometric tools.

---

## 🔧 Methodology

### 1. **Data Collection**
- 5-year daily data (2019–2024) fetched using `yfinance`
- Assets: Nifty 50 stocks
- Additional info: Shares Outstanding, P/B ratio

### 2. **Factor Construction**
- **SMB (Small Minus Big)**: Formed by median market cap split
- **HML (High Minus Low)**: Based on 30% tails of price-to-book ratios
- **MKT_EXCESS**: Nifty 50 return – daily risk-free rate (5% annualized)
- Portfolios rebalanced annually on June 30

### 3. **Fama-French Regression**
\[
R_i^t - R_f^t = \alpha + \beta_M (R_M^t - R_f^t) + \beta_{SMB} \cdot SMB_t + \beta_{HML} \cdot HML_t + \varepsilon_i^t
\]

- Estimated parameters using OLS (`statsmodels`)
- Residuals captured and stored

### 4. **Volatility Modeling**
- **Rolling 252-day variance** of residuals
- **GARCH(1,1)**:
\[
\sigma_t^2 = \omega + \alpha \varepsilon_{t-1}^2 + \beta \sigma_{t-1}^2
\]
- **EGARCH(1,1)**:
\[
\log(\sigma_t^2) = \omega + \beta \log(\sigma_{t-1}^2) + \alpha \left( \frac{|\varepsilon_{t-1}|}{\sigma_{t-1}} \right) + \gamma \left( \frac{\varepsilon_{t-1}}{\sigma_{t-1}} \right)
\]

---

## 📊 Results Summary

### RELIANCE.NS (Sample Analysis)
| Metric       | Value       | Interpretation                  |
|--------------|-------------|----------------------------------|
| Alpha (α)    | ~0          | No abnormal return               |
| Beta_MKT     | 1.0256      | Highly market-sensitive          |
| Beta_SMB     | –0.211      | Large-cap behavior               |
| Beta_HML     | 0.3116      | Slight value tilt                |
| R²           | 0.516       | 51.6% of return explained        |

### GARCH Results:
- ω = 2.39e-6  
- α = 0.05  
- β = 0.93  
- **α + β = 0.98** ⇒ volatility is highly persistent

---

## 📁 Files Generated

- `fama_french_factors_refined.csv` — SMB, HML, MKT_EXCESS factors
- `fama_french_volatility_results.csv` — Residuals, Rolling Variance, GARCH & EGARCH Volatility
- `fama_french_coefficients.csv` — Regression betas and alpha

---

## 📚 Tools & Libraries

- `yfinance`, `pandas`, `numpy`
- `statsmodels` (OLS regression)
- `arch` (GARCH & EGARCH modeling)
- `matplotlib` (Visualization)

---

## ✅ Key Takeaways

- The Fama-French 3-Factor model explains over **50% of RELIANCE’s excess return variance**
- Volatility is **clustered and persistent**, best captured using GARCH-family models
- EGARCH reveals **asymmetry** in response to shocks — realistic for Indian markets

---

## 🧠 Future Scope

- Add **momentum** and **profitability** factors (Fama-French 5-Factor Model)
- Expand to **mid-cap and small-cap indices**
- Build a **portfolio optimizer** based on factor exposures
- Deploy results via **interactive dashboards** (e.g., Streamlit)

---

## 📌 Author

Developed by **[sunny kumar]**  
Undergraduate Project | IIT Kanpur

---

