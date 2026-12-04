# WORKFLOW — Bilateral Repo Default Closeout Valuation Dispersion
1. Define Provide an independently reviewed range for contractual closeout amounts and valuation evidence. and freeze H1/metric threshold.
2. Capture source snapshots for Contract version and base currency, positions, quote sizes, timestamps, fills, costs and notice/valuation windows; validate timing: Freeze contract and information available at authorized valuation time; later fills separate validation labels.
3. Run synthetic negative cases (Crossed/stale bids, missing agreement scope, sign reversal, invalid quote size, no market case); quarantine missing/invalid observations.
4. Generate feasible baseline (Last available midpoint with standard spread) and cost ledger.
5. Train or construct Size-stratified quote interval and constrained signed valuation; compare advanced alternative on validation only.
6. Replay same frozen holdout with Absolute pricing error, interval coverage, audit evidence completeness; stress Defaults rare; stressed trade sample selection; hypothetical bids not executable; legal terms differ; compute actual capacity and costs only with evidence.
7. Gate: 15% lower error and 85–95% empirical coverage on independent episodes; zero unsupported legal valuations. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
