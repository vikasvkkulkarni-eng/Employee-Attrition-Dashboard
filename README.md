# Employee Attrition Dashboard

An interactive Excel dashboard analyzing attrition patterns across 74,499 employees, built with PivotTables, PivotCharts, and slicers — from raw data to a 20-question analysis framework to a fully cross-filterable executive dashboard.


## Overview

Employee attrition is one of the most expensive, hardest-to-diagnose problems in HR. This project turns a raw HR dataset into a decision-ready dashboard that lets a stakeholder slice attrition by role, tenure, satisfaction, and work conditions in real time — no analyst required.

**Key numbers:**
- 74,499 employees analyzed | 35,361 attrition events | 47.5% overall attrition rate
- 20 business questions defined upfront (CACTD format) before any chart was built
- 13+ interactive visuals, 6 cross-filtering slicers

## Project Structure

The workbook is organized as a pipeline, not just a dashboard:

| Sheet | Purpose |
|---|---|
| `Emp_attrition_csv` | Raw data — 26 fields per employee (demographics, role, compensation, satisfaction, work conditions) |
| `QUESTIONS` | 20 business questions in CACTD format, grouped by theme (Demographics, Job & Department, Compensation & Growth, Work Environment, Satisfaction & Recognition, Tenure) — defined *before* building any chart |
| `KPI` | Headline metrics: overall attrition rate, total employees, avg income (left vs. stayed), avg tenure, overtime attrition rate |
| `CHARTS` | PivotTable outputs backing every chart on the dashboard |
| `DASHBOARD` | The final interactive view — KPI cards, slicers, and all charts on one screen |

## Key Findings

- **Job Level is the strongest driver of attrition**: Entry-level employees leave at 63.2%, vs. 20.3% for Senior — a 3x gap.
- **Promotions have a cliff effect, not a gradual trend**: 3+ promotions drops attrition to ~24%, vs. ~49% for employees with 0–2.
- **Remote work roughly halves attrition**: 24.7% for remote employees vs. 52.8% for on-site.
- **Work-life balance rating tracks attrition almost linearly**: from 35.6% (Excellent) to 60.2% (Poor).
- **Marital status matters more than expected**: Single employees attrit at 66.8% vs. 36.0% for Married.
- Younger employees (<25), those working overtime, and those reporting poor work-life balance are all significantly more likely to leave.

## Tools & Approach

- **Excel** — PivotTables, PivotCharts, slicers for cross-filtering
- Data validated end-to-end: every dashboard figure was independently recomputed from raw rows to confirm zero formula drift
- Question-first methodology: every chart on the dashboard traces back to one of the 20 predefined business questions

## How to Explore

1. Open `Emp_attrition.xlsx` in Excel
2. Go to the `DASHBOARD` sheet
3. Use the slicers (Gender, Job Level, Age Group, Remote Status, Overtime) to filter all charts simultaneously

## Possible Next Steps

- Predictive model (logistic regression / decision tree) to rank all attrition drivers by statistical strength
- Segment overlap analysis (e.g., Job Level × Overtime × Attrition) to identify compounding risk groups
- One-page executive summary with recommended actions per driver

---
*Dataset used for portfolio/learning purposes.*
