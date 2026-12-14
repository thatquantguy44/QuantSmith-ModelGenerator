# TOOLING — Fixed-Term Securities Loan Break-Fee Pricing
A — Securities finance | US and UK equity lending | ID 06
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Suggested packages: lifelines,pymc,numpy; exact versions, transitive dependencies and hashes to be pinned in implementation after tests. No packages installed here.
Proposed shared adapters: qmg_core.sources.register(source_id,license), qmg_core.pit.snapshot(as_of), qmg_core.units.validate(record), qmg_core.evals.compare(paired). Domain package qmg.research.term_loan_break_fee: contracts.py for signed term, break schedule, quote date, fee and return completion histories; estimate only from contracts available at quote.; baseline.py for fixed-term premium using historical mean life; model.py for competing-risk survival with contract payoff; eval.py for ≥10% lower net contribution MAE; calibrated termination Brier; fixtures.py for nonbreakable term and zero-break-fee contract. Separate licensed/private connectors; no credentials or vendor payloads in repo. Log numerical tolerances and memory. Reuse opportunity: Contract optionality and endogenous term duration.
