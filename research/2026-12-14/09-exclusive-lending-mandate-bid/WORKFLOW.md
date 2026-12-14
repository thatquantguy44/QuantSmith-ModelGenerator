# WORKFLOW — Exclusive Securities-Lending Mandate Bid Valuation
A — Securities finance | US and European fund lending | ID 09
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Downside-aware bid rules reduce loss-making mandates 10% at comparable participation.
2. Source gate: public fund reports, mandate terms, historical loan opportunity and revenue, guarantee/fees; bid clock prior to award.; block unknown rights and missing time.
3. Freeze as-of input and run fixture zero eligible demand; owner recall stress.
4. Independent baseline trailing average revenue less flat buffer; candidate hierarchical cash-flow simulation and optional distributionally robust bid cap under demand and recall shocks.
5. Paired holdout and full net costs; evaluate ≥10% reduction in loss-making simulated awards; participation within 5pp; challenge selection of won mandates and unknown competing bids.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
