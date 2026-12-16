# Raleigh Hospital Pricing | Competitive Benchmarking & Data Quality

**Tech stack:** Python/Pandas · SQL Server · Power BI/DAX (documented workflow)

Hospital finance and revenue cycle teams need comparable pricing data before benchmarking competitors. This project examines 718,778 published pricing records across five Raleigh-area hospitals, focusing on reporting completeness and shared inpatient classification codes (MS-DRGs). **The executive dashboard identifies 640 MS-DRGs shared by at least three hospitals, while more than 94% of raw records use revenue or chargemaster codes.**

**Audience:** Hospital finance, revenue cycle and pricing teams; healthcare consultants and data governance teams. Patients are downstream beneficiaries, especially uninsured/self-pay patients seeking planned care.

## Dashboard

![Hospital pricing dashboard](HospitalPriceTransparencyDataProjectSneakPeek.png)

[View all six report pages (PDF)](Hospital_Price_Transparency_Sheeler_FinalPDF.pdf)

## Findings and business implications

| Evidence | Why it matters |
|---|---|
| 640 MS-DRGs were shared by at least three hospitals. | Shared inpatient classification codes provide a starting point for comparable pricing analysis. |
| Duke Raleigh contributed 57.66% of all records. | Raw record counts are uneven across providers; pooled averages may be misleading. |
| Revenue and chargemaster codes account for more than 94% of published records. | Code type and reporting scope matter when defining comparable groups. |
| Holly Hill contributed 155 records (0.02% of the dataset). | Differences in reporting coverage limit cross-hospital comparisons. |

**Recommended action:** Establish a repeatable completeness review and restrict benchmarking to comparable code groups. Review gross and cash charges separately; before changing prices, incorporate internal volumes, reimbursement, costs and financial assistance policies.

## Technical approach and validation

- **ChatGPT-assisted Python/Pandas:** Documented workflow: standardized hospital files into a combined pricing dataset.
- **SQL Server:** Documented workflow: normalized MS-DRG identifiers and assessed completeness and shared groups.
- **Comparison design:** Used matching MS-DRGs instead of comparing all raw records; the published overview shows record counts by hospital and code type. Missing prices should not be treated as zero.
- **Power BI/DAX:** Built a six-page report covering data quality, comparative pricing and outlier exploration.

**Join validation:** A comparison should produce the intended hospital-by-MS-DRG grain. Before trusting a join, check uniqueness on each side at that grain, unmatched keys and row counts before/after matching. These are recommended verification steps; the original Python and SQL source files are not published here, so their execution cannot be independently confirmed from this repository.

## Project files

[Published pricing file source](https://hospitalpricingfiles.org/) · [Detailed methodology and documented price comparisons](METHODOLOGY.md) · [Full dashboard PDF](Hospital_Price_Transparency_Sheeler_FinalPDF.pdf) · [Power BI template](Hospital_Price_Transparency_Sheeler.pbit)

## Limitations

Published charges are not actual payments, patient bills or hospital margins. Matching MS-DRGs does not guarantee identical service scope or case mix. Results support investigation, not a conclusion of overpricing, noncompliance or realized savings. Full pipeline reproduction is not currently supported by the published files.

Independent portfolio project; not affiliated with the hospitals.
