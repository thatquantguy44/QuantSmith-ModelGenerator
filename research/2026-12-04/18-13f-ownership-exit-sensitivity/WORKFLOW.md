# WORKFLOW — 13F Reported Ownership Crowding and Liquidity Exit Sensitivity
1. Define Size liquidity-risk budgets for crowded long holdings after disclosures become public. and freeze H1/metric threshold.
2. Capture source snapshots for 13F original/amended holdings, CUSIP/issuer, corporate actions, manager reporting relationships, market spreads/ADV and delistings; validate timing: Actual accession dissemination; quarter-end holdings not immediately public; no inferred current shorts; freeze latest available report.
3. Run synthetic negative cases (Same gross ownership different overlap, confidential omission, stale amendment, delisted issue); quarantine missing/invalid observations.
4. Generate feasible baseline (Institutional ownership share and ADV) and cost ledger.
5. Train or construct Sparse overlap graph with stale-vintage confidence weights; compare advanced alternative on validation only.
6. Replay same frozen holdout with Tail loss pinball, market impact prediction, calibration, capacity; stress 13F missing shorts, derivatives and nonreporting institutions; double-counted managers, corporate actions; compute actual capacity and costs only with evidence.
7. Gate: 10% lower tail pinball loss after lag controls; no causal forced-sale claim; net risk utility nonnegative. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
