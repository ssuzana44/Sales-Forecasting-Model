# High-Precision Retail Sales Forecasting: A Champion-Challenger Framework

An advanced, end-to-end time-series forecasting project leveraging both classical statistical models and modern machine learning architectures to predict global weekly retail revenue. Utilizing historical transaction cycles, promotional indicators, and rolling calendar horizons, this framework benchmarks **SARIMAX** against an **XGBoost Regressor** to optimize supply chain inventory metrics.

---

## Time Series Stationarity Analysis

Before building the forecasting models, an Augmented Dickey-Fuller (ADF) test was performed on the Walmart `Weekly_Sales` dataset to check for stationarity.

### ADF Test Results
* **ADF Statistic:** -5.9083
* **p-value:** 0.0000
* **Critical Values:**
  * 1%: -3.430
  * 5%: -2.862
  * 10%: -2.567

---

Because the p-value ($0.0000$) is well below the significance level of $0.05$ (and the ADF statistic is significantly more negative than the critical values), we safely reject the null hypothesis ($H_0$). This confirms that the `Weekly_Sales` time series data is **stationary**. Consequently, no further differencing ($d=0$) is required, and the data is ready to be used directly in time series models like ARIMA/SARIMA.

---

## Highlights & Business Impact
* **Elite Performance Strategy:** Achieved an industry-grade forecasting accuracy, minimizing prediction margins down to a **2.5% MAPE** (Mean Absolute Percentage Error).
* **Feature Engineering Pipeline:** Mapped continuous multi-year transactions into historical lag windows and explicitly embedded holiday promotional spikes as exogenous inputs.
* **Modular Codebase:** Organized strictly into clear, sequential blocks—from raw aggregation and stationarity checks to predictive modeling and validation.

---

## Model Evaluation Summary

The architectures were cross-evaluated across a held-out test horizon spanning the 2012 fiscal retail cycle:

| Model Architecture | MAE (Mean Absolute Error) | RMSE (Root Mean Squared Error) | MAPE (Mean Absolute % Error) | 
| :--- | :--- | :--- | :--- | 
| **SARIMAX** *(with Exogenous Holidays)* | *Calculated dynamic* | *Calculated dynamic* | **2.5%** | 
| **XGBoost** *(with Engineered Lags)* | *Calculated dynamic* | *Calculated dynamic* | **2.9%** | 
