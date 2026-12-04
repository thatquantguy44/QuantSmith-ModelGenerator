# TASKS — Hedge-Fund Financing Concentration Partial-Identification Monitor
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm public release vintage × aggregate segment × quarter/month and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Two latent allocations with same marginals; wide-bound negative control; missing segment | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Trailing aggregate gross leverage percentile, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Linear/conic partial-identification bounds and stress flag, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Distributionally robust correlated funding scenarios with break detection only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Stress recall at fixed false alarm rate, bound width, calibration, lead time with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Aggregate definitions change, rare events, mixed frequency and ecological fallacy; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_hedge_fund_funding_concentration_bounds_asof; test_hedge_fund_funding_concentration_bounds_baseline; test_hedge_fund_funding_concentration_bounds_negative; test_hedge_fund_funding_concentration_bounds_holdout; test_hedge_fund_funding_concentration_bounds_rights. Definition of done: 10pp better stress recall at same alert rate over independent holdout episodes or classify inconclusive; no point exposures Independent evidence, not narrative completion.
