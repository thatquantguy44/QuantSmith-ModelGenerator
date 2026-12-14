# RUNTIME — Repo Novation Leg-Level Exposure Transition
A — Securities finance | US Treasury repo | ID 01
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.repo_novation_leg_exposure.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state leg_id, original counterparty, CCP acceptance, effective guarantee, collateral and rejection events; action before exposure report using received and effective clocks.. Example future commands:
```bash
python -m qmg.research.repo_novation_leg_exposure.cli validate --config config.yaml
python -m qmg.research.repo_novation_leg_exposure.cli replay --synthetic --config config.yaml
python -m qmg.research.repo_novation_leg_exposure.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (zero seeded premature offsets; ≥20% fewer false alerts at unchanged recall), exceptions.json (end leg accepted while start leg is not; late reversal), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
