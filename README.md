# Retail Demand Forecasting at Scale 

Forecasting daily food sales at a Texas retail store using Google Cloud Platform and BigQuery ML — identifying high-risk stockout windows and translating model outputs into concrete inventory recommendations.

[View Interactive Tableau Dashboard]([https://public.tableau.com/shared/NNDZ2P43W?:display_count=n&:origin=viz_share_link])
### Business Problem 
Retail inventory managers face a recurring tradeoff: carry too little stock and you lose sales; carry too much and you tie up capital. The question this project answers is:
> ### When are we most at risk of running out of stock, and how much extra inventory should we carry to prevent lost sales?

### Key Findings
- **Friday is the highest-risk day**: 10.84% MAPE — the hardest day to forecast and the most likely to result in understocking
- **Top stockout windows: Easter weekend**, pre-Memorial Day Fridays, and end-of-month SNAP benefit days
- **Recommendation** : Increase food inventory 25–30% during high-risk periods to minimize lost sales
- **XGBoost outperformed ARIMA**: 8.45% MAPE vs. 9.56% after tuning -- a 60% improvement over the baseline

### Technical Approach
The pipeline runs entirely on GCP, processing 59M+ rows of M5 food sales data from Kaggle across three stages:

1. **Ingestion**: Loaded raw CSV files from Google Cloud Storage into BigQuery
2. **Transformation**: Unpivoted wide-format sales data (1,941 day columns) to long format using SQL ``UNPIVOT``, then joined across calendar and pricing tables
3. **Feature Engineering**: Built lag features (1-day, 7-day, 30-day), rolling averages, SNAP benefit flags, event indicators, and seasonal features using BigQuery window functions
4. **Modeling**: Trained and compared BQML ARIMA_PLUS and XGBoost models; evaluated on held-out test set

### Results
| Model | MAPE | Notes |
|---|---|---|
| ARIMA_PLUS v1 | 24.09% | Baseline |
| ARIMA_PLUS v2 | 9.56% | Tuned; 60% improvement |
| BQML XGBoost | **8.45%** | Best overall; lag features key driver |

### Repository Structure
```
├── retail_demand_final.ipynb   # Full pipeline: ingestion --> modeling --> insights
├── tx1_foods_bqml_results.csv  # Model outputs exported for Tableau
└── README.md
```
