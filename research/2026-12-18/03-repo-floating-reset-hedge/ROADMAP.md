# Roadmap — Floating Repo Reset Exposure Hedge
**QMG-20261218-03 | A — Securities finance | US dollar repo | draft design, not implemented**

Phase 0 (weeks 1–2): source and permission review for reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings; confirm whether public proxy supports target. Stop if baseline cannot be constructed.

Phase 1 (weeks 3–4): build synthetic negative fixtures and static notional hedge. AC-001/002 gate.

Phase 2 (weeks 5–10): implement constrained least squares reset buckets; compare distributionally robust hedge with basis and margin scenarios only if justified. Freeze evaluation. Reduce 20-day financing cash-flow RMSE 10% at same liquidity budget. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Phase 3 (through assumed month 6): test cash-flow RMSE, ES95, margin; sign reversal and basis shocks, capacity and economics ($1bn eligible average funding × 1.1bp net annual risk-cost assumption); independent reviewer and shadow-mode approval. No committed schedule or owner; deployment separately approved.
