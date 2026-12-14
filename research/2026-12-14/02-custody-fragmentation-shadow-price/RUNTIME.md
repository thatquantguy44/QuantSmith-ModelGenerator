# RUNTIME — Custody Account Inventory Fragmentation Shadow Price
A — Securities finance | US and EU custody | ID 02
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.custody_fragmentation_shadow_price.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state account/security balance, permitted transfer path, cutoff, settlement confirmation and obligation; as-of before daily transfer window.. Example future commands:
```bash
python -m qmg.research.custody_fragmentation_shadow_price.cli validate --config config.yaml
python -m qmg.research.custody_fragmentation_shadow_price.cli replay --synthetic --config config.yaml
python -m qmg.research.custody_fragmentation_shadow_price.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% net cost reduction; no unauthorized transfers or new misses), exceptions.json (same CUSIP in segregated account; late transfer), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
