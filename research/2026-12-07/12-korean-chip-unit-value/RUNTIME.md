# RUNTIME — B12 — Korean Semiconductor Export Unit-Value versus Volume Cycle
Proposed only; commands do not exist.
```bash
python -m qmg.research.korean_chip_unit_value.cli validate --config config.yaml
python -m qmg.research.korean_chip_unit_value.cli replay --synthetic --config config.yaml
python -m qmg.research.korean_chip_unit_value.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema HS final code, value USD, quantity/unit, release revision, KRW, firm segment margins, historical mapping. Specific clock: First preliminary/revised release separately; HS mapping and segment weights fixed before period; no subsequent final data in early forecast.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (margin MAE pp, direction accuracy, product coverage), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture HS recode or kg versus units; initial and final vintages differ. No actual runtime or data supplied.
