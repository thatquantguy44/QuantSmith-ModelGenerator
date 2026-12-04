# RUNTIME — Segment Geography Disclosure Change Detector for Equity Risk
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = issuer × filing accession × segment label × fiscal period; source rules: First public filing dissemination; prior as-of mapping frozen; later recast values only as new information.

```bash
python -m qmg.research.segment_geography_disclosure_change.cli validate --config synthetic.yaml
python -m qmg.research.segment_geography_disclosure_change.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.segment_geography_disclosure_change.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Precision, reconciliation error, false exposure changes, coverage metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
