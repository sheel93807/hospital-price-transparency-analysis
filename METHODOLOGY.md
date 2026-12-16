# Technical methodology and reference notes

[Return to the business case study](README.md)

These notes preserve the original project documentation. Recommendations are prospective; see the main README for the concise interpretation and verification boundaries.

## Executive summary

Hospital pricing files can support competitive benchmarking, revenue cycle strategy and reporting quality improvement, but publishing prices alone does not make them comparable. Healthcare organizations need consistent procedure identifiers, complete pricing fields and reliable comparisons before they can use public pricing data to inform business decisions.

This independent analytics project evaluates 718,778 published pricing records from five Raleigh-area hospitals. Using Python, SQL Server and Power BI, it standardizes disparate reporting formats, assesses pricing availability and compares published charges for matching inpatient procedure groups (MS-DRGs).

The analysis identifies 640 MS-DRGs reported by at least three hospitals and examines 636 matching MS-DRGs between Duke Raleigh Hospital and UNC Rex Healthcare. The results show that relative pricing depends heavily on which price field is compared: UNC Rex reported lower gross charges for 55.82% of matching procedures, while Duke Raleigh reported lower cash prices for 94.34%.

The primary deliverable is a decision-support dashboard for healthcare finance, revenue cycle, pricing strategy and data governance teams. It is not a patient cost estimator or an assessment of actual hospital revenue, profitability or quality of care.

## Business problem and objectives

Healthcare organizations seeking to benchmark prices against peers face a data comparability problem. Published files may use different structures, coding systems and pricing fields. Comparing unstandardized records can produce misleading conclusions, obscure competitive differences and create unnecessary manual review.

The project addresses four business questions:

1. **Reporting quality:** Which hospitals and pricing fields offer enough usable information for comparison?
2. **Competitive positioning:** How do published gross and cash charges differ for matching MS-DRGs?
3. **Pricing strategy:** Do differences between gross and cash prices suggest areas that warrant a review of self-pay pricing policies?
4. **Prioritization:** Which large price differences or data gaps should analysts investigate first?

## Intended audience and business value

**Primary consumers:** Hospital finance, revenue cycle management and pricing strategy teams. These teams are best positioned to use the dashboard for competitive benchmarking, self-pay pricing reviews and targeted investigation of pricing discrepancies.

**Secondary consumers:** Healthcare consulting firms, managed care and insurance teams, hospital executives, data governance and compliance teams, and healthcare researchers. They can use the results as preliminary market intelligence or to assess reporting quality.

**Ultimate beneficiaries:** Patients, particularly uninsured and self-pay patients seeking planned, non-emergency care. Patient financial advocates can use published cash-price information as a starting point for obtaining verified estimates. The dashboard itself is designed for professional analysts, not as a consumer-facing price estimator.

| Stakeholder | Business need | How the analysis can help |
|---|---|---|
| Hospital finance and FP&A | Understand relative published price positioning | Benchmark comparable MS-DRGs and identify pricing outliers for further financial review |
| Revenue cycle and pricing teams | Review self-pay pricing and chargemaster policies | Compare gross charges, cash charges and implied cash discounts; flag services for policy review |
| Healthcare consulting firms | Assess regional competitive positioning for clients | Identify pricing differences and reporting gaps for further market research |
| Hospital executives | Prioritize strategic initiatives | Direct analyst resources toward pricing exceptions and reporting quality improvements |
| Managed care and insurance teams | Prepare for payer and market discussions | Use published pricing ranges as preliminary market intelligence, subject to payer, plan and service comparability checks |
| Data governance and compliance teams | Improve the usability of published pricing files | Investigate missing fields, inconsistent codes and reporting formats |
| Healthcare researchers and policy analysts | Evaluate the practical usefulness of transparency data | Quantify reporting coverage and document barriers to reliable comparisons |
| Patient financial advocates | Help patients understand published pricing options | Identify available cash-price information for verification with providers; not an individualized estimate |

### Illustrative business use case

Suppose a financial analyst at UNC Rex Healthcare is asked to assess regional self-pay price positioning. Across 636 matching MS-DRGs, Duke Raleigh reported lower cash prices in 94.34% of comparisons. Average published cash discounts were approximately 73% at Duke Raleigh and 40% at UNC Rex, and Duke Raleigh's average published cash charge was approximately $21,372 lower.

These findings could help finance and revenue cycle leadership prioritize a review of self-pay pricing policies, investigate selected service groups and evaluate whether pricing adjustments could improve affordability while maintaining financial sustainability. Actual encounter volumes, reimbursement, costs, financial assistance policies and patient demand would be needed before estimating financial impact or recommending a specific price change.

This is a hypothetical use case, not work commissioned by either hospital or evidence that either organization implemented the recommendations.

## Dashboard preview

[Hospital Price Transparency Dashboard](HospitalPriceTransparencyDataProjectSneakPeek.png)

[View the complete dashboard PDF](Hospital_Price_Transparency_Sheeler_FinalPDF.pdf)

## Key findings and business implications

| Observed result | Business interpretation | Potential next action |
|---|---|---|
| UNC Rex had the lower gross charge for 55.82% of 636 matching MS-DRGs. | Gross-charge positioning differs across providers; neither provider is universally lower-priced. | Investigate comparable service groups where published gross charges are materially higher. |
| Duke Raleigh had the lower cash price for 94.34% of matching MS-DRGs. | Gross-charge comparisons alone can misrepresent relative published self-pay pricing. | Benchmark cash pricing separately and review the self-pay pricing methodology. |
| Average cash discounts were approximately 73% at Duke Raleigh and 40% at UNC Rex. | The relationship between gross and cash charges differs between the two hospitals. | Validate discount definitions and review whether the observed differences reflect intentional pricing policies. |
| Duke Raleigh's average published cash charge was approximately $21,372 lower. | The matched procedure set shows a substantial difference in published cash prices. | Investigate service-level variation before considering policy changes; this is not a realized patient saving. |
| The largest matched gross-charge difference exceeded $432,000. | Extreme published differences deserve targeted validation rather than automatic interpretation as overpricing. | Confirm coding, units, service scope and underlying source records with pricing owners. |
| 640 MS-DRGs were reported by at least three hospitals; Holly Hill lacked comparable MS-DRGs. | Market comparisons are constrained by available shared identifiers and reporting scope. | Define comparison eligibility and keep noncomparable records separate rather than treating them as zero. |
| Duke Raleigh contributed 57.66% of records; revenue and chargemaster codes accounted for more than 94% overall. | Raw record volume and coding mix can distort aggregate comparisons. | Segment analysis by hospital and code type, and use matched procedure groups for benchmarking. |

Some hospitals reported shared MS-DRGs without the same pricing fields, further limiting comparisons. All results describe the analyzed published files, not current market prices or actual transactions.

## Recommended business actions

1. **Establish a repeatable pricing data quality review.** Track field availability, valid identifiers, matched procedure coverage and source-file changes before benchmarking.
2. **Separate gross and cash pricing benchmarks.** Use like-for-like MS-DRG comparisons and investigate material differences with revenue cycle and finance teams.
3. **Create an exception review queue.** Prioritize missing fields and extreme price differences for source validation, including coding, units and service scope.
4. **Validate findings against internal business data before decisions.** Combine verified pricing information with actual encounter volumes, payer mix, reimbursement, service costs and financial assistance policies to assess revenue, margin and affordability implications.
5. **Monitor improvement over time.** If refreshed files are collected, track comparable coverage, pricing-field completeness, unresolved exceptions and changes in matched published prices.

These are proposed follow-up actions, not interventions implemented at the hospitals. No realized savings, revenue improvements or compliance outcomes were measured.

## Dataset and sources

- 718,778 standardized pricing records across 16 columns
- Five Raleigh-area hospitals
- 640 MS-DRGs reported by at least three hospitals: 627 reported by three and 13 reported by four
- 636 matching MS-DRGs with comparable gross and cash pricing fields between Duke Raleigh and UNC Rex

| Hospitals included |
|---|
| Duke Raleigh Hospital |
| UNC Rex Healthcare |
| WakeMed Raleigh Campus |
| WakeMed Mental Health & Well Being Hospital |
| Holly Hill Hospital |

Public machine-readable pricing files were obtained from the [Hospital Price Files Finder](https://hospitalpricingfiles.org/). Four hospitals used wide pricing formats with metadata and header differences; Holly Hill used a long payer-level format.

MS-DRGs (Medicare Severity Diagnosis Related Groups) are inpatient classification groups, not individual procedures or patient encounters.

## Analytical workflow

**Python and Pandas:** Inspected file structures, removed metadata and invalid header rows, standardized column names and procedure identifiers, converted pricing fields to numeric values, addressed missing values, preserved meaningful payer-level records and validated combined record counts.

**SQL Server:** Reviewed data completeness and code distributions, normalized MS-DRG identifiers, identified shared groups, compared matching hospital prices, calculated gross-charge differences and created reporting views.

**Power BI, Power Query and DAX:** Developed a six-page interactive report to communicate findings, support price exploration and document methodology.

### SQL reporting views

| View | Purpose |
|---|---|
| `vw_normalized_drg_prices` | Standardizes MS-DRG identifiers and prepares pricing records for comparison. |
| `vw_shared_drg_comparison` | Identifies MS-DRGs reported by at least three hospitals. |
| `vw_drg_hospital_comparison` | Supports hospital-level price exploration. |
| `vw_duke_unc_drg_comparison` | Aligns Duke Raleigh and UNC Rex gross charges, calculates absolute differences and identifies the higher published charge. |

## Report pages

| Page | Decision supported |
|---|---|
| Executive Overview | Understand dataset scope, reporting mix and comparable coverage. |
| Reporting Completeness and Data Availability | Identify gaps in gross, cash, minimum and maximum negotiated charge fields. |
| Comparable MS-DRG Pricing Analysis | Compare gross and cash pricing and average cash discounts for matched groups. |
| MS-DRG Procedure Price Explorer | Investigate reported prices by hospital and MS-DRG; identify unavailable fields. |
| MS-DRG Gross Charge Difference Analysis | Prioritize the twenty largest matched gross-charge differences for review. |
| Methodology, Definitions, and Limitations | Interpret results consistently and understand comparison constraints. |

## Report files

- [Power BI template (.pbit)](Hospital_Price_Transparency_Sheeler.pbit)
- [Full dashboard PDF](Hospital_Price_Transparency_Sheeler_FinalPDF.pdf)
- [Dashboard preview](HospitalPriceTransparencyDataProjectSneakPeek.png)

The template and PDF are available for review. The full source pipeline and original pricing files are not included in this repository, so independent end-to-end reproduction is not currently supported.

## Limitations

- Published gross charges, discounted cash prices and negotiated price ranges are different measures; none necessarily represents the amount collected or the patient's final responsibility.
- Insurance benefits, deductibles, negotiated arrangements, financial assistance, facility fees and additional services can affect actual costs.
- Matching MS-DRG identifiers improves comparability but does not establish identical clinical services, billing scope, quality, case mix or cost.
- Missing pricing fields are not zero prices. Reporting gaps alone do not establish regulatory noncompliance.
- Record counts represent published pricing records, not patient volumes or unique services. Averages across the matched groups do not establish volume-weighted financial impact.
- The project does not measure actual payments, service costs, margins, patient outcomes or the causal effect of pricing policies.

## Conclusion

The central business finding is that price transparency is a data quality and decision-support problem as much as a publication problem. Standardizing hospital pricing records makes it possible to identify meaningful benchmarking opportunities, distinguish gross and cash price positioning, and direct limited analyst time toward the most important data gaps and pricing exceptions.

The dashboard provides a structured starting point for hospital finance, revenue cycle and data governance teams to ask better questions. Actual pricing, contracting or financial decisions require additional internal data and validation.

Independent educational portfolio project; not affiliated with the hospitals analyzed.

## Verification boundaries

The original analysis scripts are not available in the published repository. Recommended future checks: confirm the intended analytical grain, test uniqueness of join keys at that grain, quantify unmatched keys and compare row counts and totals before and after joins. These are recommendations, not claims of completed tests.
