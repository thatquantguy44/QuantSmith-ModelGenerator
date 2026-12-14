# SPEC — Indonesia Nickel Intermediate-to-Class-1 Conversion Bottleneck
B — Domestic/global quant | Indonesia/global metals | ID 12
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Total nickel tonnage masks product-grade conversion constraints and deliverable supply. Estimate grade-specific scarcity and producer margin sensitivity. Conversion-capacity-adjusted supply improves quarterly nickel spread or margin MAE 10%.
H0: no material improvement against total mined nickel growth at equal feasible cost/risk.
## Formulation
`Q1≤min(K,ηQ_int); Q1=class-1 equivalent tonnes, K=qualified conversion capacity tonnes, η=recovery; mass balance by product; spread forecast conditional on Q1.`
## Data contract
annual USGS production vintage, project start/ramp announcements, grade inventory, spreads; after actual release only. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement total mined nickel growth with feasible costs.
- REQ-03 implement physical flow balance with constrained conversion and compare network flow with uncertain ramp and substitution elasticity only after baseline.
- REQ-04 evaluate ≥10% lower holdout spread or margin MAE; mass-balance error≤1%.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture zero conversion capacity despite abundant ore rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% lower holdout spread or margin MAE; mass-balance error≤1%; AC-04 complete evidence and no rights breach. Threat: grade definitions and capacity ramp actuals unavailable; no immediate supply assumption. Hypothetical 24-month total project expenditure $150k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 7 months. Driver: $40m eligible scenario exposure × 25 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-5.6%; at half benefit -52.8%; at zero benefit −100%; annual break-even $105.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
