# RUNTIME — Hedge-Fund Financing Concentration Partial-Identification Monitor
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = public release vintage × aggregate segment × quarter/month; source rules: Only monthly/quarterly public release vintage; no bilateral reconstruction or current-position claims.

```bash
python -m qmg.research.hedge_fund_funding_concentration_bounds.cli validate --config synthetic.yaml
python -m qmg.research.hedge_fund_funding_concentration_bounds.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.hedge_fund_funding_concentration_bounds.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Stress recall at fixed false alarm rate, bound width, calibration, lead time metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
