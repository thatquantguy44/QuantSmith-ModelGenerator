# WORKFLOW — Index Reconstitution Borrow-Imbalance Event Study
1. Define Reserve or release lendable shares around announced membership changes. and freeze H1/metric threshold.
2. Capture source snapshots for Membership list vintage, old/new weights, historical float, shares on loan, available shares, fee, eligible locate requests, prices; validate timing: At 08:00 ET use previous disseminated membership lists and prior-close loan snapshots; December 4 evening update unavailable this morning; decision before market open.
3. Run synthetic negative cases (Placebo announcements; reverse signed flow; exclude final-list edits from earlier runs); quarantine missing/invalid observations.
4. Generate feasible baseline (Trailing 20-session utilization by security) and cost ledger.
5. Train or construct Local matched event panel with signed flow proxy and pretrend tests; compare advanced alternative on validation only.
6. Replay same frozen holdout with MAE, utilization calibration, eligible fill rate, net fee opportunity cost; stress Index eligibility endogeneity and float changes; AUM proxies not actual flows; sparse independent events; compute actual capacity and costs only with evidence.
7. Gate: 10% lower MAE on held-out reconstitutions and noninferior eligible fill rate; zero inventory violations. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
