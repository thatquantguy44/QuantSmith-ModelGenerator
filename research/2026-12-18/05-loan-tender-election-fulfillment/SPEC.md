# Specification — Voluntary Tender Election Fulfillment on Open Loans
**QMG-20261218-05 | A — Securities finance | US/EU equity lending | draft design, not implemented**

## Decision and null
Fulfill owner-authorized elections before cutoff without overriding rights. H1: Reduce weighted unmet eligible elections 10%, zero unauthorized instructions. H0: candidate fails material improvement over first-come recall at comparable costs/constraints.

## Formulation
min Σ_o p_o u_o+Σ_or c_r x_or; Σ_r x_or+u_o=D_o; D election shares, x feasible settled shares, u unmet, p opportunity loss; route capacity and owner rights hard.

## Data contract
election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement first-come recall | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement deadline min-cost flow | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure weighted unmet, expense, deadlines; revoked election and revised cutoff | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: tender eligibility and acceptance distinct; no overrides. Hard constraints and legal rights override economic objective. Reduce weighted unmet eligible elections 10%, zero unauthorized instructions. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $100k net of incremental execution costs, assumed after 6 months. Driver: 500 elections × $200 net avoidable cost annually. ROI=(B*(24-d)/12−C)/C=+15.4%; 50% benefit=-42.3%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
