# RUNTIME — Index Reconstitution Borrow-Imbalance Event Study
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = security × announcement vintage × session; source rules: At 08:00 ET use previous disseminated membership lists and prior-close loan snapshots; December 4 evening update unavailable this morning; decision before market open.

```bash
python -m qmg.research.index_reconstitution_borrow_imbalance.cli validate --config synthetic.yaml
python -m qmg.research.index_reconstitution_borrow_imbalance.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.index_reconstitution_borrow_imbalance.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, MAE, utilization calibration, eligible fill rate, net fee opportunity cost metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
