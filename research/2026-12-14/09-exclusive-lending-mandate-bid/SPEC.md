# SPEC — Exclusive Securities-Lending Mandate Bid Valuation
A — Securities finance | US and European fund lending | ID 09
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
A guaranteed exclusivity payment can exceed uncertain feasible lending profit. Estimate risk-adjusted maximum bid for a defined exclusive mandate. Downside-aware bid rules reduce loss-making mandates 10% at comparable participation.
H0: no material improvement against trailing average revenue less flat buffer at equal feasible cost/risk.
## Formulation
`max_b p_win(b)·(E[R−K−b | win,b]−λES_95(b+K−R | win,b)); R/K/b=USD revenue, operating cost, guaranteed bid; p_win is bounded award probability estimated only from approved bid outcomes, not assumed known. Include no-bid with value zero; owner restrictions hard constraints; 0≤b≤risk budget. If competition is unidentified, report break-even bid bounds rather than an optimal bid.`
## Data contract
public fund reports, mandate terms, historical loan opportunity and revenue, guarantee/fees; bid clock prior to award. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement trailing average revenue less flat buffer with feasible costs.
- REQ-03 implement hierarchical cash-flow simulation and compare distributionally robust bid cap under demand and recall shocks only after baseline.
- REQ-04 evaluate ≥10% reduction in loss-making simulated awards; participation within 5pp.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture zero eligible demand; owner recall stress rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% reduction in loss-making simulated awards; participation within 5pp; AC-04 complete evidence and no rights breach. Threat: selection of won mandates and unknown competing bids. Hypothetical 24-month total project expenditure $145k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 8 months. Driver: 20 prospective mandates × $5k annual net avoided overbid. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-8.0%; at half benefit -54.0%; at zero benefit −100%; annual break-even $108.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
