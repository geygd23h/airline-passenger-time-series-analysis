# ✈️ Airline Passenger Time Series Analysis & Forecasting

## 📌 Project Overview

This project demonstrates an end-to-end Time Series Analysis and Forecasting workflow using the famous **Airline Passengers Dataset (1949–1960)**.

The objective is to analyze historical passenger trends, identify seasonality, build forecasting models, and compare forecasting performance using **ARIMA** and **SARIMA**.

---

## 📂 Dataset

Dataset: Monthly Airline Passengers (1949–1960)

Features:

- Month
- Number of Passengers

Total Records: **144 Monthly Observations**

---

# Project Workflow

## 1. Data Preparation

- Loaded dataset using Pandas
- Converted Month column to Datetime
- Set Month as Index
- Verified data types
- Checked missing values

---

## 2. Time Series Visualization

Visualized passenger growth over time.

### Observation

- Continuous upward trend
- Strong yearly seasonality
- Increasing passenger demand over time

---

## 3. Time Series Decomposition

Performed Multiplicative Seasonal Decomposition.

Components:

- Trend
- Seasonal
- Residual

### Findings

Trend:
Passenger demand consistently increased.

Seasonality:
Passenger traffic peaks every year.

Residual:
Random fluctuations remain after removing trend and seasonality.

---

## 4. Stationarity Test

Applied Augmented Dickey-Fuller (ADF) Test.

Result:

- Original Series: Non-Stationary
- Applied First Differencing
- Differenced Series became Stationary

---

## 5. Smoothing Techniques

Implemented:

- Moving Average
- Exponential Smoothing

Purpose:

- Remove short-term fluctuations
- Highlight long-term trends

---

## 6. Forecasting Models

### ARIMA

Model:

ARIMA(5,1,0)

Performance

MAE: 85.25

RMSE: 97.50

MAPE: 21.29%

---

### SARIMA

Model:

SARIMA(1,1,1)(1,1,1,12)

Performance

MAE: 23.56

RMSE: 30.14

MAPE: 5.05%

---

# Model Comparison

| Metric | ARIMA | SARIMA |
|---------|-------|---------|
| MAE | 85.25 | **23.56** |
| RMSE | 97.50 | **30.14** |
| MAPE | 21.29% | **5.05%** |

Winner:

✅ SARIMA

---

# Business Insights

## Passenger Demand is Growing

Passenger volume steadily increases over the years, indicating strong business growth.

---

## Strong Seasonal Pattern

Demand rises significantly during similar months every year.

Peak travel seasons should receive additional operational support.

---

## Capacity Planning

Airlines can proactively:

- Schedule more flights
- Increase crew availability
- Optimize airport resources

during high-demand months.

---

## Revenue Forecasting

Reliable forecasting enables airlines to estimate future ticket sales and revenue more accurately.

---

## Inventory Optimization

Forecasts help airlines plan:

- Fuel requirements
- Catering
- Ground staff
- Aircraft maintenance

efficiently.

---

## Customer Experience

Predicting demand reduces:

- Overbooking
- Flight delays
- Long waiting times

leading to improved customer satisfaction.

---

# Recommendations

✔ Use SARIMA for operational forecasting.

✔ Update the forecasting model monthly with new passenger data.

✔ Integrate external variables such as holidays, fuel prices, weather, and economic indicators for improved forecasting.

✔ Develop automated forecasting dashboards using Power BI or Tableau.

✔ Monitor forecasting accuracy regularly using MAE, RMSE, and MAPE.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn

---

# Skills Demonstrated

- Time Series Analysis
- Forecasting
- ARIMA
- SARIMA
- ADF Test
- Seasonal Decomposition
- Data Visualization
- Business Analytics
- Forecast Evaluation

---

# Project Outcome

Successfully built and evaluated forecasting models for airline passenger demand.

SARIMA significantly outperformed ARIMA, reducing forecasting error from **21.29% MAPE to only 5.05%**, making it a highly suitable model for seasonal demand forecasting.
