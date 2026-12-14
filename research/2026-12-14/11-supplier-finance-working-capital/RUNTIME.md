# RUNTIME — Supplier-Finance Adjusted Working-Capital Quality
B — Domestic/global quant | US equities and credit | ID 11
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.supplier_finance_working_capital.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state filings/accession, AP, COGS, disclosed obligations and classification, cash flows; first dissemination then next session.. Example future commands:
```bash
python -m qmg.research.supplier_finance_working_capital.cli validate --config config.yaml
python -m qmg.research.supplier_finance_working_capital.cli replay --synthetic --config config.yaml
python -m qmg.research.supplier_finance_working_capital.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% lower Brier; ≥98% extraction precision on adjudicated spans), exceptions.json (obligation outside AP; amended filing arrives later), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
