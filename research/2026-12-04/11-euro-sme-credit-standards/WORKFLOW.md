# WORKFLOW — Euro-Area Bank Lending Standards and SME Equity Credit Sensitivity
1. Define Adjust country/sector risk budgets for firms dependent on bank credit. and freeze H1/metric threshold.
2. Capture source snapshots for ECB survey actual/expected standards, balance sheet debt mix, earnings release, rates, sector returns; validate timing: Use October 27, 2026 Q3 release only after dissemination; firm debt composition available from preceding public filing; next-session earliest action.
3. Run synthetic negative cases (Lead BLS placebo, low-bank-dependence negative control, country holdout); quarantine missing/invalid observations.
4. Generate feasible baseline (Country and sector macro logistic model) and cost ledger.
5. Train or construct Hierarchical panel logit with credit supply/demand separation; compare advanced alternative on validation only.
6. Replay same frozen holdout with Brier score, calibration, earnings risk, net risk-adjusted overlay; stress Credit demand and supply confounded, bank dependence selection, four quarterly observations/year; compute actual capacity and costs only with evidence.
7. Gate: 10% Brier improvement and stable effect across held-out countries; report associations if causal assumptions fail. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
