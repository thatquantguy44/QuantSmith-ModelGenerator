# RUNTIME — A06 — Treasury Cash–Futures Cross-Margin Offset Decay
Proposed only; commands do not exist.
```bash
python -m qmg.research.cross_margin_offset_decay.cli validate --config config.yaml
python -m qmg.research.cross_margin_offset_decay.cli replay --synthetic --config config.yaml
python -m qmg.research.cross_margin_offset_decay.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema positions, DV01, contract expiry, margin estimates by scenario, eligible account/version, liquidity buffers. Specific clock: Only published method and authorized calculator snapshots available at decision; stress before roll, not hindsight parameters.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (peak shortfall ES, margin prediction error, residual DV01), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture roll into new contract with different duration and offset revoked. No actual runtime or data supplied.
