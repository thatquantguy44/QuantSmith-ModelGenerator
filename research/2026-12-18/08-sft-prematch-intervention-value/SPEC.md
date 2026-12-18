# Specification — Pre-Match Settlement Exception Intervention Value
**QMG-20261218-08 | A — Securities finance | US/EU settlements | draft design, not implemented**

## Decision and null
Prioritize unmatched instruction reviews by incremental preventable loss. H1: Improve timely resolutions per analyst hour 10% without missing mandatory cases. H0: candidate fails material improvement over oldest unmatched first at comparable costs/constraints.

## Formulation
max Σ_i x_i(τ_i L_i−c_i), Σ_i x_i t_i≤T; τ incremental resolution probability, L avoidable loss, c cost, t minutes, T staff budget; mandatory x=1.

## Data contract
instruction,status,reason,arrival,cutoff,action,duration,outcome; freeze at triage; randomize eligible review or log propensities. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement oldest unmatched first | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement randomized cost-weighted intervention study | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure timely resolutions/hour, net cost; randomized holdout; mandatory and fairness fixtures | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: selection bias; CTM source does not establish SFT coverage. Hard constraints and legal rights override economic objective. Improve timely resolutions per analyst hour 10% without missing mandatory cases. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $125k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 5 months. Driver: 1,100 extra timely resolutions × $100 net annually. ROI=(B*(24-d)/12−C)/C=+39.3%; 50% benefit=-30.3%; zero benefit=−100%; break-even annual benefit $78.9k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
