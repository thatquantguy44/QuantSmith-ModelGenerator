# TOOLING — Exclusive Securities-Lending Mandate Bid Valuation
A — Securities finance | US and European fund lending | ID 09
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Suggested packages: pymc,numpy,scipy; exact versions, transitive dependencies and hashes to be pinned in implementation after tests. No packages installed here.
Proposed shared adapters: qmg_core.sources.register(source_id,license), qmg_core.pit.snapshot(as_of), qmg_core.units.validate(record), qmg_core.evals.compare(paired). Domain package qmg.research.exclusive_lending_mandate_bid: contracts.py for public fund reports, mandate terms, historical loan opportunity and revenue, guarantee/fees; bid clock prior to award.; baseline.py for trailing average revenue less flat buffer; model.py for hierarchical cash-flow simulation; eval.py for ≥10% reduction in loss-making simulated awards; participation within 5pp; fixtures.py for zero eligible demand; owner recall stress. Separate licensed/private connectors; no credentials or vendor payloads in repo. Log numerical tolerances and memory. Reuse opportunity: Risk-adjusted valuation of exclusive lending franchise.
