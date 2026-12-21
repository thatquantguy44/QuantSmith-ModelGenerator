# 02 — Collateral Concentration Denominator-Cliff Stress

**A — Securities finance | US/EU collateralized financing | Priority 96/100 | Proposal only**

Proposed modules (not implemented): qmg.projects.collateral_denominator_cliff.adapter, features, baseline, candidate, evaluate; qmg_core.pit, sources, economics, evidence. Input config: project=collateral-denominator-cliff; decision_at ISO-8601 UTC; domain_keys and units for lot_id, issuer_id, valuation_basis, price, haircut, concentration_cap, scenario_id, withdrawal_status; source_manifest, horizon, train_end, validation_end, holdout_end, seed, cost_config, rights_scope=approved. Timing Recompute after confirmed valuations or approved withdrawals; scenario shocks frozen before validation.
Example future command (not executable today): python -m qmg.run --project collateral-denominator-cliff --config approved.yaml --mode shadow. Outputs run_manifest.json, prediction_or_action_proposals.parquet, evaluation.json and abstentions.jsonl, kept in approved environment. Hard-fail unauthorized fields, missing clocks, invalid constraints and Unrelated asset shock, zero denominator, haircut basis mismatch. No trading API.
