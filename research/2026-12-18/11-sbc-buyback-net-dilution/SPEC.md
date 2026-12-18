# Specification — Stock Compensation Net Dilution versus Buyback Offset
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

## Decision and null
Distinguish genuine net share shrinkage from employee issuance. H1: Improve next-year share growth MAE 10% over buyback yield and lagged growth. H0: candidate fails material improvement over buyback yield and lagged share growth at comparable costs/constraints.

## Formulation
ΔS=I_emp+I_other−R+X; split-adjusted shares, I issuance, R shares repurchased, X documented adjustments/residual. Diluted weighted-average shares separate.

## Data contract
issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement buyback yield and lagged share growth | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement accession-aware share bridge + panel regression | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure MAE, residual, evidence precision 98%; split and treasury retirement | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: SBC expense not shares; weighted-average versus endpoint distinction. Hard constraints and legal rights override economic objective. Improve next-year share growth MAE 10% over buyback yield and lagged growth. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $115k (engineering, data, maintenance); annual operating benefit $125k net of incremental execution costs, assumed after 4 months. Driver: $250m monitored equity × 5bp assumed annual net decision value. ROI=(B*(24-d)/12−C)/C=+81.2%; 50% benefit=-9.4%; zero benefit=−100%; break-even annual benefit $69.0k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
