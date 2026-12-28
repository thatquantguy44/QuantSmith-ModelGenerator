# Treasury futures cheapest-to-deliver switch-aware DV01 hedge

Q27-16 | B — Domestic & Global Markets | US rates futures and bond portfolios

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `treasury_futures_ctd_switch_hedge.adapter`, `treasury_futures_ctd_switch_hedge.baseline`, `treasury_futures_ctd_switch_hedge.candidate`, `treasury_futures_ctd_switch_hedge.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27116, cost scenario, holdout IDs. Domain computation: min_x sum_s p_s (DV01_port,s - x*DV01_ctd(s)/CF_ctd(s))^2 + lambda*c*abs(x-x0); x integer futures contracts with consistent par scaling; c cost, CF conversion factor, p scenario weights; CTD chosen by minimum delivery cost including carry; margin and position caps.

Future commands only (will not run until implemented):
```sh
python -m treasury_futures_ctd_switch_hedge.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m treasury_futures_ctd_switch_hedge.evals --config research-config.json --seed 27116
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On Scenario shifts CTD to different duration; single-bond assumption must fail fixture. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
