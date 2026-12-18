# Specification — Margin Minimum Transfer Amount Residual Risk
**QMG-20261218-06 | A — Securities finance | US/EU bilateral SFT | draft design, not implemented**

## Decision and null
Manage approved call timing under thresholds and rounding. H1: Reduce margin processing expense 10% without increased tail uncovered exposure. H0: candidate fails material improvement over call whenever eligible threshold reached at comparable costs/constraints.

## Formulation
m_t=Round_l(G_t)1{|Round_l(G_t)|≥M}; G contractual signed gap, l rounding increment, M minimum transfer; ES95(max(G−settled_m,0))≤ approved risk budget. Mandatory calls forced.

## Data contract
agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement call whenever eligible threshold reached | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement discrete-event residual ledger | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure cost, uncovered ES, reconciliation; threshold equality, negative return, rounding to zero | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: contract rules differ; no discretionary delay of required calls. Hard constraints and legal rights override economic objective. Reduce margin processing expense 10% without increased tail uncovered exposure. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 5 months. Driver: 950 net avoided discretionary manual actions × $100 annually. ROI=(B*(24-d)/12−C)/C=+25.3%; 50% benefit=-37.3%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
