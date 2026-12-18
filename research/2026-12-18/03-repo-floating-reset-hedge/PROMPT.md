# Parameterized research prompt — Floating Repo Reset Exposure Hedge
**QMG-20261218-03 | A — Securities finance | US dollar repo | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US dollar repo
DECISION: Size hedges to reset-sensitive cash flows rather than choose financing tenor.
H1: Reduce 20-day financing cash-flow RMSE 10% at same liquidity budget.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings
FORMULATION: min_x Σ_s p_s(Σ_i N_i Δ_i Δr_{b(i),s}−Σ_k x_k H_ks)^2+λΣ_k c_k|x_k|; N financed dollars, Δ year fraction, Δr reset shock, H hedge payoff dollars; margin/DV01 limits.
BASELINE: static notional hedge
CANDIDATE: constrained least squares reset buckets
ADVANCED: distributionally robust hedge with basis and margin scenarios
EVAL: cash-flow RMSE, ES95, margin; sign reversal and basis shocks
RISK: benchmark not equivalent to book funding; hedge may worsen tail
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
