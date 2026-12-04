# WORKFLOW — Legal-Parent Concentration Limits under Ownership Uncertainty
1. Define Escalate collateral or counterparty exposure limits robustly across legally plausible group mappings. and freeze H1/metric threshold.
2. Capture source snapshots for LEI relationship and exception codes, effective/record times, approved limit groups, exposures, legal overrides; validate timing: Before allocation; use GLEIF snapshot available then and approved effective legal grouping; never infer guarantee from accounting consolidation.
3. Run synthetic negative cases (Parent change, missing LEI, multiple plausible parents, invalid guarantee inference); quarantine missing/invalid observations.
4. Generate feasible baseline (Immediate LEI limit check plus manual review) and cost ledger.
5. Train or construct Interval graph grouping and robust limit test; compare advanced alternative on validation only.
6. Replay same frozen holdout with Seeded breach recall, false escalations, unknown coverage, solver latency; stress Accounting ownership not legal risk group; orphan/suppressed records; stale links; compute actual capacity and costs only with evidence.
7. Gate: 100% seeded breach recall; 20% fewer false escalations versus all-unknown-worst-case; zero unapproved automatic passes. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
