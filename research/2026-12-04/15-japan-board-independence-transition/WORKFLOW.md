# WORKFLOW — Japan Board Independence Transition and Capital Allocation Persistence
1. Define Identify governance transitions for fundamental research and risk-adjusted cash-flow monitoring. and freeze H1/metric threshold.
2. Capture source snapshots for JPX board composition reports, original publication time, ownership, financials, capex, delisting records, local returns; validate timing: First visible report after nightly update; archive historical versions, never reconstruct from latest-only search; next local session.
3. Run synthetic negative cases (Future director disclosure placebo, unchanged boards, delisted companies, translation mismatch); quarantine missing/invalid observations.
4. Generate feasible baseline (Lagged ROIC and industry medians) and cost ledger.
5. Train or construct Staggered matched event study with pretrend diagnostics; compare advanced alternative on validation only.
6. Replay same frozen holdout with ROIC/capex MAE, pretrends, effect persistence, net overlay; stress Reverse causality; company self-selection, translation lag, JPX latest-version search bias; compute actual capacity and costs only with evidence.
7. Gate: 10% MAE gain and acceptable pretrends; no causal claim under failed overlap or identification. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
