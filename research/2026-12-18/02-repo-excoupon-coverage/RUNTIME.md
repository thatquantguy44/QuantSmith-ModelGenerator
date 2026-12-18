# Proposed runtime — Repo Ex-Coupon Collateral Coverage Discontinuity
**QMG-20261218-02 | A — Securities finance | US/UK bonds | draft design, not implemented**

Not implemented. Planned config: run_id, as_of_utc, source_ids, geography=US/UK bonds, unit=repo_excoupon_coverage, source_license_class, seed, train/holdout windows, costs, constraints, output_dir; model-specific inputs bond, coupon schedule, price convention, ex-date, receivable status, haircut; as-of approved terms and marks before margin run.

Example future commands (not executable now):
```bash
python -m qmg.research.repo_excoupon_coverage.cli validate --config config.yaml
python -m qmg.research.repo_excoupon_coverage.cli replay --synthetic --config config.yaml
python -m qmg.research.repo_excoupon_coverage.cli evaluate --holdout --config config.yaml
```
Outputs: manifest with source/version/hash, baseline and candidate metrics (false alerts, missed deficits and cent reconciliation; negative AI where allowed and double count fixtures), evidence ledger, review. Fail closed SOURCE_UNLICENSED, FUTURE_LEAKAGE, INFEASIBLE, MISSING_COST, INSUFFICIENT_HOLDOUT. Budget CPU/memory and latency after implementation; no production runtime.
