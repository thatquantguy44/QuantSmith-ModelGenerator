# SPEC — Repo Collateral Substitution Right Option Premium
A — Securities finance | US and European repo | ID 07
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Quoted financing rates may ignore the value of a contractual future substitution right. Price a substitution right at origination, not choose individual swaps after inception. Option premium improves realized total economics forecast 10% versus ignoring rights.
H0: no material improvement against same rate for optional and nonoptional deals at equal feasible cost/risk.
## Formulation
`O=E[C_hold−min_a C_a] with no-action available (same scenario and feasible action set); USD cost difference discounted across allowable times; substitute only if coverage, eligibility and consent satisfied.`
## Data contract
agreement right and notice period, eligible collateral state, forward carry, substitution fee and observed quotes; freeze initial information before trade. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement same rate for optional and nonoptional deals with feasible costs.
- REQ-03 implement scenario option value with constrained exercise and compare least-squares Monte Carlo and robust eligibility scenarios only after baseline.
- REQ-04 evaluate ≥10% lower cost forecast MAE; option value≥0 under free exercise.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture no eligible replacement and prohibited substitution rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% lower cost forecast MAE; option value≥0 under free exercise; AC-04 complete evidence and no rights breach. Threat: counterfactual quotes sparse; rights may be conditional or costly. Hypothetical 24-month total project expenditure $155k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 7 months. Driver: $600m eligible average notional × 1.5 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-17.7%; at half benefit -58.9%; at zero benefit −100%; annual break-even $109.4k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
