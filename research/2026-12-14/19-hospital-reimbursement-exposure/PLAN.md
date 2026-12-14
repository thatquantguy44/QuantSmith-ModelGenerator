# PLAN — US Hospital Reimbursement Exposure and Credit Margins
B — Domestic/global quant | US healthcare credit/equities | ID 19
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed hospital_reimbursement_exposure features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: CMS cost report publication, facility-to-issuer history, rule effective dates and releases, financials; freeze exposure prior to rule announcement.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline consolidated payer mix and trailing margin; candidate facility exposure panel and scenario regression; advanced hierarchical measurement-error panel with ownership changes. Compare same decision universe, costs and constraints. ΔM_i≈Σ_h w_ih s_h Δp_h; w=issuer revenue share, s=eligible outpatient reimbursement share, Δp=approved effective fractional rate change; no double counting facilities.
## Controls
Stress CMS annual reports lag, payment mix and case severity; actual rule tables unverified. Fixture: facility sold before effective date; duplicate hospital. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium-high/high for public prototype.
