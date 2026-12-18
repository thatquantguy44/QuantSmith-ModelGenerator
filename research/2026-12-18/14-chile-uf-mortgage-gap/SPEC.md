# Specification — Chile UF Mortgage Indexation Asset-Liability Gap
**QMG-20261218-14 | B — Domestic/global quantitative research | Chile bank credit and CLP rates | draft design, not implemented**

## Decision and null
Separate indexed mortgage exposures and UF funding mismatch from nominal rates. H1: Improve next-quarter bank NII MAE 10% over nominal-rate model. H0: candidate fails material improvement over nominal rates and loan growth at comparable costs/constraints.

## Formulation
G=A_UF−L_UF; ΔV_index≈G ΔUF/UF, A,L CLP-equivalent indexed balances. Separate principal accretion, fair value and coupon income; not NII identity.

## Data contract
bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement nominal rates and loan growth | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement indexation-aware distributed lag | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure NII MAE and stress calibration; unpublished UF schedule test | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: hedges, repricing and accounting detail may be missing. Hard constraints and legal rights override economic objective. Improve next-quarter bank NII MAE 10% over nominal-rate model. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $90k net of incremental execution costs, assumed after 6 months. Driver: $180m monitoring exposure × 5bp assumed annual risk value. ROI=(B*(24-d)/12−C)/C=+3.8%; 50% benefit=-48.1%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
