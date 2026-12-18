# Specification — Municipal Tax-Equivalent Crossover Curve
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

## Decision and null
Estimate mandate-specific tax-adjusted relative value with credit/call/liquidity controls. H1: Reduce cost-adjusted relative-value forecast error 10% vs nominal ratio. H0: candidate fails material improvement over nominal muni/Treasury ratio at comparable costs/constraints.

## Formulation
g(τ)=y_m−(1−τ)y_T−a; tax-exempt yield y_m, matched taxable yield y_T, effective tax τ, credit/liquidity/call adjustment a in yield units; matched risk constraints.

## Data contract
CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement nominal muni/Treasury ratio | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement matched key-rate/call-adjusted curve | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: tax rates heterogeneous; public trades not executable quotes. Hard constraints and legal rights override economic objective. Reduce cost-adjusted relative-value forecast error 10% vs nominal ratio. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $135k (engineering, data, maintenance); annual operating benefit $85k net of incremental execution costs, assumed after 6 months. Driver: $170m eligible hypothetical exposure × 5bp annual net value. ROI=(B*(24-d)/12−C)/C=-5.6%; 50% benefit=-52.8%; zero benefit=−100%; break-even annual benefit $90.0k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
