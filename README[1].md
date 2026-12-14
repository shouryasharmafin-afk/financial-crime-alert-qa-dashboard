# Financial Crime Alert QA Dashboard

An Excel tracker and Power BI dashboard that show how a financial crime operations team could monitor **alert review quality (QA)** and **SLA performance** across AML transaction monitoring, sanctions screening, PEP screening and adverse media alerts.

> **All data is synthetic.** It was randomly generated for this portfolio project. It is not real bank, customer or employee data, and no employer is named. Patterns in the data come from the data generator, so they are not real-world findings. The project shows the method, not the conclusions.

**Author:** Shourya Sharma (B.Com Banking and Finance)
**Tools:** Excel (formulas, data checks), Power BI (DAX measures, slicers)

---

## The scenario

1,000 alerts reviewed between 1 Jul and 30 Sep 2026 by 8 analysts across 4 alert types. A sample of alerts (295) goes through QA and is marked Pass or Fail. Every fail gets an error category. An alert breaches SLA when it takes more than 5 days to close.

## Headline findings

| # | Finding |
|---|---------|
| 1 | **75 of 1,000 alerts (7.5%) breached SLA.** |
| 2 | **High-risk alerts breached SLA 30.5% of the time** (43 of 141), against 6.3% for Medium and 1.7% for Low. High risk is 14% of volume but 57% of all breaches. |
| 3 | **QA pass rate is 90.2%** (266 of 295 sampled alerts), just above the 90% target. |
| 4 | **3 of 8 analysts are below the QA target**: Analyst E (75.6%), Analyst C (87.8%) and Analyst G (87.1%). |
| 5 | **66% of QA fails are documentation errors** (19 of 29): missing rationale and incomplete documentation. |
| 6 | **QA pass rate improved each month:** 82.8% in July, 92.9% in August, 94.2% in September. |

### What I would recommend

1. **Review the flat 5-day SLA.** One SLA applies to every risk rating, so the slower High-risk alerts breach most. Consider a risk-tiered SLA or a priority queue so High-risk alerts are worked first.
2. **Add a rationale template or checklist to the review step**, since most QA fails are documentation errors.
3. **Coach the analysts below target and re-sample their work next month.** Treat the gaps as indicators, not proof: each analyst has only about 31 to 43 sampled alerts.

## What is in this repository

| File | What it is |
|------|-----------|
| `alerts_data.csv` | The raw synthetic data: 1,000 alerts, 11 columns |
| `Alert_QA_Tracker.xlsx` | Excel workbook: formula-driven QA and SLA summaries, error analysis, data checks, findings |
| `Alert_QA_Dashboard.pbix` | Power BI report (one page: 5 KPI cards, 4 charts, a status table, 4 slicers) |
| `Alert_QA_Dashboard.pdf` | A PDF export of the Power BI page, for a quick look without Power BI |
| `docs/dax_measures.md` | The DAX measures used in the dashboard |

## The Excel tracker

Sheets, in order: `README`, `Assumptions`, `Alerts`, `Data_Checks`, `QA_Summary`, `Error_Analysis`, `Dashboard`, `Findings`, `PowerBI_Guide`.

- **Assumptions** holds the two inputs the rest of the workbook reads: the QA pass-rate target (90%) and the SLA in days (5). Change them and every summary updates.
- **Alerts** holds the data plus a check column that recomputes the SLA flag and compares it with the flag in the source file.
- **Data_Checks** runs 11 checks before anything is reported (row count, duplicate IDs, blanks, QA logic, SLA flag, and totals that must add up). All 11 pass.
- **QA_Summary** and **Error_Analysis** break results down by risk rating, analyst, alert type, month and error category. Every figure is a formula, not a typed number.
- **Findings** writes the headline sentences from the formulas, so they stay in sync with the data.

## The Power BI dashboard

Open `Alert_QA_Dashboard.pbix` in Power BI Desktop. If Power BI cannot find the data, go to **Transform data > Source** and point it at `alerts_data.csv`.

- **Cards:** alerts reviewed, SLA breaches, SLA breach rate, QA pass rate, analysts needing coaching
- **Charts:** SLA breach rate by risk rating, QA pass rate by analyst, QA fails by error category, QA pass rate by month
- **Table:** analyst, alerts, QA pass rate and a status ("On target" or "Needs coaching")
- **Slicers:** month, alert type, risk rating, analyst

See [`docs/dax_measures.md`](docs/dax_measures.md) for the measures.

## Data dictionary (`alerts_data.csv`)

| Column | Meaning |
|--------|---------|
| `Alert_ID` | Unique ID, `AL-0001` to `AL-1000` |
| `Review_Date` | Date the alert was reviewed (1 Jul to 30 Sep 2026) |
| `Month` | `YYYY-MM`, kept as text |
| `Analyst` | Analyst A to Analyst H |
| `Alert_Type` | Transaction Monitoring, PEP Screening, Sanctions Screening or Adverse Media |
| `Risk_Rating` | High, Medium or Low |
| `Days_To_Close` | Days taken to close the alert (1 to 8) |
| `SLA_Breach` | 1 if `Days_To_Close` is more than 5, otherwise 0 |
| `QA_Sampled` | Y if the alert was picked for QA, otherwise N |
| `QA_Result` | Pass or Fail for sampled alerts, `Not Sampled` otherwise |
| `Error_Category` | Only filled for QA fails: Missing rationale, Incomplete documentation, Incorrect disposition or Procedure not followed |

QA pass rate = Pass / (Pass + Fail), using sampled alerts only.

## Assumptions and limits

- The 5-day SLA is **inferred from the data** (every alert closed in more than 5 days is flagged as a breach, whatever its risk rating). In a real team it should be confirmed with the process owner.
- The 90% QA target is an assumption for this exercise.
- QA samples per analyst are small (about 31 to 43 alerts each), so analyst differences are indicators, not proof.
- The data is synthetic, so the findings show how the analysis works rather than how any real team performs.
