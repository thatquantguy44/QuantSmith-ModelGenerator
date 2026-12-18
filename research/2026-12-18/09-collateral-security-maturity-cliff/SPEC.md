# Specification — Collateral Security Maturity Coverage Cliff
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

## Decision and null
Preposition replacements for maturing pledged securities. H1: Reduce peak coverage-shortfall ES 10% without larger carrying budget. H0: candidate fails material improvement over replace on maturity day at comparable costs/constraints.

## Formulation
C_jt=Σ_i q_ijt v_it(1−h_ij)1{t<m_i}+K_jt; m redemption timestamp, K settled eligible cash; minimize carry and transfer cost with coverage/inventory constraints.

## Data contract
CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement replace on maturity day | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement time-expanded LP ladder | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure shortfall ES, cost; holiday maturity and pending proceeds | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: public Treasury stock not pledged inventory; contract rights differ. Hard constraints and legal rights override economic objective. Reduce peak coverage-shortfall ES 10% without larger carrying budget. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $100k net of incremental execution costs, assumed after 6 months. Driver: $500m collateral × 2bp assumed net annual transfer/buffer cost reduction. ROI=(B*(24-d)/12−C)/C=+15.4%; 50% benefit=-42.3%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
