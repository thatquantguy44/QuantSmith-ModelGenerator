# WORKFLOW — Treasury Tax-Flow Reserve Drain and Repo Tail Alerts
1. Define Adjust next-session funding contingency buffer after public cash-flow surprises. and freeze H1/metric threshold.
2. Capture source snapshots for Daily TGA receipts/outlays, H.4.1 reserve vintages, OFR repo rates, policy/calendar controls, bid/ask proxy; validate timing: DTS ordinarily next-business-day by 16:00 ET; H.4.1 Thursday afternoon; OFR cleared/tri-party lags; next available session only.
3. Run synthetic negative cases (Shift release forward illegally and require rejection; holiday lag; placebo unrelated cash categories); quarantine missing/invalid observations.
4. Generate feasible baseline (Calendar dummy plus lagged spread quantile) and cost ledger.
5. Train or construct Quantile regression with flow surprise relative to rolling seasonal expectation; compare advanced alternative on validation only.
6. Replay same frozen holdout with Pinball loss, coverage, false alarms, economic contingency cost; stress Treasury cash flows endogenous to debt management; reserve data weekly, not intraday; calendar confounding; compute actual capacity and costs only with evidence.
7. Gate: 10% lower held-out pinball loss and coverage within ±3 percentage points; risk alert only if tradability unverified. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
