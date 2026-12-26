# Management review and workbook guide

## Purpose and scope

The example represents a fictional financial services processing unit. The reporting design connects service volume and quality indicators with management-accounting performance. Allocated service revenue is an illustrative internal income allocation; operating contribution is allocated service revenue less controllable expense. It is **not** statutory bank income, interest margin, EBITDA or net profit. All inputs are synthetic and use euros.

## KPI definitions

| KPI | Calculation | Interpretation |
| --- | --- | --- |
| Allocated service revenue | Sum of monthly allocated revenue | Higher is better, subject to quality and risk |
| Controllable operating expense | Sum of monthly controllable expenses | Lower is better, subject to service requirements |
| Operating contribution | Revenue − expense | Higher is better |
| SLA compliance | Cases meeting SLA ÷ completed cases | Higher is better |
| First-pass quality | Cases processed correctly first time ÷ completed cases | Higher is better |
| Cost per case | Controllable operating expense ÷ completed cases | Lower is better |
| Contribution margin | Operating contribution ÷ allocated service revenue | Higher is better |

Annual rates and cost per case use total numerators and denominators rather than simple averages of monthly percentages. Percentage-rate variances appear in percentage points; financial variances are in euros, and cost-per-case variance in euros per completed case. Favorable variance is positive: actual minus plan for higher-is-better metrics, plan minus actual for lower-is-better metrics. A zero denominator results in a not-applicable calculation rather than a misleading zero rate. Missing or invalid inputs are flagged; review data coverage before interpreting model outputs.

## Illustrative management review

The synthetic 2026 contribution gap is €75,890: €51,345 due to revenue below plan and €24,545 due to expenses above plan. SLA performance finishes the year above target, but the full-year SLA and quality ratios remain below target; the cost per case also exceeds target. These are sample signals to investigate—not documented causes or realized improvements.

| Priority | Investigation or action | Suggested owner | Monitoring |
| --- | --- | --- | --- |
| Revenue allocation | Review actual demand, mix and allocation rules versus assumptions | Finance / business lead | Monthly volume and revenue |
| Cost efficiency | Examine overtime, rework, staffing and process bottlenecks before selecting interventions | Operations manager | Cost per case, quality, SLA |
| Service quality | Segment defects and SLA misses by process and test corrective actions | Quality / process owner | First-pass quality, SLA |
| Forecast discipline | Refresh drivers from validated actuals and track forecast-to-actual differences | FP&A / operations analyst | Monthly forecast review |

## Forecast logic

For each forecast month:

- Completed cases = previous month's cases × (1 + volume growth rate), rounded to a whole case.
- Allocated revenue = forecast cases × allocated revenue per case.
- Variable expense = forecast cases × variable expense per case.
- Total controllable expense = variable expense + fixed expense.
- Operating contribution = allocated revenue − total controllable expense.
- Contribution margin = contribution ÷ allocated revenue.
- Cost per case = expense ÷ completed cases.

The January forecast starts from the December historical case volume; each later month depends on the preceding projected volume. The baseline uses editable operating assumptions rather than a statistical model. A higher volume-growth assumption affects subsequent months; a higher variable expense per case increases expenses and reduces contribution, all else equal.

## Workbook walkthrough

### Business Performance Dashboard
- **Actuals:** edit the highlighted monthly inputs (C7:N13) and KPI targets (C18:C20).
- **Performance:** review actual versus plan results, KPI values and favorable variances.
- **Dashboard:** review annual KPI status and its two native Excel charts.

### Operating Forecast
- **Actuals:** historical July–December input amounts and volumes, matching the original dashboard snapshot.
- **Assumptions:** edit January–June monthly drivers (I7:N10).
- **Forecast:** review formula-driven monthly projections.
- **Dashboard:** review actual-versus-estimate trends; A = actual, E = estimate.

Both workbooks use fixed example reporting periods and are independent. If the historical inputs change, synchronize the overlapping months manually. Keep a clean copy before testing scenarios.

## Scenario exercise

1. Open a copy of the forecast and record the baseline six-month contribution.
2. Increase January volume growth from 1.5% to 5%, leaving other assumptions unchanged. Observe how forecast volumes and the subsequent months change; historical results should remain unchanged.
3. Restore the original assumption. Increase one month's variable expense per case and examine the margin and contribution effect.
4. Clear a required growth input to observe the coverage warning, then re-enter the original value.
5. Record a management recommendation based on the trade-off between demand, capacity, service quality and cost.

## Review and validation checklist

- Check that all required historical periods and assumptions are valid.
- Reconcile overlapping historical input data across the two files.
- Confirm that annual totals equal monthly sums and rates use weighted calculations.
- Check directionality of expense and revenue variances.
- Verify that assumption changes flow through calculations and charts.
- Avoid treating estimated results as actuals.

The workbooks were generated as native .xlsx files, recalculation-tested with the initial and changed assumptions, reopened, checked for saved formula errors and inspected for chart structure. A separate desktop Microsoft Excel session was not available for testing; use Excel to confirm behavior in your own environment.
