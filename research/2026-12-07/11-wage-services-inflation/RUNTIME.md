# RUNTIME — B11 — Euro-Area Signed Wage Agreement Coverage and Services Inflation
Proposed only; commands do not exist.
```bash
python -m qmg.research.wage_services_inflation.cli validate --config config.yaml
python -m qmg.research.wage_services_inflation.cli replay --synthetic --config config.yaml
python -m qmg.research.wage_services_inflation.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema wage tracker release vintage, coverage, smoothed/unsmoothed wages, HICP flash/final, productivity, country. Specific clock: After tracker public release, forecast future HICP; separate flash/final and freeze vintage; horizon coverage not realized wage data.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (MAE pp, interval coverage, country holdout stability), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture later agreement backfilled into old vintage; low coverage at far horizon. No actual runtime or data supplied.
