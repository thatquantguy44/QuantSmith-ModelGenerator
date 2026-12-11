# RUNTIME — Securities-Lending Fee Currency Translation Attribution
Proposed module qmg.research.lending_fee_fx_attribution, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: loan × currency × day: local accrual, reporting FX source, conversion policy, booking and corrections. At daily reporting cut use only rates actually published/approved; later FX fixes create new snapshots.
Future CLI examples (not runnable):
```bash
python -m qmg.research.lending_fee_fx_attribution.cli validate --config config.yaml
python -m qmg.research.lending_fee_fx_attribution.cli replay --synthetic --config config.yaml
python -m qmg.research.lending_fee_fx_attribution.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate Residual dollars and exception precision; ≥90% residual reduction, exact synthetic identity to cent.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
