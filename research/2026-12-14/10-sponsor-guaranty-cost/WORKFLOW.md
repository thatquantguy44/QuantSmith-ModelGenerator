# WORKFLOW — Sponsored Repo Contingent Guaranty Cost Allocation
A — Securities finance | US centrally cleared Treasury repo | ID 10
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Scenario-based charge reduces stress-cost forecast error 10% relative to flat notional surcharge.
2. Source gate: sponsor agreement, member rules, positions, stress loss and approved resource costs; decision before pricing from then-current terms.; block unknown rights and missing time.
3. Freeze as-of input and run fixture two offsetting trades and guarantee termination.
4. Independent baseline flat basis-point surcharge; candidate marginal scenario expected loss and optional cooperative-game allocation of nonlinear contingent liquidity cost.
5. Paired holdout and full net costs; evaluate ≥10% lower heldout stress cost MAE; reconciled portfolio charge within 1%; challenge rare stress and rule interpretation; no assumed guarantee scope.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
