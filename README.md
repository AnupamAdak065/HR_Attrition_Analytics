# HR Attrition Analysis

End-to-end analysis of the IBM HR Analytics Employee Attrition dataset — from exploratory data analysis in Python to an interactive 6-page Power BI dashboard — built to identify why employees leave and where HR should focus retention efforts.

---

## 1. Introduction

Employee attrition is one of the most costly problems an organization can face. Every departure carries recruitment cost, ramp-up time, lost productivity, and the quiet erosion of institutional knowledge. This project analyzes the IBM HR Analytics Employee Attrition dataset to answer a direct business question: **which employees are leaving, and why?**

The project has two parts:
1. A Python-based **Exploratory Data Analysis (EDA)** that surfaces the statistical relationships in the data.
2. An interactive **Power BI dashboard** (6 pages) that operationalizes those findings into KPIs, visuals, and a live risk-scoring model HR can use to flag at-risk employees today.

The goal throughout was to keep every finding tied to a number — no vague claims, only percentages and counts that can be checked against the data.

---

## 2. Dataset Information & Methodology

**Dataset:** IBM HR Analytics Employee Attrition & Performance (fictional dataset created by IBM data scientists, commonly distributed via Kaggle).

| Property | Value |
|---|---|
| Rows | 1,470 employees |
| Columns (raw) | 35 |
| Columns (after cleaning) | 32 |
| Target variable | `Attrition` (Yes / No) |
| Missing values | None |
| Duplicate rows | None |

**Cleaning steps:**
- Dropped 3 constant columns with zero variance and no analytical value: `EmployeeCount`, `Over18`, `StandardHours`.
- Verified no missing values or duplicate records — the dataset required no imputation.

**Methodology:**
1. **EDA phase (Python):** loaded and profiled the dataset, ran univariate and bivariate analysis (crosstabs, group-by attrition rates) on each candidate driver — overtime, department, job role, income, satisfaction, business travel — and built a correlation matrix across numeric features.
2. **Modeling phase (Power BI):** rebuilt the validated findings as a live semantic model — DAX measures, calculated columns for binning (tenure, income, salary hike), and a composite **Risk Score** column that flags currently active employees who share the same characteristics as historical leavers.
3. **Dashboard phase:** organized the findings into 6 focused report pages, each mapped to one business question, with global and page-level slicers for interactive drill-down.

---

## 3. Tools & Technologies

| Category | Tool |
|---|---|
| Data analysis | Python (Pandas, NumPy) |
| Visualization (EDA) | Matplotlib, Seaborn |
| Notebook environment | Google Colab |
| Dashboarding | Power BI Desktop |
| Data modeling | DAX, Power BI Tabular Object Model |
| Version control | Git / GitHub |

---

## 4. Key Calculations & KPIs

All measures below are live DAX measures in the Power BI semantic model.

**Core KPIs**
| Measure | Definition | Value |
|---|---|---|
| `Headcount` | Total employee count | **1,470** |
| `Attrition Count` | Count of employees where Attrition = Yes | **237** |
| `Attrition Rate` | Attrition Count ÷ Headcount | **16.12%** |
| `Retention Rate` | 1 − Attrition Rate | **83.88%** |
| `Avg Tenure (Years)` | Average YearsAtCompany | **7.01 yrs** |
| `Est. Annual Cost` / `Total Attrition Cost` | Sum of (MonthlyIncome × 12) for employees who left | **$13,614,492 (~$13.6M)** |

**Compensation**
| Measure | Value |
|---|---|
| `Avg Income (Stayed)` | **$6,832.74** |
| `Avg Income (Left)` | **$4,787.09** |
| `Avg Salary Hike %` | **15.21%** |

**Satisfaction & Engagement** *(1–4 scale)*
| Measure | Value |
|---|---|
| `Avg Job Satisfaction` | **2.73** |
| `Avg Environment Satisfaction` | **2.72** |
| `Avg Relationship Satisfaction` | **2.71** |
| `Avg Work Life Balance` | **2.76** |
| `Avg Job Involvement` | **2.73** |

**Work Conditions**
| Measure | Value |
|---|---|
| `OverTime Attrition Rate` | **30.53%** |
| `Non-OverTime Attrition Rate` | **10.44%** |
| `Avg Distance From Home` | **9.19 miles** |
| `Avg Training Times Last Year` | **2.80 sessions/yr** |

**Career & Tenure**
| Measure | Value |
|---|---|
| `Avg Years In Current Role` | **4.23 yrs** |
| `Avg Years Since Last Promotion` | **2.19 yrs** |
| `Avg Num Companies Worked` | **2.69** |
| `Avg Years With Curr Manager` | **4.12 yrs** |

**Predictive Risk Score**
A composite 0–6 score built as a calculated column, incrementing by 1 for each of the following conditions an active employee meets:
- Works overtime
- Job Satisfaction ≤ 2
- Environment Satisfaction ≤ 2
- Work-Life Balance ≤ 2
- Relationship Satisfaction ≤ 2
- 4+ years since last promotion

Employees scoring 4+ are flagged **High Risk**; 2–3 is **Medium Risk**; 0–1 is **Low Risk**.

| Measure | Value |
|---|---|
| `Avg Risk Score` | **1.96 / 6** |
| `High Risk Employees` (active) | **90** |
| `High Risk Rate` | **7.3%** |
| Risk mix (active staff) | **482 Low (39.1%)** · **661 Medium (53.6%)** · **90 High (7.3%)** |

**Binning columns** (for clean chart axes): `Tenure Bucket`, `Income Band`, `Salary Hike Bucket`, each paired with a hidden numeric sort-order column so charts render in logical rather than alphabetical order.

---

## 5. Detailed Observations & Trends

**Overall attrition**
- Company-wide attrition rate is **16.12%** (237 of 1,470 employees) — roughly 1 in every 6 employees leaves.
- Average tenure across the workforce is **7.0 years**.

**Overtime — the strongest single driver**
- Employees who work overtime leave at **30.53%**, versus **10.44%** for those who don't — nearly **3x** the risk.

**Department & job role**
- Sales has the highest departmental attrition at **20.63%**, followed by HR at **19.05%**; R&D is lowest at **13.84%**.
- Sales Representative is the single riskiest role at **39.76%** attrition — nearly 2 in 5 leave. Laboratory Technician (23.94%) and Human Resources (23.08%) follow.
- Senior/leadership roles are the most stable: Research Director (2.50%), Manager (4.90%), Healthcare Representative (6.87%).

**Tenure**
- Attrition is heavily front-loaded: **34.9%** of employees in their first year leave, dropping to **18.4%** (1–3 yrs), **13.1%** (3–5 yrs), **12.3%** (5–10 yrs), and just **8.1%** at 10+ years.

**Compensation**
- Average monthly income for leavers is **$4,787**, versus **$6,833** for those who stayed — a gap of roughly **$2,046/month**.
- Median income tells the same story even more sharply: leavers' median income is **substantially lower** than stayers'.
- Of the **395** employees earning under $3K/month, **113 (28.6%)** left — the highest-risk income band by far. Only **5 of 133 (3.8%)** employees earning $15K+ left.
- Estimated **total annualized cost of attrition is ~$13.6M** in lost salary investment alone (excludes hiring/training costs).

**Job satisfaction**
- Employees with the lowest satisfaction (Level 1) leave at **22.84%**, nearly double the rate of the most satisfied group (Level 4) at **11.33%** — attrition falls steadily as satisfaction rises.

**Business travel**
- Frequent travelers leave at **24.91%**, more than 3x the rate of non-travelers (**8.00%**). Rare travelers sit in between at **~15.0%**.

**Job level & stock options (non-linear pattern worth investigating further)**
- Attrition doesn't fall in a straight line with seniority: Job Level 1 is highest (**26.3%**), but Level 3 (**14.7%**) is unexpectedly higher than Level 2 (**9.7%**). The same pattern appears in Stock Option Level, where Level 3 (**17.6%**) exceeds Levels 1 and 2. This likely reflects role/department clustering at those levels rather than a genuine "more seniority/equity = more risk" relationship, and merits a follow-up cut by department.

**Current risk exposure**
- Of currently active employees, **90 (7.3%)** are flagged **High Risk** by the composite score, **661 (53.6%)** are Medium Risk, and **482 (39.1%)** are Low Risk.
- Average risk score across active staff is **1.96 out of 6**.

---

## 6. Strategic Implications & Recommendations

1. **Reduce overtime dependency.** This is the single strongest predictor of attrition in the dataset (3x risk). Rebalance workloads, monitor employees with sustained overtime, and treat repeated overtime as an early-warning signal, not a normal operating condition.
2. **Target retention efforts at Sales, and specifically Sales Representatives and Laboratory Technicians.** These groups account for a disproportionate share of departures relative to headcount.
3. **Review compensation for the lowest income band.** Nearly 3 in 10 employees earning under $3K/month leave. Competitive salary bands, performance-based incentives, and clearer progression paths would directly address the largest cost driver of attrition (~$13.6M in estimated annual exposure).
4. **Front-load retention efforts into the first year.** With 34.9% of first-year employees leaving, onboarding, early mentorship, and 30/60/90-day check-ins likely offer the highest ROI of any retention initiative.
5. **Act on satisfaction data operationally, not just descriptively.** Since attrition risk roughly doubles from the highest to lowest satisfaction tier, regular pulse surveys tied to manager action plans (not just HR dashboards) would close the loop.
6. **Reassess business travel policy for frequent travelers.** Consider travel caps, remote-alternative options, or added compensation/time-off for roles requiring frequent travel.
7. **Operationalize the Risk Score.** The 90 currently active High Risk employees identified by the model are a ready-made shortlist for proactive 1:1 retention conversations — this is the most immediate, actionable output of the entire analysis.
8. **Investigate the Job Level 3 / Stock Option Level 3 anomaly** before drawing conclusions — cut by department and role to confirm whether this is a genuine seniority effect or a clustering artifact.

---

## 7. Dashboard & Presentation Previews

**Page 1 — Attrition Overview**
![Attrition Overview](assets/01_attrition_overview.jpg)

**Page 2 — Compensation & Attrition**
![Compensation & Attrition](assets/02_compensation_attrition.jpg)

**Page 3 — Satisfaction & Engagement Drivers**
![Satisfaction & Engagement Drivers](assets/03_satisfaction_engagement.jpg)

**Page 4 — Work Conditions Risk Factors**
![Work Conditions Risk Factors](assets/04_work_conditions_risk.jpg)

**Page 5 — Career & Tenure Analysis**
![Career & Tenure Analysis](assets/05_career_tenure.jpg)

**Page 6 — Predictive Risk Analysis**
![Predictive Risk Analysis](assets/06_predictive_risk_score.jpg)

Each page includes synced global slicers (Age, Gender, Department) plus page-specific filters, so any KPI or chart can be sliced live during a review session.

---

## 8. Conclusion

Attrition at this organization is not random — it is concentrated in a small, identifiable set of conditions: overtime work, low first-year tenure, low income, low job satisfaction, and frequent travel, with Sales and Sales Representatives as the highest-risk segment. The 16.12% overall attrition rate translates to roughly **$13.6M** in estimated annual salary cost, but the data also points to a clear, prioritized action list rather than a diffuse problem. The Predictive Risk Score turns these findings into an operational tool: **90 currently active employees** already match the profile of past leavers and represent the most immediate opportunity for targeted retention action.

---

## Project Structure

```
hr-attrition-analysis/
├── README.md
├── ibm_hr_attrition_analysis.py      # Python EDA notebook (exported script)
├── HR_Attrition_Dashboard.pbix       # Power BI dashboard
└── assets/
    ├── 01_attrition_overview.jpg
    ├── 02_compensation_attrition.jpg
    ├── 03_satisfaction_engagement.jpg
    ├── 04_work_conditions_risk.jpg
    ├── 05_career_tenure.jpg
    └── 06_predictive_risk_score.jpg
```
---

## Author & Contact

**Anupam Adak**

Data Analyst

📧 Email: anupamadak6295@gmail.com

---