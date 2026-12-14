# WORKFLOW — SFT Confirmation Unit and Quotation Semantics Validator
A — Securities finance | US and international SFT | ID 08
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Typed financial semantics catch every seeded unit mismatch and cut false breaks 25%.
2. Source gate: paired confirmation fields and versioned schema plus approved convention definitions; validate at receipt before booking.; block unknown rights and missing time.
3. Freeze as-of input and run fixture 100 bp vs 1%; price per 100 vs per 1; haircut vs initial margin.
4. Independent baseline string/field equality; candidate typed units and dimensional normalization and optional SMT equivalence plus evidence-assisted schema mapping.
5. Paired holdout and full net costs; evaluate 100% seeded unit error detection; ≥25% lower false breaks; challenge normalization cannot override ambiguous legal terms.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
