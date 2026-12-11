# RUNTIME — Stock Split Loan Entitlement Quantity Reconciliation
Proposed module qmg.research.loan_split_entitlement, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: loan × event × allocation: official ratio numerator/denominator, effective date, receipt, entitlement, fractional disposition, corrections. At event notice for provisional check; final reconciliation only when confirmed allocation available.
Future CLI examples (not runnable):
```bash
python -m qmg.research.loan_split_entitlement.cli validate --config config.yaml
python -m qmg.research.loan_split_entitlement.cli replay --synthetic --config config.yaml
python -m qmg.research.loan_split_entitlement.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate 100% seeded mismatches, ≥25% fewer false escalations, zero duplicate claims.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
