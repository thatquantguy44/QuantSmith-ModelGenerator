# Specification — US Continuing-Lease Shelter Inflation Cohort Filter
**QMG-20261218-18 | B — Domestic/global quantitative research | US inflation and rates | draft design, not implemented**

## Decision and null
Model rent reset/sampling lags to improve duration risk estimates. H1: Reduce six-month shelter forecast RMSE 10% versus AR and raw new-rent proxy. H0: candidate fails material improvement over AR(3) and raw new-rent proxy at comparable costs/constraints.

## Formulation
π_t=Σ_{k=0}^K w_k n_{t−k}+ε_t; weights nonnegative sum one, n new/renewal rent proxy; approximation not exact BLS formula.

## Data contract
reference month,first release,CPI rent/OER,proxy vintage; monthly decisions after release; freeze lag weights before holdout. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement AR(3) and raw new-rent proxy | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement nonnegative distributed lag | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure six-month RMSE, coverage; release delay and regime breaks | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: new renters not continuing renters; seasonal adjustment revisions. Hard constraints and legal rights override economic objective. Reduce six-month shelter forecast RMSE 10% versus AR and raw new-rent proxy. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $115k (engineering, data, maintenance); annual operating benefit $80k net of incremental execution costs, assumed after 5 months. Driver: $160m duration-sensitive hypothetical assets × 5bp annual decision value. ROI=(B*(24-d)/12−C)/C=+10.1%; 50% benefit=-44.9%; zero benefit=−100%; break-even annual benefit $72.6k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
