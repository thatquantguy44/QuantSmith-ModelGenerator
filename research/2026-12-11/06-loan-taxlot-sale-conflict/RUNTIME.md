# RUNTIME — Lendable Tax-Lot Sale Conflict Allocator
Proposed module qmg.research.loan_taxlot_sale_conflict, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: account × lot × security: cost basis, holding period, on-loan quantity, availability, sale instruction, approved tax policy. At approved sale instruction; use only predecision lot and loan states; no future gains or final recall confirmation.
Future CLI examples (not runnable):
```bash
python -m qmg.research.loan_taxlot_sale_conflict.cli validate --config config.yaml
python -m qmg.research.loan_taxlot_sale_conflict.cli replay --synthetic --config config.yaml
python -m qmg.research.loan_taxlot_sale_conflict.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Net modeled cost, settlement misses, tax-rule violations; ≥5% reduction and zero seeded eligibility breaches.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
