# PLAN — Canadian Lumber Producer Price Pass-Through to US Builders
B — Domestic/global quant | Canada/US equities and lumber | ID 20
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed canada_lumber_builder_margin features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: StatCan monthly IPPI vintages, US builder filings/contract inputs, FX and lumber quotes; decision after release and before earnings.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline spot lumber price change and prior margin; candidate distributed lag with firm exposure; advanced partial identification of contract pass-through and regime change. Compare same decision universe, costs and constraints. ΔGM_i=α_i+Σ_l β_l e_i Δlog(P_{t-l}·FX_{t-l})+γX; P=CAD index proxy, FX=USD/CAD, e=predetermined input exposure; fixed index units, β calibrated; no presumed hedge access.
## Controls
Stress index broad product mix, tariffs and contract timing confound causality. Fixture: index base change and CAD conversion orientation. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium/high monitoring.
