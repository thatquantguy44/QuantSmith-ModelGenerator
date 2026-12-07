# RUNTIME — A01 — SFT Netting-Opinion Expiry and Exposure Bounds
Proposed only; commands do not exist.
```bash
python -m qmg.research.netting_opinion_expiry.cli validate --config config.yaml
python -m qmg.research.netting_opinion_expiry.cli replay --synthetic --config config.yaml
python -m qmg.research.netting_opinion_expiry.cli evaluate --holdout --config config.yaml
```
Config: run_id, as_of_utc, source_ids, source_license, immutable vintage, decision_clock, train/holdout, costs, capacity_limits, seed, output_dir; domain schema agreement_version, jurisdiction, entity, opinion_effective/expiry, product_scope, signed_exposure_usd, approval_id. Specific clock: Before every limit check, only signed opinions received by t; never backfill a subsequently approved opinion.
Outputs: run_manifest.json, source_ledger.json, matched_baseline.json, candidate_metrics.json (unsupported-offset recall, false escalation rate, exposure bound width), gate_result.json, reviewer.md. Fail closed with FUTURE_DATA, RIGHTS_BLOCKED, INFEASIBLE, MISSING_COST or INSUFFICIENT_SAMPLE. Fixture expired opinion with future-dated renewal; two affiliates under separate agreements. No actual runtime or data supplied.
