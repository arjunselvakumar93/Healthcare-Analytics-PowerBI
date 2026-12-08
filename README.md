# Healthcare Patient Waitlist Analysis | Power BI

## Project Overview

This project presents an interactive Power BI dashboard developed to analyse hospital patient waiting lists from January 2018 to March 2021.

The dashboard provides an overview of healthcare service demand, patient waiting times, medical specialties, and historical trends. It includes two interactive pages: a **Summary View** for monitoring key performance indicators and a **Detailed View** for exploring patient waiting lists at a more granular level.

## Business Objectives

- Monitor patient waiting lists and compare current figures with the previous year.
- Analyse waiting time patterns across different age groups and medical specialties.
- Understand the distribution of inpatient, outpatient, and day-case waiting lists.
- Identify long waiting periods and potential areas requiring operational attention.
- Support healthcare resource planning through data-driven insights.

## Dashboard Preview

### 1. Summary View

![Power BI Summary Dashboard](screenshots/summary_dashboard.png)

The Summary View provides a high-level overview of hospital patient waiting lists and their historical trends.

**Key Features:**
- KPI cards displaying the latest monthly waiting list and previous-year waiting list.
- Average and median patient waitlist analysis.
- Donut chart showing case-type distribution.
- Stacked column chart analysing waiting duration across age groups.
- Top five medical specialties by average waiting list.
- Historical trend analysis for inpatient, outpatient, and day-case waiting lists.
- Interactive filters for archive date, case type, and medical specialty.

### 2. Detailed View

![Power BI Detailed Dashboard](screenshots/detailed_view.png)

The Detailed View allows users to explore patient waiting lists through an interactive hierarchical matrix.

**Key Features:**
- Drill-down analysis by archive date, medical specialty, age profile, and waiting-time band.
- Separate waiting-list counts for inpatients, outpatients, and day cases.
- Detailed patient waiting-list breakdown with totals.
- Interactive filters for archive date, case type, specialty, age group, and waiting duration.
- Granular analysis to identify waiting-list patterns across healthcare services.

## Key Findings

| Metric | Value |
|---|---:|
| Latest Monthly Waiting List (31 March 2021) | 708,729 |
| Previous-Year Monthly Waiting List | ~640K |
| Year-over-Year Increase | ~10.8% |
| Outpatient Waiting List | 628,756 |
| Day-Case Waiting List | 57,631 |
| Inpatient Waiting List | 22,342 |
| Outpatient Share of Latest Waiting List | 88.7% |

### Insights

- The latest monthly waiting list reached approximately 709K, compared with 640K in the previous year.
- Outpatients represented the largest share of the latest monthly waiting list, accounting for approximately 88.7%.
- Outpatient waiting lists showed an overall upward trend during the reporting period.
- The 18+ months waiting category had the highest combined average waitlist value in the displayed age-profile chart.
- Interactive specialty and age-group analysis allows users to investigate areas with longer waiting periods.

*Note: These findings are based on historical waiting-list data and do not represent current hospital performance.*

## Tools & Technologies

- **Microsoft Power BI Desktop** – Dashboard development and interactive reporting.
- **Data Visualisation** – KPI cards, donut charts, stacked column charts, line charts, and matrices.
- **Business Intelligence** – Monitoring healthcare performance and operational trends.
- **Data Analysis** – Exploring historical waiting lists and patient distribution.
- **Interactive Reporting** – Filters, slicers, and hierarchical drill-down.

## How to Explore the Project

1. Download the original `.pbix` file from this repository.
2. Open it using Microsoft Power BI Desktop.
3. Navigate between the **Summary View** and **Detailed View** pages.
4. Use the available filters to explore different medical specialties, patient age groups, case types, and waiting periods.

## Project Structure

```text
Healthcare-Analytics-PowerBI/
│
├── Hospitaldata.pbix
├── README.md
│
└── screenshots/
    ├── summary_dashboard.png
    └── detailed_view.png
```

## Author

**Arjun Selvakumar**

M.Sc. Data Science | Power BI | Data Analytics | Business Intelligence

[GitHub Profile](https://github.com/arjunselvakumar93)
