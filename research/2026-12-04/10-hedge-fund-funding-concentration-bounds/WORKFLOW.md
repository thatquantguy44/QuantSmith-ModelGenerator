# WORKFLOW — Hedge-Fund Financing Concentration Partial-Identification Monitor
1. Define Flag periods when aggregate funding vulnerability bounds widen enough to warrant scenario review. and freeze H1/metric threshold.
2. Capture source snapshots for OFR Form PF aggregate leverage/counterparty metrics, SCOOS credit terms, sponsored repo aggregates, stress target; validate timing: Only monthly/quarterly public release vintage; no bilateral reconstruction or current-position claims.
3. Run synthetic negative cases (Two latent allocations with same marginals; wide-bound negative control; missing segment); quarantine missing/invalid observations.
4. Generate feasible baseline (Trailing aggregate gross leverage percentile) and cost ledger.
5. Train or construct Linear/conic partial-identification bounds and stress flag; compare advanced alternative on validation only.
6. Replay same frozen holdout with Stress recall at fixed false alarm rate, bound width, calibration, lead time; stress Aggregate definitions change, rare events, mixed frequency and ecological fallacy; compute actual capacity and costs only with evidence.
7. Gate: 10pp better stress recall at same alert rate over independent holdout episodes or classify inconclusive; no point exposures. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
