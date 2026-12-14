# WORKFLOW — Repo Collateral Substitution Right Option Premium
A — Securities finance | US and European repo | ID 07
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Option premium improves realized total economics forecast 10% versus ignoring rights.
2. Source gate: agreement right and notice period, eligible collateral state, forward carry, substitution fee and observed quotes; freeze initial information before trade.; block unknown rights and missing time.
3. Freeze as-of input and run fixture no eligible replacement and prohibited substitution.
4. Independent baseline same rate for optional and nonoptional deals; candidate scenario option value with constrained exercise and optional least-squares Monte Carlo and robust eligibility scenarios.
5. Paired holdout and full net costs; evaluate ≥10% lower cost forecast MAE; option value≥0 under free exercise; challenge counterfactual quotes sparse; rights may be conditional or costly.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
