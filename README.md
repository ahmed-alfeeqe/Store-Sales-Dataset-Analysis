# Store Sales Dataset Analysis - Graduation Project

Comprehensive end-to-end data analytics and predictive modeling project analyzing four years of retail store transactional data (2015–2018). The repository covers dimensional data modeling (Star Schema in PostgreSQL), data preprocessing, strategic exploratory data analysis, and machine learning time-series sales forecasting.

---

## Project Structure

```
Store-Sales-Dataset-Analysis/
├── data/
│   ├── raw/
│   │   └── Superstore Sales Dataset.csv       # Original raw dataset
│   └── processed/
│       ├── superstore_clean.csv               # Cleaned & preprocessed dataset (9,799 rows)
│       ├── customer_rfm.csv                   # Customer RFM segmentation table (793 customers)
│       ├── sales_forecast_2019.csv            # 2015-2018 actuals + 2019 ML forecast (60 rows)
│       ├── category_forecast_2019.csv         # Reconciled category 2019 projections (180 rows, $0 gap)
│       └── model_metrics.csv                  # 2018 holdout model benchmark (R², MAE, RMSE, MAPE)
├── docs/
│   ├── data_model.md                          # Week 1: Star Schema ERD & relational design
│   ├── analysis_questions.md                  # Week 2: Strategic business questions & findings
│   ├── forecasting_questions.md               # Week 3: Predictive modeling & 2019 horizon forecast
│   └── tableau_dashboard_guide.md             # Week 4: Tableau Executive Dashboard documentation
├── notebooks/
│   ├── 1_data_preprocessing.ipynb             # Week 1: Cleaning, outlier detection, data export
│   ├── 2_exploratory_data_analysis.ipynb      # Week 2: EDA, business KPIs & Pareto analysis
│   └── 3_sales_forecasting.ipynb              # Week 3: Time-series modeling & ML forecasting
├── reports/
│   ├── cleaning_log.csv                       # Data cleaning audit log
│   ├── Store_Sales_Infographic_DEPI.pdf       # DEPI Round 5 Project Infographic
│   └── figures/                               # Publication-quality visual artifacts
│       ├── 01_sales_distribution.png
│       ├── 02_sales_boxplot_by_category.png
│       ├── 03_ship_days_by_mode.png
│       ├── 04_monthly_sales.png
│       ├── 05_sales_by_category_and_subcategory.png
│       ├── 06_regional_sales_performance.png
│       ├── 07_top_and_bottom_states.png
│       ├── 08_customer_segmentation_analysis.png
│       ├── 09_shipping_mode_lead_times.png
│       ├── 10_annual_sales_and_yoy_growth.png
│       ├── 11_monthly_seasonality_patterns.png
│       ├── 12_product_pareto_curve.png
│       ├── 13_sales_time_series_decomposition.png
│       ├── 14_model_evaluation_actual_vs_predicted.png
│       ├── 15_feature_importance_forecasting.png
│       ├── 16_future_12_month_sales_forecast_2019.png
│       └── 17_category_level_sales_forecast_2019.png
├── sql/
│   ├── 1_schema.sql                           # Week 1: Star schema DDL, constraints & view
│   ├── 2_load_data.sql                        # Week 1: Staging table & dimension/fact loading
│   └── 3_analysis_questions.sql               # Week 2: Analytical SQL queries for decision makers
├── tableau/
│   └── Store_Sales_Executive_Dashboard.twbx   # Week 4: Packaged Tableau Dashboard (3 Dashboards, 16 Sheets)
├── requirements.txt                           # Project dependencies
└── README.md
```

---

## Phase Breakdown

### Week 1: Data Model, Cleaning & Preprocessing
* **Status:** Completed (Intact, original files preserved).
* **Scope:** 
  - Automated cleaning and validation of 9,800 raw transactions down to 9,799 verified rows.
  - Designing a PostgreSQL Star Schema with `fact_sales` and 5 dimensions (`dim_customer`, `dim_product`, `dim_location`, `dim_ship_mode`, `dim_date`).
  - Creation of analytical reporting view `vw_sales_full`.

### Week 2: Analysis Questions Phase
* **Deliverables:**
  - `sql/3_analysis_questions.sql`: Comprehensive SQL queries answering key executive and operational questions.
  - `notebooks/2_exploratory_data_analysis.ipynb`: Complete Python EDA notebook with visualizations and statistical calculations.
  - `docs/analysis_questions.md`: Strategic report mapping business questions to analytical insights and recommendations.
  - Figures `05` through `12` in `reports/figures/`.
* **Key Findings (Audited Exact Values):**
  - **Macro Benchmarks:** \$2,261,255.41 total revenue across 4,922 unique orders (9,799 lines); Average Order Value (AOV) of \$459.42; Sales per Customer of \$2,851.52 across 793 customers and 1,861 SKUs; average delivery lag of 3.96 days.
  - **Category Breakdown:** Technology leads (\$827,455.87 / 36.59%), followed by Furniture (\$728,377.20 / 32.21%) and Office Supplies (\$705,422.33 / 31.20%, 60%+ of line volume).
  - **Geographic Concentration:** California (\$446,306.46 / 19.74%) and New York (\$306,361.15 / 13.55%) generate 33.3% of national sales; Bottom 5 states (ND, WV, ME, SD, WY) represent expansion targets.
  - **Q4 Seasonality & Pareto 80/20:** Q4 (Oct–Dec) generates **38.52% (\$871.1K)** of 2015–2018 revenue. Top **22.14% of product SKUs** (412 of 1,861 `product_id`s) drive **80.02%** of cumulative revenue.
  - **Customer Stickiness & RFM Segmentation:** **98.36%** of customers (780/793) place 2+ orders (99.77% of revenue), and **56.62%** (449/793) place 6+ orders driving **71.64% (\$1.62M)** of revenue. By RFM, 102 Champions generate \$540.2K (23.9%), while 99 At-Risk accounts hold \$444.0K (19.6%) and require immediate retention outreach.
  - **Outlier Concentration (IQR Rule > \$500.56):** 1,145 high-value transactions (11.68% of lines) generate \$1,454,775.41 (64.33% of revenue, avg \$1,270.55 vs \$93.19 standard).
  - **Data Scope Note:** The dataset tracks Gross Sales/Revenue without Cost or Profit fields; profitability is not inferred from revenue alone.

### Week 3: Forecasting Questions Phase
* **Deliverables:**
  - `notebooks/3_sales_forecasting.ipynb`: Time-series feature engineering, model benchmarking, and recursive 2019 forecasting.
  - `data/processed/sales_forecast_2019.csv` & `data/processed/category_forecast_2019.csv`: Unified forecast outputs embedded into Tableau.
  - `docs/forecasting_questions.md`: Documentation of forecasting methodology, verified test scores, and demand planning guidelines.
  - Figures `13` through `17` in `reports/figures/`.
* **Verified Methodology & Results:**
  - **Feature Pipeline:** 12-month seasonal lag (`lag_12`), short-term momentum lags (`lag_1`, `lag_2`, `lag_3`), 3-month rolling statistics, cyclical month encoding ($\sin$/$\cos$), and secular trend index.
  - **Model Benchmark (Held-Out 2018 Test Period):**
    - Random Forest Regressor: MAE = \$12,353, RMSE = \$14,829, MAPE = 24.58%, $R^2 = 0.670$.
    - Gradient Boosting Regressor: MAE = \$13,333, RMSE = \$16,148, MAPE = 27.30%, $R^2 = 0.609$.
    - Ridge Regression: MAE = \$13,907, $R^2 = 0.570$.
    - Seasonal Naïve Baseline (Lag-12): MAE = \$15,444, $R^2 = 0.462$.
  - **Driver Attribution:** The 12-month seasonal lag (`lag_12`) accounts for **66.4%** of Gradient Boosting feature importance, followed by secular trend (**12.5%**).
  - **Reconciled 2019 Forecast Horizon (\$0.00 Gap):** Full-year 2019 projected sales reach **\$876,282.54** (**+21.36%** vs 2018's \$722,052.02), peaking in November 2019 at **\$112,158.54**. Proportionally reconciled category projections sum to the exact same **\$876,282.54**: Technology **\$326,579.90** (+21.24%), Office Supplies **\$317,723.54** (+32.18%), Furniture **\$231,979.10** (+9.26%).

### Week 4: Tableau Executive Visualization Dashboard (V6 — Visually & Technically Verified)
* **Deliverables:**
  - `tableau/Store_Sales_Executive_Dashboard.twbx`: Packaged Tableau workbook with **5 embedded native `.hyper` extracts** (`superstore_clean`, `sales_forecast_2019`, `category_forecast_2019`, `customer_rfm`, `model_metrics`) visually & log-verified across all 3 Dashboards on Tableau Public 2026.2 with zero query errors.
  - `docs/tableau_dashboard_guide.md`: Complete dashboard architecture, KPIs, RFM segmentation, navigation, and technical calculation guide.
* **Dashboards Included (3 Executive Dashboards + 1 Dedicated `Executive KPIs` Sheet; All Other 18 Worksheets Hidden; Clickable Header Navigation Buttons; Context Global Filters & Dynamic Titles Across All 3 Dashboards):**
  1. **Executive Sales Overview:** Single consolidated 8-KPI Banner (`Total Revenue`, **Dynamic `YoY Sales Growth %`**, `Total Orders`, `Avg Order Value`, `Total Customers`, `Active SKUs`, `Sales / Customer`, `Avg. Ship Days`), Context Global Filters (`Order Year`, `Region`, `Category` so `FIXED` LOD revenue/shipment shares accurately adapt to every filter), YoY Monthly Comparison with Average Reference Line, Category & Pareto-annotated Sub-Category Drivers, Regional Segment Mix, and Q4/Pareto Executive Insight Banner.
  2. **Geography, RFM & Logistics:** US Revenue & YoY Growth Map, Top 10 & Bottom 5 States (`ND`, `WV`, `ME`, `SD`, `WY`), 6-Tier RFM Segmentation (**Snapshot: Dec 31, 2018**) with **Customer Share %** and **Recommended Action Playbook** per segment, Top 10 VIP Accounts, and **Independent-Axis Shipping SLA** (`Unique Orders` vs. `Avg Delivery Days` on separate scales).
  3. **Seasonality & 2019 Forecast:** Synchronized Dual-Axis 2019 ML Forecast (**\$876.3K**, +21.4%) with **visibly drawn ±12% Projected Forecast Range** (clearly labeled as projected range, not actual sales), Reconciled Category-Level 2018 Actual → 2019 Forecast (**\$0.00 gap**, with prior-year comparison & YoY % in tooltips), Global-Filtered Monthly Seasonality Heatmap (Q4 = 38.5%), Independent-Axis IQR Outlier Analysis (`>$500.56`), and **ML Model Comparison Chart (`R²` & `MAE`)** highlighting **Random Forest** as best holdout model (`R² = 0.670` variance explained, `MAE = $12,353`).

---

## Getting Started

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Run Database Scripts (PostgreSQL)
Execute in order:
1. `sql/1_schema.sql` (Creates schema and star schema tables)
2. `sql/2_load_data.sql` (Loads staging data and populates dimensions and fact table)
3. `sql/3_analysis_questions.sql` (Runs analytical queries)

### 3. Run Jupyter Notebooks
```bash
jupyter lab
```
Navigate to `notebooks/` and run:
- `1_data_preprocessing.ipynb`
- `2_exploratory_data_analysis.ipynb`
- `3_sales_forecasting.ipynb`
