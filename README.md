# FQHC Clinical Measures Data Demo

## Overview

The [FQHC Clinical Measures Data Demo](https://public.tableau.com/app/profile/wai.lam.wong/viz/UDS-FQHC-ClinicalData/Dashboard) dashboard visualizes clinical quality measures over time for a sample of Federal Qualified Health Centers (FQHCs). The  dashboard can be viewed on Tableau Public.

### Dashboard Features for the User
- `Focus on which organization?`: The user can choose to "View As" one of the FQHCs or as the aggregate of all FQHCs in the dataset ("ALL"). Sampled FQHCs' names are masked as `FQHC-1`, `FQHC-2`, etc.
- `Show which measure?`: Use this dropdown to select which measure to display on the dashboard. An overview of all measures in the specified reporting year is also available by hovering over "Viewing As <__>". Use the `Single Reporting Period` dropdown to choose the specific report.
    - The user can compare performance against other FQHCs in the sample for the specified reporting year using the KPI card overview near the top of the dashboard.
    - The user can compare performance against national UDS benchmarks and against other FQHCs in the sample across time using the run chart.
        - `Show benchmark(s)?`: The user can show/hide the benchmarks.
        - `Show annotated data point(s)?`: The user can show/hide the annotated data point(s). For this demo dashboard, the annotated data points open the [IHI Model for Improvement](https://www.ihi.org/library/model-for-improvement) webpage in a new browser tab. This feature could be used internally to share quality improvement (QI) efforts such as completed [A3 projects](https://smci.stanford.edu/toolkit-1/improvement-a3-template) and [PDSA cycles](https://www.ihi.org/sites/default/files/QIToolkit_PDSAWorksheet.pdf).
    - The user can compare how numerators, denominators, and rates changed year-over-year using the bar charts at the bottom and on the right side of the dashboard. Note the bar charts only show data for the organization the user selected to "View As".

###  Dashboard Data Sources
- *The clinical measures dataset* for sampled FQHCs is compiled from the HTML tables displayed on HRSA's Uniform Data System webpages. The HTML tables for individual program awardees are available at `https://data.hrsa.gov/topics/healthcenters/uds/overview?grantNum=<Program Awardee's Grant Number>`. Select the `Clinical Data` tab to see the original HTML table.

- *The clinical measures benchmarks dataset* is compiled from [HRSA technical assistance resources](https://bphc.hrsa.gov/data-reporting/uds-training-and-technical-assistance/clinical-care):
    - [UDS Clinical Quality Measures (CQM) Criteria](https://bphc.hrsa.gov/sites/default/files/bphc/data-reporting/uds-clinical-measures-handout.pdf)
    - [UDS Clinical Quality Measures and Healthy People 2030 Objectives and Benchmarks](https://bphc.hrsa.gov/sites/default/files/bphc/data-reporting/uds-cqm-hp-2030-objectives-benchmarks.pdf)


### Demonstration of:
- (1) User-friendly data visualization design.
- (2) Understanding of clinical quality measures related to Federally Qualified Health Centers (FQHCs). FQHCs report annually to the Health Resources and Services Administration's Uniform Data System (HRSA UDS; for more info, please see: [UDS Training and Technical Assistance](https://bphc.hrsa.gov/data-reporting/uds-training-and-technical-assistance)).
- (3) Extract-transform-load (ETL) with Python to clean and transform dataset into a tidy format ready for data visualization.
- (4) Tableau for interactive data visualization:
    - Run Chart: "Go to URL" worksheet action connects the user with related resources stored elsewhere.
    - Run Chart, Stacked Bar, Numerator/Denominator/Rate Bar Charts: "Highlight" dashboard action bidirectionally synchronizes highlighting across the charts.
    - KPI cards: highly customizable design of layout using map layers.
    - View As: embedded "Overview" worksheet on tooltip hover.