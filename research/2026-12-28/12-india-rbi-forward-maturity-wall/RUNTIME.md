# India RBI forward FX maturity-wall and hedge risk

Q27-12 | B — Domestic & Global Markets | India INR and local rates

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `india_rbi_forward_maturity_wall.adapter`, `india_rbi_forward_maturity_wall.baseline`, `india_rbi_forward_maturity_wall.candidate`, `india_rbi_forward_maturity_wall.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27112, cost scenario, holdout IDs. Domain computation: z_t=(S_short,<=1m - S_long,<=1m)/max(reserves_t,epsilon); Q_tau(|r_INR,t+h|)=a+b*z_t+c*X_t; S USD forward sale/purchase stocks (positive magnitudes), reserves in USD, r INR return; do not equate net forward stock with imminent cash settlement.

Future commands only (will not run until implemented):
```sh
python -m india_rbi_forward_maturity_wall.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m india_rbi_forward_maturity_wall.evals --config research-config.json --seed 27112
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On A large long forward position must reverse the signed pressure measure, not be treated as sale. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
