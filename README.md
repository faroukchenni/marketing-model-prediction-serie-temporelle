# Eventzella Marketing Analytics — Reservations Forecasting & Customer Segmentation

Time-series forecasting and RFM customer segmentation for **Eventzella**, an events-booking platform, built to give marketing and operations teams visibility into near-term demand and customer value.

## Problem

Eventzella's marketing and ops teams had no reliable way to anticipate daily reservation volume or distinguish high-value customers from at-risk ones — leading to reactive budget pacing (overbidding when demand is soft, underbidding when it spikes) and generic retention outreach that's either too broad or too late.

## What this project does

**1. Demand forecasting** — predicts daily reservation volume 30 days ahead, benchmarking three models on a 90-day holdout:
- ARIMA(2,1,2) as a classical baseline
- SARIMA(1,1,1)(1,0,1,7) to capture weekly seasonality (day-of-week booking patterns)
- LSTM (14-day lookback window, sliding-window supervised framing) — implemented with a TensorFlow/Keras path that automatically falls back to PyTorch if TensorFlow fails to load (common on Windows)

Each model is scored on RMSE, MAE, MAPE, sMAPE, R², and MBE (mean bias error), with residual diagnostics to catch systematic over/under-forecasting rather than relying on a single headline metric.

**2. Customer segmentation** — RFM (Recency / Frequency / Monetary) features engineered per customer, clustered with K-Means (k=4), then mapped from arbitrary cluster IDs to business-interpretable segments by ranking on monetary value and recency:

| Segment | Customers | Description |
|---|---|---|
| High-value customers | 290 | High spend, healthy frequency, recently active |
| Occasional spenders | 966 | Meaningful spend, intermittent frequency |
| Low-value customers | 2,039 | Low spend despite activity |
| Inactive / at-risk customers | 895 | Long time since last booking |

## Data

Relational schema (`eventzella_schema.xlsx`) with 11 tables: `BENEFICIARY`, `PROVIDER`, `CATEGORY`, `SUBCATEGORY`, `SERVICE`, `EVENT`, `RESERVATION`, `EVALUATION`, `COMPLAINT`, `VISITORS`, `MARKETING_SPEND`. The pipeline builds a reservation-grain fact table by joining `RESERVATION` → `EVENT` → `BENEFICIARY`, then aggregates to a continuous daily time series (missing days filled with 0 reservations).

## Pipeline

1. **Load & validate** — schema checks fail fast if expected columns are missing
2. **Build fact table** — join reservations to events to beneficiaries, derive calendar attributes
3. **Aggregate to daily series** — reindex to continuous daily timeline, diagnostic plots (rolling mean, weekday boxplots, monthly totals)
4. **Forecast** — train/evaluate ARIMA, SARIMA, LSTM on a 90-day holdout; select best model by RMSE; refit on full history and forecast 30 days forward
5. **Segment customers** — RFM feature engineering, K-Means clustering, business-label mapping
6. **Export** — `forecast_next_30_days.csv`, `customer_segmentation.csv`

## Results

Forecast and segmentation outputs are included in this repo:
- `forecast_next_30_days.csv` — daily forecast with model used
- `customer_segmentation.csv` — per-customer RFM values, cluster, and segment label

## Tech stack

Python, pandas, NumPy, statsmodels (ARIMA/SARIMAX), scikit-learn (KMeans, metrics), TensorFlow/Keras with PyTorch fallback, Matplotlib, openpyxl

## Setup

```bash
pip install -r requirements.txt
jupyter notebook marketing_analytics_eventzella.ipynb
```

Place `eventzella_schema.xlsx` (or `eventzella.xlsx`) in the project root before running — the notebook looks for either filename.

## Possible extensions

- Wrap the forecasting pipeline behind a small FastAPI endpoint for on-demand forecasts
- Add exogenous regressors (marketing spend, holidays) to SARIMA/LSTM
- Track experiment runs and model comparisons with MLflow instead of inline notebook cells
