# RUNTIME — Tax-Aware Multi-Account Equity Rebalancing Under Wash-Sale Constraints
Proposed module qmg.research.equity_tax_aware_rebalance, not implemented. Config: cutoff_utc, source_ids, grain_version, cost_config, constraints, train_window, holdout_window, random_seed, fixture_mode. Input schema: account × lot × daily trade: basis, holdings, purchases within review window, exposure mapping, tax assumptions. Before proposed rebalance using approved current and prior trades; future purchases controlled by explicit policy, not known future prices.
Future CLI examples (not runnable):
```bash
python -m qmg.research.equity_tax_aware_rebalance.cli validate --config config.yaml
python -m qmg.research.equity_tax_aware_rebalance.cli replay --synthetic --config config.yaml
python -m qmg.research.equity_tax_aware_rebalance.cli evaluate --holdout --config config.yaml
```
Output contracts: manifest.json, baseline_metrics.json, candidate_metrics.json, evidence.md; gate After-tax terminal liquidation value, tracking error, violations; ≥10% cost improvement and zero seeded prohibited cases.. Error states SOURCE_BLOCKED, FUTURE_DATA, INVALID_UNITS, INFEASIBLE, INSUFFICIENT_HOLDOUT. Fail closed; no live connectors or credentials.
