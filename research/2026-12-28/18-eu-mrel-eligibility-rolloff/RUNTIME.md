# EU bank MREL eligibility roll-off and non-call spread

Q27-18 | B — Domestic & Global Markets | European bank senior nonpreferred credit

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `eu_mrel_eligibility_rolloff.adapter`, `eu_mrel_eligibility_rolloff.baseline`, `eu_mrel_eligibility_rolloff.candidate`, `eu_mrel_eligibility_rolloff.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27118, cost scenario, holdout IDs. Domain computation: H_t=E_t-R_t; E_t=sum_i N_i I(eligible_i(t))+approved capital; R requirement in same currency/basis; for issuer decision model P(noncall_i)=logit(a+b*H_t+c*refinancing_cost+X); N nominal; eligibility and legal permission separately verified.

Future commands only (will not run until implemented):
```sh
python -m eu_mrel_eligibility_rolloff.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m eu_mrel_eligibility_rolloff.evals --config research-config.json --seed 27118
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On A bond eligible today falls below residual-maturity requirement before maturity; do not assume automatic redemption. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
