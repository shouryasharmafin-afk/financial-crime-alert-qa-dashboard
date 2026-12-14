# DAX measures

These are the measures behind the Power BI dashboard (`Alert_QA_Dashboard.pbix`). The data table in the model is called `AlertData` and is loaded from `alerts_data.csv`.

## Core measures

```dax
Alerts = COUNTROWS(AlertData)

QA Sampled = CALCULATE(COUNTROWS(AlertData), AlertData[QA_Sampled] = "Y")
QA Passed  = CALCULATE(COUNTROWS(AlertData), AlertData[QA_Result] = "Pass")
QA Failed  = CALCULATE(COUNTROWS(AlertData), AlertData[QA_Result] = "Fail")

QA Pass Rate   = DIVIDE([QA Passed], [QA Sampled], 0)
QA Error Rate  = DIVIDE([QA Failed], [QA Sampled], 0)
QA Sample Rate = DIVIDE([QA Sampled], [Alerts], 0)

SLA Breaches    = SUM(AlertData[SLA_Breach])
SLA Breach Rate = DIVIDE([SLA Breaches], [Alerts], 0)

Pass Target = 0.90

Status = IF([QA Pass Rate] >= [Pass Target], "On target", "Needs coaching")

Analysts Needing Coaching =
    COUNTROWS(FILTER(VALUES(AlertData[Analyst]), [QA Pass Rate] < [Pass Target]))
```

## Documentation-error measures

Drafted in the `PowerBI_Guide` sheet of `Alert_QA_Tracker.xlsx`:

```dax
Doc Errors = CALCULATE(
    COUNTROWS(AlertData),
    AlertData[Error_Category] IN {"Missing rationale", "Incomplete documentation"}
)

Doc Error Share = DIVIDE([Doc Errors], [QA Failed], 0)
```

## Why `DIVIDE`

`DIVIDE(a, b, 0)` returns 0 instead of an error when the denominator is 0, which happens when a slicer selection leaves no sampled alerts.

## How the figures were checked

The expected values on the full data set are: 1,000 alerts, 75 SLA breaches (7.5%), 295 QA sampled, 266 passed, 29 failed (90.2% pass rate), 3 analysts below the 90% target, and 19 documentation errors (66% of fails). The Excel tracker computes the same figures with formulas, and its `PowerBI_Guide` sheet has a table for comparing them with the dashboard.
