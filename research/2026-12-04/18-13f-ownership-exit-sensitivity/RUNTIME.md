# RUNTIME — 13F Reported Ownership Crowding and Liquidity Exit Sensitivity
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = manager × security × accession × public time; source rules: Actual accession dissemination; quarter-end holdings not immediately public; no inferred current shorts; freeze latest available report.

```bash
python -m qmg.research.13f_ownership_exit_sensitivity.cli validate --config synthetic.yaml
python -m qmg.research.13f_ownership_exit_sensitivity.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.13f_ownership_exit_sensitivity.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Tail loss pinball, market impact prediction, calibration, capacity metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
