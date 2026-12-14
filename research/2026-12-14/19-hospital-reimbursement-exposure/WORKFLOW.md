# WORKFLOW — US Hospital Reimbursement Exposure and Credit Margins
B — Domestic/global quant | US healthcare credit/equities | ID 19
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Facility-weighted exposure improves next-year issuer operating margin MAE 10% versus consolidated payer mix.
2. Source gate: CMS cost report publication, facility-to-issuer history, rule effective dates and releases, financials; freeze exposure prior to rule announcement.; block unknown rights and missing time.
3. Freeze as-of input and run fixture facility sold before effective date; duplicate hospital.
4. Independent baseline consolidated payer mix and trailing margin; candidate facility exposure panel and scenario regression and optional hierarchical measurement-error panel with ownership changes.
5. Paired holdout and full net costs; evaluate ≥10% margin MAE improvement; ≥98% mapping precision; challenge CMS annual reports lag, payment mix and case severity; actual rule tables unverified.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
