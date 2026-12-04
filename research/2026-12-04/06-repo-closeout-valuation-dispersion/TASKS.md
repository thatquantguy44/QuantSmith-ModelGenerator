# TASKS — Bilateral Repo Default Closeout Valuation Dispersion
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm agreement × security × quote timestamp × executable size and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Crossed/stale bids, missing agreement scope, sign reversal, invalid quote size, no market case | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Last available midpoint with standard spread, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Size-stratified quote interval and constrained signed valuation, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Robust liquidation schedule with liquidity impact and price uncertainty only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Absolute pricing error, interval coverage, audit evidence completeness with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Defaults rare; stressed trade sample selection; hypothetical bids not executable; legal terms differ; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_repo_closeout_valuation_dispersion_asof; test_repo_closeout_valuation_dispersion_baseline; test_repo_closeout_valuation_dispersion_negative; test_repo_closeout_valuation_dispersion_holdout; test_repo_closeout_valuation_dispersion_rights. Definition of done: 15% lower error and 85–95% empirical coverage on independent episodes; zero unsupported legal valuations Independent evidence, not narrative completion.
