# RUNTIME — A07 — Standing Settlement Instruction Version-Change Risk Gate
Proposed only; commands do not exist.
```bash
python -m qmg.research.ssi_version_change_risk.cli validate --config config.yaml
python -m qmg.research.ssi_version_change_risk.cli replay --synthetic --config config.yaml
python -m qmg.research.ssi_version_change_risk.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema synthetic SSI key, market, account token, version, effective/received time, approval proof, settlement release status. Specific clock: Compare authenticated records at release time; no backdating verification; retain old and new versions.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (seeded recall, benign false escalations, review latency), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture stale authenticated instruction, duplicate change, missing second approval. No actual runtime or data supplied.
