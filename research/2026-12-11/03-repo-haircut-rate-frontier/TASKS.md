# TASKS — Repo Haircut–Rate Joint Quote Frontier
All tasks BLOCKED pending implementation; evidence must be linked to close.
| Task | Work | Acceptance |
|---|---|---|
| T01 | Verify entitlement and schema for RFQ × simultaneous quote pair: cash, collateral value, haircut convention, executable rate, term, fees, risk terms | REQ-001, AC-001 |
| T02 | Implement clock fixture: Before quote expiry; only alternatives executable at identical decision time. | Reject future and duplicate records |
| T03 | Build Lowest eligible rate | REQ-002, AC-002 independent reference |
| T04 | Implement Cost-normalized Pareto frontier | REQ-003, AC-003 reproducible candidate |
| T05 | Stress Negative haircut or alternative convention, expired quote, package/netting confounding; reject invalid conversion. | Negative fixture and failure report |
| T06 | Evaluate Net cost per cash dollar, quote coverage; ≥5% improvement, no higher approved risk or legal violations. | REQ-004, AC-004 signed holdout evidence |
| T07 | Review access, costs and configuration hash | NFR-001, AC-005 |
Planned tests: test_repo_haircut_rate_frontier_asof, test_repo_haircut_rate_frontier_baseline, test_repo_haircut_rate_frontier_negative, test_repo_haircut_rate_frontier_holdout. None executed.
