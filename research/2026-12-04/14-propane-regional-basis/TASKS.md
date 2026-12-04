# TASKS — US Regional Propane Inventory Segmentation and Location Basis
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm PADD × weekly release vintage × location quote and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Swap PADD labels, no-flow bottleneck, publication lag, zero liquidity | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement National stock z-score and seasonal basis, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Location-pair error correction with regional stock shocks, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Physical flow constrained state-space model with latent bottleneck only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Basis MAE, hedge RMSE, net cost, tail basis risk with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Stocks may not measure usable inventory; pipeline constraints unobserved; seasonal changes; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_propane_regional_basis_asof; test_propane_regional_basis_baseline; test_propane_regional_basis_negative; test_propane_regional_basis_holdout; test_propane_regional_basis_rights. Definition of done: 10% lower forecast/hedge error and nonnegative net hedge utility after spreads; block execution without location contracts Independent evidence, not narrative completion.
