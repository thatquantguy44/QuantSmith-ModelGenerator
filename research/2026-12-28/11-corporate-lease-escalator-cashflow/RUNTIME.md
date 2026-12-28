# US operating-lease CPI escalator exposure

Q27-11 | B — Domestic & Global Markets | US retail and logistics equities/credit

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `corporate_lease_escalator_cashflow.adapter`, `corporate_lease_escalator_cashflow.baseline`, `corporate_lease_escalator_cashflow.candidate`, `corporate_lease_escalator_cashflow.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27111, cost scenario, holdout IDs. Domain computation: DeltaRent_s=sum_b A_b r_b [clip(beta_b*pi_s,floor_b,cap_b)]*eligible_fraction_b; A area, r base rent per area, beta CPI linkage, pi inflation, floors/caps contractual growth, fraction reset within horizon. Fixed and variable components separate; no assumed clause when absent.

Future commands only (will not run until implemented):
```sh
python -m corporate_lease_escalator_cashflow.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m corporate_lease_escalator_cashflow.evals --config research-config.json --seed 27111
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On Fixed rent with no CPI clause must not be labeled floating; unknown cap returns interval. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
