# TASKS — Cross-Border Fertilizer Cost Shock and Crop Input Margin
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm crop × country × season × release vintage and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Zero fertilizer exposure, outdated price survey rejected, exchange conversion, yield drought | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Crop-price-only margin proxy, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Structural input-output margin scenario with lagged procurement, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Bayesian hierarchical pass-through and stochastic input substitution only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Margin MAE, hedge ES, sensitivity to input price, FX and yield with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress World Bank benchmark differs from farmgate cost; annual weights, subsidies and currency distort pass-through; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_fertilizer_crop_input_margin_asof; test_fertilizer_crop_input_margin_baseline; test_fertilizer_crop_input_margin_negative; test_fertilizer_crop_input_margin_holdout; test_fertilizer_crop_input_margin_rights. Definition of done: 10% improvement with pre-season data; zero invented foreign nutrient quantities; no trading claim absent executable inputs Independent evidence, not narrative completion.
