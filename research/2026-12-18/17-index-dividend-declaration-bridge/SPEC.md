# Specification — Index Dividend Futures Declaration-to-Settlement Bridge
**QMG-20261218-17 | B — Domestic/global quantitative research | US index derivatives | draft design, not implemented**

## Decision and null
Distinguish realized dividend points, declared and undeclared cash flows. H1: Reduce settlement forecast MAE 10% versus seasonal baseline, no increase in hedge ES. H0: candidate fails material improvement over trailing seasonal dividend growth at comparable costs/constraints.

## Formulation
D_T=D_realized,t+Σ_i w_it d_i; w shares/divisor exposure, d eligible remaining ordinary dividend dollars. min_x Var(D_T−x F_T)+cost with liquidity and margin bounds.

## Data contract
index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement trailing seasonal dividend growth | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement declared point bridge plus issuer hazard | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure settlement MAE, hedge RMSE, ES; special dividend/rebalance | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: membership and executable history licensing; declared dividends can change. Hard constraints and legal rights override economic objective. Reduce settlement forecast MAE 10% versus seasonal baseline, no increase in hedge ES. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $145k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 7 months. Driver: $190m equivalent hypothetical exposure × 5bp net annual value, depth cap. ROI=(B*(24-d)/12−C)/C=-7.2%; 50% benefit=-53.6%; zero benefit=−100%; break-even annual benefit $102.4k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
