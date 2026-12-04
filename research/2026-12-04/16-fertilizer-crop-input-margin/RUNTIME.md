# RUNTIME — Cross-Border Fertilizer Cost Shock and Crop Input Margin
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = crop × country × season × release vintage; source rules: Monthly public price vintage after release; pre-season nutrient weights; annual USDA values not current foreign application rates.

```bash
python -m qmg.research.fertilizer_crop_input_margin.cli validate --config synthetic.yaml
python -m qmg.research.fertilizer_crop_input_margin.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.fertilizer_crop_input_margin.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Margin MAE, hedge ES, sensitivity to input price, FX and yield metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
