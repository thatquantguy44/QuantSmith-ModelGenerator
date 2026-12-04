# WORKFLOW — Money-Fund Repo Counterparty Rollover Concentration
1. Define Diversify funding sources and prearrange replacement capacity before concentrated external maturities. and freeze H1/metric threshold.
2. Capture source snapshots for N-MFP repo holdings, fund family, reported counterparty, maturity, collateral category, fund assets and release timestamp; validate timing: Use first public accession or later bulk download timestamp; monthly planning only, no real-time rollover prediction.
3. Run synthetic negative cases (Treat missing family as unknown; simulate same gross maturity with two different concentrations; remove overlapping funds); quarantine missing/invalid observations.
4. Generate feasible baseline (Total maturing reported repo dollars by bucket) and cost ledger.
5. Train or construct Family-clustered rollover regression plus concentration stress; compare advanced alternative on validation only.
6. Replay same frozen holdout with Contraction forecast MAE, concentration, replacement liquidity cost, coverage; stress Sparse snapshots omit intervening trades; fund family links imperfect; repo amounts may be reported at different granularity; compute actual capacity and costs only with evidence.
7. Gate: 10% MAE improvement; 90% nominal stress interval coverage checked; no unsupported fund-level renewal prediction. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
