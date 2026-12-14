# RUNTIME — Daylight Overdraft Cost Attribution for SFT Settlement
A — Securities finance | US Fedwire-linked settlement | ID 05
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.daylight_credit_attribution.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state timestamped payment and securities settlement cash flows, collateralized capacity, approved tariff; compute after events, optimize before next queue cutoff.. Example future commands:
```bash
python -m qmg.research.daylight_credit_attribution.cli validate --config config.yaml
python -m qmg.research.daylight_credit_attribution.cli replay --synthetic --config config.yaml
python -m qmg.research.daylight_credit_attribution.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (reconcile total cost within 1%; ≥5% reduction in simulated controllable fee), exceptions.json (offsetting credits arrive before versus after debit), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
