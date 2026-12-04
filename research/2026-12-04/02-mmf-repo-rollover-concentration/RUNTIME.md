# RUNTIME — Money-Fund Repo Counterparty Rollover Concentration
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = fund series × repo counterparty × disclosed maturity bucket × filing vintage; source rules: Use first public accession or later bulk download timestamp; monthly planning only, no real-time rollover prediction.

```bash
python -m qmg.research.mmf_repo_rollover_concentration.cli validate --config synthetic.yaml
python -m qmg.research.mmf_repo_rollover_concentration.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.mmf_repo_rollover_concentration.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Contraction forecast MAE, concentration, replacement liquidity cost, coverage metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
