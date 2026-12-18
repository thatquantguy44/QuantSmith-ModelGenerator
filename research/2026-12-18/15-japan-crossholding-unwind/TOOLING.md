# Tooling — Japanese Cross-Shareholding Unwind and Free-Float Supply
**QMG-20261218-15 | B — Domestic/global quantitative research | Japan equities | draft design, not implemented**

Proposed libraries: Polars, networkx, lxml, linearmodels. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.japan_crossholding_unwind: contracts.py (issuer,holder,report,share count,classification,release,split; freeze ownership and listing universe at decision), baseline.py (lagged turnover + announcement flag), model.py (bitemporal ownership graph panel), policy.py (hard limits), evaluate.py (MAE, edge precision; merger/split/placebo), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test transfer/reclassification not necessarily sale. No implemented interfaces claimed.
