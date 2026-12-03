# Week 1: Find and Clean the Data — Tamil Nadu District Rainfall (2018–2019)

**Program:** Data Analytics Winter Internship (Yuva Intern)  
**Intern:** Rishiraj Roy  
**Tools Used:** Microsoft Excel / Google Sheets  

---

## Project Overview
This project focuses on sourcing, auditing, and cleaning an official Indian meteorological dataset from **data.gov.in** (`rainfall_by_districts_2020.csv`) to prepare it for exploratory data analysis and visualization.

The dataset records seasonal and annual rainfall (in millimeters) across **32 districts of Tamil Nadu** for the hydrological year **June 2018 to May 2019**, comparing **Actual Rainfall** against **Normal Rainfall** across four meteorological seasons:
- South West Monsoon (Jun–Sep 2018)
- North East Monsoon (Oct–Dec 2018)
- Winter Season (Jan–Feb 2019)
- Hot Weather Season (Mar–May 2019)

- **Raw Dimensions:** 33 rows × 12 columns (32 districts + 1 embedded `Total / State Average` row)
- **Cleaned Dimensions:** 32 rows × 12 standardized core columns (+ 2 formula-driven variance columns in Excel)

---

## Data Cleaning Summary
All transformations were performed on a working copy while preserving the untouched raw CSV:
1. **Removed Embedded Summary Row:** Deleted Row 33 (`Total` / `State Average`) from the core table to prevent double-counting in aggregations and rebuilt a dynamic `AVERAGE` row separately.
2. **Duplicate & Null Audit:** Verified **0 duplicate rows** and **0 missing/blank cells** across all 384 district data cells.
3. **Standardized Headers:** Converted 12 verbose headers containing apostrophes (e.g., `June'2018`) into clean `snake_case` column names (e.g., `SW_Monsoon_Actual_mm`).
4. **Data Type & Text Cleanup:** Converted `S_No` from text to integer (`1–32`), trimmed district names for consistent spelling, and formatted all 10 rainfall columns consistently to 1 decimal place (`#,##0.0` mm).
5. **Feature Engineering:** Added formula-driven `Variance_Actual_vs_Normal_mm` and `Deficit_or_Surplus_Pct` columns, plus a KPI summary dashboard and comparison chart.

---

## Five Analytical Questions
1. **Annual Extremes:** Which districts recorded the highest and lowest Total Actual Rainfall (The Nilgiris at 1,516.7 mm vs. Karur at 350.5 mm)?
2. **Actual vs. Normal Deficit:** Which districts experienced the largest rainfall shortfall (in mm and %) compared to their Total Normal Rainfall?
3. **Seasonal Dominance:** How does seasonal rainfall distribution differ between coastal/southern districts (North East Monsoon reliant) and western/northern districts (South West Monsoon reliant)?
4. **Winter & Hot Weather Anomalies:** Which districts received zero or near-zero rainfall during Winter (Jan–Feb 2019) and Hot Weather (Mar–May 2019), and which stood out as wet outliers?
5. **Statewide Benchmark Performance:** How many districts met or exceeded annual Normal Rainfall (3 of 32 districts), and how closely does the recalculated mean (698.8 mm actual vs. 960.0 mm normal) match the reported State Average?

---

## Repository Contents
| File | Description |
| :--- | :--- |
| `rainfall_by_districts_2020.csv` | Original raw dataset from `data.gov.in` |
| `Rainfall_By_Districts_2020_Cleaned.xlsx` | 4-tab Excel workbook (`Cleaned_Data`, `Raw_Data`, `Cleaning_Log`, `Summary_Dashboard`) |
| `Week1_Find_and_Clean_Data_Report.docx` | Full 2–3 page Week 1 submission report with Before & After visuals |

---

## Links
- **Dataset Source:** [data.gov.in — Rainfall by Districts : SHB 2020](#paste-your-data-gov-in-link-here)
- **Cleaned Google Sheet:** [View Cleaned Sheet](#paste-your-google-sheets-link-here)
