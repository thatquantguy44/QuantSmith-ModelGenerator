# RUNTIME — Settlement Cancel/Replace Race Replay
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = settlement intent × instruction version × event arrival order; source rules: Validate at message receipt; use ingestion time for knowledge and authoritative sequence for state; late events replayed without retrospective decisions.

```bash
python -m qmg.research.settlement_cancel_replace_race.cli validate --config synthetic.yaml
python -m qmg.research.settlement_cancel_replace_race.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.settlement_cancel_replace_race.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Duplicate economic instructions, false blocks, retry precision, p99 latency metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
