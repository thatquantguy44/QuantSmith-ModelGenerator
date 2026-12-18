# Specification — SOMA Small-Value Exercise Demand Decontamination
**QMG-20261218-04 | A — Securities finance | US Treasury lending | draft design, not implemented**

## Decision and null
Separate test exercises from ordinary auction scarcity features. H1: Cut false scarcity alerts on exercises 20% and improve next-session pinball loss 5%. H0: candidate fails material improvement over pool operations by date at comparable costs/constraints.

## Formulation
s_it=Q_bid,ordinary/max(Q_available,ε); tag ordinary only if known by t, never infer from low volume. Forecast conditional qτ(s_i,t+1).

## Data contract
operation_id,CUSIP,submission,acceptance,availability,type,announcement and result time; version amended dates; abstain on unknown type. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement pool operations by date | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement tagged quantile forecast | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: voluntary participants not whole market; public availability may be incomplete. Hard constraints and legal rights override economic objective. Cut false scarcity alerts on exercises 20% and improve next-session pinball loss 5%. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $95k (engineering, data, maintenance); annual operating benefit $75k net of incremental execution costs, assumed after 4 months. Driver: 750 avoided alert reviews × $100 annually. ROI=(B*(24-d)/12−C)/C=+31.6%; 50% benefit=-34.2%; zero benefit=−100%; break-even annual benefit $57.0k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
