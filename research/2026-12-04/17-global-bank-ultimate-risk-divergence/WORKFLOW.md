# WORKFLOW — Global Bank Ultimate-Risk Transfer Divergence
1. Define Adjust country stress concentration using both consolidated risk bases without assuming guarantees are complete. and freeze H1/metric threshold.
2. Capture source snapshots for BIS consolidated banking series by risk basis, claims categories, reporting breaks, currency, sovereign/financial sector spreads; validate timing: BIS public quarterly release only; verify risk-basis series definitions and same universe before comparison.
3. Run synthetic negative cases (Mismatched claim sector, zero denominator, reporting-system change, sign inversion); quarantine missing/invalid observations.
4. Generate feasible baseline (Immediate-counterparty claim share) and cost ledger.
5. Train or construct Matched series panel with normalized risk-transfer difference; compare advanced alternative on validation only.
6. Replay same frozen holdout with Country stress rank error, ES scenario sensitivity, coverage; stress Aggregate reporting breaks, guarantees incomplete, nationality vs residence confusion; compute actual capacity and costs only with evidence.
7. Gate: 10% rank-error reduction; no comparison on mismatched universes; report bounds where data missing. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
