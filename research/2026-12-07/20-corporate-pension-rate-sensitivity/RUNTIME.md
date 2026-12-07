# RUNTIME — B20 — US Corporate Defined-Benefit Pension Discount-Rate Exposure
Proposed only; commands do not exist.
```bash
python -m qmg.research.corporate_pension_rate_sensitivity.cli validate --config config.yaml
python -m qmg.research.corporate_pension_rate_sensitivity.cli replay --synthetic --config config.yaml
python -m qmg.research.corporate_pension_rate_sensitivity.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema as-filed pension note assets/liabilities, discount rate, sensitivities, planned contributions, asset mix, yield/returns. Specific clock: At filing accession; do not use later amended note; current yield scenario not realized future cash flow; holdout next annual contribution.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (contribution MAE USD scaled by assets, stress ranking, extraction accuracy), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture multiple plans, negative funded status, duration absent, non-US plan mix. No actual runtime or data supplied.
