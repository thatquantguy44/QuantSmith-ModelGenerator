# RUNTIME — Euro-Area Bank Lending Standards and SME Equity Credit Sensitivity
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = issuer × country × quarterly release vintage; source rules: Use October 27, 2026 Q3 release only after dissemination; firm debt composition available from preceding public filing; next-session earliest action.

```bash
python -m qmg.research.euro_sme_credit_standards.cli validate --config synthetic.yaml
python -m qmg.research.euro_sme_credit_standards.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.euro_sme_credit_standards.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Brier score, calibration, earnings risk, net risk-adjusted overlay metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
