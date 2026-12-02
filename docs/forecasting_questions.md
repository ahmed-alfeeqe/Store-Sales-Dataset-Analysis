# Week 3: Forecasting Questions Phase

## 1. Executive Summary & Purpose

The objective of **Week 3** is to transition from retrospective historical analytics (Weeks 1 & 2) into prospective predictive modeling. Utilizing 48 continuous months of cleaned transactional data (2015–2018), we formulate forecasting questions, benchmark multiple scikit-learn architectures on a strict out-of-sample 2018 test set, and generate a unified 12-month recursive forecast for 2019 (overall and by product category).

Tools & Deliverables:
- **Python (`scikit-learn`, `pandas`, `numpy`, `matplotlib`, `seaborn`)**
- **Notebook:** `notebooks/3_sales_forecasting.ipynb`
- **Unified Forecast Datasets (Embedded in Tableau):**
  - `data/processed/sales_forecast_2019.csv` (60 rows: 2015–2018 actuals + 2019 Gradient Boosting forecast, prior-year sales, YoY growth %, ±12% confidence bounds)
  - `data/processed/category_forecast_2019.csv` (180 rows: 2015–2018 actuals + 2019 category-level projections)
- **Graphical Deliverables:** `reports/figures/13_` through `17_`.

---

## 2. Verified 2018 Held-Out Model Benchmark (Train: 2015–2017 | Test: 2018)

| Model Architecture | MAE ($) | RMSE ($) | MAPE (%) | $R^2$ Score |
|---|---:|---:|---:|---:|
| **Random Forest Regressor** | **\$12,353.03** | **\$14,828.85** | **24.58%** | **0.670** |
| **Gradient Boosting Regressor** | \$13,332.94 | \$16,147.95 | 27.30% | 0.609 |
| **Ridge Regression** | \$13,906.98 | \$16,924.49 | 32.34% | 0.570 |
| **Seasonal Naïve Baseline (Lag-12)** | \$15,444.18 | \$18,932.10 | 24.86% | 0.462 |

- All three ML models outperform the Seasonal Naïve Baseline (`$15,444` MAE, $R^2 = 0.462$).
- **Feature Importance Attribution (Gradient Boosting trained on full 2015–2018 history):**
  - `lag_12` (12-Month Seasonal Lag): **66.4%**
  - `trend` (Secular Growth Index): **12.5%**
  - `lag_2` (2-Month Trailing Momentum): **9.0%**
  - `month` (Calendar Month): **5.3%**
  - `rolling_mean_3` (3-Month Moving Average): **3.3%**

---

## 3. Unified 2019 Forecast Results (Matched Across Notebook, CSV & Tableau)

### Overall 2019 Projection (Gradient Boosting Recursive Forecast)
- **2018 Full-Year Actual Revenue:** **\$722,052.02**
- **2019 Projected Annual Revenue:** **\$876,282.54** (**+21.36% YoY growth** vs. 2018)
- **Projected Peak Month:** **November 2019** at **\$112,158.54**
- **Recommended Inventory Buffer Band:** **±12%** prediction interval (`$771.1K` conservative floor to `$981.4K` upside ceiling).

### Reconciled Category-Level 2019 Projections (`category_forecast_2019.csv` — Exact `$0.00` Discrepancy)
| Category | 2018 Actual | 2019 Projected (Reconciled) | Expected YoY Growth | Planning Action |
|---|---:|---:|---:|---|
| **Technology** | \$269,370.69 | **\$326,579.90** | **+21.24%** | Lock supplier lead times by Q2/Q3 ahead of Q4 peak |
| **Office Supplies** | \$240,367.54 | **\$317,723.54** | **+32.18%** | Fastest-growing category — expand warehouse velocity capacity |
| **Furniture** | \$212,313.80 | **\$231,979.10** | **+9.26%** | Moderate growth — optimize bulky storage footprint |
| **Total (Exact Match)** | **\$722,052.02** | **\$876,282.54** | **+21.36%** | **Reconciled month-by-month to total ML forecast (`$0.00` gap)** |

---

## 4. Deliverables Index

| Deliverable | Location | Description |
|---|---|---|
| **Forecasting Notebook** | `notebooks/3_sales_forecasting.ipynb` | End-to-end feature engineering, model benchmarking, and recursive 2019 forecast |
| **Overall 2019 Forecast CSV** | `data/processed/sales_forecast_2019.csv` | Unified monthly actuals & 2019 ML forecast embedded into Tableau |
| **Category 2019 Forecast CSV** | `data/processed/category_forecast_2019.csv` | Category-level monthly actuals & 2019 projections embedded into Tableau |
| **Time Series Decomposition** | `reports/figures/13_sales_time_series_decomposition.png` | Observed sales, 12-month trend, and seasonal cycle |
| **Model Benchmark Plot** | `reports/figures/14_model_evaluation_actual_vs_predicted.png` | Held-out 2018 actuals vs. all 4 candidate models |
| **Feature Importance Plot** | `reports/figures/15_feature_importance_forecasting.png` | Top predictive drivers (`lag_12` = 66.4%) |
| **12-Month 2019 Forecast Plot** | `reports/figures/16_future_12_month_sales_forecast_2019.png` | 2019 monthly projection with ±12% confidence band |
| **Category Forecast Plot** | `reports/figures/17_category_level_sales_forecast_2019.png` | Separate 2019 projections for Technology, Furniture, and Office Supplies |
