# WORKFLOW — US Inventory-Sales Disagreement and Earnings Margin Compression
1. Define Adjust forward earnings margin estimates and flag excess inventory exposure. and freeze H1/metric threshold.
2. Capture source snapshots for Census inventories/sales, QFR financial tables, SEC filing revenue/cost of sales, sector mapping, earnings timestamps; validate timing: First release date only; September MTIS released November 17; never map quarter-end to availability; issuer fundamentals before decision.
3. Run synthetic negative cases (Use placebo future release, inflation shock, delisted issuer, missing COGS); quarantine missing/invalid observations.
4. Generate feasible baseline (Trailing issuer gross margin and sector growth) and cost ledger.
5. Train or construct Mixed-frequency panel regression with sector random effects; compare advanced alternative on validation only.
6. Replay same frozen holdout with Margin MAE, directional accuracy, calibration, cost-adjusted overlay; stress Nominal price inflation, compositional changes, current-vintage revisions; compute actual capacity and costs only with evidence.
7. Gate: 10% holdout MAE improvement and sign stability across demand regimes; no lookahead. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
