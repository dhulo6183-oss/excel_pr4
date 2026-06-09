# 📊 PerfTrack — Employee Performance Dashboard

> **Professional HR Analytics Dashboard · FY 2024 · 5,000 Employees · Netflix-Style Dark Theme**

---

## 📌 Project Overview

**PerfTrack** is a fully built, professional-grade Employee Performance Analytics Dashboard designed for internal HR and management reporting. It transforms raw employee data into a structured, visually rich Excel workbook with **10 KPI metrics**, **7 analytical sheets**, and **3 computed performance columns** — all styled in a dark, executive-grade theme.

| Field | Details |
|---|---|
| **Project Name** | PerfTrack — Employee Performance Analytics |
| **File** | `Employee_Performance_Dashboard_PRO.xlsx` |
| **Source Data** | `Employee_Performance_Dataset.xlsx` |
| **Total Records** | 5,000 employees |
| **Departments** | 5 (Sales, Finance, HR, IT, Marketing) |
| **Job Roles** | 15 unique roles |
| **Reporting Period** | FY 2024 |
| **Total Sheets** | 7 |
| **Theme** | Dark executive (navy-black, blue accent) |

---

## 📁 File Structure

```
Employee_Performance_Dashboard_PRO.xlsx
│
├── 🎯 Dashboard              ← Executive summary, KPI cards, dept table
├── 📊 Employee Data          ← All 5,000 records with computed columns
├── 📈 Dept Analytics         ← Department deep-dive & role rankings
├── 🚀 Promotions             ← Promotion eligibility analysis & top 30
├── 📉 KPI Analysis           ← KPI scores, perf bands, training & bonus
├── 📋 Attendance & Bonus     ← Attendance metrics + bonus payout analysis
└── 📋 Documentation          ← Data dictionary, KPI formulas, field guide
```

---

## 🗂️ Sheet Details

### 🎯 Sheet 1 — Dashboard
The executive summary view. Designed for senior management and HR leads.

**KPI Cards (Row 1)**
| KPI | Value |
|---|---|
| Total Employees | 5,000 |
| Avg Performance Score | 74.78 / 100 |
| Avg KPI Score | 77.38 |
| Promotion Eligible | 695 (13.9%) |
| Excellent Rated | 1,042 (20.8%) |

**KPI Cards (Row 2)**
| KPI | Value |
|---|---|
| Avg Attendance | 87.47% |
| Task Completion | 84.98% |
| Efficiency Index | Computed score |
| Engagement Score | Composite index |
| Avg Bonus | ₹5,011.90 |

**Sections:**
- Department Performance Summary table (5 rows × 10 columns)
- Ratings Distribution (Excellent / Good / Average / Poor)
- Workload Distribution by Department
- Top 10 Job Roles by KPI Score with band classification

---

### 📊 Sheet 2 — Employee Data
Full dataset of all 5,000 employees with auto-filter and freeze panes enabled.

**Original Columns (15):**
`Employee ID · Name · Department · Job Role · Performance Score · KPI Score · Attendance (%) · Peer Rating · Task Completion (%) · Work Hours Logged · Manager Feedback · Training Hours · Promotion Eligibility · Workload Category · Ratings`

**Computed Columns Added (3 NEW):**
| Column | Formula |
|---|---|
| **Efficiency Score** | `Performance Score × Attendance (%) / 100` |
| **Engagement Score** | `avg(Peer Rating/5, Task Completion%/100, Manager Feedback/5) × 100` |
| **Bonus** | Tiered: ₹6,000 / ₹5,500 / ₹5,000 / ₹4,500 / ₹4,000 |

**Features:** Color-coded Ratings column · Promotion Eligibility highlighted · Auto-filter on all columns · Frozen header row

---

### 📈 Sheet 3 — Department Analytics
Multi-section department breakdown with all analytical views in one place.

**Sections:**
1. **Performance Metrics** — Avg Perf, Avg KPI, Attendance, Task Completion, Peer Rating, Training Hours, Avg Hours per dept
2. **New KPI Metrics** — Efficiency, Engagement, Manager Feedback, Promotion Rate per dept
3. **Ratings Breakdown** — Excellent / Good / Average / Poor counts + Excellent % per dept
4. **Workload Distribution** — Normal vs High Workload split + Bonus totals per dept
5. **All 15 Job Role KPI Rankings** — Ranked by Avg KPI Score with S/A/B Tier classification

---

### 🚀 Sheet 4 — Promotions
Full analysis of the 695 promotion-eligible employees.

**Summary Cards:**
- Total Eligible: **695** (13.9% of workforce)
- Not Eligible: **4,305** (86.1%)
- Highest Rate: **HR Dept** (15.2%)
- Lowest Rate: **IT & Sales** (13.2–13.3%)

**Tables:**
- Promotion eligibility by department (count, rate, dept share, avg performance of eligible)
- **Top 30 promotion-eligible employees** (sorted by Performance Score) with full profile: ID, Name, Department, Job Role, Scores, Attendance, Rating

---

### 📉 Sheet 5 — KPI Analysis
Deep-dive analytics on KPI performance, score distribution, training, and bonuses.

**Sections:**
1. **KPI Score by Department** — Avg, Min, Max, Std Dev, vs Overall benchmark
2. **Performance Score Bands** *(NEW)* — Elite (90–100), High (75–89), Mid (60–74), Low (50–59) with KPI and attendance correlation
3. **All 15 Role KPI Rankings** — Full ranked table with tier labels
4. **Training Hours Impact** *(NEW)* — Avg training by rating band + KPI correlation
5. **Bonus Payout by Department** *(NEW)* — Total bonus, avg bonus, bonus per KPI point

---

### 📋 Sheet 6 — Attendance & Bonus *(NEW SHEET)*
Entirely new analytical layer covering attendance depth and bonus payout structure.

**Sections:**
1. **Summary Cards** — Avg Attendance, Max Individual, Min Individual, Total Bonus Pool
2. **Attendance by Department** — Avg, Min, Max, Std Dev, count above 90%, count below 80%, ranking
3. **Bonus by Department** — Total bonus, avg bonus, earner counts by tier per dept
4. **Bonus Tier Breakdown** — Full company-wide view:

| Tier | Score Range | Employees | Total Paid |
|---|---|---|---|
| ₹6,000 | 90–100 | Elite performers | — |
| ₹5,500 | 80–89 | High performers | — |
| ₹5,000 | 70–79 | Mid-high | — |
| ₹4,500 | 60–69 | Mid-low | — |
| ₹4,000 | 50–59 | Low performers | — |

---

### 📋 Sheet 7 — Documentation
Complete reference guide for the project.

- Project overview and metadata
- Sheet guide with descriptions
- Full data dictionary (all 18 fields including computed)
- All new KPI formulas with explanations
- Bonus formula logic

---

## 📐 Data Dictionary

| Field | Type | Range | Description |
|---|---|---|---|
| Employee ID | Integer | — | Unique identifier per employee |
| Name | Text | — | Full employee name |
| Department | Text | 5 values | Sales, Finance, HR, IT, Marketing |
| Job Role | Text | 15 values | Role within department |
| Performance Score | Integer | 50–100 | Overall performance score |
| KPI Score | Float | 60.01–94.99 | Key Performance Indicator score |
| Attendance (%) | Float | ~70–99.5 | % of working days present |
| Peer Rating | Float | 1.0–5.0 | Peer review score |
| Task Completion (%) | Float | ~60–99 | % of tasks completed on time |
| Work Hours Logged | Integer | 35–55 | Hours logged per period |
| Manager Feedback | Float | 3.0–5.0 | Manager satisfaction score |
| Training Hours | Integer | 0–30 | Professional development hours |
| Promotion Eligibility | Text | Yes / No | Eligible for promotion this cycle |
| Workload Category | Text | 2 values | Normal Workload / High Workload |
| Ratings | Text | 4 values | Excellent / Good / Average / Poor |
| **Efficiency Score** ⭐ | Float | Computed | Performance × Attendance / 100 |
| **Engagement Score** ⭐ | Float | Computed | Normalised avg of peer, task, manager |
| **Bonus** ⭐ | Integer | ₹4,000–₹6,000 | Performance-linked bonus tier |

> ⭐ = Computed column added in this dashboard build

---

## 📊 Key Metrics at a Glance

### Department Summary

| Department | Employees | Avg Perf | Avg KPI | Attendance% | Promotions | Promo Rate |
|---|---|---|---|---|---|---|
| Finance | 1,016 | 75.16 | 77.39 | 87.55% | 144 | 14.2% |
| HR | 1,010 | 75.83 | 77.66 | 87.27% | 154 | 15.2% |
| IT | 974 | 74.68 | 77.45 | 87.66% | 129 | 13.2% |
| Marketing | 965 | 73.86 | 76.90 | 87.26% | 130 | 13.5% |
| Sales | 1,035 | 74.34 | 77.50 | 87.58% | 138 | 13.3% |
| **TOTAL / AVG** | **5,000** | **74.78** | **77.38** | **87.47%** | **695** | **13.9%** |

### Ratings Distribution

| Rating | Count | % of Workforce |
|---|---|---|
| ⭐ Excellent | 1,042 | 20.8% |
| ▲ Good | 1,477 | 29.5% |
| ● Average | 1,483 | 29.7% |
| ▼ Poor | 998 | 20.0% |

### Top 5 Job Roles by KPI Score

| Rank | Job Role | Avg KPI | Tier |
|---|---|---|---|
| #1 | Recruitment Specialist | 78.11 | S-Tier |
| #2 | Auditor | 77.97 | A-Tier |
| #3 | Sales Executive | 77.74 | A-Tier |
| #4 | HR Manager | 77.69 | A-Tier |
| #5 | Data Analyst | 77.62 | A-Tier |

### Performance Score Bands

| Band | Score Range | Category |
|---|---|---|
| 🥇 Elite | 90–100 | Top performers |
| 🥈 High | 75–89 | Above average |
| 🥉 Mid | 60–74 | Developing |
| ⚠️ Low | 50–59 | Needs support |

---

## ⭐ New KPIs Added in This Build

| KPI | What It Measures | Where |
|---|---|---|
| **Efficiency Index** | How well performance translates given attendance | Dashboard, Dept Analytics |
| **Engagement Score** | Composite of peer review, task delivery, manager satisfaction | Dashboard, Employee Data |
| **Bonus Payout** | 5-tier performance-linked bonus structure | All sheets |
| **Workload Distribution** | High vs Normal workload split per department | Dashboard, Dept Analytics |
| **Performance Score Bands** | Elite / High / Mid / Low classification | KPI Analysis |
| **Training Impact Analysis** | Training hours vs ratings correlation | KPI Analysis |
| **Bonus Tier Breakdown** | Company-wide bonus distribution by tier | Attendance & Bonus |
| **Attendance Deep-Dive** | Min, Max, Std Dev, above/below thresholds per dept | Attendance & Bonus |
| **Manager Feedback KPI** | Dept-level satisfaction card on dashboard | Dashboard |
| **Avg Work Hours Card** | Weekly hours logged per employee on dashboard | Dashboard |

---

## 🎨 Design System

| Element | Style |
|---|---|
| **Theme** | Dark executive (navy-black background) |
| **Primary Color** | Professional Blue `#1F6FEB` |
| **Accent Colors** | Gold · Green · Cyan · Red · Purple · Lime |
| **Font** | Calibri (consistent throughout) |
| **KPI Cards** | Left blue accent border · large value · label · subtext |
| **Tables** | Alternating dark rows · color-coded values · section headers |
| **Tab Colors** | Color-coded per sheet for quick navigation |
| **Grid Lines** | Hidden on all sheets for clean presentation |

---

## 🛠️ How to Use

1. **Open** `Employee_Performance_Dashboard_PRO.xlsx` in Microsoft Excel or Google Sheets
2. **Start on 🎯 Dashboard** for the executive overview
3. **Use 📊 Employee Data** to filter, search, or sort individual records
4. **Navigate to 📈 Dept Analytics** for department-level comparisons
5. **Check 🚀 Promotions** to review eligible employees and plan promotion cycles
6. **Use 📉 KPI Analysis** for score distribution and role benchmarking
7. **Review 📋 Attendance & Bonus** for compensation and attendance reporting
8. **Refer to 📋 Documentation** for field definitions and formula logic

---

## 📎 Source Files

| File | Purpose |
|---|---|
| `Employee_Performance_Dataset.xlsx` | Source data (5,000 raw records) |
| `Employee_Performance_Dashboard_PRO.xlsx` | Final professional dashboard output |
| `README.md` | This documentation file |

---

## 📝 Notes

- All data is for **FY 2024** reporting purposes
- The **Bonus** column is computed based on Performance Score tiers — it is not sourced from payroll
- **Efficiency** and **Engagement** scores are composite analytics indexes, not original survey fields
- The dashboard is **confidential** and intended for internal HR and management use only
- Formulas are value-based (no live Excel formulas) to ensure compatibility across versions

---

*PerfTrack · Employee Performance Analytics · FY 2024 · Built with PerfTrack Dashboard Builder*
