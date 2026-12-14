# RUNTIME — Fixed-Term Securities Loan Break-Fee Pricing
A — Securities finance | US and UK equity lending | ID 06
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.term_loan_break_fee.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state signed term, break schedule, quote date, fee and return completion histories; estimate only from contracts available at quote.. Example future commands:
```bash
python -m qmg.research.term_loan_break_fee.cli validate --config config.yaml
python -m qmg.research.term_loan_break_fee.cli replay --synthetic --config config.yaml
python -m qmg.research.term_loan_break_fee.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% lower net contribution MAE; calibrated termination Brier), exceptions.json (nonbreakable term and zero-break-fee contract), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
