# RUNTIME — Bilateral Repo Default Closeout Valuation Dispersion
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = agreement × security × quote timestamp × executable size; source rules: Freeze contract and information available at authorized valuation time; later fills separate validation labels.

```bash
python -m qmg.research.repo_closeout_valuation_dispersion.cli validate --config synthetic.yaml
python -m qmg.research.repo_closeout_valuation_dispersion.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.repo_closeout_valuation_dispersion.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Absolute pricing error, interval coverage, audit evidence completeness metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
