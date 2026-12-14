# RUNTIME — Exclusive Securities-Lending Mandate Bid Valuation
A — Securities finance | US and European fund lending | ID 09
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.exclusive_lending_mandate_bid.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state public fund reports, mandate terms, historical loan opportunity and revenue, guarantee/fees; bid clock prior to award.. Example future commands:
```bash
python -m qmg.research.exclusive_lending_mandate_bid.cli validate --config config.yaml
python -m qmg.research.exclusive_lending_mandate_bid.cli replay --synthetic --config config.yaml
python -m qmg.research.exclusive_lending_mandate_bid.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% reduction in loss-making simulated awards; participation within 5pp), exceptions.json (zero eligible demand; owner recall stress), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
