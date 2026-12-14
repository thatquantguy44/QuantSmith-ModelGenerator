# WORKFLOW — Coffee Crop-Year Revision and Calendar Carry
B — Domestic/global quant | Brazil/Vietnam/global coffee | ID 18
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Vintage crop balance innovations reduce next-month calendar-spread forecast MAE 10%.
2. Source gate: USDA report prior and current released vintages, crop year, export and inventory, futures quotes; December 16 release unavailable today; use actual release clock.; block unknown rights and missing time.
3. Freeze as-of input and run fixture unreleased report and revised crop-year mapping.
4. Independent baseline seasonal spread and lagged inventories; candidate release-event local projections and optional state-space marketed supply with crop-year scenarios.
5. Paired holdout and full net costs; evaluate ≥10% lower holdout MAE; positive after-cost paper economics required for trading; challenge Brazil/Vietnam grades differ, two reports/year limits effective n.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
