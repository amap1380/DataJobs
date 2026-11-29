# Data Jobs Dashboard

**A two-page Power BI report that turns a flat CSV of job postings into a filterable market
overview and a per-role deep dive.**

---

## Overview

Job seekers ask four questions, and most job-board dashboards answer none of them well:

1. **How many** data jobs are being posted, and is that number going up or down?
2. **What do they pay** — yearly and hourly, by role?
3. **What does the role actually look like** — remote? insured? degree required? contract or
   full-time? which platform is it advertised on?
4. **Where are they** — which countries, and does location change the pay?

I built this report around those four questions. It is deliberately **two pages, not two
dozen**: a summary page for comparing roles against each other, and a focused detail page
that only appears when you drill into a specific job title.

The whole experience is filterable by role and by posting date, so the same report answers
"the whole data market in 2024" and "remote Data Engineer postings last quarter" without a
single extra visual.

![Market overview](docs/dashboard.png)
![Role deep dive](docs/drillthrough.png)

---

## The data

| Property      | Value                                                        |
| ------------- | ------------------------------------------------------------ |
| Table         | `job_postings_flat` — one flat table, one row per posting |
| Columns       | 17                                                           |
| Source        | CSV, ingested with `Csv.Document` in Power Query           |
| Storage mode  | Import                                                       |
| Time coverage | Postings through **2024**                              |

| Group                   | Columns                                                                     |
| ----------------------- | --------------------------------------------------------------------------- |
| Role                    | `job_title_short`, `job_title`, `job_schedule_type`                   |
| Location                | `job_location`, `job_country`, `search_location`                      |
| Posting                 | `job_via`, `job_posted_date`                                            |
| Requirements & benefits | `job_work_from_home`, `job_health_insurance`, `job_no_degree_mention` |
| Compensation            | `salary_year_avg`, `salary_hour_avg`, `salary_rate`                   |
| Company                 | `company_name`                                                            |
| Skills                  | `job_skills`, `job_type_skills`                                         |

I kept this as a single denormalised table on purpose. At this size an import-mode flat
table is faster to build, faster to query, and easier to reason about than a star schema
whose only dimension would be a date table. The trade-off is that there is no reusable
dimension layer — acceptable here, and noted in "What I'd build next".

---

## Page 1 — Market overview

*The comparison page. Everything responds to the role and date slicers.*

**Header** — report title plus a *Drill through to Job title* button.

**Filters** — a role slicer (`job_title_short`) and a date-range slicer (`job_posted_date`).

**KPI row** — the four numbers that set the scene:

| Card                        | What it shows                                                     |
| --------------------------- | ----------------------------------------------------------------- |
| Count of job_title_short    | Total postings in the current filter context                      |
| Median Yearly Salary ($USD) | `MEDIAN(salary_year_avg)`                                       |
| Median Hourly Salary ($USD) | `MEDIAN(salary_hour_avg)`                                       |
| Salary star rating          | Median yearly salary mapped to 0–5 stars over a $75k–$150k band |

**What is the trend of Jobs in 2024?** — a line chart of job count over the date hierarchy,
drillable Year → Quarter → Month → Day. This is where seasonality and hiring spikes show up.

**Yearly vs Hourly Salary of Jobs** — a scatter chart with one point per role: median yearly
salary on X, median hourly on Y. Roles sitting above the trend line earn well per hour
relative to their annual figure — usually contract-heavy work.

**What is the most in-demand job in data?** — horizontal bar chart ranking roles by
posting volume, sorted descending.

**Role × quarter matrix** — a pivot table with job titles on rows, quarters on columns, and
job count, yearly salary and hourly salary as values. Each row carries a **sparkline with
data bars**, so magnitude and direction are readable in one glance instead of two visuals.

---

## Page 2 — Role deep dive

*Not a page you navigate to — a drillthrough target. Right-clicking any role on page 1 (or
using the header button) carries that role's context across and filters this entire page to
it. A back arrow returns to the summary page with the original filter state intact.*

**Role card** — the selected job title, as the page's subject line.

**Salary gauges**

| Gauge                       | Reading                                                            |
| --------------------------- | ------------------------------------------------------------------ |
| Median Yearly Salary ($USD) | Median for this role, with the market average as the target marker |
| Median Hourly Salary ($USD) | Same, hourly                                                       |

The target marker is the point: it converts a bare number into "this role pays above or
below the market".

**Composition donuts**

| Donut                 | Question answered                              |
| --------------------- | ---------------------------------------------- |
| % WFH                 | What share of this role's postings are remote? |
| % Health Insurance    | How often is insurance actually offered?       |
| % No Degree mentioned | How often is no degree required?               |

**What Platform has the most jobs?** — which job boards dominate for this role.

**Where are Jobs Globally?** — a map by country, sized by posting volume, with median yearly
salary on tooltip.

**What are the types of jobs?** — a treemap of `job_schedule_type` (full-time, contract,
part-time, internship), showing the shape of the employment market for that role.

---

## Skills demonstrated

| Area                           | What this project shows                                                                                                                                                                  |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|                                |                                                                                                                                                                                          |
| **Report design**        | 1920 × 1080 `FitToPage` canvas, KPI row, consistent visual grammar (donuts for proportion, gauges for benchmark, scatter for correlation, treemap for composition, map for geography) |
| **Interaction design**   | Drillthrough with a bound parameter, back-navigation button, cross-filtering slicers, action buttons with themed hover and selected states                                               |
| **Advanced visuals**     | Pivot table with sparklines and data bars, date-hierarchy drill-down, tooltip-level detail on the map                                                                                    |
| **Engineering practice** | PBIP/TMDL project format — the model is reviewable text under version control, not an opaque binary                                                                                     |

---

## Design decisions & trade-offs

**Median over average, everywhere.** The single most consequential choice. Every salary
number on both pages is a median, because averages flatter this dataset and the reader is
usually asking "what would *I* earn", not "what does the market total".

**Two pages, not one per role.** The obvious alternative was a page or bookmark per job
title. Drillthrough does the same job with zero maintenance cost — add a new role to the
data and the experience already works, with no new page to build or keep in sync.

**Comparison on page 1, investigation on page 2.** Page 1 stays legible because it compares
roles; page 2 can afford depth because it only ever shows one. Neither page duplicates a
visual from the other.

**Flat table over star schema.** Right for this dataset and this delivery; wrong if the
report ever needed a shared conformed dimension or incremental refresh.

**Sparklines inside the matrix.** A chart per role would have meant a dozen charts and no
comparability. One pivot with inline sparklines answers "how many, how much, and which way"
in a single object.

---



## Project structure

```
Data_Jobs_Dashboard.pbip
├── Data_Jobs_Dashboard.SemanticModel/
│   └── definition/
│       ├── model.tmdl
│       ├── relationships.tmdl
│       ├── tables/job_postings_flat.tmdl   ← table, columns, measure, M partition
│       └── cultures/en-US.tmdl
└── Data_Jobs_Dashboard.Report/
    └── definition/
        ├── report.json
        └── pages/
            ├── f3a4c310…/   ← "Data Jobs Dashboard"
            └── 2d360565…/   ← "Job Title Drill Through"
```

Everything except the source CSV lives in plain text, so a change to a measure or a visual
shows up as a readable diff in Git.

---

## Opening the project

1. Clone the repo.
2. Enable **Power BI Project (.pbip)** save format in Power BI Desktop:
   *File → Options and settings → Options → Preview features*.
3. Open `Data_Jobs_Dashboard.pbip`.
4. Point the `job_postings_flat` partition at your copy of the CSV, then refresh.

---

**Built with** Power BI Desktop · DAX · Power Query (M) · TMDL / PBIP
