# Specification — BIS Effective FX Weight Vintage Import-Cost Exposure
**QMG-20261218-20 | B — Domestic/global quantitative research | Multi-country including EM | draft design, not implemented**

## Decision and null
Estimate import-cost FX exposure using predetermined import weights. H1: Reduce six-month producer-price RMSE 10% versus broad NEER and lagged inflation. H0: candidate fails material improvement over published NEER + AR at comparable costs/constraints.

## Formulation
z_ct=Σ_j w_cj,v(t) Δlog(e_cjt); e local currency per partner currency, w latest available import weights ≥0 sum one; sign-consistent comparator; distributed pass-through lag.

## Data contract
country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement published NEER + AR | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement frozen-weight panel distributed lag | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure RMSE, sign stability, country holdout; future weight and inverted FX tests | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: BIS weights reflect competition not importer-specific exposure; archived weights may be missing. Hard constraints and legal rights override economic objective. Reduce six-month producer-price RMSE 10% versus broad NEER and lagged inflation. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $75k net of incremental execution costs, assumed after 5 months. Driver: $150m hypothetical monitoring exposure × 5bp annual net value. ROI=(B*(24-d)/12−C)/C=-1.0%; 50% benefit=-50.5%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
