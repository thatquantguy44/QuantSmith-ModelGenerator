# RUNTIME — Indonesia Nickel Intermediate-to-Class-1 Conversion Bottleneck
B — Domestic/global quant | Indonesia/global metals | ID 12
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.indonesia_nickel_conversion.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state annual USGS production vintage, project start/ramp announcements, grade inventory, spreads; after actual release only.. Example future commands:
```bash
python -m qmg.research.indonesia_nickel_conversion.cli validate --config config.yaml
python -m qmg.research.indonesia_nickel_conversion.cli replay --synthetic --config config.yaml
python -m qmg.research.indonesia_nickel_conversion.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% lower holdout spread or margin MAE; mass-balance error≤1%), exceptions.json (zero conversion capacity despite abundant ore), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
