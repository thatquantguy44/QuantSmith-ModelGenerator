# README — Korea contract-asset conversion and cash realization
B — Domestic/global quant | Korean industrial equities | 12 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: B — Domestic/global quant; Korean industrial equities; score 95/100.

Problem/decision: Revenue recognized ahead of unconditional billing can create contract assets; reported backlog or revenue alone may miss cash realization risk.

Hypothesis/go threshold: 10% lower next-four-quarter cash conversion MAE; 98% evidence precision. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: CA_t=CA_{t−1}+U_t−B_t−I_t+u_t; CA contract assets, U unbilled earned revenue, B transfers to receivables, I impairment, u other changes; cash target separate; B≥0 when observable.

Baseline: Lagged revenue and receivables growth. Candidate: Evidence-backed contract-asset bridge and panel model. Advanced: Competing conversion/impairment hazards with partial identification.

Input contract: corp_code, disclosure_receipt, contract_asset, transfers, impairment, cashflow, consolidated_scope. Timing: After original DART disclosure; use original receipt, not regenerated bulk snapshot. Leakage/survivorship risks: Revisions; confusing billing with cash; survivorship of contractors; KRW units.

1. Public first: OpenDART original XML and financial statements; detailed rollforwards may be unavailable. Verified source pages (not datasets downloaded):
- https://engopendart.fss.or.kr/intro/main.do
2. Licensed: licensed equity returns and historical issuer master. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned analyst labeled footnotes. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $120k (development/data/maintenance), annual net benefit $110k after direct execution friction, launch delay 5 months, driver $220m monitored exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=45.1%; at 50% benefit -27.4%; zero benefit −100%; annual break-even $75.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; public extraction prototype feasible. Publication contribution: Revenue recognition versus cash realization in project industries. Novelty screen: Unlike German backlog conversion: earned but not unconditionally billable revenue.

