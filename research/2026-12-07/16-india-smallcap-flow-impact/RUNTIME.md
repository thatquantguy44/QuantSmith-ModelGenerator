# RUNTIME — B16 — India Small-Cap Mutual Fund Flow Pressure and Exit Costs
Proposed only; commands do not exist.
```bash
python -m qmg.research.india_smallcap_flow_impact.cli validate --config config.yaml
python -m qmg.research.india_smallcap_flow_impact.cli replay --synthetic --config config.yaml
python -m qmg.research.india_smallcap_flow_impact.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema AMFI release category flows, fund-level flows/AUM, lagged disclosed holdings, ADV, quotes, fees. Specific clock: Only published monthly reports and previously available holdings; fund-level missingness not imputed from aggregate as fact.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (pinball loss, tail alert recall, realized slippage), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture flow release after month end; dissolved fund; stale holdings. No actual runtime or data supplied.
