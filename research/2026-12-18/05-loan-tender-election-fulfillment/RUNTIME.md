# Proposed runtime — Voluntary Tender Election Fulfillment on Open Loans
**QMG-20261218-05 | A — Securities finance | US/EU equity lending | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US/EU equity lending, unit=loan_tender_election_fulfillment, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline.

Example future commands (not executable now):
```bash
python -m qmg.research.loan_tender_election_fulfillment.cli validate --config config.yaml
python -m qmg.research.loan_tender_election_fulfillment.cli replay --synthetic --config config.yaml
python -m qmg.research.loan_tender_election_fulfillment.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (weighted unmet, expense, deadlines; revoked election and revised cutoff), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
