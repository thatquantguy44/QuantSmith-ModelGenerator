# Workflow — Floating Repo Reset Exposure Hedge
**QMG-20261218-03 | A — Securities finance | US dollar repo | draft design, not implemented**

```mermaid
flowchart TD
 A[Authorized sources] --> B[As-of schema and fixtures]
 B --> C[Costed baseline]
 C --> D[Candidate and ablation]
 D --> E[Paired holdout]
 E --> F{Pass constraints and gate?}
 F -->|No| G[Negative or blocked result]
 F -->|Yes| H[Independent review and shadow]
```

Inputs: reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings. Comparator: static notional hedge. Candidate: constrained least squares reset buckets. Evaluate cash-flow RMSE, ES95, margin; sign reversal and basis shocks. Gate: Reduce 20-day financing cash-flow RMSE 10% at same liquidity budget.. Stress benchmark not equivalent to book funding; hedge may worsen tail. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
