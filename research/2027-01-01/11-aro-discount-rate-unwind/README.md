# README — Asset retirement obligation discount-rate unwind
B — Domestic/global quant | US energy and industrial credit | 11 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: B — Domestic/global quant; US energy and industrial credit; score 97/100.

Problem/decision: Reported decommissioning liability changes mix accretion, revisions and cash settlement; extract genuine future cash burden for credit analysis.

Hypothesis/go threshold: 10% lower next-year cash settlement MAE; ≥98% audited extraction precision, ≥60% issuer coverage. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: A_t=A_{t−1}+Acc_t+New_t+Rev_t−Cash_t+u_t; A liability, Acc accretion, New new obligations, Rev estimate revisions, Cash settlements, u unexplained residual. Forecast cash with nonnegative hazard weights; liability is not undiscounted cash.

Baseline: Lagged total ARO and capital expenditure. Candidate: Accession-aware liability bridge and panel regression. Advanced: Interval cashflow model with vintage discount and timing uncertainty.

Input contract: CIK, accession, ARO rollforward items, forecast horizon, cash settlement, filing_acceptance. Timing: At filing dissemination; original filings not restated retrospectively; targets from future filings. Leakage/survivorship risks: Mergers, disposals, classification changes and missing closed issuers; accretion not cash.

1. Public first: SEC EDGAR disclosures and XBRL; footnotes needed. Verified source pages (not datasets downloaded):
- https://www.sec.gov/search-filings/edgar-application-programming-interfaces
2. Licensed: licensed historical bond spreads and issuer mapping. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned analyst adjudication, optional portfolio limits. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $115k (development/data/maintenance), annual net benefit $125k after direct execution friction, launch delay 4 months, driver $250m monitored credit exposure × 5 bp assumed annual decision value. ROI=(B*(24-d)/12-C)/C=81.2%; at 50% benefit -9.4%; zero benefit −100%; annual break-even $69.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; public disclosure prototype high feasibility. Publication contribution: Environmental liability cash-flow transmission to credit. Novelty screen: Distinct from IAS29, supplier finance and lease escalation: discounted decommissioning obligations.

