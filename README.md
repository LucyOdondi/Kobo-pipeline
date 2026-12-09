# Kobo Learner Survey Pipeline

An automated Python pipeline for NGO monitoring and evaluation (M&E) data. It pulls learner attendance and literacy survey submissions from the KoboToolbox API, cleans and standardises the data, and flags quality problems such as duplicate records, conflicting learner IDs, implausible ages, missing GPS, and suspiciously fast interviews. The cleaned output feeds a Power BI dashboard that tracks programme reach and outcomes by county.

> **All data in this project is synthetic.** No real learners, schools, or beneficiaries are included. Learner codes are anonymised and GPS points are randomly placed.

## Why this project

Field survey data is rarely analysis-ready. Duplicate entries, reused learner IDs, implausible ages, and missing GPS points are routine, and M&E teams spend a lot of time fixing them by hand before they can report to donors. This project automates that work end to end and makes the quality issues visible instead of silently deleting records.

## Dashboard preview

| Programme overview | Data quality |
|---|---|
| ![Programme overview page](dashboard/screenshots/overview.png) | ![Data quality page](dashboard/screenshots/data-quality.png) |

- [Dashboard PDF](dashboard/Learners%20Attendance%20and%20Literacy%20Survey%20Dashboard.pdf)
- [Power BI file (.pbix)](dashboard/Learners%20Attendance%20and%20Literacy%20Survey.pbix)

## How it works

```mermaid
flowchart LR
    A[KoboToolbox form<br/>synthetic submissions] -->|API v2| B[extract.py<br/>raw JSON]
    B --> C[clean.py<br/>clean and flag]
    C --> D[learners_clean.csv<br/>data_quality_issues.csv]
    D --> E[load.py<br/>MySQL tables]
    E --> F[SQL views<br/>programme indicators]
    F --> G[CSV exports]
    D --> H[Power BI dashboard]
    G --> H
```

| Step | Script | What it does |
|---|---|---|
| 1. Extract | `src/extract.py` | Calls the KoboToolbox API (v2), follows pagination, and saves every submission as raw JSON. |
| 2. Clean | `src/clean.py` | Flattens grouped field names, converts types and time zones, maps codes to labels, splits the multi-select absence reasons into 0/1 columns, normalises learner codes, and applies the quality checks. |
| 3. Load | `src/load.py` | Loads the clean tables into MySQL, creates the SQL indicator views from `sql/indicators.sql`, and exports the view results as CSVs for Power BI. |
| Run all | `src/run_pipeline.py` | Runs the three steps in order and stops if one fails. |

## The survey

A short Kobo form (built from an XLSForm, see `form/`) collects:

- **Survey details:** consent, enumerator ID, interview date, county, area of residence (rural or urban), school name, GPS point
- **Learner details:** anonymised learner code, age, sex, grade level, days attended last week (0 to 5), reasons for missed days (select multiple), reading assessment score (0 to 100)

Skip logic hides everything after the consent question if consent is "No", and the absence reasons only appear when attendance is under 5 days.

## Data quality checks

Records with problems are **flagged, not deleted**, so reviewers can see what was found. Only exact duplicates are removed from the analysis file. Learner codes are normalised first (spaces removed, upper case), so `TUR- 0001` and `TUR-0001` are treated as the same code.

| Check | Rule | Found in sample |
|---|---|---|
| Exact duplicate | Identical values on all key fields | 0 |
| Code conflict | Same learner code on different learners | 6 records (3 codes) |
| County mismatch | Code prefix does not match the county | 1 |
| Implausible age | Age outside 4 to 17 | 4 |
| Missing GPS | No GPS point captured | 1 |
| Fast interview | Duration under 40% of the median | 0 (see limitations) |
| Straight-lining | One enumerator with identical answers on every record (3 or more records) | 0 |

**Sample result:** 22 raw submissions, 2 consent refusals removed, 20 consented records. Eleven of those have at least one issue (12 issues in total), leaving 9 records that pass every check. Programme indicators use only those 9.

## Programme indicators

Defined as SQL views in `sql/indicators.sql` and as DAX measures in the Power BI file. The DAX results were checked against the SQL output.

- Learners assessed (valid records)
- Average days attended last week
- Share of learners attending all 5 days
- Average reading score
- Absence reasons by county
- Data quality issues by type and county

## Project structure

```
Kobo-pipeline/
├── dashboard/            Power BI file, PDF export, screenshots
├── form/                 XLSForm used to build the Kobo survey
├── sql/
│   └── indicators.sql    Indicator and data quality views (MySQL)
├── src/
│   ├── extract.py
│   ├── clean.py
│   ├── load.py
│   └── run_pipeline.py
├── .env.example          Template for connection settings
├── requirements.txt
└── README.md
```

Raw and processed data (`data/`) is not committed. It is created when you run the pipeline.

## Setup

**Requirements:** Python 3.10 or later, MySQL 8, a KoboToolbox account with the survey deployed, and Power BI Desktop to open the dashboard.

```
git clone https://github.com/LucyOdondi/Kobo-pipeline.git
cd Kobo-pipeline
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

On Mac or Linux, activate the environment with `source .venv/bin/activate`.

1. Copy `.env.example` to `.env` and fill in your Kobo API token, form ID, server URL, and MySQL details.
2. Create the database in MySQL:

```sql
CREATE DATABASE kobo_pipeline;
```

3. Run the pipeline from the project folder:

```
python src/run_pipeline.py
```

**Outputs**

| Location | Contents |
|---|---|
| `data/raw/submissions_raw.json` | Untouched API response |
| `data/clean/learners_clean.csv` | Analysis-ready learner table with quality flags |
| `data/clean/data_quality_issues.csv` | One row per issue found |
| `data/powerbi/*.csv` | Indicator views exported for Power BI |
| MySQL `kobo_pipeline` | Tables `learners` and `data_quality_issues`, plus the indicator views |

## Design decisions

- **Flag, don't delete.** Silent deletion hides problems from the people who can fix them. Flags let the dashboard show how much data is excluded and why.
- **One row per issue.** The data quality table lists each problem separately, so a field team can work through it as a correction list.
- **Indicators from valid records only.** Averages and attendance rates exclude flagged records, and the dashboard footnote states how many records that leaves.
- **SQL for the logic that matters.** Indicator definitions live in versioned SQL views, so they can be reviewed and reused outside Power BI.
- **Secrets stay out of Git.** The API token and database password live in `.env`, which is ignored by Git.

## Limitations

- **Small synthetic sample.** Only 9 records pass all checks, so county-level figures rest on one to three learners each. Treat the dashboard as a demonstration of the method, not as findings.
- **Random GPS points.** Coordinates in the sample do not match the counties, so the dashboard uses county names for geography.
- **Interview durations.** Sample records were typed in quickly from a spreadsheet, so the fast-interview check cannot trigger meaningfully here. With real field data, the median-based rule would apply.
- **Interview dates.** Dates in the sample do not line up with the dates the records were submitted.
- **Local database.** MySQL runs on a local machine, so hosted schedulers such as GitHub Actions cannot reach it.

## Next steps

- Schedule the pipeline with Windows Task Scheduler
- Join learner results to 2019 Kenya census (KNBS) county figures to compare programme reach against school-age population, once real programme data is available
- Add an enumerator quality view for field supervisors
- Add automated tests for the cleaning and flagging rules

## Tech stack

Python (requests, pandas, python-dotenv, SQLAlchemy, PyMySQL) · KoboToolbox API · MySQL · SQL · Power BI · DAX · Git and GitHub

## About

Built by Lucy as a portfolio project for M&E and data analyst roles. Connect with me on [LinkedIn](https://www.linkedin.com/in/your-profile).
