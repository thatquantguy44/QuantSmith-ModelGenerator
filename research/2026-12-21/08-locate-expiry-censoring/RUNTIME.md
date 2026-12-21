# 08 — Locate Request Expiry Censoring and Latent Demand Lifetime

**A — Securities finance | US stock loan | Priority 90/100 | Proposal only**

Proposed modules (not implemented): qmg.projects.locate_expiry_censoring.adapter, features, baseline, candidate, evaluate; qmg_core.pit, sources, economics, evidence. Input config: project=locate-expiry-censoring; decision_at ISO-8601 UTC; domain_keys and units for request_id, open_at, explicit_cancel_at, fill_at, administrative_expiry_at, followup_label, requested_qty; source_manifest, horizon, train_end, validation_end, holdout_end, seed, cost_config, rights_scope=approved. Timing Feature cutoff at request arrival or decision; subsequent reopen and cancellation are labels, not predictors.
Example future command (not executable today): python -m qmg.run --project locate-expiry-censoring --config approved.yaml --mode shadow. Outputs run_manifest.json, prediction_or_action_proposals.parquet, evaluation.json and abstentions.jsonl, kept in approved environment. Hard-fail unauthorized fields, missing clocks, invalid constraints and Expiry followed by fill, duplicate request, informative expiry. No trading API.
