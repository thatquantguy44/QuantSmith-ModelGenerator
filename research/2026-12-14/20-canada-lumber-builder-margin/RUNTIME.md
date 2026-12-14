# RUNTIME — Canadian Lumber Producer Price Pass-Through to US Builders
B — Domestic/global quant | Canada/US equities and lumber | ID 20
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.canada_lumber_builder_margin.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state StatCan monthly IPPI vintages, US builder filings/contract inputs, FX and lumber quotes; decision after release and before earnings.. Example future commands:
```bash
python -m qmg.research.canada_lumber_builder_margin.cli validate --config config.yaml
python -m qmg.research.canada_lumber_builder_margin.cli replay --synthetic --config config.yaml
python -m qmg.research.canada_lumber_builder_margin.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% margin MAE improvement with holdout issuer coverage≥70%), exceptions.json (index base change and CAD conversion orientation), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
