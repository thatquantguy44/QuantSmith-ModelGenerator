# 05 — Securities-Lending Benchmark Self-Inclusion Bias

**A — Securities finance | US/EU equity lending | Priority 93/100 | Proposal only**

Proposed modules (not implemented): qmg.projects.lending_benchmark_self_inclusion.adapter, features, baseline, candidate, evaluate; qmg_core.pit, sources, economics, evidence. Input config: project=lending-benchmark-self-inclusion; decision_at ISO-8601 UTC; domain_keys and units for security_id, date, fee, weight, approved peer cohort, coverage, own contribution, fee convention; source_manifest, horizon, train_end, validation_end, holdout_end, seed, cost_config, rights_scope=approved. Timing Peer snapshots as originally disseminated, not revised constituents; exclude evaluated participant only when permitted.
Example future command (not executable today): python -m qmg.run --project lending-benchmark-self-inclusion --config approved.yaml --mode shadow. Outputs run_manifest.json, prediction_or_action_proposals.parquet, evaluation.json and abstentions.jsonl, kept in approved environment. Hard-fail unauthorized fields, missing clocks, invalid constraints and Single contributor, unknown weights, cash rebate sign mismatch. No trading API.
