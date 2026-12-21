# 04 — Shared Settlement-Agent Concentration Stress

**A — Securities finance | US cleared and bilateral repo | Priority 94/100 | Proposal only**

Proposed modules (not implemented): qmg.projects.settlement_agent_common_dependency.adapter, features, baseline, candidate, evaluate; qmg_core.pit, sources, economics, evidence. Input config: project=settlement-agent-common-dependency; decision_at ISO-8601 UTC; domain_keys and units for obligation_id, confirmed_agent_id, route_share, notional, capacity, service_status, delay_label; source_manifest, horizon, train_end, validation_end, holdout_end, seed, cost_config, rights_scope=approved. Timing Agent mappings must be known and authorized before stress date; incident outcomes are labels.
Example future command (not executable today): python -m qmg.run --project settlement-agent-common-dependency --config approved.yaml --mode shadow. Outputs run_manifest.json, prediction_or_action_proposals.parquet, evaluation.json and abstentions.jsonl, kept in approved environment. Hard-fail unauthorized fields, missing clocks, invalid constraints and Missing agent mapping, double-counted routes, capacity breach. No trading API.
