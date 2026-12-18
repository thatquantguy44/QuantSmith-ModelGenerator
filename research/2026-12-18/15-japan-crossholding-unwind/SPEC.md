# Specification — Japanese Cross-Shareholding Unwind and Free-Float Supply
**QMG-20261218-15 | B — Domestic/global quantitative research | Japan equities | draft design, not implemented**

## Decision and null
Separate announced strategic stake reductions from realized float changes. H1: Improve next-quarter turnover MAE 10% beyond announcements, ≥98% verified edge precision. H0: candidate fails material improvement over lagged turnover + announcement flag at comparable costs/constraints.

## Formulation
U_i=Σ_j max(0,H_ji,t−1−H_ji,t)/Float_i,t−1; H split-adjusted strategic stake, only verified disposals, ambiguous changes interval-valued.

## Data contract
issuer,holder,report,share count,classification,release,split; freeze ownership and listing universe at decision. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement lagged turnover + announcement flag | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement bitemporal ownership graph panel | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure MAE, edge precision; merger/split/placebo | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: transfer/reclassification not necessarily sale. Hard constraints and legal rights override economic objective. Improve next-quarter turnover MAE 10% beyond announcements, ≥98% verified edge precision. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $135k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 6 months. Driver: $190m monitored exposure × 5bp assumed annual value. ROI=(B*(24-d)/12−C)/C=+5.6%; 50% benefit=-47.2%; zero benefit=−100%; break-even annual benefit $90.0k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
