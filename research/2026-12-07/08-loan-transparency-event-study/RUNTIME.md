# RUNTIME — A08 — Prospective Loan Transparency and Fee Dispersion Study
Proposed only; commands do not exist.
```bash
python -m qmg.research.loan_transparency_event_study.cli validate --config config.yaml
python -m qmg.research.loan_transparency_event_study.cli replay --synthetic --config config.yaml
python -m qmg.research.loan_transparency_event_study.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema rule scope, actual dissemination timestamp, fee observations, term, security, volume and eligible participants. Specific clock: Freeze eligibility and outcome definition before actual event; public dissemination deferred beyond 24-month horizon under verified order; no pre-event results claimed.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (dispersion ratio, pre-trend test, coverage, participation), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture placebo date, rule scope revision, no public feed, delayed publication. No actual runtime or data supplied.
