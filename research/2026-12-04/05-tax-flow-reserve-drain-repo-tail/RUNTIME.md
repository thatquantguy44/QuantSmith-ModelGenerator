# RUNTIME — Treasury Tax-Flow Reserve Drain and Repo Tail Alerts
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = publication event × next eligible session; source rules: DTS ordinarily next-business-day by 16:00 ET; H.4.1 Thursday afternoon; OFR cleared/tri-party lags; next available session only.

```bash
python -m qmg.research.tax_flow_reserve_drain_repo_tail.cli validate --config synthetic.yaml
python -m qmg.research.tax_flow_reserve_drain_repo_tail.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.tax_flow_reserve_drain_repo_tail.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Pinball loss, coverage, false alarms, economic contingency cost metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
