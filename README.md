# Power BI Compliance Performance Dashboard

An interactive two-page compliance dashboard created in Microsoft Fabric Power BI web on Linux. The project analyzes 25 compliance cases by status, risk level, department, compliance category, and overdue status to help stakeholders identify high-risk cases, overdue work, and departments requiring attention.

## Business Purpose

The dashboard was designed to help compliance stakeholders monitor case volume, evaluate risk exposure, identify overdue work, compare departmental workloads, and investigate individual case records.

## Project Objectives

- Summarize total compliance cases and case-status counts.
- Compare case volume across departments and risk levels.
- Identify overdue cases requiring follow-up.
- Provide interactive filters for focused analysis.
- Support both high-level monitoring and detailed case review.

## Tools and Technologies

- Microsoft Fabric
- Power BI web
- Microsoft Excel
- Google Docs
- Linux

## Dashboard Pages

### Dashboard Overview

Provides five KPI cards, charts comparing cases by risk level and department, an overdue-cases-by-department chart, and interactive slicers for focused analysis.

### Case Details

Provides a record-level compliance table and interactive filtering by department, status, overdue flag, and risk level.

## Key Findings

- The dashboard analyzed 25 total compliance cases.
- Case statuses included 7 Open, 7 Pending, 6 Closed, and 5 In Review.
- Eighteen cases were identified as overdue.
- Finance and Quality had the largest overdue workloads, with 4 overdue cases each.
- The risk distribution included 6 Critical, 6 High, 6 Medium, and 7 Low-risk cases.

## Dashboard Screenshots

### Dashboard Overview

![Dashboard Overview](screenshots/Dashboard_Overview.png)

### Case Details

![Case Details](screenshots/Case_Details.png)

## Repository Contents

```text
Compliance_Performance_Dashboard/
├── README.md
├── data/
│   └── Compliance_Performance_Dashboard.xlsx
├── reports/
│   ├── Compliance_Performance_Dashboard.pdf
│   └── Power_BI_Compliance_Performance_Dashboard_Portfolio_Report.docx
└── screenshots/
    ├── Dashboard_Overview.png
    └── Case_Details.png
```
    
## Skills Demonstrated

- Power BI dashboard development
- Microsoft Fabric web
- Data preparation and helper columns
- KPI development
- Compliance-performance analysis
- Interactive slicers and filtering
- Conditional formatting
- Dashboard testing and validation
- Business-focused documentation

## Challenges and Solutions

The dashboard was created entirely in Microsoft Fabric web on Linux without Power BI Desktop. A Risk_Score helper column was used to display risk levels in the correct priority order, and the completed report was tested to confirm that KPI cards, charts, slicers, and case-level results responded correctly.

## Future Improvements

Future versions could include a larger historical dataset, trend analysis, average case age, closure-time measures, overdue rates, drill-through navigation, and automated refresh.

## Project Files

- [View the exported dashboard PDF](reports/Compliance_Performance_Dashboard.pdf)
- [Open the source workbook](data/Compliance_Performance_Dashboard.xlsx)
- [Download the portfolio report](reports/Power_BI_Compliance_Performance_Dashboard_Portfolio_Report.docx)

## Author

Shane Knight

