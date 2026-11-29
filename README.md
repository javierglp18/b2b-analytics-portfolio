# B2B Data Analytics, BI & Predictive Modeling Portfolio

**Javier González Li Puma** — Freelance Data Analyst & Business Intelligence Consultant (Barcelona, Spain | CET)  
`SQL (BigQuery, Databricks)` · `Python (Pandas, Scikit-learn, Openpyxl)` · `Power BI (DAX, Power Query)` · `Advanced Excel` · `Microsoft Copilot & AI Workflow Automation`

> **Note on Confidentiality:** All datasets, metrics, client names, and financial figures showcased in this repository are **100% synthetic**, engineered solely to demonstrate production-grade analytics architecture, predictive modeling rigor, and executive-ready reporting without exposing proprietary client data.

---

## Portfolio Overview

| Project | Business Problem Solved | Core Stack | Deliverables |
| :--- | :--- | :--- | :--- |
| **[1. Multi-Region B2B Event & Lead Benchmark](#1-multi-region-b2b-event--lead-performance-benchmark-20242026)** | Standardize multi-region commercial performance across 216 events ($74.36M revenue) to pinpoint new-account acquisition and lead-capture gaps. | SQL, Python (Pandas, Openpyxl), Excel (`SUMIFS`, Heatmaps) | Automated Executive Dashboard + Dynamic Multi-Tab Excel Workbook |
| **[2. B2B Client Renewal & Churn Prediction](#2-b2b-client-renewal--churn-prediction-model)** | Identify at-risk B2B accounts 90 days pre-renewal and quantify ARR exposure ($15.25M High-Risk) into an actionable Customer Success queue. | Python (Pandas, Scikit-learn, SciPy), 5-Fold Stratified CV, Excel | ML Benchmark Report + Scored Account Prioritization Queue |

---

## 1. Multi-Region B2B Event & Lead Performance Benchmark (2024–2026)

### Business Context
Global B2B event teams often struggle with fragmented regional spreadsheets that obscure whether event spend generates net-new pipeline or merely recycles existing accounts. This project demonstrates an automated SQL-to-Python-to-Excel reporting workflow built over **208,524 attendee records**, **216 global events**, **78,180 organizations**, and **$74.36M in event revenue** across 6 regions and 3 event formats.

### Key Findings & Commercial Impact
* **Audience Renewal vs. Net-New Account Gap:** Asia-Pacific achieves a high New Audience Rate (**86.3%**) and leading Lead Capture Coverage (**81.5%**), yet trails the global benchmark in New Client Account Acquisition (**29.0% vs. 34.8%**) — highlighting strong repeat-company attendance and a clear lever for targeted net-new logo campaigns.
* **Regional Commercial Efficiency:** Middle East (**41.3%**) and Nordics (**40.0%**) lead in net-new organization penetration, while Latin America presents the largest immediate upside in on-site sales lead scanning (**65.8%** vs. **75.2%** global benchmark).
* **Multi-Year Growth Trajectory:** Modeled annual volume expanded from **62,259 attendees ($22.00M)** in 2024 to **77,946 attendees ($27.95M)** in 2026.

### Visual Deliverables
![Executive Benchmark Dashboard](images/01_Benchmark_Executive_Dashboard.png)

![Regional x Event Format Heatmap Matrix](images/02_Benchmark_Heatmap_Matrix.png)

**Download Workbook:** [`B2B_Multi_Region_Benchmark_Portfolio.xlsx`](workbooks/B2B_Multi_Region_Benchmark_Portfolio.xlsx)

---

## 2. B2B Client Renewal & Churn Prediction Model

### Business Context
Reactive churn management costs B2B organizations millions in preventable ARR loss. This end-to-end Python machine learning pipeline models **2,500 B2B accounts** (evaluated on a **500-account holdout set** representing **$41.30M in ARR**) to score renewal probability, validate behavioral churn drivers statistically, and route accounts into commercial playbooks.

### Methodology & Governance
* **Leakage-Free Feature Engineering:** Excluded post-renewal flags, future contract IDs, and calendar-year artifacts to guarantee reliable out-of-sample generalization.
* **Model Benchmarking (5-Fold Stratified CV):** Evaluated Logistic Regression, Random Forest, and Extra Trees against a 57.2% majority-class baseline.
  * **Selected Model (Random Forest):** **86.2% Test Accuracy** (**+29.0 pp** over baseline), **89.3% ROC-AUC**, **87.5% Precision**, **88.5% Renewal Recall**, and **88.0% F1-Score**.
* **Statistical Validation (Welch's t-test):** Confirmed top renewal predictors — **Account Tenure (20.7%)**, **Active Licensed Seats % (18.5%)**, and **Q4 Usage Velocity Change (15.2%)** — accounting for **54.4%** of total predictive importance.

### Actionable Risk Triage (500 Scored Holdout Accounts)
* **High Risk (<45% Renewal Prob.):** 200 accounts (**$15.25M ARR**) -> Routed to Executive QBR + Retention Offer 90 days pre-renewal.
* **Medium Risk:** 72 accounts (**$6.29M ARR**) -> Triggered CSM Adoption Check-in.
* **Low Risk:** 228 accounts (**$19.76M ARR**) -> Prioritized for Multi-Year Expansion Pitch.

### Visual Deliverables
![Renewal Prediction Executive Summary](images/03_Renewal_Prediction_Executive_Summary.png)

![Account-Level Churn Risk Scoring Queue](images/04_Renewal_Account_Risk_Scoring.png)

**Download Workbook:** [`B2B_Renewal_Prediction_Portfolio.xlsx`](workbooks/B2B_Renewal_Prediction_Portfolio.xlsx)

---

## Freelance Availability & Engagement Model

I partner with B2B teams on **fixed-scope, asynchronous deliverables** — ideal for organizations that need senior analytical output without long onboarding cycles:
* Automated SQL, Python & Databricks Reporting Pipelines
* Executive Power BI Dashboards & Dynamic Excel Workbooks
* Customer Churn, Renewal & Account Scoring Models
* AI-Assisted Analytics Workflows & Microsoft Copilot Agents

**Contact:** javgonza98@gmail.com | [LinkedIn](https://www.linkedin.com/in/javier-gonzalez-li-puma-568411221/)
