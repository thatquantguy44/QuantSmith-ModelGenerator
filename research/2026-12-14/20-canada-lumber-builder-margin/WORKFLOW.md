# WORKFLOW — Canadian Lumber Producer Price Pass-Through to US Builders
B — Domestic/global quant | Canada/US equities and lumber | ID 20
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Lagged price and exposure model improves quarterly gross margin MAE 10% over spot lumber-only benchmark.
2. Source gate: StatCan monthly IPPI vintages, US builder filings/contract inputs, FX and lumber quotes; decision after release and before earnings.; block unknown rights and missing time.
3. Freeze as-of input and run fixture index base change and CAD conversion orientation.
4. Independent baseline spot lumber price change and prior margin; candidate distributed lag with firm exposure and optional partial identification of contract pass-through and regime change.
5. Paired holdout and full net costs; evaluate ≥10% margin MAE improvement with holdout issuer coverage≥70%; challenge index broad product mix, tariffs and contract timing confound causality.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
