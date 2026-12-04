# TASKS — US Inventory-Sales Disagreement and Earnings Margin Compression
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm sector × release month × issuer reporting quarter and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Use placebo future release, inflation shock, delisted issuer, missing COGS | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Trailing issuer gross margin and sector growth, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Mixed-frequency panel regression with sector random effects, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare State-space restocking vs involuntary inventory decomposition only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Margin MAE, directional accuracy, calibration, cost-adjusted overlay with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Nominal price inflation, compositional changes, current-vintage revisions; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_us_inventory_sales_margin_asof; test_us_inventory_sales_margin_baseline; test_us_inventory_sales_margin_negative; test_us_inventory_sales_margin_holdout; test_us_inventory_sales_margin_rights. Definition of done: 10% holdout MAE improvement and sign stability across demand regimes; no lookahead Independent evidence, not narrative completion.
