# WORKFLOW — Declared Disaster Exposure and Property Insurer Earnings Jump Risk
1. Define Set research alerts and earnings-event risk budgets for insurers with disclosed geographic exposures. and freeze H1/metric threshold.
2. Capture source snapshots for FEMA declarations/assistance, insurer disclosed geographic premiums, reported catastrophe loss and announcement times, options prices if licensed; validate timing: Use first publication snapshot, not incident date; hold exposure weights from pre-event filing; label outcomes only after insurer report.
3. Run synthetic negative cases (Zero exposure state, amendment lag, duplicate declaration, severity absent, delisted insurer); quarantine missing/invalid observations.
4. Generate feasible baseline (Nationwide event count plus trailing loss ratio) and cost ledger.
5. Train or construct Exposure-weighted hierarchical event classifier; compare advanced alternative on validation only.
6. Replay same frozen holdout with Brier, calibration, tail earnings error, option hedge economics; stress Administrative declaration selection, geographic exposure incomplete, policy coverage/reinsurance unknown; compute actual capacity and costs only with evidence.
7. Gate: 10% Brier improvement; no declaration-to-insured-loss causal assumption; no trading claim without quotes. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
