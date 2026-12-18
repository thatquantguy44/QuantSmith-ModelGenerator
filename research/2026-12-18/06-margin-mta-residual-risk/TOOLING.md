# Tooling — Margin Minimum Transfer Amount Residual Risk
**QMG-20261218-06 | A — Securities finance | US/EU bilateral SFT | draft design, not implemented**

Proposed libraries: Decimal, SimPy, numpy, Hypothesis. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.margin_mta_residual_risk: contracts.py (agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled), baseline.py (call whenever eligible threshold reached), model.py (discrete-event residual ledger), policy.py (hard limits), evaluate.py (cost, uncovered ES, reconciliation; threshold equality, negative return, rounding to zero), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test contract rules differ; no discretionary delay of required calls. No implemented interfaces claimed.
