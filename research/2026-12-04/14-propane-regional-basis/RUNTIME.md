# RUNTIME — US Regional Propane Inventory Segmentation and Location Basis
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = PADD × weekly release vintage × location quote; source rules: Use weekly publication timestamp, not week-ending date; hedge after release and quote refresh.

```bash
python -m qmg.research.propane_regional_basis.cli validate --config synthetic.yaml
python -m qmg.research.propane_regional_basis.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.propane_regional_basis.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Basis MAE, hedge RMSE, net cost, tail basis risk metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
