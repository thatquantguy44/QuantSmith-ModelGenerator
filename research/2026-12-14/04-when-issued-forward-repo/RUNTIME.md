# RUNTIME — When-Issued Treasury Forward-Start Repo Allocation Risk
A — Securities finance | US Treasury primary market | ID 04
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.when_issued_forward_repo.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state auction announcement and result release, own bid/allocation, forward repo quote, issue-day inventory; decision strictly before result.. Example future commands:
```bash
python -m qmg.research.when_issued_forward_repo.cli validate --config config.yaml
python -m qmg.research.when_issued_forward_repo.cli replay --synthetic --config config.yaml
python -m qmg.research.when_issued_forward_repo.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% cost reduction; fill rate noninferiority within 2pp), exceptions.json (zero award and failed replacement quote), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
