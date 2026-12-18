# Specification — German Unfilled Order Coverage and Industrial Revenue
**QMG-20261218-12 | B — Domestic/global quantitative research | Germany/EU industrial equities | draft design, not implemented**

## Decision and null
Estimate backlog conversion rather than assume new orders become revenue. H1: Improve next-quarter revenue-growth MAE 10% beyond new orders and production. H0: candidate fails material improvement over lagged orders and production at comparable costs/constraints.

## Formulation
K=B/max(Y,ε); B backlog and Y turnover in compatible units or official months-of-orders; ΔB=N−F−C+u only for compatible levels, N new orders, F fulfilled, C cancellations, u residual.

## Data contract
sector,month,release,backlog,turnover,orders,price adjustment,vintage; join release time to next session; prior issuer exposures. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement lagged orders and production | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement mixed-frequency distributed lag | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure MAE, sector holdout; incompatible units and future revisions | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: indices not additive; residual is not observed cancellations. Hard constraints and legal rights override economic objective. Improve next-quarter revenue-growth MAE 10% beyond new orders and production. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $100k net of incremental execution costs, assumed after 5 months. Driver: $200m monitored exposure × 5bp assumed annual decision value. ROI=(B*(24-d)/12−C)/C=+31.9%; 50% benefit=-34.0%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
