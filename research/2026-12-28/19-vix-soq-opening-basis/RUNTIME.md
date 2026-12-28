# VIX settlement SOQ versus opening-index hedge basis

Q27-19 | B — Domestic & Global Markets | US volatility derivatives

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `vix_soq_opening_basis.adapter`, `vix_soq_opening_basis.baseline`, `vix_soq_opening_basis.candidate`, `vix_soq_opening_basis.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27119, cost scenario, holdout IDs. Domain computation: b_t=SOQ_t-VIX_open,t; Q_tau(b_t|X_pre)=a+b*X_pre; X pre-settlement option quote coverage/spreads and term structure; hedge x minimizes E[(L_s-x H_s)^2]+c|x| subject to approved positions and margin. Settlement prices labels only.

Future commands only (will not run until implemented):
```sh
python -m vix_soq_opening_basis.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m vix_soq_opening_basis.evals --config research-config.json --seed 27119
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On A delayed opening option may not have a pre-auction executable price; abstain instead of forward fill. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
