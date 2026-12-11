# RUNTIME — Loan Minimum-Fee and Invoice Aggregation Assurance
Proposed module qmg.research.loan_minimum_fee_invoice, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: invoice group × contract × loan line: accruals, currency, group key, minimum fee, rounding convention, amendments. At invoice generation using effective approved schedule known by cutoff.
Future CLI examples (not runnable):
```bash
python -m qmg.research.loan_minimum_fee_invoice.cli validate --config config.yaml
python -m qmg.research.loan_minimum_fee_invoice.cli replay --synthetic --config config.yaml
python -m qmg.research.loan_minimum_fee_invoice.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Adjustment dollar MAE, exact cent matches; ≥20% fewer verified errors and all seeded boundary cases caught.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
