# RUNTIME — SFT Confirmation Unit and Quotation Semantics Validator
A — Securities finance | US and international SFT | ID 08
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.sft_confirmation_unit_validator.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state paired confirmation fields and versioned schema plus approved convention definitions; validate at receipt before booking.. Example future commands:
```bash
python -m qmg.research.sft_confirmation_unit_validator.cli validate --config config.yaml
python -m qmg.research.sft_confirmation_unit_validator.cli replay --synthetic --config config.yaml
python -m qmg.research.sft_confirmation_unit_validator.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (100% seeded unit error detection; ≥25% lower false breaks), exceptions.json (100 bp vs 1%; price per 100 vs per 1; haircut vs initial margin), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
