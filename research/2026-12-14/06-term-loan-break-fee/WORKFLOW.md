# WORKFLOW — Fixed-Term Securities Loan Break-Fee Pricing
A — Securities finance | US and UK equity lending | ID 06
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Option-adjusted break prices reduce holdout realized contribution forecast MAE 10%.
2. Source gate: signed term, break schedule, quote date, fee and return completion histories; estimate only from contracts available at quote.; block unknown rights and missing time.
3. Freeze as-of input and run fixture nonbreakable term and zero-break-fee contract.
4. Independent baseline fixed-term premium using historical mean life; candidate competing-risk survival with contract payoff and optional joint fee and termination hazard with real-option valuation.
5. Paired holdout and full net costs; evaluate ≥10% lower net contribution MAE; calibrated termination Brier; challenge termination right, recall and borrower behavior endogenous.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
