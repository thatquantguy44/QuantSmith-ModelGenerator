# WORKFLOW — Offshore Corporate Issuance Nationality Misclassification Risk
1. Define Improve country risk screening by mapping issuer nationality and currency before sovereign/sector credit limits. and freeze H1/metric threshold.
2. Capture source snapshots for BIS IDS residence/nationality series, maturities, currencies, FX and credit spread proxies, country GDP and rates; validate timing: Use public BIS vintage release, not reference quarter; next eligible local market decision.
3. Run synthetic negative cases (Offshore conduit scenario, currency valuation shock, zero denominator, no hedge assumption); quarantine missing/invalid observations.
4. Generate feasible baseline (Residence-only debt ratio and macro controls) and cost ledger.
5. Train or construct Hierarchical panel local projection using residence-nationality gaps; compare advanced alternative on validation only.
6. Replay same frozen holdout with Spread forecast MAE, rank stability, coverage, hedge-adjusted economic test; stress Nationality is parent domicile not guarantee; FX denomination not unhedged exposure; aggregate face values; compute actual capacity and costs only with evidence.
7. Gate: 10% out-of-sample MAE improvement and robust results under FX valuation adjustment; no trade without executable spreads. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
