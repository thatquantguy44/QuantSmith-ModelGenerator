# RUNTIME — Coffee Crop-Year Revision and Calendar Carry
B — Domestic/global quant | Brazil/Vietnam/global coffee | ID 18
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.coffee_crop_revision_carry.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state USDA report prior and current released vintages, crop year, export and inventory, futures quotes; December 16 release unavailable today; use actual release clock.. Example future commands:
```bash
python -m qmg.research.coffee_crop_revision_carry.cli validate --config config.yaml
python -m qmg.research.coffee_crop_revision_carry.cli replay --synthetic --config config.yaml
python -m qmg.research.coffee_crop_revision_carry.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% lower holdout MAE; positive after-cost paper economics required for trading), exceptions.json (unreleased report and revised crop-year mapping), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
