# RUNTIME — Legal-Parent Concentration Limits under Ownership Uncertainty
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = LEI × effective relationship vintage × exposure date; source rules: Before allocation; use GLEIF snapshot available then and approved effective legal grouping; never infer guarantee from accounting consolidation.

```bash
python -m qmg.research.legal_parent_concentration_bounds.cli validate --config synthetic.yaml
python -m qmg.research.legal_parent_concentration_bounds.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.legal_parent_concentration_bounds.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Seeded breach recall, false escalations, unknown coverage, solver latency metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
