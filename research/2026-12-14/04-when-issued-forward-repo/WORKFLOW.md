# WORKFLOW — When-Issued Treasury Forward-Start Repo Allocation Risk
A — Securities finance | US Treasury primary market | ID 04
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Chance-constrained forward commitments reduce expected replacement loss 10% without reducing filled volume more than 2%.
2. Source gate: auction announcement and result release, own bid/allocation, forward repo quote, issue-day inventory; decision strictly before result.; block unknown rights and missing time.
3. Freeze as-of input and run fixture zero award and failed replacement quote.
4. Independent baseline fixed fraction of requested auction size; candidate empirical quantile allocation with asymmetric losses and optional distributionally robust stochastic programming.
5. Paired holdout and full net costs; evaluate ≥10% cost reduction; fill rate noninferiority within 2pp; challenge public auction results do not reveal own awards; endogenous bids.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
