# WORKFLOW — Fund Securities-Lending Yield Opportunity Attribution
1. Define Identify which lending programs merit deeper mandate or execution diligence without ranking managers unfairly. and freeze H1/metric threshold.
2. Capture source snapshots for Fund holdings and NAV, actual reported lending revenue from applicable annual filings, fund type, fee sharing if disclosed, closures; validate timing: Annual filing first-public time; holdings snapshots only as publicly available before forecast; validate matching fiscal period and units.
3. Run synthetic negative cases (Delisted funds, zero-report versus missing, fiscal year shift, no-holdings counterfactual); quarantine missing/invalid observations.
4. Generate feasible baseline (Style median lending revenue per NAV) and cost ledger.
5. Train or construct Hierarchical partial pooling and composition-adjusted residuals; compare advanced alternative on validation only.
6. Replay same frozen holdout with Weighted MAE, interval coverage, residual stability, matched-style error; stress Unobserved restrictions and revenue conventions; N-CEN schema gap; reporting selection and survivorship; compute actual capacity and costs only with evidence.
7. Gate: 10% MAE improvement in held-out fund families; no attribution to fee or utilization without actual supporting data. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
