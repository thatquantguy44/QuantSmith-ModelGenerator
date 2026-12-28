# Mexico fuel excise stimulus and inflation pass-through

Q27-14 | B — Domestic & Global Markets | Mexico macro, local inflation-linked rates and FX

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `mexico_fuel_tax_pass_through.adapter`, `mexico_fuel_tax_pass_through.baseline`, `mexico_fuel_tax_pass_through.candidate`, `mexico_fuel_tax_pass_through.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27114, cost scenario, holdout IDs. Domain computation: net_tax_t=statutory_IEPS_t-stimulus_t; Delta p_t=a+b Delta wholesale_t+c Delta net_tax_t+d FX_t+e; all pesos/liter on matching fuel grade; estimate CPI contribution via then-published weights, not assume full pass-through.

Future commands only (will not run until implemented):
```sh
python -m mexico_fuel_tax_pass_through.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m mexico_fuel_tax_pass_through.evals --config research-config.json --seed 27114
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On Diesel stimulus must not be applied to gasoline or wrong effective week. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
