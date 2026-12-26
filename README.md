# Business Performance & KPI Dashboard

**Portfolio project | Management reporting · Financial analysis · Operational performance · Forecasting**

This project demonstrates how a retail financial services operations team could monitor business performance, identify gaps against plan, and translate operational drivers into a forward-looking financial forecast. It is designed for managers and business analysts who work in Excel rather than code.

All figures are **synthetic, illustrative management-reporting data**. This is a self-directed portfolio exercise, not a report about a real bank, employer, client or realized result.

## Download the Excel workbooks

| Workbook | What it demonstrates | Download |
| --- | --- | --- |
| Business Performance Dashboard | Monthly and full-year actual versus plan reporting, service-level KPIs, variance calculations, editable targets and two charts | [Business_Performance_Dashboard.xlsx](workbooks/Business_Performance_Dashboard.xlsx?raw=true) |
| Operating Forecast | Six months of historical actuals, six months of driver-based projections, adjustable monthly assumptions, linked calculations and two charts | [Operating_Forecast.xlsx](workbooks/Operating_Forecast.xlsx?raw=true) |

Download either workbook and open it in desktop Microsoft Excel. The calculations and charts are embedded in the files; no macros, software installation beyond Excel, or external data connections are required. If Excel opens a downloaded file in Protected View, enable editing only if you trust the source.

## 1. Business performance dashboard

![Excel executive dashboard with annual actual-versus-plan summary, operating contribution trend, and SLA trend](previews/business-performance-dashboard.png)

**Reporting period:** January–December 2026.

| Metric | Actual | Plan / target | Interpretation |
| --- | ---: | ---: | --- |
| Allocated service revenue | €2,708,115 | €2,759,460 | €51,345 below plan |
| Controllable operating expense | €1,977,421 | €1,952,876 | €24,545 above plan |
| Operating contribution | €730,694 | €806,584 | €75,890 unfavorable (9.4% below plan) |
| SLA compliance | 94.0% | 95.0% | −1.0 percentage points |
| First-pass quality | 91.3% | 93.0% | −1.7 percentage points |
| Cost per completed case | €16.18 | €14.60 | €1.58 above target |

In this fictional example, the operating contribution shortfall is explained by both revenue below plan and expenses above plan. The SLA trend improves during the year and reaches the target in October, but annual performance remains below target. The management priority is to investigate demand mix, rework and cost productivity before committing to corrective actions.

**Workbook tabs:** Dashboard (summary and charts), Performance (monthly calculations and full-year results), Actuals (editable historical inputs, plan and target values).

## 2. Driver-based operating forecast

![Excel forecast dashboard with projected monthly revenue, expense and contribution and two trend charts](previews/operating-forecast-dashboard.png)

**Historical period:** July–December 2026. **Forecast period:** January–June 2027.

| Forecast KPI | January–June 2027 baseline estimate |
| --- | ---: |
| Completed cases | 70,538 |
| Allocated service revenue | €1,587,269 |
| Controllable operating expense | €1,029,758 |
| Operating contribution | €557,511 |
| Contribution margin | 35.1% |
| Cost per completed case | €14.60 |

The model estimates monthly performance from case-volume growth, allocated revenue per completed case, variable expense per case, and fixed expense. Change the highlighted assumptions to explore alternate operating scenarios. The forecast values and charts recalculate from the inputs.

**Workbook tabs:** Dashboard (forecast summary and trends), Assumptions (editable drivers), Forecast (monthly calculations), Actuals (historical input data).

## How to explore

1. Download the dashboard and review KPI status and the monthly charts.
2. On the dashboard's **Actuals** sheet, change a monthly input or target in the highlighted input cells. Review the change in **Performance** and **Dashboard**.
3. Download the forecast and review the base assumptions on **Assumptions**.
4. Change one month’s volume growth or unit cost assumption, then review the effect on projected revenue, expense and contribution.
5. Check the data coverage indicators before interpreting the results. An incomplete input is not the same as zero.

The workbooks are independent snapshots; the original six-month historical data reconciles across files. If you update one file's July–December historical data, update the corresponding inputs in the other manually. Forecasts are illustrative estimates, not predictions or guarantees.

## Supporting documentation

- [Management review and workbook guide](docs/management-review.md) — formulas, variance logic, illustrative recommendations, and review checklist.

## Skills demonstrated

Management reporting · Excel formulas and charts · KPI design · Budget-versus-actual analysis · Financial planning and analysis · Driver-based forecasting · Operational performance analysis · Data quality controls · Business decision support

**Portfolio context:** [Project Management Toolkit](https://github.com/MashaJunuz/project-management-toolkit) · [Banking Operations & Process Improvement](https://github.com/MashaJunuz/banking-operations-improvement) · [Digital Banking Transformation](https://github.com/MashaJunuz/digital-banking-transformation)
