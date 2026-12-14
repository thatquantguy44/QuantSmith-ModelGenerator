# WORKFLOW — Supplier-Finance Adjusted Working-Capital Quality
B — Domestic/global quant | US equities and credit | ID 11
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Obligation-adjusted payable measures improve next-year cash-flow downside Brier score 10%.
2. Source gate: filings/accession, AP, COGS, disclosed obligations and classification, cash flows; first dissemination then next session.; block unknown rights and missing time.
3. Freeze as-of input and run fixture obligation outside AP; amended filing arrives later.
4. Independent baseline reported DPO and cash flow trend; candidate evidence-backed adjustment with logistic panel and optional partial identification and survival model for financing unwind.
5. Paired holdout and full net costs; evaluate ≥10% lower Brier; ≥98% extraction precision on adjudicated spans; challenge disclosure classification and accounting overlap; do not subtract unknown balances.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
