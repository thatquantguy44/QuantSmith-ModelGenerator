# SPEC — ETF Collateral Look-Through Issuer Concentration
A — Securities finance | US and European noncash collateral | ID 03
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Fund-level collateral labels may hide overlapping constituent issuer exposures. Evaluate collateral concentration subject to contractual look-through rules. Look-through bounds detect all seeded concentration breaches and cut false flags 15%.
H0: no material improvement against direct instrument issuer classification at equal feasible cost/risk.
## Formulation
`X_j=Σ_i v_i w_ij; v=USD collateral value, w=issuer weight; enforce X_j≤L_j when agreement requires; uncertain weights in bounded simplex; report worst-case X_j.`
## Data contract
fund holding vintage and disclosure time, collateral lots, issuer mapping, approved limits; decide before acceptance; stale holdings remain intervals. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement direct instrument issuer classification with feasible costs.
- REQ-03 implement sparse exposure matrix with missing-weight bounds and compare robust linear program across uncertain holdings only after baseline.
- REQ-04 evaluate 100% seeded breach recall; ≥15% fewer false positives; reconcile weights.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture two ETFs share issuer; unknown residual all in capped issuer rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate 100% seeded breach recall; ≥15% fewer false positives; reconcile weights; AC-04 complete evidence and no rights breach. Threat: fund holdings lag, derivatives and cash complicate look-through. Hypothetical 24-month total project expenditure $100k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 4 months. Driver: 500 manual cases × $180 net/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+50.0%; at half benefit -25.0%; at zero benefit −100%; annual break-even $60.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
