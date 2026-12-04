# RUNTIME — Matched-Book Security-Specific Quantity Gap Control
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = security × book × decision timestamp; source rules: After confirmed inventory events, before proposed borrow/return; quotes must be executable at action size.

```bash
python -m qmg.research.matched_book_quantity_gap.cli validate --config synthetic.yaml
python -m qmg.research.matched_book_quantity_gap.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.matched_book_quantity_gap.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Net replacement cost, uncovered duration, fill rate, tail shortage metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
