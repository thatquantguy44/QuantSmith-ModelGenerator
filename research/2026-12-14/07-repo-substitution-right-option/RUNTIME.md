# RUNTIME — Repo Collateral Substitution Right Option Premium
A — Securities finance | US and European repo | ID 07
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Proposed module `qmg.research.repo_substitution_right_option.cli`; no executable implementation. Config: run_id, source_ids, available_at, train/holdout windows, seed, cost_config, constraints, data units; domain state agreement right and notice period, eligible collateral state, forward carry, substitution fee and observed quotes; freeze initial information before trade.. Example future commands:
```bash
python -m qmg.research.repo_substitution_right_option.cli validate --config config.yaml
python -m qmg.research.repo_substitution_right_option.cli replay --synthetic --config config.yaml
python -m qmg.research.repo_substitution_right_option.cli evaluate --holdout --config config.yaml
```
Outputs: manifest.json, source_ledger.json, paired_metrics.json (≥10% lower cost forecast MAE; option value≥0 under free exercise), exceptions.json (no eligible replacement and prohibited substitution), report.md. Fail closed on RIGHTS_BLOCKED, CLOCK_UNKNOWN, UNIT_INVALID, INFEASIBLE, INSUFFICIENT_SAMPLE. No live write adapters. Runtime performance thresholds to be benchmarked on synthetic fixtures.
