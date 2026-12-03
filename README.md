# Week 1: Find and Clean the Data — Tamil Nadu District Rainfall (2018–2019)

**Program:** Data Analytics Winter Internship (Yuva Intern)  
**Intern:** Rishiraj Roy  
**Tools Used:** Microsoft Excel / Google Sheets  

---

## Project Overview
This project focuses on sourcing, auditing, profiling, and cleaning an official Indian meteorological dataset from **data.gov.in** (`rainfall_by_districts_2020.csv`) to prepare it for downstream exploratory analysis and visualization.

The dataset records seasonal and annual rainfall (in millimeters) across all **32 administrative districts of Tamil Nadu** for the hydrological year **June 2018 to May 2019**, comparing **Actual Rainfall** against **Normal Rainfall** across four meteorological seasons:
- **South West Monsoon** (Jun–Sep 2018)
- **North East Monsoon** (Oct–Dec 2018)
- **Winter Season** (Jan–Feb 2019)
- **Hot Weather Season** (Mar–May 2019)

- **Raw Dimensions:** 33 rows × 12 columns (396 cells — 32 districts + 1 embedded `Total / State Average` row)
- **Cleaned Dimensions:** 32 rows × 12 standardized core columns (384 verified cells) + formula-driven variance and validation columns

---

## Data Quality Audit & Statistical Profile (32 Cleaned Districts)
| Column Name (Cleaned) | Nulls | Zeros | Min (mm) | Max (mm) | Mean (mm) | Median (mm) | Std Dev (mm) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `SW_Monsoon_Actual_mm` | 0 | 0 | 57.9 | 876.9 | 293.2 | 270.4 | 166.7 |
| `NE_Monsoon_Actual_mm` | 0 | 0 | 123.2 | 816.6 | 351.8 | 331.6 | 161.9 |
| `Winter_Actual_mm` | 0 | 6 | 0.0 | 23.0 | 4.6 | 2.5 | 5.4 |
| `Hot_Weather_Actual_mm` | 0 | 1 | 0.0 | 213.2 | 49.3 | 33.8 | 50.9 |
| `Total_Actual_mm` | 0 | 0 | 350.5 | 1,516.7 | 698.8 | 637.2 | 247.0 |
| `Total_Normal_mm` | 0 | 0 | 618.2 | 1,522.7 | 960.0 | 915.0 | 229.6 |

---

## Key Cleaning Actions & Quantified Impact
1. **Removed Embedded Summary Row (Row 33):** Deleted the `Total / State Average` row from the core table, preventing a **+698.8 mm (+3.13%) SUM inflation error** (`23,059.7 mm → 22,360.9 mm`) and correcting the row count (`33 → 32`).
2. **Duplicate & Completeness Audit:** Verified **0 duplicate district rows** and **0 missing/blank cells** across all 384 core cells; confirmed 6 Winter and 1 Hot Weather `0.0` entries are valid zero-rain readings.
3. **Standardized Headers:** Converted 12 verbose headers with apostrophes (e.g., `June'2018`) into clean `snake_case` names (e.g., `SW_Monsoon_Actual_mm`).
4. **Data Type & Text Cleanup:** Converted `S_No` from text to integer (`1–32`), applied `TRIM()` across all 32 district names, and standardized all 320 rainfall cells to `#,##0.0` mm.
5. **Cross-Check & Feature Engineering:** Verified `0.0 mm` discrepancy between seasonal sums and annual totals across all 32 districts, and added formula-driven `Variance_mm` and `Deficit_Pct` columns.

---

## Five Analytical Questions for Week 2
1. **Annual Extremes:** Which districts recorded the highest and lowest Total Actual Rainfall (e.g., The Nilgiris at 1,516.7 mm vs. Karur at 350.5 mm), and what does this 1,166.2 mm spread imply about regional water disparity?
2. **Deficit Severity:** Which districts suffered the steepest percentage and absolute millimeter shortfalls compared to Normal Rainfall, and how many cross the Severe Deficit (-30%) threshold?
3. **Seasonal Monsoon Dominance:** How does annual rainfall performance differ between North East Monsoon-dominant districts and South West Monsoon-dominant districts?
4. **Dry-Season Anomalies:** Which districts recorded zero rainfall during Winter (6 districts) or Hot Weather (1 district — Chennai), and which hill/western districts acted as wet outliers?
5. **Statewide Benchmark Compliance:** How many of the 32 districts met or exceeded their annual Normal Rainfall, and how closely does the recalculated 32-district mean (698.8 mm) match the reported State Average?

---

## Repository Contents
| File | Description |
| :--- | :--- |
| `rainfall_by_districts_2020.csv` | Original raw dataset from `data.gov.in` |
| `Rainfall_By_Districts_2020_Cleaned_v2.xlsx` | 5-tab Excel workbook (`Cleaned_Data`, `Raw_Data`, `Data_Quality_Profile`, `Cleaning_Log`, `Summary_Dashboard`) |
| `Week1_Find_and_Clean_Data_Report_v2.docx` | Full Week 1 submission report with data profile, cleaning impact chart, and Before & After visuals |

---

## Links
- **Dataset Source:** [data.gov.in — Rainfall by Districts : SHB 2020](https://www.data.gov.in/resource/rainfall-districts-shb-2020)
- **Cleaned Google Sheet:** [View Week 1 Cleaned Sheet](#paste-your-google-sheets-link-here)
