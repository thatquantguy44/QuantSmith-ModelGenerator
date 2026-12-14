# SPEC — Custody Account Inventory Fragmentation Shadow Price
A — Securities finance | US and EU custody | ID 02
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Aggregate inventory may be in the wrong settlement account despite sufficient total stock. Decide whether to preposition holdings across authorized same-market accounts. Account-aware allocation cuts transfer and missed-delivery costs 10% against aggregate availability.
H0: no material improvement against aggregate security FIFO with reactive transfer at equal feasible cost/risk.
## Formulation
`min Σ_ab k_ab x_ab + Σ_b p_b u_b; x=shares moved, u=unmet shares, k/p=USD per share; balances plus inflows−outflows≥0, transfers only approved and settled by cutoff.`
## Data contract
account/security balance, permitted transfer path, cutoff, settlement confirmation and obligation; as-of before daily transfer window. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement aggregate security FIFO with reactive transfer with feasible costs.
- REQ-03 implement time-expanded min-cost flow and compare robust multi-period flow with uncertain settlement duration only after baseline.
- REQ-04 evaluate ≥10% net cost reduction; no unauthorized transfers or new misses.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture same CUSIP in segregated account; late transfer rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% net cost reduction; no unauthorized transfers or new misses; AC-04 complete evidence and no rights breach. Threat: account segregation and collateral rights cannot be inferred. Hypothetical 24-month total project expenditure $125k (engineering, data, maintenance); annual incremental benefit $120k net of direct implementation/execution frictions; launch delay 5 months. Driver: $600m eligible annual transfer notional × 2 bp avoidable cost. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+52.0%; at half benefit -24.0%; at zero benefit −100%; annual break-even $78.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
