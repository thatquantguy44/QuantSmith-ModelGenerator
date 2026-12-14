# WORKFLOW — Custody Account Inventory Fragmentation Shadow Price
A — Securities finance | US and EU custody | ID 02
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Account-aware allocation cuts transfer and missed-delivery costs 10% against aggregate availability.
2. Source gate: account/security balance, permitted transfer path, cutoff, settlement confirmation and obligation; as-of before daily transfer window.; block unknown rights and missing time.
3. Freeze as-of input and run fixture same CUSIP in segregated account; late transfer.
4. Independent baseline aggregate security FIFO with reactive transfer; candidate time-expanded min-cost flow and optional robust multi-period flow with uncertain settlement duration.
5. Paired holdout and full net costs; evaluate ≥10% net cost reduction; no unauthorized transfers or new misses; challenge account segregation and collateral rights cannot be inferred.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
