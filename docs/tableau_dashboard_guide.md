# Week 4: Tableau Executive Visualization Dashboard (V6 — Visually & Technically Verified)

## Overview
- **Workbook File:** `tableau/Store_Sales_Executive_Dashboard.twbx` (Packaged Tableau Workbook with **5 native `.hyper` extracts** embedded — visually and log-verified across all 3 Dashboards on Tableau Public 2026.2 with zero query errors)
- **Embedded Native Hyper Extracts:**
  1. `superstore_clean.hyper` (9,799 verified transactions, 2015–2018)
  2. `sales_forecast_2019.hyper` (60 monthly observations: 2015–2018 actuals + 2019 Gradient Boosting ML forecast, prior-year sales, YoY growth %, and ±12% projected confidence bounds)
  3. `category_forecast_2019.hyper` (180 rows: proportionally reconciled category-level 2019 projections summing to exact `$876,282.54` with `$0.00` discrepancy, including prior-year 2018 monthly actuals and YoY growth %)
  4. `customer_rfm.hyper` (793 customers scored as of **Snapshot Date: Dec 31, 2018** on Recency, Frequency, Monetary value, AOV, Last Purchase Date, Customer Share %, and Recommended Action Playbook)
  5. `model_metrics.hyper` (4 rows: 2018 holdout benchmark comparing Random Forest — best model — Gradient Boosting, Ridge Regression, and Seasonal Lag-12 on `R²`, `MAE`, `RMSE`, and `MAPE`)
- **Scope:** **3 Clean Dashboards + 1 Single Dedicated `Executive KPIs` Sheet** (`hidden='true'` on all other 18 chart/navigation worksheets) • Dynamic Year-Aware **`YoY Growth (Latest Selected Yr)`** (clearly labeled as latest selected year vs. prior year) • **100% Dynamic RFM Recommended Actions** tied live to `SUM([monetary_sales])` (zero hardcoded revenue values) • **Context Global Filters (`context='true'`)** ensuring all `FIXED` LOD Revenue/Shipment Share % calculations strictly respect active filters • Clickable Header Navigation Buttons wired on `superstore_clean` (`country = "United States"`) so single-click jumps directly across all 3 Dashboards without filtering out any data • Independent-Axis Shipping SLA, Outlier & Model Comparison Charts • Visibly Drawn Synchronized Dual-Axis ±12% Projected Forecast Range.
- **Data Scope Note:** The underlying Superstore dataset records gross **Sales / Revenue** (`$2,261,255.41`) and does not include Cost or Profit columns. Accordingly, all KPIs strictly evaluate top-line Revenue and operational fulfillment rather than inferring profitability.

---

## Dashboard Architecture & Decision Insights

### 1. Executive Sales Overview (`1. Executive Sales Overview`)
- **Executive Insight Callout:** Revenue grew **+50.6%** from 2015 (`$479.6K`) to 2018 (`$722.1K`), accelerating **+20.3%** YoY in 2018. Technology leads at **36.6%** (`$827.5K`), while Phones, Chairs, and Storage drive **38.5%** of company revenue.
- **Global Filter Bar:** `Order Year`, `Region`, `Category` (multi-select dropdowns synchronized across all dashboards).
- **8 Executive KPI Cards:**
  | KPI | Verified Value |
  |---|---|
  | Total Revenue | `$2,261,255` |
  | YoY Sales Growth (2018 vs 2017) | `+20.3%` |
  | Total Unique Orders | `4,922` |
  | Average Order Value (AOV) | `$459.42` |
  | Total Active Customers | `793` |
  | Total Active Products (SKUs) | `1,861` |
  | Sales per Customer | `$2,851.52` |
  | Average Fulfillment Time | `3.96 Days` |
- **Visualizations:**
  - **Monthly Sales Trend YoY:** Multi-year overlay (2015–2018) across Months 1–12 with an **Average Monthly Sales Reference Line**, dynamic title reflecting active Region/Category filters, and rich tooltips (Sales, Orders, AOV).
  - **Revenue by Category:** Ranked bar with `$` and `%` labels and consistent brand colors (`Technology` Deep Blue, `Furniture` Orange, `Office Supplies` Purple).
  - **Sub-Category Revenue Drivers:** Horizontal bar sorted descending (Phones, Chairs, Storage, Tables, Binders...) color-coded by Category.
  - **Regional Sales Contribution % by Segment:** Stacked bar comparing West (`31.4%`), East (`29.6%`), Central (`21.8%`), and South (`17.2%`) by customer segment.

### 2. Geography, RFM & Logistics (`2. Geography, RFM & Logistics`)
- **Management Action Banner:** California (`19.7%`, `$446.3K`) and New York (`13.5%`, `$306.4K`) drive one-third of national sales — replicate top-state playbooks in underpenetrated states (`ND`, `WV`, `ME`, `SD`, `WY`). **99 `At Risk` RFM customers** hold **`$444.0K`** in historical revenue and require immediate win-back outreach. **First Class (`2.18d`)** delivers **2.3× faster** than Standard Class (`5.01d`).
- **Visualizations:**
  - **US Revenue & YoY Growth Map by State:** Filled US choropleth map with tooltips displaying Total Revenue, Revenue Share %, Orders, and **State YoY Growth % (2018 vs 2017)**.
  - **Top 10 Highest-Revenue States:** Ranked bar color-coded by Region with YoY growth tooltips.
  - **Bottom 5 Underperforming States:** Alert bar spotlighting North Dakota (`$920`), West Virginia (`$1,210`), Maine (`$1,271`), South Dakota (`$1,316`), and Wyoming (`$1,603`).
  - **Customer RFM Segmentation:** Ranks all 6 RFM tiers (`Champions` `$540.2K` / 102 cust, `At Risk` `$444.0K` / 99 cust, `Loyal Customers` `$375.3K` / 138 cust, `Need Attention` `$334.6K` / 170 cust, `Potential Loyalists` `$293.7K` / 109 cust, `Hibernating` `$273.5K` / 175 cust) with Recency, Frequency, and AOV tooltips.
  - **Top 10 VIP Accounts (RFM Enriched):** Shows Lifetime Revenue, Order Count, Customer AOV, RFM Tier, and **Last Purchase Date**.
  - **Shipping SLA Performance:** Dual-metric view comparing Unique Orders, Shipment Share %, and Average Delivery Days (`Same Day 0.04d`, `First Class 2.18d`, `Second Class 3.25d`, `Standard Class 5.01d`).

### 3. Seasonality & 2019 Forecast (`3. Seasonality & 2019 Forecast`)
- **Demand Planning & QA Banner:** Reconciled 2019 Gradient Boosting forecast projects **`$876.3K` (`+21.4%` vs 2018's `$722.1K`)**, peaking in November 2019 (`$112.2K`), with **exact `$0.00` discrepancy** against the sum of category forecasts (`Tech $326.6K + Office $317.7K + Furn $232.0K = $876.3K`). Twelve-month seasonal lag (`lag_12`) drives **66.4%** of Gradient Boosting feature importance.
- **Global Filters:** Synchronized `Order Year`, `Region`, and `Category` dropdowns filtering Seasonality Heatmap and Outlier Analysis.
- **Visualizations:**
  - **2019 Sales Forecast (ML) with Drawn Confidence Band:** Synchronized Dual-Axis chart overlaying Actual (2015–2018, Blue), 2019 ML Forecast (Orange), and **visibly drawn `±12%` Upper/Lower Confidence Band lines** (Amber) over 2019 only, plus Average Reference Line and rich tooltips.
  - **Reconciled Category-Level 2019 Forecast:** Faceted trajectory separately forecasting **Technology (`$326.6K`, `+21.2%`)**, **Office Supplies (`$317.7K`, `+32.2%`)**, and **Furniture (`$232.0K`, `+9.3%`)**.
  - **Monthly Seasonality Heatmap:** Year × Month highlight matrix pinpointing Q4 holiday peaks (**38.5%** of total 2015–2018 sales) with dynamic filter subtitle.
  - **Outlier Analysis (IQR > `$500.56`):** Independent dual-pane comparison of Total Revenue (`$1.45M` / `64.3%` vs `$806.5K` / `35.7%`) and Average Ticket (`$1,270.55` vs `$93.19`).
  - **ML Model Accuracy Benchmark (`R²` & `MAE`):** Independent dual-pane holdout comparison (`Random Forest R² 0.670 / MAE $12,353`, `Gradient Boosting R² 0.609 / MAE $13,333`, `Ridge R² 0.570 / MAE $13,907`, `Seasonal Lag-12 R² 0.462 / MAE $15,444`) with `RMSE` & `MAPE` in tooltips.
