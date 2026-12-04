# RUNTIME — Global Bank Ultimate-Risk Transfer Divergence
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = reporting banking system × counterparty country × quarterly vintage; source rules: BIS public quarterly release only; verify risk-basis series definitions and same universe before comparison.

```bash
python -m qmg.research.global_bank_ultimate_risk_divergence.cli validate --config synthetic.yaml
python -m qmg.research.global_bank_ultimate_risk_divergence.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.global_bank_ultimate_risk_divergence.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Country stress rank error, ES scenario sensitivity, coverage metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
