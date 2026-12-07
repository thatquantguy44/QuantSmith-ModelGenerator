# RUNTIME — A03 — Borrower-Initiated Return Batch Timing and Relending
Proposed only; commands do not exist.
```bash
python -m qmg.research.borrower_return_batching.cli validate --config config.yaml
python -m qmg.research.borrower_return_batching.cli replay --synthetic --config config.yaml
python -m qmg.research.borrower_return_batching.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema loan_id, return_notice_time, actual_settlement_time, security, shares, relending demand, cutoffs. Specific clock: Predict on received return notice; only settlement confirmation permits new delivery; retain censored outstanding loans.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (idle-share-hours, settlement SLA, net fee, failed deliveries), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture late partial return and cancellation after notice; censored loan still open. No actual runtime or data supplied.
