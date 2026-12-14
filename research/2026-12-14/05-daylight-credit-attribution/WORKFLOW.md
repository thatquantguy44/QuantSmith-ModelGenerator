# WORKFLOW — Daylight Overdraft Cost Attribution for SFT Settlement
A — Securities finance | US Fedwire-linked settlement | ID 05
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Path-aware marginal cost improves allocation reconciliation and lowers avoidable overdraft expense 5%.
2. Source gate: timestamped payment and securities settlement cash flows, collateralized capacity, approved tariff; compute after events, optimize before next queue cutoff.; block unknown rights and missing time.
3. Freeze as-of input and run fixture offsetting credits arrive before versus after debit.
4. Independent baseline pro rata gross payment amount; candidate time-ordered path reconstruction and marginal counterfactual and optional sampled Shapley allocation with event feasible scenarios.
5. Paired holdout and full net costs; evaluate reconcile total cost within 1%; ≥5% reduction in simulated controllable fee; challenge actual intraday pricing policy and legal eligibility not established by historical page.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
