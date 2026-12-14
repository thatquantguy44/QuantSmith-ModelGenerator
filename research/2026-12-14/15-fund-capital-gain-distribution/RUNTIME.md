# RUNTIME — Mutual Fund Capital-Gain Distribution Tax Drag Nowcast
B — Domestic/global quant | US taxable fund allocation | ID 15
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.fund_capital_gain_distribution.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state fund filings, announced estimates and dates, distribution outcomes, NAV, turnover; use only public announcements available before allocation.. Example future commands:
```bash
python -m qmg.research.fund_capital_gain_distribution.cli validate --config config.yaml
python -m qmg.research.fund_capital_gain_distribution.cli replay --synthetic --config config.yaml
python -m qmg.research.fund_capital_gain_distribution.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% lower MAE and calibrated 80% interval coverage; no leakage), exceptions.json (announcement after decision; zero distribution fund), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
