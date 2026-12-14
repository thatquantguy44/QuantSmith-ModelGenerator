# WORKFLOW — Mutual Fund Capital-Gain Distribution Tax Drag Nowcast
B — Domestic/global quant | US taxable fund allocation | ID 15
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Preannounced distribution and realized-gain features improve distribution-size MAE 10% over historical yield.
2. Source gate: fund filings, announced estimates and dates, distribution outcomes, NAV, turnover; use only public announcements available before allocation.; block unknown rights and missing time.
3. Freeze as-of input and run fixture announcement after decision; zero distribution fund.
4. Independent baseline prior-year distribution yield; candidate hierarchical two-part distribution-size model and optional interval forecast with flows and embedded gains uncertainty.
5. Paired holdout and full net costs; evaluate ≥10% lower MAE and calibrated 80% interval coverage; no leakage; challenge holdings market value not tax basis; tax treatment varies.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
