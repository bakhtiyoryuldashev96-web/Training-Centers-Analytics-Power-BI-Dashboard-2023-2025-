# Training Centers Analytics — Power BI Dashboard (2023–2025)

An interactive 2-page Power BI dashboard analyzing revenue, pricing trends, monthly enrollment dynamics, course duration, and student demographics across 5 training center branches in Uzbekistan.

## Dashboard Preview

### Page 1 — Executive Overview
[screenshots/page1_overview.png]

### Page 2 — Demographics & Performance Details
[screenshots/page2_details.png]

## Business Questions Answered
1. Average `Course_Fee` by registration year.
2. Monthly student registration trends (`YearMonth`).
3. Course duration (`Course_End_Date - Registration_Date`) and distribution across program lengths.
4. Average `Course_Fee` breakdown by `Gender` and `Course`.
5. Percentage of remaining days until course completion (`Remaining Days %`).
6. Interactive, executive-ready dashboard design with cross-filtering and page navigation.

## Key Insights
- **Headline Metrics:** 150 students (50% Male / 50% Female), **$28,750** total revenue, **$191.67** average course fee, and **55.8 days** average duration.
- **Yearly Fee Trend:** Average fee decreased from **$197.89** (2023) to **$188.46** (2024) and **$175.00** (2025).
- **Branch Performance:** **Business Pro** leads in revenue (**$7,000**, 36 students), whereas **Math Academy** commands the highest average fee (**$208.70**).
- **Courses & Cities:** **Graphic Design** is the highest-grossing course (**$7,200**, avg **$218.18**), **Python** has the most students (**36**), and **Tashkent** leads among cities (**$7,350**).
- **Demographics:** Average age is **28.1** (15–40); average fee is virtually equal between Male (**$192.67**) and Female (**$190.67**) students.
- **Course Progress:** As of the dataset snapshot (`2025-04-28`), average remaining duration is **2.6%** overall and **27.9%** for the 2025 cohort.

## Data Model & Technical Stack
- **Tools:** Power BI Desktop, Power Query, DAX.
- **Model:** Fact table `Oquv` connected (`1:*`) to a custom `Calendar` table on `Registration_Date`, plus a dedicated measures table (`Logics`).
- **Key DAX Measures & Columns:**
  - `Avg Course Fee = AVERAGE('Oquv'[Course_Fee])`
  - `Avg Course Duration = AVERAGEX('Oquv', DATEDIFF('Oquv'[Registration_Date], 'Oquv'[Course_End_Date], DAY))`
  - Dynamic `Top Course Name` and `Top Branch Name` via `TOPN` + `MAXX`
  - `Remaining Days %` clamped to `[0%, 100%]`

## Repository Contents
- `Training_Centers_Dashboard.pbix` — Power BI Desktop report
- `Oquv_markazlari_powerbi.xlsx` — Source dataset (150 records)
- `screenshots/` — High-resolution dashboard screenshots
