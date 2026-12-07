# RUNTIME — B17 — UK Gilt LDI Nonlinear Duration-Liquidity Feedback
Proposed only; commands do not exist.
```bash
python -m qmg.research.gilt_ldi_convexity_stress.cli validate --config config.yaml
python -m qmg.research.gilt_ldi_convexity_stress.cli replay --synthetic --config config.yaml
python -m qmg.research.gilt_ldi_convexity_stress.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema nominal/real gilt curves, swap DV01 proxies, stress buffer scenarios, market depth and historical liquidity. Specific clock: BoE curves only after published following-day update; no use of same-day future public curve; stress scenarios use as-of exposures.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (tail exceedance calibration, stress yield error, sensitivity), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture negative cash, illiquid sale cap, nonconvergent feedback. No actual runtime or data supplied.
