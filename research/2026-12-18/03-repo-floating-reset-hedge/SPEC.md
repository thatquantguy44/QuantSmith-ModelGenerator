# Specification — Floating Repo Reset Exposure Hedge
**QMG-20261218-03 | A — Securities finance | US dollar repo | draft design, not implemented**

## Decision and null
Size hedges to reset-sensitive cash flows rather than choose financing tenor. H1: Reduce 20-day financing cash-flow RMSE 10% at same liquidity budget. H0: candidate fails material improvement over static notional hedge at comparable costs/constraints.

## Formulation
min_x Σ_s p_s(Σ_i N_i Δ_i Δr_{b(i),s}−Σ_k x_k H_ks)^2+λΣ_k c_k|x_k|; N financed dollars, Δ year fraction, Δr reset shock, H hedge payoff dollars; margin/DV01 limits.

## Data contract
reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-001 | Reconstruct eligible decision states | AC-001: schema and as-of negative fixtures |
| REQ-002 | Implement static notional hedge | AC-002: deterministic baseline with feasible economics |
| REQ-003 | Implement constrained least squares reset buckets | AC-003: paired holdout, same information and constraints |
| REQ-004 | Measure cash-flow RMSE, ES95, margin; sign reversal and basis shocks | AC-004: gate and uncertainty reported |
| NFR-001 | Deterministic seeds, hashes, decimal/solver tolerance | AC-005: replay stable and forbidden data rejected |

Risk: benchmark not equivalent to book funding; hedge may worsen tail. Hard constraints and legal rights override economic objective. Reduce 20-day financing cash-flow RMSE 10% at same liquidity budget. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

## Economics
Illustrative only, not measured: 24-month project expenditure $150k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 6 months. Driver: $1bn eligible average funding × 1.1bp net annual risk-cost assumption. ROI=(B*(24-d)/12−C)/C=+10.0%; 50% benefit=-45.0%; zero benefit=−100%; break-even annual benefit $100.0k. No double counting; actual capacity/adoption/costs unverified.
No live actions or confirmed performance.
