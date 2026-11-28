# Storm Overflow Spills in England, 2020 to 2025

**South West Water had the highest average spill hours per overflow in England in 2025, more than twice the national average, and owns 23% of the overflows that were among the worst 10% in at least four of the last five years.**

An end-to-end analysis of six years of Environment Agency storm overflow returns (84,443 records across 10 water and sewerage companies), built with Excel Power Query and PostgreSQL. Every stage was reconciled against the source files and the Environment Agency's published figures.

![Excel company briefing](images/excel_briefing.png)

---

## The questions

1. Is the national picture getting better, or does it just follow the weather?
2. Which companies perform worst, and can their monitoring data be trusted?
3. Which individual overflows should be investigated first?

---

## Key findings

**1. Spill totals follow rainfall, not a clear trend.**
For the same 4,924 overflows reporting in every year from 2021 to 2025, average spill hours were low in dry 2022 (155.5) and 2025 (166.9), and high in wet 2023 (316.0) and 2024 (327.5). A fall in one year does not by itself show investment.

| Year | Overflows | Total spills | Total spill hours | Avg hours per overflow |
|---|---:|---:|---:|---:|
| 2020 | 12,287 | 402,233 | 2,403,862 | 198.4 |
| 2021 | 14,464 | 372,482 | 2,667,374 | 215.3 |
| 2022 | 14,574 | 301,091 | 1,754,921 | 134.2 |
| 2023 | 14,530 | 464,056 | 3,606,170 | 257.0 |
| 2024 | 14,285 | 450,398 | 3,614,428 | 254.9 |
| 2025 | 14,303 | 292,119 | 1,878,240 | 131.8 |

**2. Monitoring has improved sharply, even though spills have not clearly fallen.**
Overflows returning no data fell from 2,075 in 2021 to 54 in 2025. Monitors working for less than 90% of the year fell from 1,953 in 2022 to 1,020 in 2025. Severn Trent's share of under-90% monitors fell from 20.3% to 3.6% over the same period.

**3. South West Water stands out.**
Its average spill hours per overflow were above the England average in every year from 2020 to 2025. In 2025 it averaged 299.9 hours against 131.8 nationally, and six of the ten worst overflows in England were South West Water's.

**4. 598 overflows are persistent offenders.**
These were in the worst 10% for spill hours in at least four of the five years from 2021 to 2025, which points to capacity problems rather than one wet year. South West Water owns 140 of them (23.4%) while operating 9.5% of overflows. Northumbrian Water owns 1 while operating 10.9%.

**5. About 1 in 8 overflows discharges near a bathing or shellfish water.**
These sensitive overflows accounted for 36,131 spills in 2025.

**6. The worst single overflow in 2025** was Salcombe Regis WWTW CSO (South West Water), which spilled 235 times for 5,446 hours, roughly 227 days.

---

## Recommendations

**1. Target persistent offenders, not this year's worst list.**
An overflow in the worst 10% in four or five years running has a capacity problem, while one that was bad only in wet 2024 may not. Fixing the 598 persistent offenders reduces spills every year. South West Water's 140 should come first, ranked by spill hours.
*How to check it worked:* their share of national spill hours falls in the like-for-like group, in wet and dry years alike.

**2. Judge performance against rainfall, not raw totals.**
Spills fell 35% between 2024 and 2025, but the like-for-like group shows the drop followed the weather. A report that credited 2025's fall to investment would be wrong. Companies should be compared on a fixed group of overflows, with rainfall added as the next step.
*How to check it worked:* year-on-year changes are reported both raw and like-for-like, and the two are explained when they differ.

**3. Treat zero spills from a faulty monitor as unknown, not clean.**
Some overflows report no spills while their monitor worked for less than 90% of the year. These should be flagged separately so a quiet result is not mistaken for a good one, and monitor uptime should be tracked as a KPI in its own right.
*How to check it worked:* every company's share of under-90% monitors is published next to its spill figures.

**4. Put sensitive waters first.**
About 1 in 8 overflows discharges near a bathing or shellfish water. Persistent offenders in those locations carry the highest public health risk, so they should lead the investment queue. Several of the ten worst overflows in 2025 are already in this group.
*How to check it worked:* spills into sensitive waters fall faster than spills overall.

**5. Standardise the reporting template.**
Cleaning six years of returns uncovered blank cells that meant zero, column names that changed every year, two different percentage scales, placeholder text, notes typed into the data and duplicate rows counted twice in the official totals. A single template with built-in validation would remove these errors at source and save every analyst who uses the data many hours of cleaning.
*How to check it worked:* future returns load with no manual fixes and reconcile exactly with the published totals.

**What would make these recommendations stronger:** rainfall data by catchment, the cost of fixing each overflow, and site matching across years using the Environment Agency's Unique IDs.

---

## How it was built

| Stage | Tool | What it does |
|---|---|---|
| Clean | Excel Power Query | One reusable function (`fnCleanFile`) cleans every company file across four different yearly layouts |
| Reconcile | Excel | Totals checked against the Environment Agency's published 2020 summary, company by company |
| Model | PostgreSQL | Raw staging table, corrected copy, and a star schema (`dim_company`, `dim_site`, `fact_annual_return`) |
| Analyse | PostgreSQL | 12 analysis views using window functions (`RANK`, `LAG`, `PERCENT_RANK`), CTEs and `FILTER` aggregates |
| Report | Excel | One-page company briefing with dropdowns, `XLOOKUP`, dynamic arrays, conditional formatting and a live trend chart |

```
EA annual returns (xlsx, 2020-2025)
        │  Excel Power Query: fnCleanFile
        ▼
edm_clean.csv (84,443 rows, 21 columns)
        │  PostgreSQL
        ▼
stg_edm  →  stg_edm_clean  →  dim_company / dim_site / fact_annual_return  →  12 views
        │
        ▼
Excel company briefing
```

---

## Data quality and reconciliation

Row counts and totals were checked at every stage: 84,443 records in the CSV, the staging table, the corrected copy and the fact table.

**2020 totals against the Environment Agency's published summary:**

| Company | Result | Reason for any difference |
|---|---|---|
| Anglian, Dwr Cymru, Northumbrian, Severn Trent, Thames, Yorkshire | Exact match | |
| South West Water | 1 overflow and 107 spills lower | One exact duplicate row, counted twice in the official total |
| United Utilities | 4 overflows and 851 spills lower | Four exact duplicate rows, confirmed in the raw file |
| Southern Water | Spills match exactly | 491 emergency overflows excluded, as they are not storm overflows |
| Wessex Water | 20 spills higher (0.07%) | Likely rounding of non-integer spill counts |

**Problems found in the source data and how they were handled:**

- **Blank meant zero.** Southern Water left spill cells blank where an overflow didn't spill. Where the monitor was working, blanks were set to 0 and flagged in a `zero_filled` column. The result matched the EA's published 19% zero-spill figure (18.99%).
- **Mixed percentage scales.** Monitor uptime switched between 0 to 1 and 0 to 100 between companies and years, and once within a single sheet. The scale was detected per sheet from the majority of values.
- **Placeholder text.** Values such as "N/A", "Not Applicable", "0" and "tbc" were treated as blank. Without this, every overflow in 2024 and 2025 appeared to discharge near a bathing or shellfish water.
- **Missing site names.** Unpermitted overflows with no EA site name (for example, 22 Wessex Water overflows in 2021) used the company's own operational name instead of being dropped.
- **Notes typed into the data.** A note at the bottom of Severn Trent's 2021 sheet was removed, and a combined "All companies" sheet in 2025 was skipped to avoid counting every overflow twice.
- **Hidden characters.** One 2024 header contained non-breaking spaces, which stopped it matching until the header cleaning was extended.
- **Excel's 1900 leap-year bug.** From 2024, durations changed from decimal hours to hh:mm:ss. Excel treats 1900 as a leap year, which added a day to durations and overstated 2024 spill hours by about 326,000 hours. The conversion was corrected in Power Query, and 24 remaining overflows with durations between 60 and 61 days were corrected in SQL by Unique ID (−576 hours in total).

---

## Limitations

- **Site names and permits change between years**, especially between 2020 and later years, so the same physical overflow can appear under more than one site key. Trends therefore use a like-for-like group of 4,924 overflows matched in all five years from 2021.
- **Spills depend heavily on rainfall.** Year-on-year changes are compared with the like-for-like group, but rainfall itself is not yet modelled.
- **Spill counts use the EA's 12/24-hour counting method**, so one long storm can count as several spills.

Possible next steps: match 2023 to 2025 overflows using the EA's Unique IDs, join Met Office rainfall data, and add a Power BI version of the report.

---

## Repository structure

```
excel/
    fnCleanFile.pq            Power Query function used to clean every file
    company_briefing.xlsx     One-page company briefing (dropdowns, XLOOKUP, trend chart, top 10)
    reconciliation.png        2020 totals compared with the EA summary
    data/                     SQL view outputs the briefing reads from
        v_company_yoy.csv
        v_national_year.csv
        v_investigation_priority.csv
sql/
    01_staging.sql            Raw staging table
    02_build.sql              Corrected copy, star schema and 12 analysis views
    03_quality_checks.sql     Row counts, totals and correction checks
    04_findings.sql           Queries behind the findings above
images/
    excel_briefing.png        Excel company briefing
README.md
```

The raw files and the cleaned CSV are not included because of their size. Download links are below.

---

## How to reproduce

1. Download the annual returns for 2020 to 2025 from the Environment Agency (link below).
2. In Excel, paste `excel/fnCleanFile.pq` into a blank query, then run it on each year's file and append the results. Export as `edm_clean.csv`.
3. In PostgreSQL, run `sql/01_staging.sql`, import the CSV into `edm.stg_edm`, then run `02_build.sql`.
4. Run `03_quality_checks.sql` to confirm the totals, then `04_findings.sql`.

---

## Data source

Environment Agency, [Event Duration Monitoring: Storm Overflows Annual Returns](https://www.data.gov.uk/dataset/19f6064d-7356-466f-844e-d20ea10ae9fd/event-duration-monitoring-storm-overflows-annual-returns). The 2025 return includes the Environment Agency's August 2026 revision following resubmission by Anglian Water.

Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

---

**Om Barve** · MSc Data Science, University of Sheffield · [LinkedIn](https://linkedin.com/in/contactombarve)
