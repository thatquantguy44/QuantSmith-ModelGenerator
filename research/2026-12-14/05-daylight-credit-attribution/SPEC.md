# SPEC — Daylight Overdraft Cost Attribution for SFT Settlement
A — Securities finance | US Fedwire-linked settlement | ID 05
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Gross settlement cash use does not measure marginal intraday overdraft cost. Assign scarce intraday credit costs to financing settlement obligations. Path-aware marginal cost improves allocation reconciliation and lowers avoidable overdraft expense 5%.
H0: no material improvement against pro rata gross payment amount at equal feasible cost/risk.
## Formulation
`C=∫ r(t)[-B(t)-H(t)]^+dt; B=USD cash balance, H=eligible collateralized/free credit amount, r=USD per USD-time; apply approved cap and fee function; ΔC_i=C(all)-C(without i) as diagnostic not additive.`
## Data contract
timestamped payment and securities settlement cash flows, collateralized capacity, approved tariff; compute after events, optimize before next queue cutoff. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement pro rata gross payment amount with feasible costs.
- REQ-03 implement time-ordered path reconstruction and marginal counterfactual and compare sampled Shapley allocation with event feasible scenarios only after baseline.
- REQ-04 evaluate reconcile total cost within 1%; ≥5% reduction in simulated controllable fee.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture offsetting credits arrive before versus after debit rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate reconcile total cost within 1%; ≥5% reduction in simulated controllable fee; AC-04 complete evidence and no rights breach. Threat: actual intraday pricing policy and legal eligibility not established by historical page. Hypothetical 24-month total project expenditure $120k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 5 months. Driver: $2m hypothetical annual controllable liquidity costs × 5%. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+31.9%; at half benefit -34.0%; at zero benefit −100%; annual break-even $75.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
