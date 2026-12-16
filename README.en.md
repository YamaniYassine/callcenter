# 📞 Call Center Analysis 2018–2021 · Power BI

[🇫🇷 Version française](README.md) · **🇬🇧 English**

Interactive Power BI dashboard analysing **nearly 131,000 calls** handled by a call center over four years (2018–2021): call volumes, revenue, service level (SLA) compliance and team performance.

![Demo](images/demo.gif)

---

## Contents

1. [Business context](#1-business-context)
2. [Data](#2-data)
3. [Approach](#3-approach)
4. [Results by page](#4-results-by-page)
5. [Analysis and recommendations](#5-analysis-and-recommendations)
6. [Repository structure](#6-repository-structure)
7. [Skills](#7-skills)

---

## 1. Business context

A call center operating from **3 sites** (Jacksonville FL, Aurora CO, Spokane WA) handles three types of requests: **Sales**, **Billing** and **Tech Support**. Each call is billed per minute, at a rate that depends on the call type and increases every year.

Management wanted a single tool to answer three questions:

- **Activity**: how many calls do we handle, when, and of what type?
- **Revenue**: how much does the activity generate, how does it grow year over year, and where does revenue come from (site, call type, team)?
- **Performance**: are teams meeting the expected service level (SLA)? Which managers and employees keep customers waiting the longest?

## 2. Data

| Source | Content | Volume |
|---|---|---|
| `Call_Center_Data_2018/2019/2020.csv`, `Call_Center_Data_2021.xlsx` | One call per row: timestamp, type, employee, duration, wait time, abandoned flag | ~33,000 rows per year |
| `Lookup_Tables.xlsx` | Employees (name, site, manager) and call types | 64 employees, 12 managers, 3 types |
| `Call_Charges.xlsx` | Per-minute rate by call type and year | 3 types × 4 years |

Source files are in `data/`.

## 3. Approach

### 3.1 Data preparation (Power Query)

- **Consolidation** of four years of calls (3 CSV files + 1 Excel file) into a single `Calls` fact table.
- **Data typing and normalisation** of timestamps (US `M/D/YYYY H:MM` format converted to date/time), durations and wait times.
- **Unpivoting** the rate table: the source file has one column per year; it was reshaped into one row per *call type × year* so each call can be matched with the right rate.
- **Removal of the `CallAbandoned` column**, not used in the analysis.
- **Quality checks**: no missing values, no duplicates, every employee in the calls exists in the Employees table.
- **Derived columns**: call year, applicable per-minute rate, SLA status.
- **SLA definition**: the `SLA Compliance` column is `Within SLA` when the wait time (`WaitTime`) is **under 35 seconds**, otherwise `Outside SLA`.

### 3.2 Data model (star schema)

![Data model](images/04_model.png)

- **Calls**: fact table (one call per row).
- **Calendar** and **Time**: date and hour dimensions, for analysis by year, month and hour of day.
- **Employee**: employee dimension with a **Manager > Employee hierarchy** (drill-down in the performance matrix).
- **Call Type**: call type dimension.
- **Call Charges** rates (by type and year) are matched to each call to compute its revenue.
- A dedicated **Measures** table holds all DAX measures.

### 3.3 DAX measures

All formulas are in [`dax/measures.dax`](dax/measures.dax).

| Measure | Purpose |
|---|---|
| `Total Calls` | Number of calls |
| `Total Revenue` | `SUMX` of *duration (min) × per-minute rate* over each call |
| `Avg Revenue per Call` | Average revenue per call |
| `Revenue LY` / `Revenue YoY %` | Prior-year revenue and annual growth (time intelligence) |
| `YoY Label` | Annual growth formatted with its sign (+14.6%) for chart labels |
| `Avg Call Duration (sec)` / `Avg Wait Time (sec)` | Average call duration and wait time |
| `Calls Outside SLA`, `Outside SLA %`, `Within SLA %` | Service level tracking |
| `Employés` | `DISTINCTCOUNT` of active employees |

### 3.4 Report design

- **3 pages** linked by a button navigation bar: *Overview*, *Revenue*, *Managers & employees*.
- **Shared filters**: date range slicer and site.
- A **KPI row** at the top of each page, then visuals from high level to detail.
- Consistent navy blue palette across the report.

## 4. Results by page

### Page 1 · Overview

![Overview](images/01_vue_globale.png)

| KPI | Value |
|---|---|
| Calls handled | **131K** |
| Average revenue per call | **$81.15** |
| Average call duration | **748 s** (≈ 12.5 min) |
| Calls outside SLA | **11.73%** |

- **By type**: Tech Support accounts for **50%** of calls (66K), Billing **33%** (44K) and Sales **16%** (21K).
- **Seasonality**: the monthly pattern repeats every year, with a **dip in February**, a **peak in March** and another dip in September. January 2021 stands out as the busiest month of the period (~3,000 calls).
- **Hours**: activity is **steady from 8 am to 7 pm** (≈ 10.7K to 11.1K calls per hour slot), with a slight peak at noon; it is almost zero after 8 pm.
- **SLA**: compliance is **remarkably uniform**, around 88% regardless of site (88.08% to 88.46%) or call type (88.07% to 88.49%).

### Page 2 · Revenue

![Revenue](images/02_revenus.png)

| KPI | Value |
|---|---|
| Total revenue 2018–2021 | **$10.62M** |
| Revenue 2021 | **$3.27M** |
| Growth 2021 vs 2020 | **+14.6%** |
| Average revenue per call | **$81.15** |

- **Steady growth**: $2.07M (2018) → $2.43M (2019, +17.0%) → $2.85M (2020, +17.6%) → $3.27M (2021, +14.6%), i.e. **+58% over four years**.
- **By site**: Jacksonville **$3.82M**, Aurora **$3.66M**, Spokane **$3.14M**.
- **By type**: Tech Support **$5.0M**, Billing **$3.3M**, Sales **$2.3M**.
- **By manager**: four teams exceed **$1.15M** (Elsie Taplin $1.18M, Ardath Ducharme $1.17M, Jamar Prahl $1.17M, Casey Bainbridge $1.16M); the smallest (Deidre Robbs) generates $0.46M.

### Page 3 · Managers & employees

![Managers and employees](images/03_managers_employes.png)

| KPI | Value |
|---|---|
| Average wait time | **27.1 s** |
| Calls within SLA | **88.3%** |
| Calls outside SLA | **15.35K** |
| Headcount | **64 employees · 12 managers** |

- **Performance matrix** (with Manager > Employee drill-down): calls, wait time, duration, SLA and revenue for each team.
- **Wait time by manager**: from **24.6 s** (Deidre Robbs) to **28.9 s** (Jamar Prahl).
- **SLA by manager**: from **87.3%** (Jamar Prahl) to **89.0%** (Deidre Robbs).
- **Employees**: the longest wait times are for Dwana Rymer (31.0 s), Kelvin Nicoletti (30.5 s) and Alla Winkel (29.9 s).
- **Duration vs wait time scatter** by employee: no clear link between call length and wait time, so differences come from organisation rather than call length.

## 5. Analysis and recommendations

**1. Revenue growth is driven by pricing, not volume.**
Call volume is flat (~33K per year, even slightly down) while revenue grew 58% in four years. The increase comes from annual per-minute rate rises, especially for Tech Support (rate almost doubled between 2018 and 2021). *Next step*: this lever has limits; future growth will need more volume or higher-value services.

**2. Tech Support is the core of the business.**
It represents half of all calls and almost half of revenue ($5.0M out of $10.62M), and its rate grows the fastest. *Next step*: prioritise training and tooling for this team (knowledge base, self-service for simple requests).

**3. SLA is a global issue, not a local one.**
About 12% of calls fall outside the SLA, and this rate is nearly identical across the three sites and three call types. No single site or team is the problem; overall capacity is. *Next step*: review workforce planning, especially for peak hours and peak months (March, July, December).

**4. Workload doesn't explain everything for managers.**
Jamar Prahl and Casey Bainbridge handle similar volumes (~14,300 calls), yet the first shows 28.9 s wait time and 87.3% SLA versus 26.0 s and 88.7% for the second. *Next step*: share practices from the best-performing teams (Casey Bainbridge, Deidre Robbs, Rana Taub) and coach employees whose wait time exceeds 29 s.

**5. Team revenue mostly reflects team size.**
Average call duration varies little between managers (737 to 761 s), so revenue per call is very similar everywhere. Revenue gaps between managers mainly come from the number of calls handled. *Next step*: compare teams on headcount-adjusted metrics (revenue and calls per employee) rather than raw revenue.

**Going further**: add the abandonment rate (≈ 6% of calls in the source data), track revenue per employee, and add a monthly volume forecast to anticipate peaks.

## 6. Repository structure

```
.
├── README.md                 ← French version
├── README.en.md              ← this document (EN)
├── report/
│   └── Call_Center_Analysis.pbix   ← Power BI report
├── images/                   ← screenshots of the 3 pages + the data model
├── dax/
│   └── measures.dax          ← DAX measures
└── data/                     ← source data (CSV / Excel)
```

**Open the report**: download `report/Call_Center_Analysis.pbix` and open it in Power BI Desktop, or publish it to the Power BI service.

## 7. Skills

`Power BI` · `Power Query` (append, unpivot, data typing) · `Star schema modelling` · `DAX` (SUMX, CALCULATE, DIVIDE, time intelligence, DISTINCTCOUNT) · `Data storytelling` · `Dashboard design`

