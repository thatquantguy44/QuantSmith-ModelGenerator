# RUNTIME — US Hospital Reimbursement Exposure and Credit Margins
B — Domestic/global quant | US healthcare credit/equities | ID 19
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.hospital_reimbursement_exposure.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state CMS cost report publication, facility-to-issuer history, rule effective dates and releases, financials; freeze exposure prior to rule announcement.. Example future commands:
```bash
python -m qmg.research.hospital_reimbursement_exposure.cli validate --config config.yaml
python -m qmg.research.hospital_reimbursement_exposure.cli replay --synthetic --config config.yaml
python -m qmg.research.hospital_reimbursement_exposure.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% margin MAE improvement; ≥98% mapping precision), exceptions.json (facility sold before effective date; duplicate hospital), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
