# Store Sales Dataset Analysis — DEPI Round 5 Graduation Project

> **Digital Egypt Pioneers Initiative (DEPI) — Round 5 | Professional Data Analysis Track**

---

## Project Idea

Retail organizations generate thousands of daily transactions across products, regions, customer segments, and fulfillment channels, yet raw transactional tables rarely translate into immediate executive decisions. **Store Sales Dataset Analysis** transforms four years of US Superstore transactional records (2015–2018; 9,799 verified rows) into a complete end-to-end **Business Intelligence & Predictive Analytics** solution—combining a normalized PostgreSQL Star Schema, SQL & Python Exploratory Data Analysis, RFM Customer Segmentation, Machine Learning 2019 Demand Forecasting, and an interactive 3-page Tableau Executive Dashboard.

---

## Project Overview & Objectives

- **Data Engineering & Modeling:** Clean and validate 9,800 raw retail records down to 9,799 verified transactions, detect revenue outliers statistically via the IQR rule (`> $500.56`), and load the data into a PostgreSQL **Star Schema** (`fact_sales` + 5 dimensions + analytical reporting view `vw_sales_full`).
- **Strategic Business Analytics:** Answer high-impact executive, merchandising, regional, customer retention, and logistics SLA questions using PostgreSQL SQL and Python visual EDA.
- **Customer Value & Retention (RFM):** Segment all 793 customers into 6 actionable RFM tiers (`Champions`, `Loyal Customers`, `Potential Loyalists`, `Need Attention`, `At Risk`, `Hibernating`) as of the **Dec 31, 2018** snapshot.
- **Predictive Demand Forecasting:** Engineer time-series lag, rolling, and cyclical seasonality features to benchmark 4 ML/baseline models on a held-out 2018 test set and produce a **fully reconciled 2019 monthly & category-level sales forecast** (`$0.00` discrepancy).
- **Executive Decision Dashboard:** Deliver a packaged, self-contained **Tableau Executive Dashboard** (`.twbx` with 5 embedded native `.hyper` extracts) enabling executives to monitor dynamic YoY KPIs, cross-filter across dimensions, and plan 2019 inventory budgets.

---

## Tools & Technologies

| Layer | Technologies |
|---|---|
| **Programming & Analytics** | Python (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`), Jupyter Notebook |
| **Database & Data Modeling** | PostgreSQL, SQL (Star Schema DDL, Window Functions, CTEs, Views) |
| **Machine Learning** | `scikit-learn` (Random Forest, Gradient Boosting, Ridge Regression, Seasonal Lag-12) |
| **BI & Visualization** | Tableau Public 2026.2 (`.twbx`, native `.hyper` extracts, Context Filters, LODs, Actions) |
| **Version Control & Docs** | Git, GitHub, Markdown |

---

## Team Members

| No. | Name |
|---|---|
| 1 | **Rowan Osama** |
| 2 | **Martin Ehab** |
| 3 | **Ahmed Mohamed** |
| 4 | **Mostafa Hamdy** |
| 5 | **Marwan Khaled** |

---

## Roles & Responsibilities

| Member | Phase | Core Responsibilities & Deliverables |
|---|---|---|
| **Rowan Osama** | **Week 1** | Data Cleaning & Preprocessing, IQR Outlier Detection, PostgreSQL Star Schema Design & Data Loading (`1_data_preprocessing.ipynb`, `1_schema.sql`, `2_load_data.sql`, `docs/data_model.md`, ERD, `reports/cleaning_log.csv`, Figures `01–04`). |
| **Martin Ehab** | **Week 2** | Exploratory Data Analysis (EDA), Analytical SQL Queries, Business KPIs, Product Pareto 80/20 Analysis, Regional & Shipping SLA Insights (`2_exploratory_data_analysis.ipynb`, `3_analysis_questions.sql`, `docs/analysis_questions.md`, Figures `05–12`). |
| **Ahmed Mohamed** | **Week 3** | Time-Series Decomposition, Feature Engineering (`lag_12`, rolling & cyclical features), ML Model Benchmarking (RF, GB, Ridge, Lag-12), and Reconciled 2019 Overall & Category Forecasting (`3_sales_forecasting.ipynb`, `docs/forecasting_questions.md`, Figures `13–17`, forecast & metrics CSVs). |
| **Mostafa Hamdy & Marwan Khaled** | **Week 4** | Interactive Tableau Executive Dashboard Development (3 Dashboards + Consolidated Dynamic KPI Sheet, RFM Segmentation, Dual-Axis Confidence Band, Model Benchmark & Cross-Filtering), Dashboard Guide & DEPI Infographic (`tableau/Store_Sales_Executive_Dashboard.twbx`, `docs/tableau_dashboard_guide.md`, `reports/Store_Sales_Infographic_DEPI.pdf`). |

---

## Work Plan & Timeline

| Phase | Milestone | Status | Key Outputs |
|---|---|---|---|
| **Week 1** | Data Model, Cleaning & Preprocessing | Completed | Cleaned dataset (`9,799` rows), PostgreSQL Star Schema, ERD, Figures `01–04` |
| **Week 2** | Analysis Questions Phase (SQL & EDA) | Completed | Analytical SQL suite, EDA notebook, Pareto & seasonality report, Figures `05–12` |
| **Week 3** | Forecasting Questions Phase (ML) | Completed | Holdout 2018 benchmark, reconciled 2019 forecasts (`$0.00` gap), Figures `13–17` |
| **Week 4** | Tableau Executive Dashboard & Final Delivery | Completed | Packaged `.twbx` (5 `.hyper` extracts), Dashboard Guide, DEPI Infographic |

---

## KPIs

All KPIs below are audited directly from `data/processed/superstore_clean.csv` (2015–2018) and synchronized 100% across SQL, Notebooks, CSVs, and Tableau:

| KPI | Verified Value | Business Context |
|---|---|---|
| **Total Revenue** | **\$2,261,255.41** | Gross sales across 9,799 verified transactions (2015–2018) |
| **Total Unique Orders** | **4,922** | Distinct customer orders processed |
| **Average Order Value (AOV)** | **\$459.42** | Gross revenue per unique order |
| **Total Active Customers** | **793** | Unique accounts (`98.4%` repeat with 2+ orders) |
| **Total Active Products (SKUs)** | **1,861** | Distinct `product_id` SKUs (`22.1%` drive `80.0%` of revenue) |
| **Sales per Customer** | **\$2,851.52** | Average 4-year customer lifetime revenue |
| **Average Delivery Time** | **3.96 Days** | First Class (`2.18d`) is **2.3× faster** than Standard Class (`5.01d`) |
| **YoY Sales Growth (2018 vs. 2017)** | **+20.30%** | 4-year expansion of **+50.56%** from 2015 (`$479.6K`) to 2018 (`$722.1K`) |
| **Top Revenue Category** | **Technology (\$827.5K / 36.6%)** | Followed by Furniture (`$728.4K` / `32.2%`) and Office Supplies (`$705.4K` / `31.2%`) |
| **Top Revenue Region** | **West (\$710.2K / 31.4%)** | Followed by East (`29.6%`), Central (`21.8%`), and South (`17.2%`) |
| **Q4 Seasonality Share** | **38.52% (\$871.1K)** | October–December accounts for over one-third of annual sales |
| **High-Value Outliers (`IQR > $500.56`)** | **1,145 lines (11.7%) → 64.3% Rev** | `\$1,454,775.41` revenue (`$1,270.55` avg ticket vs. `$93.19` standard) |
| **Reconciled 2019 Forecasted Sales** | **\$876,282.54 (+21.36% YoY)** | Peak in November 2019 (`$112.2K`); `±12%` projected range (`$771K–$981K`) |

> **Data Scope Note:** The Superstore dataset records gross **Sales / Revenue** and does not contain Cost or Profit columns; profitability is intentionally not fabricated or inferred from revenue alone.

---

## Project Methodology

1. **Data Cleaning & Validation:** Removed invalid/duplicate anomalies (`9,800 → 9,799` rows), standardized dates, engineered `ship_days`, `order_year`, `order_quarter`, `order_month`, `year_month`, and flagged IQR outliers (`Q3 + 1.5 × IQR = $500.56`).
2. **Dimensional Modeling (PostgreSQL):** Built `fact_sales` linked to `dim_customer`, `dim_product`, `dim_location`, `dim_ship_mode`, and `dim_date`, exposed via `vw_sales_full`.
3. **Exploratory & Customer Analytics:** Computed YoY growth, category/sub-category concentration, Pareto 80/20 curve, shipping SLA benchmarks, and 6-tier **RFM Customer Segmentation** (Snapshot Date: `Dec 31, 2018`).
4. **Time-Series Machine Learning:** Created 11 engineered features (`trend`, `month`, `quarter`, `sin_month`, `cos_month`, `lag_1`, `lag_2`, `lag_3`, `lag_12`, `rolling_mean_3`, `rolling_std_3`), evaluated on strict out-of-sample 2018 holdout, and generated proportionally reconciled 2019 forecasts (`$0.00` gap between overall and category sums).
5. **Interactive BI Engineering:** Packaged all 5 native `.hyper` extracts into Tableau with Context Global Filters (`context='true'`), dynamic YoY calculations, dynamic revenue-linked RFM action playbooks, clickable navigation actions, and cross-filtering.

---

## Key Findings & Business Insights

- **Strong Multi-Year Expansion:** Annual revenue grew **+50.56%** from 2015 (`$479,574.84`) to 2018 (`$722,052.02`), accelerating **+30.64%** in 2017 and **+20.30%** in 2018.
- **Category & Sub-Category Concentration:** Technology leads at **36.59%** (`$827,455.87`); top sub-categories (Phones, Chairs, Storage, Tables, Binders) anchor top-line performance.
- **Pareto Principle (80/20):** The top **22.14% of product SKUs** (`412` of `1,861`) generate **80.02%** of total cumulative revenue.
- **Geographic Concentration & Expansion Targets:** California (`$446.3K` / `19.7%`) and New York (`$306.4K` / `13.5%`) drive **33.3%** of national sales, while the Bottom 5 states (`ND`, `WV`, `ME`, `SD`, `WY`) represent targeted growth opportunities.
- **Customer Loyalty & RFM Action Playbook (Snapshot: Dec 31, 2018):**
  - **98.36%** of customers (`780/793`) place 2+ orders (`99.77%` of revenue), and **56.62%** (`449/793`) place **6+ orders**, generating **71.64% (`$1.62M`)** of revenue.
  - **Champions (102 | 12.9%):** `$540.2K` → *Reward & Retain (VIP Perks & Early Access)*.
  - **At Risk (99 | 12.5%):** `$444.0K` → *Urgent Re-Engagement Campaign*.
  - **Hibernating (175 | 22.1%):** `$273.5K` → *Automated Win-Back Campaign*.
- **Fulfillment SLA:** Standard Class carries **59.8%** of shipments at `5.01` avg days, whereas First Class delivers in `2.18` days (**2.3× faster**).

---

## Machine Learning & Forecasting

### Verified 2018 Holdout Model Comparison (Train: 2015–2017 | Test: 2018)

| Model | $R^2$ Score *(Variance Explained)* | MAE ($) | RMSE ($) | MAPE (%) |
|---|---:|---:|---:|---:|
| **Random Forest Regressor** *(Best Holdout Model)* | **0.670** | **\$12,353.03** | **\$14,828.85** | **24.58%** |
| **Gradient Boosting Regressor** *(2019 Recursive Forecast)* | 0.609 | \$13,332.94 | \$16,147.95 | 27.30% |
| **Ridge Regression** | 0.570 | \$13,906.98 | \$16,924.49 | 32.34% |
| **Seasonal Naïve Baseline (Lag-12)** | 0.462 | \$15,444.18 | \$18,932.10 | 24.86% |

- *$R^2$ measures the proportion of variance in monthly sales explained by the model (not classification accuracy).*
- **Feature Importance Attribution:** `lag_12` accounts for **66.4%** of Gradient Boosting feature importance, followed by secular `trend` (**12.5%**).

### Reconciled 2019 Forecast Horizon (Exact `$0.00` Discrepancy)

| Category | 2018 Actual | 2019 Projected (Reconciled) | Expected YoY Growth |
|---|---:|---:|---:|
| **Technology** | \$269,370.69 | **\$326,579.90** | **+21.24%** |
| **Office Supplies** | \$240,367.54 | **\$317,723.54** | **+32.18%** |
| **Furniture** | \$212,313.80 | **\$231,979.10** | **+9.26%** |
| **Total (Exact Match)** | **\$722,052.02** | **\$876,282.54** | **+21.36%** |

---

## Tableau Executive Dashboard Previews

### 1. Executive Sales Overview (Dynamic YoY KPIs, YoY Trends, Category & Pareto Drivers)
![Executive Sales Overview](reports/figures/18_tableau_dashboard_1_overview.png)

### 2. Geography, RFM Customer Loyalty & Logistics SLA
![Geography, RFM & Logistics](reports/figures/19_tableau_dashboard_2_geo_rfm.png)

### 3. Seasonality, Reconciled 2019 ML Forecast (±12% Range) & Model Comparison
![Seasonality & 2019 Forecast](reports/figures/20_tableau_dashboard_3_forecast.png)

---

## Instructor

- **Eng. ISLAM ATEF** — DEPI Round 5 Professional Data Analysis Track

---

## Project Files & Final Submission Links

- **Final Deliverable Package (Google Drive):** [Open Final Submission Folder](https://drive.google.com/drive/folders/17CWDv6sXo1hTG2CcNfjltw_vzHA3eX0o?usp=drive_link)
- **Interactive Tableau Packaged Workbook:** [`tableau/Store_Sales_Executive_Dashboard.twbx`](tableau/Store_Sales_Executive_Dashboard.twbx) *(opens directly in Tableau Public 2026.2+ with 5 embedded `.hyper` extracts)*
- **DEPI Project Infographic (PDF):** [`reports/Store_Sales_Infographic_DEPI.pdf`](reports/Store_Sales_Infographic_DEPI.pdf)
- **Documentation Suite:**
  - [`docs/data_model.md`](docs/data_model.md) — Week 1 Star Schema & ERD
  - [`docs/analysis_questions.md`](docs/analysis_questions.md) — Week 2 Strategic Business Insights
  - [`docs/forecasting_questions.md`](docs/forecasting_questions.md) — Week 3 ML Forecasting Methodology & Results
  - [`docs/tableau_dashboard_guide.md`](docs/tableau_dashboard_guide.md) — Week 4 Tableau Architecture & Interactivity Guide

### Repository Structure

```text
Store-Sales-Dataset-Analysis/
├── data/
│   ├── raw/
│   │   └── Superstore Sales Dataset.csv
│   └── processed/
│       ├── superstore_clean.csv
│       ├── customer_rfm.csv
│       ├── sales_forecast_2019.csv
│       ├── category_forecast_2019.csv
│       └── model_metrics.csv
├── docs/
│   ├── data_model.md
│   ├── analysis_questions.md
│   ├── forecasting_questions.md
│   └── tableau_dashboard_guide.md
├── notebooks/
│   ├── 1_data_preprocessing.ipynb
│   ├── 2_exploratory_data_analysis.ipynb
│   └── 3_sales_forecasting.ipynb
├── reports/
│   ├── cleaning_log.csv
│   ├── Store_Sales_Infographic_DEPI.pdf
│   └── figures/
│       ├── 01_sales_distribution.png ... 17_category_level_sales_forecast_2019.png
│       ├── 18_tableau_dashboard_1_overview.png
│       ├── 19_tableau_dashboard_2_geo_rfm.png
│       └── 20_tableau_dashboard_3_forecast.png
├── sql/
│   ├── 1_schema.sql
│   ├── 2_load_data.sql
│   └── 3_analysis_questions.sql
├── tableau/
│   └── Store_Sales_Executive_Dashboard.twbx
├── requirements.txt
└── README.md
```

---

## Installation & Getting Started

### 1. Install Python Dependencies
```bash
pip install -r requirements.txt
```

### 2. Run PostgreSQL Star Schema & Analytical SQL
Execute in order:
1. `sql/1_schema.sql` — Creates Star Schema tables, constraints, and `vw_sales_full`
2. `sql/2_load_data.sql` — Loads staging data and populates dimensions and `fact_sales`
3. `sql/3_analysis_questions.sql` — Runs Week 2 executive analytical queries

### 3. Run Jupyter Notebooks
```bash
jupyter lab
```
Execute `notebooks/1_data_preprocessing.ipynb` → `notebooks/2_exploratory_data_analysis.ipynb` → `notebooks/3_sales_forecasting.ipynb`.

### 4. Open Tableau Executive Dashboard
Open `tableau/Store_Sales_Executive_Dashboard.twbx` directly in **Tableau Public Desktop (2026.2+)** or **Tableau Desktop**—all 5 `.hyper` extracts are pre-packaged inside.
