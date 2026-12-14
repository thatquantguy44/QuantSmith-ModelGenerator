# WORKFLOW — ETF Collateral Look-Through Issuer Concentration
A — Securities finance | US and European noncash collateral | ID 03
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Look-through bounds detect all seeded concentration breaches and cut false flags 15%.
2. Source gate: fund holding vintage and disclosure time, collateral lots, issuer mapping, approved limits; decide before acceptance; stale holdings remain intervals.; block unknown rights and missing time.
3. Freeze as-of input and run fixture two ETFs share issuer; unknown residual all in capped issuer.
4. Independent baseline direct instrument issuer classification; candidate sparse exposure matrix with missing-weight bounds and optional robust linear program across uncertain holdings.
5. Paired holdout and full net costs; evaluate 100% seeded breach recall; ≥15% fewer false positives; reconcile weights; challenge fund holdings lag, derivatives and cash complicate look-through.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
