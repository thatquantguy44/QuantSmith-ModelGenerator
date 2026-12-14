# TOOLING — Sponsored Repo Contingent Guaranty Cost Allocation
A — Securities finance | US centrally cleared Treasury repo | ID 10
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Suggested packages: numpy,scipy,cvxpy; exact versions, transitive dependencies and hashes to be pinned in implementation after tests. No packages installed here.
Proposed shared adapters: qmg_core.sources.register(source_id,license), qmg_core.pit.snapshot(as_of), qmg_core.units.validate(record), qmg_core.evals.compare(paired). Domain package qmg.research.sponsor_guaranty_cost: contracts.py for sponsor agreement, member rules, positions, stress loss and approved resource costs; decision before pricing from then-current terms.; baseline.py for flat basis-point surcharge; model.py for marginal scenario expected loss; eval.py for ≥10% lower heldout stress cost MAE; reconciled portfolio charge within 1%; fixtures.py for two offsetting trades and guarantee termination. Separate licensed/private connectors; no credentials or vendor payloads in repo. Log numerical tolerances and memory. Reuse opportunity: Contingent sponsorship economics.
