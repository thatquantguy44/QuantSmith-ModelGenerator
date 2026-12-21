# 12 — Australian Building Approval-to-Commencement Conversion and Supplier Demand

**B — Domestic/global quant | Australian equities and macro | Priority 96/100 | Proposal only**

1. Source: - [Public foundation](https://www.abs.gov.au/statistics/industry/building-and-construction/building-approvals-australia) — Historical approval releases; future release dates and revisions must be captured.
   - [Public foundation](https://www.abs.gov.au/statistics/industry/building-and-construction/building-activity-australia) — Quarterly activity; September 2026 release scheduled Jan 13 2027; no future results used.
   - [Public foundation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Public submission and XBRL APIs; custom disclosures need evidence extraction.
2. Freeze decision snapshot: Monthly approvals and quarterly building activity only at first release; Sep-quarter activity scheduled Jan 13 2027 excluded. Validate region, building_type, approval_count, commencements, completion_count, release_version, issuer geography.
3. Register H1 Cohort conversion model reduces next-two-quarter starts RMSE by 10% versus lagged approvals regression. before holdout.
4. Baseline Lagged approvals and prior starts; then Constrained distributed-lag cohort model; challenger Hierarchical state space with cohort attrition and vintage error only on development set.
5. Evaluate RMSE, MAE, cohort mass conservation, run Revised approvals, inconsistent units, incomplete quarter, seasonal change, compare same rights/feasibility and costs.
6. Report confidence intervals, failures, Illustrative only: 24-month all-in research/engineering/data/maintenance cost $110k; launch month 5; annual net operating benefit $100k, assumption $500m hypothetical sector exposure × 2 bp annual net decision benefit. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +43.9%; 50% realization -28.0%; zero benefit −100%; break-even annual benefit $69.5k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
7. Reviewer approves further research or archives negative result. No automatic execution. BLOCKED for empirical validation: Issuer segments, market returns and construction materials exposure; Approved sector coverage and decision usage. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.
