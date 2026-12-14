# SPEC — Sponsored Repo Contingent Guaranty Cost Allocation
A — Securities finance | US centrally cleared Treasury repo | ID 10
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Sponsor obligations can generate contingent costs absent from ordinary client financing fees. Estimate attributable contingent guarantee cost for pricing, not legal exposure recognition. Scenario-based charge reduces stress-cost forecast error 10% relative to flat notional surcharge.
H0: no material improvement against flat basis-point surcharge at equal feasible cost/risk.
## Formulation
`K_i=E[L(S)−L(S\i)]+λ[ES(L(S))−ES(L(S\i))]; S=portfolio, L=USD contractual sponsor loss; charge attribution separately reconcile total, only approved scope.`
## Data contract
sponsor agreement, member rules, positions, stress loss and approved resource costs; decision before pricing from then-current terms. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement flat basis-point surcharge with feasible costs.
- REQ-03 implement marginal scenario expected loss and compare cooperative-game allocation of nonlinear contingent liquidity cost only after baseline.
- REQ-04 evaluate ≥10% lower heldout stress cost MAE; reconciled portfolio charge within 1%.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture two offsetting trades and guarantee termination rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% lower heldout stress cost MAE; reconciled portfolio charge within 1%; AC-04 complete evidence and no rights breach. Threat: rare stress and rule interpretation; no assumed guarantee scope. Hypothetical 24-month total project expenditure $160k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 8 months. Driver: $500m average eligible client financing × 2 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-16.7%; at half benefit -58.3%; at zero benefit −100%; annual break-even $120.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
