# SPEC — SOFR Volume-Median Influence and Clearing-Mix Sensitivity
ID QMG-20261211-10; A — Securities finance; US Treasury repo benchmark risk; status draft.
## Decision and falsification
A stable median can conceal sensitivity to marginal changes in volume distribution around its central rank.
H1: Public percentile-based sensitivity bands improve next-release SOFR move calibration versus rate persistence; microdata counterfactuals explicitly conditional.
H0: Persistence and trailing median move is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
m=inf{r:F_w(r)≥0.5}; F_w(r)=Σ_j v_j1(r_j≤r)/Σv_j; perturbed F=(1−a)F+aG for added-volume share a∈[0,1], scenario CDF G.
## Inputs and clocks
business day × rate percentile: published SOFR quantiles/volume; optional eligible transaction rates/weights. After actual benchmark release; freeze vintage and model next release; no intraday assumption. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Persistence and trailing median move; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Partial-identification bounds using published quantiles; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Interval coverage at least 90% for nominal 90% bands and ≥10% lower interval score vs baseline; no claim of exact influence with aggregates.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Quantile interpolation not identified; compositional filtering, unknown G, benchmark revisions; compare wide honest bounds.
## Economics
Illustrative only: total 24-month project cost $115k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 5 months. Lever: 500 analyst hours × $140 net plus $20k assumed monitoring utility = $90k/year. Base ROI 23.9%, 50% benefit ROI -38.0%, zero benefit −100%; break-even annual benefit $72.6k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
