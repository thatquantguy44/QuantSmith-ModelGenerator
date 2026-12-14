# SPEC — Fixed-Term Securities Loan Break-Fee Pricing
A — Securities finance | US and UK equity lending | ID 06
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Negotiated break fees may misprice borrower early return rights on fixed-term loans. Quote term fee and authorized break premium versus open lending. Option-adjusted break prices reduce holdout realized contribution forecast MAE 10%.
H0: no material improvement against fixed-term premium using historical mean life at equal feasible cost/risk.
## Formulation
`V=E[∫_0^τ qf(t)dt + K(τ)1{τ<T}−C(τ)]; q=shares or dollar notional consistent with f, τ=return time, K=USD break fee, C=cost; τ limited by contract and T.`
## Data contract
signed term, break schedule, quote date, fee and return completion histories; estimate only from contracts available at quote. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement fixed-term premium using historical mean life with feasible costs.
- REQ-03 implement competing-risk survival with contract payoff and compare joint fee and termination hazard with real-option valuation only after baseline.
- REQ-04 evaluate ≥10% lower net contribution MAE; calibrated termination Brier.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture nonbreakable term and zero-break-fee contract rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% lower net contribution MAE; calibrated termination Brier; AC-04 complete evidence and no rights breach. Threat: termination right, recall and borrower behavior endogenous. Hypothetical 24-month total project expenditure $150k (engineering, data, maintenance); annual incremental benefit $120k net of direct implementation/execution frictions; launch delay 7 months. Driver: $400m average eligible term book × 3 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+13.3%; at half benefit -43.3%; at zero benefit −100%; annual break-even $105.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
