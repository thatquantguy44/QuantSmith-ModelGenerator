# RUNTIME — A05 — Beneficial-Owner Lending Mandate Effective-Date Drift
Proposed only; commands do not exist.
```bash
python -m qmg.research.owner_mandate_effective_drift.cli validate --config config.yaml
python -m qmg.research.owner_mandate_effective_drift.cli replay --synthetic --config config.yaml
python -m qmg.research.owner_mandate_effective_drift.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema mandate version, signed/received/effective timestamps, rule scope, grandfather flag, loan origination and status. Specific clock: Evaluate at origination and every effective rule transition using only received signed versions; future effective amendments are not retroactive.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (seeded violation recall, false flags, rule provenance completeness), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture future-dated restriction with grandfathered legacy loan; ambiguous exception. No actual runtime or data supplied.
