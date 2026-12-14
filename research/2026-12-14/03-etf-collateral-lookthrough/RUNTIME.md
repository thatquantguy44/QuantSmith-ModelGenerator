# RUNTIME — ETF Collateral Look-Through Issuer Concentration
A — Securities finance | US and European noncash collateral | ID 03
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.etf_collateral_lookthrough.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state fund holding vintage and disclosure time, collateral lots, issuer mapping, approved limits; decide before acceptance; stale holdings remain intervals.. Example future commands:
```bash
python -m qmg.research.etf_collateral_lookthrough.cli validate --config config.yaml
python -m qmg.research.etf_collateral_lookthrough.cli replay --synthetic --config config.yaml
python -m qmg.research.etf_collateral_lookthrough.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (100% seeded breach recall; ≥15% fewer false positives; reconcile weights), exceptions.json (two ETFs share issuer; unknown residual all in capped issuer), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
