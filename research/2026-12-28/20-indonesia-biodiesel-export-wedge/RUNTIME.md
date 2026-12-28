# Indonesia biodiesel mandate palm oil exportable surplus

Q27-20 | B — Domestic & Global Markets | Indonesia / Malaysian palm oil, global edible-oil and commodity FX risk

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `indonesia_biodiesel_export_wedge.adapter`, `indonesia_biodiesel_export_wedge.baseline`, `indonesia_biodiesel_export_wedge.candidate`, `indonesia_biodiesel_export_wedge.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27120, cost scenario, holdout IDs. Domain computation: X_s=max(0,Q_s+S0_s-Food_s-Other_s-B_s/k_s-S1_s); B biodiesel liters actually produced, k liters per tonne feedstock, Q production, S stocks, all other terms tonnes; X exportable surplus bound, not actual exports; constrain all flows nonnegative and physically feasible.

Future commands only (will not run until implemented):
```sh
python -m indonesia_biodiesel_export_wedge.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m indonesia_biodiesel_export_wedge.evals --config research-config.json --seed 27120
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On Mandate is 50% but realized blend lower: model must not force announced demand. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
