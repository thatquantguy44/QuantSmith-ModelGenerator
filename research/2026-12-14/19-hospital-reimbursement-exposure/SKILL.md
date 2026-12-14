---
name: hospital-reimbursement-exposure
description: "Research procedure for US Hospital Reimbursement Exposure and Credit Margins"
---
# SKILL — US Hospital Reimbursement Exposure and Credit Margins
B — Domestic/global quant | US healthcare credit/equities | ID 19
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Map reimbursement sensitivity to issuer downside and bond watchlists.
1. Confirm hypothesis and authorized clock/fields: CMS cost report publication, facility-to-issuer history, rule effective dates and releases, financials; freeze exposure prior to rule announcement..
2. Register sources and units; build fixture facility sold before effective date; duplicate hospital.
3. Calculate ΔM_i≈Σ_h w_ih s_h Δp_h; w=issuer revenue share, s=eligible outpatient reimbursement share, Δp=approved effective fractional rate change; no double counting facilities.
4. Reproduce consolidated payer mix and trailing margin; implement facility exposure panel and scenario regression; ablate hierarchical measurement-error panel with ownership changes.
5. Evaluate ≥10% margin MAE improvement; ≥98% mapping precision; stress CMS annual reports lag, payment mix and case severity; actual rule tables unverified; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
