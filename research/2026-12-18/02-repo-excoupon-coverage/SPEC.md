# Specification — Repo Ex-Coupon Collateral Coverage Discontinuity
**QMG-20261218-02 | A — Securities finance | US/UK bonds | draft design, not implemented**

## Decision and null
Separate coupon detachment valuation changes from genuine margin deficits. H1: Reduce false margin alerts 25% with zero seeded missed coverage deficits. H0: candidate fails material improvement over clean price or stale dirty mark at comparable costs/constraints.

## Formulation
G=R−[Σ_i q_i(P_i+AI_i)(1−h_i)/100+E]; R required coverage, q face, P clean price, AI accrued per 100, h haircut, E explicitly eligible receivable; otherwise E=0.

## Data contract
bond, coupon schedule, price convention, ex-date, receivable status, haircut; as-of approved terms and marks before margin run. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement clean price or stale dirty mark | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement coupon-state coverage ledger | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure false alerts, missed deficits and cent reconciliation; negative AI where allowed and double count fixtures | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: coupon receipt/ownership and ex-date conventions differ. Hard constraints and legal rights override economic objective. Reduce false margin alerts 25% with zero seeded missed coverage deficits. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 5 months. Driver: 1,100 investigations × $100 net annually. ROI=(B*(24-d)/12−C)/C=+45.1%; 50% benefit=-27.4%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
