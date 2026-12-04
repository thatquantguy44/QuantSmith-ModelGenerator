# WORKFLOW — US Regional Propane Inventory Segmentation and Location Basis
1. Define Size regional price-basis hedges and procurement contingency limits. and freeze H1/metric threshold.
2. Capture source snapshots for EIA regional propane stocks, location price quotes, transport proxy, temperature/calendar controls, revised release snapshots; validate timing: Use weekly publication timestamp, not week-ending date; hedge after release and quote refresh.
3. Run synthetic negative cases (Swap PADD labels, no-flow bottleneck, publication lag, zero liquidity); quarantine missing/invalid observations.
4. Generate feasible baseline (National stock z-score and seasonal basis) and cost ledger.
5. Train or construct Location-pair error correction with regional stock shocks; compare advanced alternative on validation only.
6. Replay same frozen holdout with Basis MAE, hedge RMSE, net cost, tail basis risk; stress Stocks may not measure usable inventory; pipeline constraints unobserved; seasonal changes; compute actual capacity and costs only with evidence.
7. Gate: 10% lower forecast/hedge error and nonnegative net hedge utility after spreads; block execution without location contracts. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
