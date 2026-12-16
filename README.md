# Raleigh Hospital Price Transparency Analysis

**Business question:** Can hospital finance teams reliably compare published prices across regional competitors, and does lower gross pricing imply lower self-pay pricing?

**Audience:** Hospital finance, revenue cycle and pricing teams; healthcare consultants and data governance teams. Patients are downstream beneficiaries, especially uninsured/self-pay patients seeking planned care.

## Dashboard

![Hospital pricing dashboard](HospitalPriceTransparencyDataProjectSneakPeek.png)

[View all six report pages (PDF)](Hospital_Price_Transparency_Sheeler_FinalPDF.pdf)

## Findings and business implications

| Evidence | Why it matters |
|---|---|
| UNC Rex had lower gross charges for 55.82% of 636 matching MS-DRGs; Duke Raleigh had lower cash prices for 94.34%. | Gross charges alone can misrepresent competitive self-pay positioning. |
| Average published cash discounts were about 73% at Duke and 40% at UNC Rex. | Revenue cycle teams should investigate differences in discount policies and service mix. |
| The largest matched gross-charge difference exceeded $432,000. | Large discrepancies warrant source, coding and billing-scope validation before any pricing decision. |
| Only 640 MS-DRGs were reported by at least three hospitals; Holly Hill lacked comparable MS-DRGs. | Reporting scope and inconsistent coding constrain meaningful market comparisons. |

**Recommended action:** Benchmark gross and cash charges separately; prioritize extreme differences and missing fields for review. Before changing prices, combine verified comparisons with internal volumes, reimbursement, costs and financial assistance policies.

## Technical approach and validation

- **ChatGPT-assisted Python/Pandas:** Standardized 718,778 pricing records from five hospitals with different file formats, preserving meaningful payer-level records.
- **SQL Server:** Normalized MS-DRG identifiers, assessed field completeness, identified shared groups and created four documented reporting views.
- **Comparison design:** Used matching MS-DRGs instead of comparing all raw records; record counts and missing price availability were assessed. Missing values were not interpreted as zero prices.
- **Power BI/DAX:** Built a six-page report covering data quality, comparative pricing and outlier exploration.

**Join validation:** A comparison should produce the intended hospital-by-MS-DRG grain. Before trusting a join, check uniqueness on each side at that grain, unmatched keys and row counts before/after matching. These are recommended verification steps; the original Python and SQL source files are not published here, so their execution cannot be independently confirmed from this repository.

## Project files

[Detailed methodology](METHODOLOGY.md) · [Full dashboard PDF](Hospital_Price_Transparency_Sheeler_FinalPDF.pdf) · [Power BI template](Hospital_Price_Transparency_Sheeler.pbit)

## Limitations

Published charges are not actual payments, patient bills or hospital margins. Matching MS-DRGs does not guarantee identical service scope or case mix. Results support investigation, not a conclusion of overpricing, noncompliance or realized savings. Full pipeline reproduction is not currently supported by the published files.

Independent portfolio project; not affiliated with the hospitals.
