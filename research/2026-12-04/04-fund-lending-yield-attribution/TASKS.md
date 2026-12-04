# TASKS — Fund Securities-Lending Yield Opportunity Attribution
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm fund series × fiscal year × holding disclosure vintage and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Delisted funds, zero-report versus missing, fiscal year shift, no-holdings counterfactual | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Style median lending revenue per NAV, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Hierarchical partial pooling and composition-adjusted residuals, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Partial identification of lendable fraction with uncertainty decomposition only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Weighted MAE, interval coverage, residual stability, matched-style error with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Unobserved restrictions and revenue conventions; N-CEN schema gap; reporting selection and survivorship; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_fund_lending_yield_attribution_asof; test_fund_lending_yield_attribution_baseline; test_fund_lending_yield_attribution_negative; test_fund_lending_yield_attribution_holdout; test_fund_lending_yield_attribution_rights. Definition of done: 10% MAE improvement in held-out fund families; no attribution to fee or utilization without actual supporting data Independent evidence, not narrative completion.
