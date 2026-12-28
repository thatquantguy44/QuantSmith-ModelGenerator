# French nuclear availability revision and power hedge

Q27-13 | B — Domestic & Global Markets | France and adjacent European power markets

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `france_nuclear_availability_revisions.adapter`, `france_nuclear_availability_revisions.baseline`, `france_nuclear_availability_revisions.candidate`, `france_nuclear_availability_revisions.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27113, cost scenario, holdout IDs. Domain computation: z_t,h=sum_u [A_u,t(h)-A_u,t-1(h)]; spread_h=a+b*z_t,h+c*load_forecast+d*fuel+e; A expected MW per unit for delivery h, aggregate comparable MW; hedge size constrained by approved exposure and executable liquidity.

Future commands only (will not run until implemented):
```sh
python -m france_nuclear_availability_revisions.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m france_nuclear_availability_revisions.evals --config research-config.json --seed 27113
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On An outage extension announced after decision cannot alter earlier forecast. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
