# SPEC — Repo Novation Leg-Level Exposure Transition
A — Securities finance | US Treasury repo | ID 01
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
A transaction-level cleared flag hides differences between start and end leg guarantee timing. Recognize exposure only after the applicable leg-level guarantee event. Leg-aware recognition eliminates seeded premature offsets and reduces adjudicated false exposure alerts 20%.
H0: no material improvement against trade-level cleared flag at equal feasible cost/risk.
## Formulation
`E(t)=Σ_l max(V_l(t)-C_l(t),0)·1{g_l(t)=0}; l=leg, V/C=USD replacement value/collateral, g=approved guarantee effective flag. Cleared exposure reported separately; no double counting.`
## Data contract
leg_id, original counterparty, CCP acceptance, effective guarantee, collateral and rejection events; action before exposure report using received and effective clocks. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement trade-level cleared flag with feasible costs.
- REQ-03 implement event-sourced leg guarantee state machine and compare SMT verification of permissible transitions only after baseline.
- REQ-04 evaluate zero seeded premature offsets; ≥20% fewer false alerts at unchanged recall.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture end leg accepted while start leg is not; late reversal rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate zero seeded premature offsets; ≥20% fewer false alerts at unchanged recall; AC-04 complete evidence and no rights breach. Threat: novation terms differ by product; unmatched acceptance cannot imply guarantee. Hypothetical 24-month total project expenditure $110k (engineering, data, maintenance); annual incremental benefit $120k net of direct implementation/execution frictions; launch delay 4 months. Driver: 600 avoidable investigations × $200 net each/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+81.8%; at half benefit -9.1%; at zero benefit −100%; annual break-even $66.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
