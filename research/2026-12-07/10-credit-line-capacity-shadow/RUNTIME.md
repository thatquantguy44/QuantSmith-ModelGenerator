# RUNTIME — A10 — Counterparty Credit-Line Capacity Allocation under Loan Demand
Proposed only; commands do not exist.
```bash
python -m qmg.research.credit_line_capacity_shadow.cli validate --config config.yaml
python -m qmg.research.credit_line_capacity_shadow.cli replay --synthetic --config config.yaml
python -m qmg.research.credit_line_capacity_shadow.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema loan request, available inventory, fee, stressed marginal exposure coefficient, approved line and usage, response outcome. Specific clock: At request arrival only approved current limits and observed quote; include rejects, cancellations and future-demand uncertainty.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (net contribution USD, credit usage, fill rate, opportunity regret), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture line reduced before quote expiry, concurrent requests, no eligible capacity. No actual runtime or data supplied.
