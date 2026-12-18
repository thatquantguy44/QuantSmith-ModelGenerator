# Specification — EU ETS Free Allocation Shortfall and Industrial Margin
**QMG-20261218-13 | B — Domestic/global quantitative research | EU industrial equities/credit | draft design, not implemented**

## Decision and null
Measure carbon cost exposure after free allocations and uncertain allowance inventories. H1: Improve next-year EBITDA margin MAE 10% versus gross emissions, ≥98% operator-parent precision. H0: candidate fails material improvement over gross emissions × carbon price at comparable costs/constraints.

## Formulation
C_s=p_s max(0,E_s−A_s−B_s); E tonnes emitted, A eligible free allowances, B usable banked allowances, p EUR/tonne; hedge/pass-through separate, unknown B bounded.

## Data contract
installation,operator,parent vintage,verified emissions,allocation,publication date,price; freeze ownership and released amounts. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement gross emissions × carbon price | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement exposure intervals and panel | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure margin MAE, mapping precision, coverage; operator sale and delay | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: registry not hedge or allowance bank data; no forced zero inventories. Hard constraints and legal rights override economic objective. Improve next-year EBITDA margin MAE 10% versus gross emissions, ≥98% operator-parent precision. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $145k (engineering, data, maintenance); annual operating benefit $105k net of incremental execution costs, assumed after 6 months. Driver: $210m monitored exposure × 5bp assumed annual net risk value. ROI=(B*(24-d)/12−C)/C=+8.6%; 50% benefit=-45.7%; zero benefit=−100%; break-even annual benefit $96.7k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
