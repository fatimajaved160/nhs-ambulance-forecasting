# 🏥 NHS Ambulance Demand & Response Time Forecasting

A full end-to-end time series analysis and forecasting project on NHS ambulance 
services using SARIMA models. Built as part of a data science portfolio to 
demonstrate real-world application of statistical forecasting methodology.

---

## 📊 Live Results

| Series | Best Model | Accuracy |
|---|---|---|
| Ambulance Call Volumes | SARIMA(0,1,1)(0,1,1)[12] | 99.69% |
| Response Times | SARIMA(1,1,2)(1,1,1)[12] | 99.30% |

---

## 🔍 Project Overview

NHS ambulance services face growing demand and worsening response times. 
This project models both trends using SARIMA, forecasts 24 months ahead, 
and derives actionable policy insights.

**Key Questions:**
- How are ambulance call volumes trending and what drives seasonality?
- Are response times deteriorating and will they continue to worsen?
- Which SARIMA configuration best forecasts each series?

---

## 📈 Key Findings

- Ambulance calls grew steadily from 2,850/month (2013) to 3,750/month (2022)
- Peak demand occurs in **July** (summer effect — outdoor activity, heat incidents)
- Response times have worsened every year since 2015
- NHS 10-minute response target has not been met since 2019
- Moderate correlation (r=0.559) between call volumes and response times
- **Forecast: calls will reach 3,836/month by July 2024**
- **Forecast: response times will reach 14.2 minutes by July 2024 — 42% above NHS target**

---

## ⚠️ Critical Insight — AIC vs MAPE

In **both** datasets the model with the lowest AIC was NOT the best 
forecasting model. This was observed consistently across two independent 
series and confirms a fundamental principle in time series forecasting:

> In-sample fit metrics alone are insufficient for model selection. 
> Always validate on held-out test data.

---

## 🛠️ Methodology

### 1. Data Cleaning
- Linear interpolation for March 2020 missing value (COVID disruption)
- Anomalous December 2021 response time (17.8 min) replaced via interpolation
- Both series converted to proper datetime index

### 2. Exploratory Analysis
- Additive seasonal decomposition (period=12)
- Seasonal strength (190.69) exceeded trend strength (110.21)
- Confirmed summer-driven demand pattern

### 3. Stationarity Testing
- Augmented Dickey-Fuller (ADF) test applied to all differencing combinations
- Calls: d=1 alone sufficient for stationarity
- Response times: required both d=1 and D=1 together

### 4. Model Identification
- ACF plots used to identify q (moving average order)
- PACF plots used to identify p (autoregressive order)
- Seasonal spikes at lag 12 confirmed P=1, Q=1 starting values

### 5. Model Selection
- 5 SARIMA configurations compared per series
- Train/test split: last 12 months held out as test set
- Selected by lowest MAPE on test set (not AIC)

### 6. Residual Diagnostics
- Ljung-Box test confirmed white noise residuals
- 11/12 lags showed p > 0.05 for winning model

---

## 📁 Project Structure
```
nhs-ambulance-forecasting/
├── data/
│   ├── ambulance_calls.txt
│   ├── ambulance_pressure.txt
│   ├── ambulance_cleaned.csv
│   ├── calls_full.csv
│   └── pressure_cleaned.csv
├── notebooks/
│   ├── 01_data_loading_cleaning.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_sarima_calls.ipynb
│   ├── 04_sarima_response_times.ipynb
│   └── 05_conclusions.ipynb
├── reports/
│   ├── eda_overview.png
│   ├── seasonality_analysis.png
│   ├── decomposition_calls.png
│   ├── acf_pacf.png
│   ├── sarima_forecast.png
│   ├── future_forecast.png
│   ├── future_forecast_pressure.png
│   ├── model_comparison.csv
│   ├── model_comparison_pressure.csv
│   └── master_summary.png
└── README.md
```

---

## 🧰 Tech Stack

- Python, Pandas, NumPy
- Statsmodels (SARIMA)
- Scikit-learn (evaluation metrics)
- Matplotlib & Seaborn
- Jupyter Notebook
- Git & GitHub

---

## 📋 Model Comparison Tables

### Ambulance Calls
| Model | AIC | MAPE | Accuracy |
|---|---|---|---|
| SARIMA(0,1,1)(0,1,1)[12] | 753.40 | 0.31% | **99.69%** |
| SARIMA(1,1,0)(1,1,0)[12] | 757.60 | 0.34% | 99.66% |
| SARIMA(1,1,1)(1,1,1)[12] | 739.43 | 0.37% | 99.63% |
| SARIMA(1,1,2)(1,1,1)[12] | 727.77 | 0.41% | 99.59% |
| SARIMA(2,1,1)(1,1,1)[12] | 734.98 | 0.44% | 99.56% |

### Response Times
| Model | AIC | MAPE | Accuracy |
|---|---|---|---|
| SARIMA(1,1,2)(1,1,1)[12] | -135.29 | 0.70% | **99.30%** |
| SARIMA(2,1,1)(1,1,1)[12] | -137.79 | 0.79% | 99.21% |
| SARIMA(0,1,1)(0,1,1)[12] | -142.58 | 0.83% | 99.17% |
| SARIMA(2,1,2)(1,1,1)[12] | -135.01 | 0.87% | 99.13% |
| SARIMA(1,1,1)(1,1,1)[12] | -141.26 | 1.06% | 98.94% |

---

## 🔮 24-Month Forecast Summary (2023-2024)

| Metric | Calls Forecast | Response Time Forecast |
|---|---|---|
| Average | 3,400/month | 12.9 minutes |
| Peak | 3,836 (July 2024) | 14.2 min (July 2024) |
| Lowest | 3,100 (Dec 2023) | 11.9 min (Jan 2023) |
| vs Target/Historical | +23% above historical avg | +42% above NHS target |

---

## 💡 Policy Recommendation

NHS trusts should plan for a 20%+ increase in call volumes ahead of 
summer 2024. Response time deterioration requires urgent capacity 
intervention. Current trajectories suggest the NHS 10-minute target 
will not be met without significant structural change.

---

*Project by Fatima Javed | Data Science MSc*  
*Tools: Python · Statsmodels · SARIMA · Pandas · Matplotlib*
```

