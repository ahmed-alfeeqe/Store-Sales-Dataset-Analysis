# Week 2: Analysis Questions Phase

## 1. Executive Summary & Purpose

The objective of **Week 2** is to transition from data preparation to strategic business intelligence. By interrogating the cleaned Superstore sales dataset (9,799 verified transactions across 2015–2018), we formulate and answer critical questions that executive leaders, category managers, regional sales heads, and logistics planners need to optimize revenue, streamline operations, and enhance customer lifetime value.

> **Data Scope Note:** This dataset tracks **Sales (Gross Revenue)** and operational fulfillment attributes; Cost and Profit columns are not present in the source file. Accordingly, all metrics evaluate top-line Revenue performance rather than inferring profitability.

The analysis is performed using:
- **SQL (PostgreSQL):** Scripts in `sql/3_analysis_questions.sql` targeting both the consolidated analytical view `vw_sales_full` and normalized star-schema tables (`fact_sales`, `dim_*`).
- **Python (pandas, seaborn, matplotlib):** Documented comprehensively in `notebooks/2_exploratory_data_analysis.ipynb`.
- **Visual Evidence:** High-resolution charts saved in `reports/figures/`.

---

## 2. Core Business Analysis Questions

### Category 1: Executive Financial & Operational KPIs
* **Question 1.1:** What is the overall macro performance of the Superstore across the 4-year lifecycle?
* **Business Stakeholder:** Chief Executive Officer (CEO), Chief Financial Officer (CFO).
* **Findings:**
  - Total Revenue: **\$2,261,255.41** across **4,922 unique orders** and **9,799 line items**.
  - Average Order Value (AOV): **\$459.42** per unique order (Average line item value: **\$230.76**).
  - Sales per Customer: **\$2,851.52** across **793 active customers**.
  - Active Catalog Size: **1,861 unique product SKUs**.
  - Average Shipping Lead Time: **3.96 days** (Median 4 days).

---

### Category 2: Product Category & Sub-Category Performance
* **Question 2.1:** Which product categories generate the highest total revenue, and how does item volume compare to gross dollars?
* **Question 2.2:** What are the top and bottom performing sub-categories within each category?
* **Findings:**
  - **Technology:** Generates **\$827,455.87 (36.59% of total revenue)** across 1,813 transactions with the highest average line ticket (**\$456.40**).
  - **Furniture:** Generates **\$728,377.20 (32.21% of revenue)** from 2,077 transactions (average line ticket **\$350.69**).
  - **Office Supplies:** Generates **\$705,422.33 (31.20% of revenue)** from 5,909 transactions (over 60% of total unit volume, average line ticket **\$119.38**).
  - **Top Sub-Categories:** **Phones** (\$327,782.45), **Chairs** (\$322,822.76), and **Storage** (\$219,343.39) collectively account for **38.5%** of all company revenue.
  - **Underperforming Sub-Categories:** **Fasteners** (\$3,001.96), **Labels** (\$12,347.73), and **Envelopes** (\$16,354.20).

---

### Category 3: Geographic & Regional Territory Dominance
* **Question 3.1:** How do sales and shipping speeds vary across geographic regions (West, East, Central, South)?
* **Question 3.2:** Which states drive national revenue, and which 5 states require market intervention?
* **Findings:**
  - **West Region:** **\$710,219.68 (31.41%)** — top performing region.
  - **East Region:** **\$669,237.35 (29.60%)**.
  - **Central Region:** **\$492,646.91 (21.79%)**.
  - **South Region:** **\$389,151.46 (17.21%)** — lowest volume territory.
  - **Top 5 States (51.9% of National Revenue):** California (**\$446,306.46 / 19.74%**), New York (**\$306,361.15 / 13.55%**), Texas (\$168,572.53 / 7.45%), Washington (\$135,206.85 / 5.98%), and Pennsylvania (\$116,276.65 / 5.14%).
  - **Bottom 5 Underperforming States:** North Dakota (\$919.91), West Virginia (\$1,209.82), Maine (\$1,270.53), South Dakota (\$1,315.56), and Wyoming (\$1,603.14).

---

### Category 4: Customer Segmentation & RFM Loyalty Analysis
* **Question 4.1:** How do sales distribute across Consumer, Corporate, and Home Office segments?
* **Question 4.2:** How do customers segment under **RFM (Recency, Frequency, Monetary)** scoring, and where is churn risk concentrated?
* **Findings (`data/processed/customer_rfm.csv`):**
  - **Champions (102 customers / 12.9%):** Generate **\$540,221.91 (23.9% of revenue)** — avg recency **26 days**, avg **9.3 orders**.
  - **At Risk (99 customers / 12.5%):** Represent **\$443,964.28 (19.6% of historical revenue)** with high historical frequency (avg **7.6 orders**) but dormant for an average of **229 days** — highest-priority win-back target.
  - **Loyal Customers (138 / 17.4%):** **\$375,272.64** (avg 53 days recency, 8.3 orders).
  - **Need Attention (170 / 21.4%):** **\$334,572.94** (avg 101 days recency, 4.9 orders).
  - **Potential Loyalists (109 / 13.7%):** **\$293,726.39** (avg 27 days recency, 5.5 orders).
  - **Hibernating (175 / 22.1%):** **\$273,497.27** (avg 376 days recency, 3.7 orders).

---

### Category 5: Logistics & Fulfillment Performance
* **Question 5.1:** How are orders split across shipping modes, and is First Class significantly faster than Standard Class?
* **Findings:**
  - **Standard Class:** 5,858 lines (**59.78% share**, 2,945 orders) — avg delivery **5.01 days**.
  - **Second Class:** 1,902 lines (**19.41% share**, 944 orders) — avg delivery **3.25 days**.
  - **First Class:** 1,501 lines (**15.32% share**, 772 orders) — avg delivery **2.18 days** (**2.3× faster** than Standard Class).
  - **Same Day:** 538 lines (**5.49% share**, 261 orders) — avg delivery **0.04 days**.

---

### Category 6: Temporal Trends, YoY Growth & Seasonality
* **Findings:**
  - **2015:** \$479,574.84
  - **2016:** \$459,436.01 (**-4.20%** YoY dip)
  - **2017:** \$600,192.55 (**+30.64%** YoY surge)
  - **2018:** \$722,052.02 (**+20.30%** YoY growth)
  - Overall 4-year compound expansion: **+50.56%** from 2015 to 2018.
  - **Q4 Seasonality:** Q4 (Oct–Dec) drives **38.52% (\$871,138.18)** of total 2015–2018 sales, peaking in **November** and **December**.
  - **Repeat Customers:** **98.36%** of accounts (780/793) place 2+ orders (99.77% of revenue), and **56.62%** (449/793) place **6+ orders**, driving **71.64% (\$1.62M)** of total revenue.

---

### Category 7: Revenue Concentration & Outlier Analysis (IQR Rule)
* **Exact IQR Detection Threshold (`Q3 + 1.5 × IQR`):** `Q1 = $17.25`, `Q3 = $210.57`, `IQR = $193.32` → **Threshold = \$500.56** (Max Standard = \$500.24; Min Outlier = \$501.81).
* **Findings:**
  - **High-Value Outliers (`> $500.56`):** **1,145 transactions (11.68% of lines)** generate **\$1,454,775.41 (64.33% of total revenue)** with an average transaction value of **\$1,270.55**.
  - **Standard Transactions (`<= $500.56`):** **8,654 transactions (88.32% of lines)** generate **\$806,480.00 (35.67% of total revenue)** with an average transaction value of **\$93.19**.
  - **Product Pareto:** The top **22.14% of product SKUs** (412 of 1,861 `product_id`s) generate **80.02% of cumulative revenue**.
