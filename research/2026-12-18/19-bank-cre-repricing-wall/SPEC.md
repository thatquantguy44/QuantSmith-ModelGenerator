# Specification — US Bank CRE Repricing versus Maturity Wall
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

## Decision and null
Separate contractual resets from balloon maturities in CRE stress monitoring. H1: Improve four-quarter CRE delinquency Brier score 10% versus concentration/lagged delinquency. H0: candidate fails material improvement over CRE/assets and historic delinquency at comparable costs/constraints.

## Formulation
DSCR_s=NOI_s/(I_s+A_s); I interest, A scheduled principal service; maturity balloon separately. Exposure-weight stress with missing bucket bounds.

## Data contract
bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement CRE/assets and historic delinquency | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement interval stress features + logistic panel | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure Brier, calibration, tail recall; missing maturities and failed banks | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: aggregate Call Reports lack loan terms/NOI; do not infer exact maturity. Hard constraints and legal rights override economic objective. Improve four-quarter CRE delinquency Brier score 10% versus concentration/lagged delinquency. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $150k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 7 months. Driver: $190m hypothetical bank exposure × 5bp assumed annual risk value. ROI=(B*(24-d)/12−C)/C=-10.3%; 50% benefit=-55.1%; zero benefit=−100%; break-even annual benefit $105.9k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
