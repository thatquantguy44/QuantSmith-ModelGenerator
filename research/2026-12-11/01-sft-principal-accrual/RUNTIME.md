# RUNTIME — Settlement-Aware SFT Principal Accrual Reconstruction
Proposed module qmg.research.sft_principal_accrual, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: trade ID × settlement leg × day: signed cash, quantities, contractual accrual start/end basis, correction versions, rate and invoice. At daily close use confirmed events and approved terms recorded before close; later correction produces a new version.
Future CLI examples (not runnable):
```bash
python -m qmg.research.sft_principal_accrual.cli validate --config config.yaml
python -m qmg.research.sft_principal_accrual.cli replay --synthetic --config config.yaml
python -m qmg.research.sft_principal_accrual.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Dollar MAE and exception precision; ≥25% lower adjudicated absolute error and 100% seeded principal errors detected.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
