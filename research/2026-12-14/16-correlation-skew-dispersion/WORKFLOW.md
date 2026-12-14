# WORKFLOW — Index Dispersion Hedge under Correlation-Skew Asymmetry
B — Domestic/global quant | US equity index options | ID 16
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Skew-aware hedge reduces heldout downside hedge ES 10% at equal carry budget.
2. Source gate: index and constituent option bid/ask, weights, realized returns, strike/tenor, corporate actions; synchronized quotes before hedge.; block unknown rights and missing time.
3. Freeze as-of input and run fixture non-PSD correlation and missing component quote.
4. Independent baseline ATM correlation hedge with constant weights; candidate skew-slice correlation stress and constrained hedge and optional PSD scenario covariance and robust vega allocation.
5. Paired holdout and full net costs; evaluate ≥10% lower 95% ES with carry within 5%; no arbitrage violations; challenge index and component skew mismatch, quote depth, historical membership.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
