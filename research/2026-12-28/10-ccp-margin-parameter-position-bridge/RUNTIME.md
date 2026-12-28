# Cleared SFT margin parameter-versus-position change attribution

Q27-10 | A — Securities Finance | US/EU cleared securities financing

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `ccp_margin_parameter_position_bridge.adapter`, `ccp_margin_parameter_position_bridge.baseline`, `ccp_margin_parameter_position_bridge.candidate`, `ccp_margin_parameter_position_bridge.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27110, cost scenario, holdout IDs. Domain computation: M(P,theta); phi_P=0.5*[M(P1,t0)-M(P0,t0)+M(P1,t1)-M(P0,t1)]; phi_theta=DeltaM-phi_P; P portfolio, theta approved parameter/model version. If counterfactual valuations unavailable return unidentified residual; same units and model scope.

Future commands only (will not run until implemented):
```sh
python -m ccp_margin_parameter_position_bridge.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m ccp_margin_parameter_position_bridge.evals --config research-config.json --seed 27110
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On If old model executable unavailable, label residual rather than invent old valuation. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
