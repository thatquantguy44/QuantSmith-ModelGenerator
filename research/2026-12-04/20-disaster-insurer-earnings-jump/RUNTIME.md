# RUNTIME — Declared Disaster Exposure and Property Insurer Earnings Jump Risk
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = insurer × state × declaration vintage × reporting period; source rules: Use first publication snapshot, not incident date; hold exposure weights from pre-event filing; label outcomes only after insurer report.

```bash
python -m qmg.research.disaster_insurer_earnings_jump.cli validate --config synthetic.yaml
python -m qmg.research.disaster_insurer_earnings_jump.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.disaster_insurer_earnings_jump.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Brier, calibration, tail earnings error, option hedge economics metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
