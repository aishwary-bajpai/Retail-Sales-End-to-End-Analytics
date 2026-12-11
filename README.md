# 📊 Retail Store Sales: End-to-End Data Cleaning, Statistical EDA & BI Dashboard

## 📌 Business Problem
Retail chains often lose margin and stock efficiency due to unrecorded POS product codes, blind discounting, and unmonitored seasonal spikes. This end-to-end project audits **12,575 raw retail transactions**, restores missing product/pricing records through deterministic logic, validates channel behavior statistically, and delivers an interactive **2-page Power BI Executive Dashboard**.

---

## 🏗️ Project Architecture & Workflow
1. **Data Quality Audit & Deterministic Imputation (`notebooks/data_cleaning.ipynb`):**
   - Recovered **604 missing `Item` names** via deterministic `(Category, Price Per Unit) -> Item` mapping.
   - Back-calculated `Price Per Unit = Total Spent / Quantity` to recover **609 missing prices and items** (`0` missing product/price records remaining).
   - Restored **126 missing `Quantity`** (`Total Spent / Price Per Unit`) and **126 missing `Total Spent`** (`Quantity * Price Per Unit`) records, while preserving 478 unrecoverable rows and 4,199 `NaN` discount flags to prevent artificial data distortion.
2. **Statistical Exploratory Data Analysis (Python):**
   - Conducted Pareto 80/20 product analysis, seasonal trend evaluation, and spending distribution checks (`Pearson r = 0.711` between basket size and total spend).
   - Executed a non-parametric **Mann-Whitney U hypothesis test** on top online-gap items (`Item_19_CEA`, `Item_22_CEA`, `Item_20_EHE`), confirming statistically higher online order quantities (`p = 0.0061`, Rank-Biserial Effect Size `r = -0.20`).
3. **Star Schema Modeling & Executive BI (`dashboard/Retail_Sales_Dashboard.pbix`):**
   - Modeled a clean Star Schema (`cleaned_sales` fact table linked to `DimProduct` and `DimDate`).
   - Built dynamic DAX measures (`CALCULATE`, `ALL`, `DIVIDE`, `PREVIOUSMONTH` MoM Growth %) and a 90-day ETS sales forecast (`95% CI`, excluding partial Jan 2025 data).

---

## 💡 Key Findings & Actionable Recommendations (`WHAT → WHY → ACTION`)

| Focus Area | Key Finding (`WHAT` & `WHY`) | Recommended Action (`ACTION`) |
| :--- | :--- | :--- |
| **Revenue & Retention** | Generated **$1,566,257** across **12,575 orders** (valid-bill AOV: **$129.47**). All 25 customer IDs are repeat buyers. | Introduce a tiered loyalty program to increase purchase frequency among repeat accounts. |
| **Category Balance** | **Butchers ($208.8K)** leads revenue, while all 8 categories remain tightly balanced (**11.6%–13.3%** share each). | Maintain balanced inventory allocation across all 8 core categories rather than over-indexing on one. |
| **Peak Seasonality** | **January ($176.1K combined)** consistently drives peak monthly demand; **Dec 2024 ($48.7K)** saw a strong holiday surge. | Ramp up stock procurement and store staffing 3–4 weeks ahead of the Dec–Jan peak window. |
| **Channel & Basket Size** | **Online ($798.1K)** and **In-Store ($768.2K)** perform nearly evenly (~51% vs. 49%), with significantly larger online basket quantities for top electronics/household items (`p = 0.0061`). | Prioritize online stock availability and digital wallet promotions for high-ticket electronics & household SKUs. |
| **Discount Discipline** | **33.75%** confirmed discounted revenue vs. **33.18%** full-price (**33.07%** unrecorded `NaN`). | Fix POS logging for `Discount Applied` and restrict broad discounting where full-price demand is already strong. |

---

## 🖥️ Dashboard Preview

### Page 1: Executive Overview
![Executive Overview](dashboard/dashboard_page1.png)

### Page 2: Diagnostic Analysis & 90-Day Forecast
![Diagnostic Analysis](dashboard/dashboard_page2.png)

---

## 📂 Repository Structure
- `data/` — Raw (`retail_store_sales.csv`) and cleaned (`cleaned_sales.csv`) datasets.
- `notebooks/` — End-to-end data cleaning, statistical hypothesis testing, and EDA notebook (`data_cleaning.ipynb`).
- `dashboard/` — Interactive Power BI report (`Retail_Sales_Dashboard.pbix`) and high-resolution previews.
-
