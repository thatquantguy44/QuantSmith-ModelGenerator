# Tooling — SOMA Small-Value Exercise Demand Decontamination
**QMG-20261218-04 | A — Securities finance | US Treasury lending | draft design, not implemented**

Proposed libraries: Polars, DuckDB, statsmodels, scikit-learn. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.soma_exercise_decontamination: contracts.py (operation_id,CUSIP,submission,acceptance,availability,type,announcement and result time; version amended dates; abstain on unknown type), baseline.py (pool operations by date), model.py (tagged quantile forecast), policy.py (hard limits), evaluate.py (alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test voluntary participants not whole market; public availability may be incomplete. No implemented interfaces claimed.
