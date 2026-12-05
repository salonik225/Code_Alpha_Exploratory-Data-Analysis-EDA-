# 📊 Sample Superstore — Exploratory Data Analysis (EDA)

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0?style=for-the-badge)](https://seaborn.pydata.org/)
[![SciPy](https://img.shields.io/badge/SciPy-Hypothesis%20Testing-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)](https://scipy.org/)
[![Internship](https://img.shields.io/badge/CodeAlpha-Task%202%20EDA-00B4D8?style=for-the-badge)](#)

> An end-to-end **Exploratory Data Analysis (EDA)** and **statistical business intelligence** study on the US Retail **Sample Superstore** dataset (`9,994` transactions across `2014–2017`), uncovering revenue drivers, margin leaks, discount thresholds, regional performance, customer profitability, and statistically validated business recommendations.

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Executive KPI Summary](#-executive-kpi-summary)
- [Repository Structure](#-repository-structure)
- [Dataset Overview & Data Quality](#-dataset-overview--data-quality)
- [Analysis Workflow](#-analysis-workflow)
- [Key Findings & Quantitative Insights](#-key-findings--quantitative-insights)
  - [1. Univariate & Distribution Insights](#1-univariate--distribution-insights)
  - [2. Category & Sub-Category Performance](#2-category--sub-category-performance)
  - [3. Regional & Segment Performance](#3-regional--segment-performance)
  - [4. Shipping Mode Efficiency](#4-shipping-mode-efficiency)
  - [5. Time-Series & Year-over-Year Growth](#5-time-series--year-over-year-growth)
  - [6. Discount Impact & Correlation Analysis](#6-discount-impact--correlation-analysis)
  - [7. Statistical Hypothesis Testing](#7-statistical-hypothesis-testing)
  - [8. Customer Revenue vs. Profitability](#8-customer-revenue-vs-profitability)
- [Actionable Business Recommendations](#-actionable-business-recommendations)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Analytical Notes](#-analytical-notes)

---

## 🎯 Project Overview

Retail businesses often generate strong top-line revenue while silently losing margin through aggressive discounting, unprofitable product lines, or high fulfillment costs. Conducted as **CodeAlpha Task 2 (`T2_Code_Alpha_EDA.ipynb`)**, this project systematically investigates transactional retail data across **4 years (`2014-01-03` to `2017-12-30`)** to answer core business questions:

- Which product categories and sub-categories drive **profit** versus **losses**?
- How strongly do **discounts** erode transaction profitability, and at what threshold do orders turn negative?
- How do **regions**, **customer segments**, and **shipping modes** compare in both volume and profit margin?
- Are observed differences in profitability across segments, categories, and discount tiers **statistically significant**?
- Who are the highest-revenue, highest-profit, and loss-making customers?

---

## 📈 Executive KPI Summary

| Metric | Value |
| :--- | :--- |
| **Total Sales** | **$2,297,200.86** |
| **Total Profit** | **$286,397.02** |
| **Overall Profit Margin** | **12.47%** |
| **Total Unique Orders** | **5,009** |
| **Total Line-Item Records** | **9,994** |
| **Unique Customers** | **793** |
| **Unique Products** | **1,862** |
| **Date Range** | **2014-01-03 to 2017-12-30** |

---

## 📁 Repository Structure

```text
Task 2/
├── Sample - Superstore.csv     # Raw retail transactional dataset (9,994 rows × 21 columns)
├── T2_Code_Alpha_EDA.ipynb     # Complete Jupyter Notebook (113 cells: EDA, stats, visuals, insights)
└── README.md                   # Project documentation & analytical summary
```

---

## 🗂️ Dataset Overview & Data Quality

The dataset [`Sample - Superstore.csv`](./Sample%20-%20Superstore.csv) contains **9,994 rows** and **21 columns** (`latin1` encoding, ~1.6+ MB in memory):

| Group | Columns |
| :--- | :--- |
| **Order & Shipping** | `Row ID`, `Order ID`, `Order Date`, `Ship Date`, `Ship Mode` |
| **Customer & Geography** | `Customer ID`, `Customer Name`, `Segment`, `Country`, `City`, `State`, `Postal Code`, `Region` |
| **Product Catalog** | `Product ID`, `Category`, `Sub-Category`, `Product Name` |
| **Financials & Metrics** | `Sales`, `Quantity`, `Discount`, `Profit` |

### Data Quality Audit
- **Missing Values:** `0` across all 21 columns.
- **Duplicate Rows:** `0` duplicate records.
- **Negative Sales:** `0` invalid negative sales entries (range: `$0.444` to `$22,638.48`).
- **Loss-Making Transactions:** `1,871` line items (`18.72%` of transactions) recorded negative profit (minimum: `-$6,599.98`).
- **Date Integrity:** `0` invalid shipping dates once `Order Date` and `Ship Date` are parsed as `datetime` (see [Analytical Notes](#-analytical-notes)).

---

## 🔄 Analysis Workflow

```mermaid
flowchart LR
    A["1. Data Loading & Quality Audit"] --> B["2. Business KPI Baseline"]
    B --> C["3. Univariate & Outlier Analysis"]
    C --> D["4. Bivariate & Time-Series Trends"]
    D --> E["5. Discount & Correlation Matrix"]
    E --> F["6. Welch's t-Test Hypothesis Testing"]
    F --> G["7. Region, Shipping & Customer Deep-Dive"]
    G --> H["8. Dashboard & Recommendations"]
```

---

## 🔍 Key Findings & Quantitative Insights

### 1. Univariate & Distribution Insights

| Feature | Mean | Median | Std. Dev. | Min | Max | Skewness |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sales (`$`)** | `229.86` | `54.49` | `623.25` | `0.44` | `22,638.48` | `12.97` |
| **Profit (`$`)** | `28.66` | `8.67` | `234.26` | `-6,599.98` | `8,399.98` | `7.56` |
| **Quantity** | `3.79` | `3.00` | `2.23` | `1` | `14` | `1.28` |
| **Discount** | `15.62%` | `20.00%` | `20.65%` | `0%` | `80%` | `1.68` |

- **Highly Right-Skewed Revenue & Profit:** Most orders are small purchases (median sales `$54.49`, median quantity `3` units), while a small number of large enterprise/high-ticket orders pull the mean up significantly.
- **Outliers Retained:** Boxplot diagnostics identified extreme high-value sales and both positive/negative profit outliers; these represent legitimate large orders and heavily discounted losses rather than corrupt data.

---

### 2. Category & Sub-Category Performance

| Category | Records | Total Sales | Total Profit | Profit Margin |
| :--- | :---: | :---: | :---: | :---: |
| **Technology** | `1,847` | `$836,154.03` | **`$145,454.95`** | **`17.40%`** |
| **Office Supplies** | `6,026` | `$719,047.03` | `$122,490.80` | `17.04%` |
| **Furniture** | `2,121` | `$741,999.80` | `$18,451.27` | **`2.49%`** |

- **Margin Gap:** **Technology** leads both revenue and profit, while **Furniture** generates more sales than Office Supplies (`$742.0K` vs. `$719.0K`) yet yields an alarmingly thin **2.49% margin**.
- **Loss-Making Sub-Categories:** Furniture losses are concentrated in **Tables (`-$17,725.48` profit on `$206,965.53` sales)** and **Bookcases (`-$3,472.56` profit)**, alongside **Supplies (`-$1,189.10`)** in Office Supplies.
- **Top Profit Drivers:** **Copiers (`$55,617.82`)**, **Phones (`$44,515.73`)**, and **Accessories (`$41,936.64`)** lead sub-category profitability.

---

### 3. Regional & Segment Performance

#### By Region
| Region | Records | Total Sales | Total Profit | Profit Margin |
| :--- | :---: | :---: | :---: | :---: |
| **West** | `3,203` | **`$725,457.82`** | **`$108,418.45`** | **`14.94%`** |
| **East** | `2,848` | `$678,781.24` | `$91,522.78` | `13.48%` |
| **Central** | `2,323` | `$501,239.89` | `$39,706.36` | **`7.92%`** |
| **South** | `1,620` | `$391,721.90` | `$46,749.43` | `11.93%` |

- **West** is the strongest market in volume, revenue, profit, and margin (`14.94%`).
- **Central** generates `$109.5K` more sales than **South** (`$501.2K` vs. `$391.7K`) but **less profit** (`$39.7K` vs. `$46.7K`), resulting in the lowest regional margin (`7.92%`).

#### By Customer Segment
| Segment | Records | Total Sales | Total Profit |
| :--- | :---: | :---: | :---: |
| **Consumer** | `5,191` | `$1,161,401.34` | `$134,119.21` |
| **Corporate** | `3,020` | `$706,146.37` | `$91,979.13` |
| **Home Office** | `1,783` | `$429,653.15` | `$60,298.68` |

---

### 4. Shipping Mode Efficiency

| Ship Mode | Records | Total Sales | Total Profit | Profit Margin |
| :--- | :---: | :---: | :---: | :---: |
| **Standard Class** | `5,968` | **`$1,358,215.74`** | **`$164,088.79`** | `12.08%` |
| **Second Class** | `1,945` | `$459,193.57` | `$57,446.64` | `12.51%` |
| **First Class** | `1,538` | `$351,428.42` | `$48,969.84` | **`13.93%`** |
| **Same Day** | `543` | `$128,363.12` | `$15,891.76` | `12.38%` |

- **Standard Class** drives ~59% of revenue and 57% of total profit, while **First Class** achieves the highest profit margin (**13.93%**).

---

### 5. Time-Series & Year-over-Year Growth

| Year | Total Sales | YoY Sales Growth | Total Profit | YoY Profit Growth |
| :---: | :---: | :---: | :---: | :---: |
| **2014** | `$484,247.50` | — | `$49,543.97` | — |
| **2015** | `$470,532.51` | `-2.83%` | `$61,618.60` | `+24.37%` |
| **2016** | `$609,205.60` | `+29.47%` | `$81,795.17` | `+32.74%` |
| **2017** | `$733,215.26` | `+20.36%` | `$93,439.27` | `+14.24%` |

- **Strong Multi-Year Expansion:** Revenue grew **+51.4%** and Profit grew **+88.6%** from 2014 to 2017.
- **Seasonality:** Monthly breakdowns show recurring Q4 peaks (especially late-year months) across all four years.

---

### 6. Discount Impact & Correlation Analysis

#### Correlation Matrix
| | Sales | Profit | Quantity | Discount |
| :--- | :---: | :---: | :---: | :---: |
| **Sales** | `1.00` | `+0.48` | `+0.20` | `-0.03` |
| **Profit** | `+0.48` | `1.00` | `+0.07` | **`-0.22`** |
| **Quantity** | `+0.20` | `+0.07` | `1.00` | `+0.01` |
| **Discount** | `-0.03` | **`-0.22`** | `+0.01` | `1.00` |

#### Loss Rate by Discount Level
| Discount Level | Loss-Making Transactions (%) |
| :---: | :---: |
| `0%` (`4,798` rows) | **`0.00%`** |
| `10%` (`94` rows) | `4.26%` |
| `20%` (`3,657` rows) | `13.73%` |
| `15%` (`52` rows) | `32.69%` |
| `30%` (`227` rows) | **`91.63%`** |
| `40%` (`206` rows) | **`87.38%`** |
| `32%`, `45%`, `50%`, `60%`, `70%`, `80%` | **`100.00%`** |

> [!WARNING]
> **Critical Margin Cliff:** Every single transaction with a discount of **32%** or **45%–80%** resulted in a net financial loss (`100%` loss rate). Even at `30%` and `40%`, roughly **9 out of 10** orders lose money.

---

### 7. Statistical Hypothesis Testing

All tests were conducted using **Welch's two-sample independent t-test** (`equal_var=False`) at significance level **$\alpha = 0.05$**:

| Hypothesis Test | Group 1 Mean | Group 2 Mean | $t$-statistic | $p$-value | Decision ($\alpha = 0.05$) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Consumer vs. Corporate Profit** | `$25.84` | `$30.46` | `-0.856` | `0.3923` | **Fail to reject $H_0$** — No statistically significant difference in mean profit |
| **Technology vs. Office Supplies Profit** | `$78.75` | `$20.33` | `5.727` | `< 0.0001` (`0.0`) | **Reject $H_0$** — Technology earns significantly higher average profit |
| **No Discount vs. Discounted Profit** | `$66.90` | `-$6.66` | `15.738` | `4.36e-55` | **Reject $H_0$** — Discounted transactions are significantly less profitable |

---

### 8. Customer Revenue vs. Profitability

High sales do not automatically equate to high profit:
- **Top Revenue Customer:** `Sean Miller` (`$25,043.05` in sales) does not appear in the top 5 profit-generating customers.
- **Top Profit Customers:** `Tamara Chand` (`$8,981.32`), `Raymond Buch` (`$6,976.10`), `Sanjit Chand` (`$5,757.41`), `Hunter Lopez` (`$5,622.43`), and `Adrian Barton` (`$5,444.81`).
- **Top Loss-Making Customers:** `Cindy Stewart` (`-$6,626.39`), `Grant Thornton` (`-$4,108.66`), `Luke Foster` (`-$3,583.98`), `Sharelle Roach` (`-$3,333.91`), and `Henry Goldwyn` (`-$2,797.96`).

---

## 💡 Actionable Business Recommendations

| Identified Challenge | Supporting Evidence | Strategic Recommendation |
| :--- | :--- | :--- |
| **1. Excessive Discounting Erodes Profit** | Discounted orders average `-$6.66` profit vs. `+$66.90` at 0% discount ($p = 4.36 \times 10^{-55}$); `≥30%` discounts produce `87%–100%` loss rates. | Cap standard promotional discounts around **20%** and require margin-approval guardrails for deeper markdowns. |
| **2. Furniture Underperforms on Margin** | Furniture yields only `2.49%` margin vs. `17.40%` for Technology. | Audit supplier costs, shipping overhead, and regional pricing across the Furniture catalog. |
| **3. Tables & Bookcases Generate Losses** | Tables (`-$17,725.48`) and Bookcases (`-$3,472.56`) are the largest sub-category drains. | Reprice loss-making SKUs, bundle with higher-margin items, or discontinue unviable discount tiers. |
| **4. Regional Margin Disparity** | Central region has a `7.92%` margin compared to `14.94%` in the West. | Investigate Central-region discounting habits and tailor region-specific category mixes. |
| **5. Customer Value Mismatch** | Several high-revenue buyers generate net negative profit. | Shift account retention and loyalty programs to prioritize **profitability** rather than gross sales volume alone. |
| **6. Strong Q4 & Multi-Year Growth** | Sales grew `+51.4%` from 2014 to 2017 with consistent Q4 surges. | Scale Technology & Office Supplies inventory ahead of Q4 seasonal peaks. |

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Data Manipulation:** `pandas`, `numpy`
- **Data Visualization:** `matplotlib`, `seaborn`
- **Statistical Testing:** `scipy.stats` (`ttest_ind`)
- **Environment:** Jupyter Notebook (`Python 3 (Anaconda)`)

---

## 🚀 Getting Started

1. **Clone or download** this repository to your local machine.
2. **Install the required Python libraries:**
   ```bash
   pip install pandas numpy matplotlib seaborn scipy jupyter
   ```
3. **Launch Jupyter Notebook** from the project directory:
   ```bash
   jupyter notebook T2_Code_Alpha_EDA.ipynb
   ```
4. **Run all cells** (`Kernel → Restart & Run All`) to reproduce all KPIs, statistical tests, and visualizations. Ensure [`Sample - Superstore.csv`](./Sample%20-%20Superstore.csv) remains in the same directory as the notebook.

---

## 📝 Analytical Notes

- **Date Comparison in Cell 5:** The initial data quality check `(df["Ship Date"] < df["Order Date"]).sum()` runs before `Order Date` and `Ship Date` are converted with `pd.to_datetime()` in Cell 46, which compares raw `MM/DD/YYYY` strings lexicographically and reports `1,565`. Once parsed as `datetime`, there are **`0`** rows where `Ship Date` precedes `Order Date`.
- **Cell 21 vs. Cell 22:** Cell 21 plots `Category` counts (`Office Supplies`: `6,026`, `Furniture`: `2,121`, `Technology`: `1,847`), while the accompanying markdown note in Cell 22 summarizes `Segment` counts (`Consumer`: `5,191`, `Corporate`: `3,020`, `Home Office`: `1,783`).
