# RUNTIME — B19 — International ETF Holiday Fair-Value Hedge Error
Proposed only; commands do not exist.
```bash
python -m qmg.research.international_etf_holiday_nav.cli validate --config config.yaml
python -m qmg.research.international_etf_holiday_nav.cli replay --synthetic --config config.yaml
python -m qmg.research.international_etf_holiday_nav.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema ETF quotes, public holdings snapshots, official NAV methodology, local calendars/closes, FX and proxy futures. Specific clock: Freeze as-of holdings and local market close; only proxy moves observed before decision; next open is outcome, not feature.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (next-open hedge RMSE, interval coverage, net spread cost), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture US holiday/local market open, daylight saving, already fair-valued official NAV. No actual runtime or data supplied.
