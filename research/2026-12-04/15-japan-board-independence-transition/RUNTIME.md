# RUNTIME — Japan Board Independence Transition and Capital Allocation Persistence
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = listed company × governance report version × fiscal period; source rules: First visible report after nightly update; archive historical versions, never reconstruct from latest-only search; next local session.

```bash
python -m qmg.research.japan_board_independence_transition.cli validate --config synthetic.yaml
python -m qmg.research.japan_board_independence_transition.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.japan_board_independence_transition.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, ROIC/capex MAE, pretrends, effect persistence, net overlay metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
