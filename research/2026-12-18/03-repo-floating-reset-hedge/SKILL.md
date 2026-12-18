---
name: repo-floating-reset-hedge
description: "Floating Repo Reset Exposure Hedge research workflow for US dollar repo"
---
# Reusable research skill
**QMG-20261218-03 | A — Securities finance | US dollar repo | draft design, not implemented**

Trigger: Size hedges to reset-sensitive cash flows rather than choose financing tenor.

1. Read SPEC and source rights; reconstruct reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings at decision time.
2. Build synthetic positive and negative fixtures, including cash-flow RMSE, ES95, margin; sign reversal and basis shocks.
3. Run/verify baseline static notional hedge before candidate constrained least squares reset buckets; compare advanced distributionally robust hedge with basis and margin scenarios only if warranted.
4. Freeze splits and costs, test hypothesis: Reduce 20-day financing cash-flow RMSE 10% at same liquidity budget.
5. Stress benchmark not equivalent to book funding; hedge may worsen tail; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
