# Hi, I'm Stephen Snudden

**Associate Professor of Economics** | Forecasting • Structural Modelling • Macroeconomics

> **Start here:** 📐 [Random-walk cheat sheet](https://github.com/SSEconomics/rw-cheatsheet) · 💻 [MIDAS for Stata](https://github.com/SSEconomics/bumidas-stata) · 📺 [YouTube](https://youtube.com/@ssnudden) · 🌐 [Research](https://stephensnudden.com/)  · ⚠️ [EIA daily oil data note](https://github.com/SSEconomics/eia-daily-oil-spot-audit)

**Rethinking 50 Years of Empirical Macroeconomics**  
Recent methodological advances reveal critical, overlooked biases in standard macroeconomic practices:
* **Forecasts:** Forecasts of period averages need to be tested against the end-of-period no-change, the optimal forecast for a random walk null. Instead, they were tested against the period-average no-change resulting in spurious predictability, calling into question macroeconomic forecasting results from the last 50 years.  **[Cheat sheet: how to test correctly](https://github.com/SSEconomics/rw-cheatsheet)**
* **Structural:** A random walk (RW) does not aggregate to a moving average (MA) process. Consequently, macro model estimated on monthly or quarterly averages potentially mistimed shocks and introduced spurious endogeneity.
* **Solution:** Halve your forecast error and minimize endogeneity and mistiming through high-frequency techniques.

This page distributes the insights, data, Stata and R code, and techniques to elevate empirical macro.

---

## 💻 Featured Software

### 📦 [MIDAS for Stata](https://github.com/SSEconomics/bumidas-stata)
*Mixed-frequency data construction, estimation, and forecasting in Stata.*

- **`bumidas`** — Bottom-Up MIDAS estimation and model selection.
- **`mfcollapse`** — constructs mixed-frequency datasets from daily, weekly, or monthly data.
- **`umidas`** — unrestricted MIDAS estimation.
- **`rmidas`** — restricted MIDAS with Almon, step, Legendre, exponential Almon, and beta weights.
- Supports direct multi-step forecasts, multiple high-frequency predictors, and BIC/AIC/HQIC selection.
- Includes examples, certification tests, simulations, a foreign-exchange application, and conference materials.

###  [📺 Filters & The Business Cycle](https://github.com/SSEconomics/business-cycle-filters)
*A deep dive into business cycle filtration.*

---

## 💎 Featured Data Resources 
*High-frequency and real-time datasets for Econometrics and Machine Learning.*

> **Key Advantage:** Using high-frequency and end-of-month (EOM) data enables testing against the **random walk hypothesis**, **reduces shock mistiming**, **avoids spurious endogeneity**, and can **improve forecasting accuracy by up to 40%** compared to using monthly averages. Moreover, to ensure your empirical results are actually relevant, you must backtest using **real-time data**, relying strictly on pre-revision data that accounts for publication lags.

### ⚡ High-Frequency & End-of-Month (EOM) Datasets
*Optimized for accurate shock timing and testing the random walk null.*

| Dataset | Scope | Tech Highlights |
| :--- | :--- | :--- |
| **[Real-Time Daily & EOM EERs](https://github.com/SSEconomics/real-time-daily-eers)** | 160 Countries | **World's first** real-time daily/EOM effective exchange rate dataset. |
| **[17 Primary Commodities](https://github.com/SSEconomics/commodity-spot-and-futures-data)** | Global Markets | EOM spot and futures & futures-based forecasts. |
| **[EOM Backcasted Oil Prices](https://github.com/SSEconomics/backcasted-crude-oil-prices)** | Since 1973 | WTI/Brent/RAC EOM and backcasted spot prices. |
| **[Daily CPI Interpolation](https://github.com/SSEconomics/daily-cpi)** | Daily CPI | Interpolated daily CPI to construct real daily prices. Includes Stata and R code. |


> [!WARNING]
> **Data note, December 2026.** EIA and FRED daily oil spot prices are missing historical days since EIA's September 16, 2026 update: 890 for Brent, 743 for WTI, and more in nine petroleum product series, mostly from 1993 to 2006. Monthly averages, end-of-month prices, and returns built from the daily series are affected. EIA is aware and is looking into it.
>
> **[What is affected and how to get the complete history](https://github.com/SSEconomics/eia-daily-oil-spot-audit)**

### ⏱️ Real-time Period-Average Datasets
*Backtest forecasts using only the information actually available at each point in time.*

| Dataset | Scope | Tech Highlights |
| :--- | :--- | :--- |
| **[Real-Time Oil Vintages](https://github.com/SSEconomics/real-time-crude-oil-market-data)** | Monthly Vintages | Real-time global crude oil production, activity, and inventories.|

### [📺 Canadian Economic Data Guide](https://github.com/SSEconomics/statscan-econ-data-guide)
*A streamlined gateway to Canadian Data.*

---

### 🎓 Economics Time-Series Masterclass (R & Stata)
*Level up your data analysis and coding from "Zero to Hero."*

* **[📺 The Stata Economics Masterclass](https://github.com/SSEconomics/stata-economics-masterclass)** *(Complete: 5 Videos + Code)*
* **[💻 The R Economics Masterclass](https://github.com/SSEconomics/r-economics-masterclass)** *(In Development: Starter code available now, videos coming soon!)*

#### **What You Will Master (The 5 Tutorials):**

1. **Automated Import & Cleaning:** Stop wasting time on manual data formatting.
2. **Debug Like a Pro:** Identifying AI "slop" and structural errors.
3. **Core Skills:** Graphing, priors, and predictive modeling.
4. **Monte Carlo:** Using simulations to verify your results.
5. **The "Copy-Paste" Intervention:** Full automation of result reporting.

---

### 🔗 **Connect**
[<img src="https://img.shields.io/badge/YouTube-Subscribe-red?style=for-the-badge&logo=youtube" />](https://youtube.com/@ssnudden)
[<img src="https://img.shields.io/badge/Website-StephenSnudden.com-333333?style=for-the-badge" />](https://stephensnudden.com/)
