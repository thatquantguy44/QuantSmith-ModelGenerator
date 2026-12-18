# Specification — Securities Loan Indemnity Deductible Attachment
**QMG-20261218-07 | A — Securities finance | US agency lending | draft design, not implemented**

## Decision and null
Estimate contract-specific contingent indemnity layers. H1: Improve stress-cost MAE 10% over proportional allocation and reproduce fixture payouts exactly. H0: candidate fails material improvement over proportional notional cost at comparable costs/constraints.

## Formulation
P_s=min(L,max(0,X_s−D)); X covered loss, D deductible, L limit; expected payout Σp_s P_s plus capital/expense. Exclusions applied first.

## Data contract
coverage ID, exclusions, limits, loss definition, collateral closeout; known approved scope before quote; realized loss labels later. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement proportional notional cost | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement payout waterfall Monte Carlo | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure payout exactness, stress MAE; exclusions and exhausted aggregate limit | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: deductibles are hypothetical contract terms, not universal market features. Hard constraints and legal rights override economic objective. Improve stress-cost MAE 10% over proportional allocation and reproduce fixture payouts exactly. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $155k (engineering, data, maintenance); annual operating benefit $90k net of incremental execution costs, assumed after 7 months. Driver: $300m hypothetical covered balance × 3bp avoided annual underpricing. ROI=(B*(24-d)/12−C)/C=-17.7%; 50% benefit=-58.9%; zero benefit=−100%; break-even annual benefit $109.4k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
