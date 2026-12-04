# RUNTIME — US Inventory-Sales Disagreement and Earnings Margin Compression
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = sector × release month × issuer reporting quarter; source rules: First release date only; September MTIS released November 17; never map quarter-end to availability; issuer fundamentals before decision.

```bash
python -m qmg.research.us_inventory_sales_margin.cli validate --config synthetic.yaml
python -m qmg.research.us_inventory_sales_margin.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.us_inventory_sales_margin.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Margin MAE, directional accuracy, calibration, cost-adjusted overlay metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
