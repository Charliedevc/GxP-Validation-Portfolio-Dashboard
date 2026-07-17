# GxP Validation Portfolio Dashboard

![Illustrative dashboard preview](assets/dashboard-preview.svg)

A public-safe Power BI portfolio project that demonstrates how a CSV/ECQ team can monitor regulated technology projects across qualification, validation, release, and retirement activities.

The dataset is fictional and sanitized. It preserves realistic GxP workflow structure without exposing employer, employee, asset, document, or system information.

## Project Summary

This dashboard consolidates **17 validation and qualification projects** into a five-page Power BI reporting experience:

- **Portfolio Overview** — project counts, status mix, items needing attention, and upcoming releases
- **Project Detail** — project ownership, release dates, risks, deliverables, upcoming work, and recently completed work
- **Deliverables & Bottlenecks** — document status distribution and action lists
- **Qualification Progress** — asset-level authoring, execution, closeout, release, and risk tracking
- **Retirement Portfolio** — retirement progress, due dates, risk status, and asset detail

## Business Problem

Validation teams often manage project status across separate spreadsheets, document repositories, meetings, and email updates. That makes it difficult to answer basic portfolio questions quickly:

- Which projects are at risk?
- What releases are coming next?
- Which documents are blocking execution or closeout?
- Which assets are ready for business or production release?
- What was completed this week, and what is due next?

This project demonstrates a structured reporting model that turns those inputs into an executive and operational dashboard.

## Data Model

The primary relationship structure is:

```text
Projects (1) ──── (*) Deliverables
    │
    └──────────── (*) Weekly Tasks

Qualification Tracker  → asset-level qualification reporting
Retirement Tracker     → asset-level retirement reporting
```

## Repository Contents

```text
assets/
  dashboard-preview.svg
data/
  GxP Validation Portfolio - Sanitized Source.xlsx
  csv/
    Projects.csv
    Deliverables.csv
    Weekly_Tasks.csv
    Qualification_Tracker.csv
    Retirement_Tracker.csv
docs/
  data-dictionary.md
  publication-checklist.md
  report-pages.md
power-bi/
  README.md
.gitignore
LICENSE
README.md
```

## Sanitized Source Preview

![Sanitized Excel source preview](assets/source-workbook-preview.png)

## Skills Demonstrated

- Power BI dashboard design
- Data modeling and relationship design
- Power Query data preparation
- DAX and KPI logic
- GxP / CSV portfolio reporting
- Qualification and retirement lifecycle tracking
- Risk, due-date, and bottleneck visualization
- Excel-to-Power BI reporting architecture
- Data sanitization for a public portfolio

## Portfolio-Safe Dataset

The source workbook and CSV extracts use fictional:

- project and system names
- project leads and business owners
- asset identifiers
- change-action numbers
- document identifiers
- dates, risks, dependencies, and task descriptions

The original working PBIX is **not included** because imported Power BI models can retain embedded source data. Follow the instructions in [`power-bi/README.md`](power-bi/README.md) to refresh the report against the sanitized workbook before adding a PBIX file.

## Resume Bullet

> Built a Power BI validation portfolio dashboard from the ground up to track deliverables, asset qualification progress, risks, releases, and weekly execution priorities across 17 regulated technology projects.

## Suggested Repository Name

`GxP-Validation-Portfolio-Dashboard`
