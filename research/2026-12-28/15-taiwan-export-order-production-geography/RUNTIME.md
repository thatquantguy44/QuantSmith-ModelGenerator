# Taiwan export orders production-location bridge

Q27-15 | B — Domestic & Global Markets | Taiwan macro and Asian electronics equities

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `taiwan_export_order_production_geography.adapter`, `taiwan_export_order_production_geography.baseline`, `taiwan_export_order_production_geography.candidate`, `taiwan_export_order_production_geography.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27115, cost scenario, holdout IDs. Domain computation: D_t=sum_s O_s,t*w_s,v; O product-sector order value, w latest published domestic production share in [0,1]; foreign component O-D. Predict industrial output growth with distributed lags; no firm allocation from aggregate shares.

Future commands only (will not run until implemented):
```sh
python -m taiwan_export_order_production_geography.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m taiwan_export_order_production_geography.evals --config research-config.json --seed 27115
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On A new production share cannot be applied to prior decision vintages. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
