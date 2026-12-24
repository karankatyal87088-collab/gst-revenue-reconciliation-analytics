# 📊 GST Revenue Reconciliation Analysis

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

An end-to-end financial data reconciliation and exploratory analytics project examining **105 months of India’s Goods and Services Tax (GST) collections (July 2017 – March 2026)**, standardized in **INR Crore (₹ Cr)**[cite: 12]. Built as part of the **MBA Finance – Final Capstone Evaluation (Generative AI & Data Analytics)** at **Chitkara University**[cite: 7].

---

## 🎯 Project Overview & Business Problem

Goods and Services Tax (GST) is a foundational revenue stream for the Indian government[cite: 12]. This project transforms raw monthly statutory GSTN records into verified, decision-useful insights for a **Finance Manager**—the primary decision owner responsible for indirect tax forecasting, variance analysis, and fiscal review[cite: 12].

### Core Analytical Questions
1. How have monthly gross GST collections changed over time[cite: 12]?
2. Which financial year recorded the highest gross GST collection[cite: 12]?
3. How much cumulative revenue came from **domestic** versus **import** components[cite: 12]?
4. Which GST tax components (**CGST, SGST, IGST, Compensation Cess**) contribute most to total collection[cite: 12]?
5. What data-quality limitations and reconciliation checks should be considered before executive reporting[cite: 12]?

---

## 📁 Verified Data Source

* **Dataset:** GST Monthly Collections GSTN Report (`GST_Monthly_Collections_105_Rows_GSTN_Report.csv`)[cite: 12]
* **Authoritative Source:** GSTN – *9 Years of GST Statistical Report (2017–2026)*, pp. 17–25[cite: 12]
* **Source URL:** [https://gstn.org.in/](https://gstn.org.in/)[cite: 12]
* **Observation Grain:** 1 monthly observation per row (105 rows × 18 columns)[cite: 12]
* **Reporting Period:** July 2017 (`2017-07-01`) to March 2026 (`2026-03-01`)[cite: 12]
* **Unit Standard:** ₹ Crore (INR Crore)[cite: 12]

---

## 🔍 Key Findings & Reconciliation Highlights

| Metric / KPI | Verified Value (₹ Cr) | Notes |
| :--- | :---: | :--- |
| **Cumulative Gross GST** | **₹14,131,771.0** | Across 105 monthly records[cite: 12] |
| **Average Monthly Gross GST** | **₹134,588.3** | Median: ₹131,526.0 Cr[cite: 12] |
| **Gross Domestic GST** | **₹10,584,015.0** | Dominant revenue source (~74.9%)[cite: 7, 12] |
| **Gross Import GST** | **₹3,547,756.1** | Trade-linked component (~25.1%)[cite: 7, 12] |
| **Peak Financial Year** | **FY 2025-26** | ₹2,331,818.0 Cr total (₹194,318.2 Cr/month avg.)[cite: 12] |
| **Data Quality Audit** | **PASS** | 0 missing cells, 0 duplicates, 0 repeated dates[cite: 12] |
| **IQR Outlier Boundary** | **₹285,392.0** | 0 months flagged above upper boundary[cite: 12] |

### ⚠️ Data Governance & Limitations Noted
* **Partial-Year Base:** FY 2017-18 covers **9 months** (Jul 2017 – Mar 2018) and should be normalized by monthly averages rather than compared directly as raw annual totals[cite: 12].
* **Genuine Zero Entry:** `Cess_Domestic` contains **1 genuine zero** (July 2017 launch month), which was retained rather than treated as missing data[cite: 12].
* **Rounding Variance:** The sum of domestic and import totals shows a minor `₹0.1 Cr` rounding difference against the headline gross total[cite: 12].

---

## 💡 Recommendations

* **Normalize on Monthly Run-Rates:** Use rolling 12-month averages and medians rather than raw annual sums to avoid partial-year or seasonal distortion[cite: 7, 12].
* **Decouple Domestic & Import Forecasts:** Track domestic GST against internal consumption trends while monitoring import GST against trade volumes and FX sensitivity[cite: 7].
* **Automate Ingestion Checks:** Keep automated validation rules for missing cells, duplicate dates, unit consistency, and rounding tolerance in monthly reporting pipelines[cite: 7, 12].

---

## 🛠️ Tools & Technologies Used

* **Python (Google Colab):** Data inspection, cleaning, aggregation, and reconciliation[cite: 12]
* **Pandas & NumPy:** Data manipulation, descriptive statistics, and IQR outlier screening[cite: 12]
* **Matplotlib & Seaborn:** Bar charts, histograms, and box plots for distribution & trend analysis[cite: 12]
* **NotebookLM:** Source-grounded research synthesis and domain verification[cite: 7]
* **GitHub:** Version control and portfolio documentation[cite: 7]

---

## 📂 Repository Deliverables

* `GST_Revenue_Reconciliation.ipynb` — Group Google Colab analysis notebook[cite: 12]
* `G5_2620982612_Karan_Katyal_Report-v2.docx` — Individual Industry Capstone Project Report[cite: 7]
* `Group5_Capstone_PPT.pptx` — Group Capstone Presentation *(upload file)*
* `Group5_Prompt_Engineering_Log.pdf` — Group Prompt Engineering Log & AI-Use Declaration *(upload file)*

---

## 👤 Individual Contribution & Skills Acquired

**Submitted By:** Karan Katyal | **Roll No.:** `2620982612` | **Group No.:** `5`[cite: 7]  
**Submitted To:** Professor Lavanya Srivastava[cite: 7]  
**Institution:** Chitkara University — MBA Finance[cite: 7]  
**NotebookLM Link:** *(Paste your public "Anyone with the link – Viewer" URL here)*

### Contribution Summary
* Verified the primary GSTN statistical dataset and mapped source page citations (pp. 17–25)[cite: 7, 12].
* Contributed to Python data cleaning, IQR outlier checks, and financial-year aggregations in Google Colab[cite: 7, 12].
* Authored the individual case-study report separating reported facts from analytical interpretation, accompanied by custom visual charts[cite: 7].

### Skills Acquired
* Financial Data Reconciliation & Data-Quality Auditing[cite: 7, 12]
* Exploratory Data Analysis (EDA) in Python (`pandas`, `numpy`)[cite: 12]
* Business Data Visualization (`matplotlib`, `seaborn`)[cite: 12]
* Prompt Engineering, Source Verification & AI-Assisted Financial Reporting[cite: 7]

---

## 📎 AI-Use Declaration

Generative AI tools (Google Gemini, Perplexity, and NotebookLM) were used for research discovery, Python code structuring, prompt refinement, and report formatting[cite: 7]. All numerical outputs, cumulative sums, financial-year totals, and IQR calculations were independently verified against the raw GSTN CSV dataset inside Google Colab[cite: 7].
