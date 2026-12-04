# WORKFLOW — Matched-Book Security-Specific Quantity Gap Control
1. Define Choose permitted borrow/return adjustments to limit uncovered security-specific share gaps. and freeze H1/metric threshold.
2. Capture source snapshots for Shares lent/borrowed, owned eligible supply, contractual return rights, borrow quote sizes, restrictions, event timestamps; validate timing: After confirmed inventory events, before proposed borrow/return; quotes must be executable at action size.
3. Run synthetic negative cases (Zero inventory, borrow termination, quote capacity shock, locked restricted stock); quarantine missing/invalid observations.
4. Generate feasible baseline (Fixed maximum uncovered shares per security) and cost ledger.
5. Train or construct Convex asymmetric replacement cost inventory controller; compare advanced alternative on validation only.
6. Replay same frozen holdout with Net replacement cost, uncovered duration, fill rate, tail shortage; stress Borrow quote selection, hidden owner recalls; shared lots double-counted; compute actual capacity and costs only with evidence.
7. Gate: 10% reduction in replacement cost; no deterioration in fill beyond 1pp; zero unapproved shortfalls. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
