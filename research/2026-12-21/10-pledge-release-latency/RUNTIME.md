# 10 — Post-Maturity Pledge Release Latency and Reuse Readiness

**A — Securities finance | US collateral financing | Priority 88/100 | Proposal only**

Proposed modules (not implemented): qmg.projects.pledge_release_latency.adapter, features, baseline, candidate, evaluate; qmg_core.pit, sources, economics, evidence. Input config: project=pledge-release-latency; decision_at ISO-8601 UTC; domain_keys and units for lot_id, obligation_id, maturity_at, withdrawal_request_at, confirmation_at, restriction_status, balance; source_manifest, horizon, train_end, validation_end, holdout_end, seed, cost_config, rights_scope=approved. Timing Decision at maturity/request; only final confirmations unlock inventory; late amendments update state prospectively.
Example future command (not executable today): python -m qmg.run --project pledge-release-latency --config approved.yaml --mode shadow. Outputs run_manifest.json, prediction_or_action_proposals.parquet, evaluation.json and abstentions.jsonl, kept in approved environment. Hard-fail unauthorized fields, missing clocks, invalid constraints and Maturity without release, rejected withdrawal, collateral reuse rights unclear. No trading API.
