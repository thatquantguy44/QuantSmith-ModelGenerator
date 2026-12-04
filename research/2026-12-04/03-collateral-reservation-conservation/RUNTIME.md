# RUNTIME — Collateral Reservation Conservation and Double-Pledge Proof
Design only; commands illustrative, not executable in this repository.

Config: `as_of_utc, decision_at, source_ids, license_class, vintage_ids, market_calendar, grain, train_window, holdout_window, cost_model, risk_limits, seed, output_dir`. Grain = custody lot × legal account × event ID × sequence; source rules: Before accepting each proposed reservation; only confirmed prior settlement/release events can increase usable balance.

```bash
python -m qmg.research.collateral_reservation_conservation.cli validate --config synthetic.yaml
python -m qmg.research.collateral_reservation_conservation.cli replay --fixture-mode --config synthetic.yaml
python -m qmg.research.collateral_reservation_conservation.cli evaluate --holdout --config approved.yaml
```

Expected outputs: schema report, source/claim ledger, baseline and candidate decisions, Unauthorized allocations, false blocks, replay reproducibility, p99 validation latency metrics, manifest, risk/negative test results, review status. No raw private artifacts in public repo. Fail with SOURCE_RIGHTS_BLOCKED, MISSING_AVAILABILITY, INFEASIBLE, INSUFFICIENT_HOLDOUT or EVIDENCE_MISSING. Runtime must never infer rights or bypass human review.
