# Split-rating collateral eligibility transition

Q27-07 | A — Securities Finance | US/EU corporate bond collateral

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `collateral_rating_disagreement_transition.adapter`, `collateral_rating_disagreement_transition.baseline`, `collateral_rating_disagreement_transition.candidate`, `collateral_rating_disagreement_transition.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27107, cost scenario, holdout IDs. Domain computation: min_x c*x+E[p*(R-V_s(x))_+]; V_s=sum_i q_i v_i h_i^adj I(approved_rule(ratings_i,s)); x replacements; q quantity, v price, h^adj haircut multiplier, R required value; eligible substitutes, issuer limits and coverage mandatory.

Future commands only (will not run until implemented):
```sh
python -m collateral_rating_disagreement_transition.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m collateral_rating_disagreement_transition.evals --config research-config.json --seed 27107
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On Two agencies disagree and mandate uses lower rating; engine must obey mandate not average. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
