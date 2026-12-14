# SPEC — Index Dispersion Hedge under Correlation-Skew Asymmetry
B — Domestic/global quant | US equity index options | ID 16
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
ATM implied correlation can understate asymmetric downside co-movement and dispersion hedge risk. Choose bounded dispersion hedge given correlation-skew and executable option costs. Skew-aware hedge reduces heldout downside hedge ES 10% at equal carry budget.
H0: no material improvement against ATM correlation hedge with constant weights at equal feasible cost/risk.
## Formulation
`ρ=(σ_I²−Σw_i²σ_i²)/(2Σ_{i<j}w_iw_jσ_iσ_j); implied vols annualized, weights fixed as-of; enforce feasible covariance PSD, vega and gamma limits; compare strike slices consistently.`
## Data contract
index and constituent option bid/ask, weights, realized returns, strike/tenor, corporate actions; synchronized quotes before hedge. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement ATM correlation hedge with constant weights with feasible costs.
- REQ-03 implement skew-slice correlation stress and constrained hedge and compare PSD scenario covariance and robust vega allocation only after baseline.
- REQ-04 evaluate ≥10% lower 95% ES with carry within 5%; no arbitrage violations.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture non-PSD correlation and missing component quote rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% lower 95% ES with carry within 5%; no arbitrage violations; AC-04 complete evidence and no rights breach. Threat: index and component skew mismatch, quote depth, historical membership. Hypothetical 24-month total project expenditure $165k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 8 months. Driver: $30m hypothetical risk capital × 30 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-27.3%; at half benefit -63.6%; at zero benefit −100%; annual break-even $123.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
