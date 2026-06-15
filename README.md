# Predicting Retail Stockout Risk with Scalable Demand Forecasting

Forecasting daily food sales across three Texas retail stores using Google Cloud Platform and BigQuery ML — identifying store-specific stockout risk windows and translating model outputs into concrete inventory recommendations.

[View Interactive Tableau Dashboard](https://public.tableau.com/shared/NNDZ2P43W?:display_count=n&:origin=viz_share_link)

### Business Problem

Retail inventory managers face a recurring tradeoff: carry too little stock and you lose sales; carry too much and you tie up capital. The question this project answers is:

> ### When are we most at risk of running out of stock, and how much extra inventory should we carry to prevent lost sales?

### Key Findings

- **Stockout risk is store-specific**: Friday is the highest-risk day for TX_1 (9.73% MAPE), while Wednesday carries the highest risk for TX_2 (10.35%) and TX_3 (9.72%) — a blanket policy would miss the real risk windows
- **Forecast bias creates inventory risk**: periods where actual demand exceeded predictions revealed scenarios where relying on point forecasts alone could understock shelves
- **SNAP benefit days forecast well**: contrary to expectation, error is comparable or lower on SNAP days, suggesting the model anticipates those demand spikes
- **Recommendation**: increase inventory buffers by 20–30% during high-risk windows as a targeted starting point for reducing potential lost sales
  
### Technical Approach

The pipeline runs entirely on GCP, processing 59M+ rows of M5 food sales data from Kaggle across three stages:

1. **Ingestion**: Loaded raw CSV files from Google Cloud Storage into BigQuery
2. **Transformation**: Unpivoted wide-format sales data (1,941 day columns) to long format using SQL `UNPIVOT`, then joined across calendar and pricing tables
3. **Feature Engineering**: Built lag features (1-day, 7-day, 30-day), rolling averages, SNAP benefit flags, event indicators, and seasonal features using BigQuery window functions — partitioned by store
4. **Modeling**: Trained and compared BQML ARIMA_PLUS and XGBoost models across all three stores; evaluated on a held-out test set (Feb–May 2016)

### Key Insight

The baseline ARIMA model produced 24% MAPE due to a structural flaw — splitting the time series by weekday rather than modeling each store as a continuous daily series. Correcting this alone reduced error to ~10% before any tuning. XGBoost further improved accuracy by incorporating lag features and rolling averages.

### Results

| Model | MAPE | Notes |
|---|---|---|
| ARIMA_PLUS (baseline) | 24.09% | Weekday used as time-series ID — structural flaw |
| ARIMA_PLUS (multi-store) | 9.8–10.6% | Corrected structure; per-store modeling |
| BQML XGBoost | **7.5–8.3%** | Best overall; lag features key driver |

### Repository Structure

```
├── retail_stockout_risk.ipynb        # Full pipeline: ingestion --> modeling --> insights
├── tx_foods_tableau_export.csv       # Model outputs exported for Tableau
└── README.md
```
