# Specification — Spin-Off Loan Multi-Asset Entitlement Ledger
**QMG-20261218-01 | A — Securities finance | US equities | draft design, not implemented**

## Decision and null
Resolve parent, child and fractional cash obligations without treating unsettled claims as inventory. H1: Catch every seeded omission/duplicate and cut verified exception costs 20%. H0: candidate fails material improvement over parent-only quantity reconciliation at comparable costs/constraints.

## Formulation
e_j=q a_j−d_j; q eligible loan shares, a_j approved entitlement per share in asset j, d_j settled delivery. Unpaid quantities nonnegative except approved reversals; cash-in-lieu separate.

## Data contract
loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement parent-only quantity reconciliation | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement rational arithmetic multi-asset ledger | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure unexplained quantity per asset and cost; revised ratio, fraction, duplicate settlement fixtures | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: custodian distribution need not equal contractual borrower obligation. Hard constraints and legal rights override economic objective. Catch every seeded omission/duplicate and cut verified exception costs 20%. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $110k (engineering, data, maintenance); annual operating benefit $125k net of incremental execution costs, assumed after 4 months. Driver: 1,000 avoided exceptions × $125 net annually. ROI=(B*(24-d)/12−C)/C=+89.4%; 50% benefit=-5.3%; zero benefit=−100%; break-even annual benefit $66.0k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
