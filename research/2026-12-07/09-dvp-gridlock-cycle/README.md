# DvP Settlement Gridlock Cycle Feasibility
**A09 · Securities finance · US / European securities settlement · 89/100 · design only**
## Research question
Cash and securities dependencies may form cycles that cannot settle individually despite feasible atomic multilateral execution where supported. Decision hypothesis: A permitted atomic-cycle scheduler lowers peak prefunded cash by 10% versus FIFO without increasing late obligations.
## Mathematical specification
min_x max_t Σ_p prefund_p,t + λ Σ_e delay_e; x_e∈{0,1}; each participant cash/securities balances nonnegative before/after atomic batch, deadlines and platform atomicity required.
## Design
Data: obligation edge, cash USD, security ID, shares, deadlines, balances, platform capability, legal netting permission. Availability: At settlement decision use confirmed balances and currently accepted instructions; atomic cycles only when platform explicitly supports them.
Baseline: FIFO with cash prefunding. Candidate: MILP cycle selection with cash and security conservation. Advanced: Rolling horizon decomposition plus adversarial arrival stress.
Metrics: peak prefund, weighted lateness, throughput, invariant violations. Go/no-go: ≥10% lower peak cash with zero additional missed deadlines or conservation violations.
Risk: Payment-system research cannot establish legal DvP batch support; no unilateral netting.. Capacity: Simulated 100–1000 legs; complexity limits and FIFO fallback; no live settlement.
Difficulty: High. Production feasibility: Medium; atomicity approval critical. Publication potential: DvP extension of liquidity-saving optimization.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $160k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $115k, assumed from $50m peak eligible cash × 23 bps annual net opportunity cost. Gross 24-month benefit $153.3k; net ROI -4.2% = (benefit−cost)/cost. At 50% benefit realization ROI -52.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $120.0k.
## Sources and novelty
- [Garratt et al., Auction-based liquidity saving mechanisms (2025)](https://www.bis.org/publications/working-paper-1318-auction-based-liquidity-saving-mechanisms) — Payment-system liquidity-saving mechanism research; DvP securities experiment here is separate. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Garratt, Lu and Tian, How Banks Create Gridlock to Save Liquidity (2023)](https://www.bankofcanada.ca/2023/05/staff-working-paper-2023-26/) — Payment-gridlock empirical work; no implication that arbitrary securities settlement cycles can be netted. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed settlement platform rule/reference data. Permissioned: Approved obligation and liquidity event replay (not in public repository).
Batch 13 contagion tracks failures and Batch 15 compression preserves cash flows; this selects feasible atomic liquidity-saving cycles.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
