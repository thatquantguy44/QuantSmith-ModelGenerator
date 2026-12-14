# RUNTIME — Sponsored Repo Contingent Guaranty Cost Allocation
A — Securities finance | US centrally cleared Treasury repo | ID 10
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.sponsor_guaranty_cost.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state sponsor agreement, member rules, positions, stress loss and approved resource costs; decision before pricing from then-current terms.. Example future commands:
```bash
python -m qmg.research.sponsor_guaranty_cost.cli validate --config config.yaml
python -m qmg.research.sponsor_guaranty_cost.cli replay --synthetic --config config.yaml
python -m qmg.research.sponsor_guaranty_cost.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% lower heldout stress cost MAE; reconciled portfolio charge within 1%), exceptions.json (two offsetting trades and guarantee termination), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
