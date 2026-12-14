# SPEC — Canadian Lumber Producer Price Pass-Through to US Builders
B — Domestic/global quant | Canada/US equities and lumber | ID 20
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Producer prices, US construction demand and builders' actual contracted input costs can diverge. Estimate lagged input price pass-through and hedge budget for builders. Lagged price and exposure model improves quarterly gross margin MAE 10% over spot lumber-only benchmark.
H0: no material improvement against spot lumber price change and prior margin at equal feasible cost/risk.
## Formulation
`ΔGM_i=α_i+Σ_l β_l e_i Δlog(P_{t-l}·FX_{t-l})+γX; P=CAD index proxy, FX=USD/CAD, e=predetermined input exposure; fixed index units, β calibrated; no presumed hedge access.`
## Data contract
StatCan monthly IPPI vintages, US builder filings/contract inputs, FX and lumber quotes; decision after release and before earnings. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement spot lumber price change and prior margin with feasible costs.
- REQ-03 implement distributed lag with firm exposure and compare partial identification of contract pass-through and regime change only after baseline.
- REQ-04 evaluate ≥10% margin MAE improvement with holdout issuer coverage≥70%.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture index base change and CAD conversion orientation rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% margin MAE improvement with holdout issuer coverage≥70%; AC-04 complete evidence and no rights breach. Threat: index broad product mix, tariffs and contract timing confound causality. Hypothetical 24-month total project expenditure $120k (engineering, data, maintenance); annual incremental benefit $60k net of direct implementation/execution frictions; launch delay 6 months. Driver: $40m scenario exposure × 15 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-25.0%; at half benefit -62.5%; at zero benefit −100%; annual break-even $80.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
