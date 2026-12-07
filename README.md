# Henry Hub Natural Gas Price Forecasting

### Time Series Analysis | Box–Jenkins Methodology | ARIMA / SARIMA

A time series forecasting project analyzing monthly Henry Hub Natural Gas Spot Prices using the Box–Jenkins methodology. The project investigates historical price behavior, evaluates stationarity, compares ARIMA/SARIMA models, and generates 12-month out-of-sample forecasts.

---

## Project Overview

Natural gas prices are influenced by supply and demand, weather conditions, storage levels, geopolitical events, and international energy markets. Understanding their historical behavior can help businesses improve energy budgeting, procurement planning, and risk management.

The objective of this project is to determine whether historical Henry Hub natural gas prices can be modeled using ARIMA/SARIMA techniques and how accurately the selected model can forecast prices over a 12-month horizon.

**Research Question:**

Can a Box–Jenkins ARIMA/SARIMA model accurately forecast monthly Henry Hub natural gas spot prices?

## Dataset

The dataset was obtained from the Federal Reserve Economic Data (FRED) database.

| Attribute        | Description                                   |
| ---------------- | --------------------------------------------- |
| Dataset          | Henry Hub Natural Gas Spot Price              |
| Source           | FRED / U.S. Energy Information Administration |
| Frequency        | Monthly                                       |
| Period           | January 1997 – October 2026                   |
| Observations     | 358                                           |
| Unit             | USD/MMBtu                                     |
| Training set     | January 1997 – October 2025                   |
| Holdout set      | November 2025 – October 2026                  |
| Forecast horizon | 12 months                                     |

**Data source:** [FRED – Henry Hub Natural Gas Spot Price](https://fred.stlouisfed.org/series/MHHNGSP)

MMBtu stands for one million British Thermal Units, a standard energy measurement used in natural gas pricing.

## Methodology

The project follows the four main stages of the Box–Jenkins methodology.

1. **Identification**

   - Exploratory time series analysis.
   - Stationarity assessment using ADF and KPSS tests.
   - Evaluation of differencing requirements.

2. **Estimation**

   - Estimation of multiple ARIMA/SARIMA candidate models.
   - Model comparison using Akaike Information Criterion (AIC) and Bayesian Information Criterion (BIC).

3. **Diagnostic Checking**

   - Residual analysis.
   - Ljung–Box test to evaluate residual autocorrelation.

4. **Forecasting**

   - Generation of 12-month forecasts.
   - Calculation of 95% prediction intervals.
   - Comparison with a naïve forecasting benchmark.

## Stationarity Analysis

Two statistical tests were used:

- **Augmented Dickey-Fuller (ADF):** Tests the null hypothesis of a unit root.
- **KPSS:** Tests the null hypothesis of stationarity.

| Series                       |  ADF p-value | KPSS p-value |
| ---------------------------- | -----------: | -----------: |
| Original level               |       0.0174 |       0.0416 |
| First difference             | 2.36 × 10⁻¹² |       0.1000 |
| Seasonal difference (lag 12) |  7.37 × 10⁻⁷ |       0.1000 |

The tests provided mixed evidence about stationarity at the original level. Both differenced series showed evidence consistent with stationarity.

## Model Selection

Several ARIMA/SARIMA specifications were estimated and compared using AIC and BIC.

The selected model was:

### ARIMA(2,0,1) × (0,0,1,12)

| Criterion   |      Value |
| ----------- | ---------: |
| AIC         |   763.8551 |
| BIC         |   786.6859 |
| Convergence | Successful |

The selected model contains:

- Two non-seasonal autoregressive terms.
- No non-seasonal differencing.
- One non-seasonal moving-average term.
- One seasonal moving-average term.
- A seasonal period of 12 months.

The model was selected based on the lowest AIC among the evaluated candidates.

## Model Diagnostics

The Ljung–Box test was applied to assess residual autocorrelation.

| Test               | Statistic | p-value |
| ------------------ | --------: | ------: |
| Ljung–Box (lag 24) |   22.6283 |  0.3641 |

Since the p-value exceeds 0.05, we fail to reject the null hypothesis of no residual autocorrelation up to lag 24.

This indicates that the model passed this diagnostic check, although it does not guarantee forecasting accuracy.

## Forecasting Performance

The selected SARIMA model was evaluated against a naïve benchmark using the 12-month holdout period.

The naïve benchmark uses the last observed training value (3.19 USD/MMBtu) as the forecast for every holdout month.

### Performance Comparison

| Metric | SARIMA Model | Naïve Benchmark |
| ------ | -----------: | --------------: |
| RMSE   |       1.4567 |      **1.3793** |
| MAE    |       0.9659 |      **0.7200** |
| MAPE   |       23.68% |      **15.11%** |

**Key finding:** The naïve benchmark outperformed the selected SARIMA model across all three forecasting metrics.

This demonstrates that a statistically more complex model does not necessarily provide better out-of-sample forecasts.

## Forecast Visualization

The following figure compares actual prices, SARIMA forecasts, and 95% prediction intervals over the holdout period.



### Important Observations

- The model struggled to capture the sharp price increase in January 2026.
- The actual January 2026 price reached 7.72 USD/MMBtu, while the model forecast approximately 3.20 USD/MMBtu.
- Prediction intervals widened as the forecast horizon increased.
- The October 2026 lower prediction bound became slightly negative, illustrating a limitation of unconstrained Gaussian ARIMA prediction intervals.

## Technologies Used

- **Python** – Data analysis and modeling.
- **Pandas** – Data manipulation.
- **NumPy** – Numerical computations.
- **Matplotlib** – Data visualization.
- **Statsmodels** – ARIMA/SARIMA estimation, stationarity tests, and diagnostics.
- **Scikit-learn** – Forecast evaluation metrics.

## Project Structure

```text
henry-hub-term-project/
├── venv
    └── henry_hub_analysis.py
    ├── requirements.txt
    ├── README.md
    └── report.pdf
├── output/
   └── 05_holdout_forecast.pn
```

## Limitations and Future Improvements

The project uses a univariate time series approach, meaning that forecasts rely on historical natural gas prices alone.

It does not directly incorporate external explanatory variables such as:

- Weather conditions and temperature.
- Natural gas production and consumption.
- Storage inventory levels.
- LNG exports.
- Geopolitical events and supply disruptions.

Future improvements could include:

- Developing multivariate forecasting models.
- Evaluating alternative forecasting techniques.
- Comparing ARIMA/SARIMA with exponential smoothing and machine learning models.
- Exploring models that better handle sudden price shocks.
- Improving the realism of prediction intervals.

## Conclusion

This project demonstrates the practical application of the Box–Jenkins methodology to energy price forecasting.

The selected SARIMA model passed the Ljung–Box residual autocorrelation diagnostic, but its out-of-sample performance was weaker than the naïve benchmark.

The main conclusion is that model selection criteria and residual diagnostics are important, but forecasting performance on unseen data is essential when evaluating the practical usefulness of a model.

---

**Academic Project:** Time Series Analysis and Forecasting
**Institution:** Tunis Business School (TBS)
**Topic:** Henry Hub Natural Gas Spot Price Forecasting
**Methodology:** Box–Jenkins ARIMA/SARIMA
