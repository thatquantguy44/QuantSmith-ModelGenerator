# SPEC — US Hospital Reimbursement Exposure and Credit Margins
B — Domestic/global quant | US healthcare credit/equities | ID 19
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
System-level financials hide variation in Medicare outpatient exposure across hospitals. Map reimbursement sensitivity to issuer downside and bond watchlists. Facility-weighted exposure improves next-year issuer operating margin MAE 10% versus consolidated payer mix.
H0: no material improvement against consolidated payer mix and trailing margin at equal feasible cost/risk.
## Formulation
`ΔM_i≈Σ_h w_ih s_h Δp_h; w=issuer revenue share, s=eligible outpatient reimbursement share, Δp=approved effective fractional rate change; no double counting facilities.`
## Data contract
CMS cost report publication, facility-to-issuer history, rule effective dates and releases, financials; freeze exposure prior to rule announcement. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement consolidated payer mix and trailing margin with feasible costs.
- REQ-03 implement facility exposure panel and scenario regression and compare hierarchical measurement-error panel with ownership changes only after baseline.
- REQ-04 evaluate ≥10% margin MAE improvement; ≥98% mapping precision.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture facility sold before effective date; duplicate hospital rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% margin MAE improvement; ≥98% mapping precision; AC-04 complete evidence and no rights breach. Threat: CMS annual reports lag, payment mix and case severity; actual rule tables unverified. Hypothetical 24-month total project expenditure $130k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 6 months. Driver: 600 research reviews × $150 annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+3.8%; at half benefit -48.1%; at zero benefit −100%; annual break-even $86.7k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
