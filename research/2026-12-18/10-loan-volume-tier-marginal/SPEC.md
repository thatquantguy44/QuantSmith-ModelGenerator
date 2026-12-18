# Specification — Tiered Securities-Loan Fee Schedule Marginal Economics
**QMG-20261218-10 | A — Securities finance | US/EU lending | draft design, not implemented**

## Decision and null
Optimize eligible volume subject to marginal versus all-volume rate schedules. H1: Improve modeled net contribution 5%, detect all seeded boundary errors. H0: candidate fails material improvement over flat mean fee at comparable costs/constraints.

## Formulation
R(Q)=Σ_k f_k max(0,min(Q,b_k)−b_{k−1})Δ (marginal) or Q f_{k(Q)}Δ (all-volume); Q eligible balance, b thresholds, f fee, Δ year fraction; q≤available.

## Data contract
schedule,scope,volume units,tiers,rule type,effective version,balances; freeze before allocation; final realized volumes only outcome. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement flat mean fee | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement piecewise fee ledger and allocation | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure marginal contribution and exact reconciliation; boundary, all-volume drop, overlap | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: hypothetical structures; scope and legal approval critical. Hard constraints and legal rights override economic objective. Improve modeled net contribution 5%, detect all seeded boundary errors. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $100k (engineering, data, maintenance); annual operating benefit $85k net of incremental execution costs, assumed after 4 months. Driver: $425m eligible balances × 2bp assumed annual contribution. ROI=(B*(24-d)/12−C)/C=+41.7%; 50% benefit=-29.2%; zero benefit=−100%; break-even annual benefit $60.0k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
