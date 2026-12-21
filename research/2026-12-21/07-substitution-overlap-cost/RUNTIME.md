# 07 — Repo Substitution In-Flight Collateral Overlap Cost

**A — Securities finance | US DVP and bilateral repo | Priority 91/100 | Proposal only**

Proposed modules (not implemented): qmg.projects.substitution_overlap_cost.adapter, features, baseline, candidate, evaluate; qmg_core.pit, sources, economics, evidence. Input config: project=substitution-overlap-cost; decision_at ISO-8601 UTC; domain_keys and units for substitution_id, original_lot, replacement_lot, reserve/settle/release times, coverage, transfer fee, cutoffs; source_manifest, horizon, train_end, validation_end, holdout_end, seed, cost_config, rights_scope=approved. Timing Only confirmed release/settlement states and available cutoff rules; no assumed instant swap.
Example future command (not executable today): python -m qmg.run --project substitution-overlap-cost --config approved.yaml --mode shadow. Outputs run_manifest.json, prediction_or_action_proposals.parquet, evaluation.json and abstentions.jsonl, kept in approved environment. Hard-fail unauthorized fields, missing clocks, invalid constraints and Late original release, replacement fail, duplicate events, missing finality. No trading API.
