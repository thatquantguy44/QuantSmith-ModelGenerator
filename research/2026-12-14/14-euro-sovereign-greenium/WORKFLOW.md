# WORKFLOW — Euro Sovereign Greenium Liquidity-Matched Twin Curve
B — Domestic/global quant | Germany/France euro rates | ID 14
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Liquidity-adjusted twin model reduces heldout spread forecast RMSE 10% versus raw yield gap.
2. Source gate: bond issuance terms, point-in-time quotes and sizes, liquidity, matched universe; decision after synchronized executable quotes.; block unknown rights and missing time.
3. Freeze as-of input and run fixture missing twin, stale bid or mismatch duration.
4. Independent baseline nearest-maturity conventional bond yield difference; candidate duration/key-rate constrained matching regression and optional state-space liquidity and clientele decomposition.
5. Paired holdout and full net costs; evaluate ≥10% lower holdout RMSE and positive after-cost paper value before execution; challenge selection and liquidity confounding; greenium not causal without identification.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
