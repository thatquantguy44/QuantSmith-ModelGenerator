# Treasury Cash–Futures Cross-Margin Offset Decay
**A06 · Securities finance · US eligible CME–FICC accounts · 92/100 · design only**
## Research question
Margin offsets can change as futures roll, basis widens or hedge DV01 drifts; today's margin saving can vanish under stress. Decision hypothesis: Stress-aware offset monitoring reduces projected peak collateral shortfall by 10% versus fixed offset percentages at equal hedge exposure.
## Mathematical specification
ΔIM_s=IMcash_s+IMfut_s−IMjoint_s in USD; choose hedge h to min E[funding(IMjoint)]+λ ES95(shortfall); |DV01cash+h DV01fut|≤ε, approved accounts/limits only.
## Design
Data: positions, DV01, contract expiry, margin estimates by scenario, eligible account/version, liquidity buffers. Availability: Only published method and authorized calculator snapshots available at decision; stress before roll, not hindsight parameters.
Baseline: Static offset haircut and DV01 hedge. Candidate: Scenario offset decay surface and constrained hedge. Advanced: Robust multi-period roll/hedge optimization.
Metrics: peak shortfall ES, margin prediction error, residual DV01. Go/no-go: ≥10% lower peak shortfall ES with same DV01 tolerance and no eligibility violation.
Risk: Actual CCP algorithms/account approvals are not public; estimates cannot certify margin.. Capacity: Read-only shadow estimator; model risk and member access gate; include roll spreads.
Difficulty: High. Production feasibility: Medium; depends on member estimates. Publication potential: Dynamic margin offset sensitivity.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $175k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $130k, assumed from $100m eligible liquidity buffer × 13 bps annual net funding saving. Gross 24-month benefit $173.3k; net ROI -1.0% = (benefit−cost)/cost. At 50% benefit realization ROI -50.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $131.3k.
## Sources and novelty
- [DTCC CME–FICC cross-margining](https://www.dtcc.com/products-and-services/clearing-settlement-services/fixed-income-clearing-corporation-ficc/government-securities-division-gsd/cme-ficc-cross-margining-program) — Describes eligible Treasury/futures offsets and end-user launch April 2026; actual access and model inputs require approval. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [OFR repo release](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate cleared and tri-party series are generally delayed one and two days respectively, preliminary daily update at 3 PM; not executable quotes. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed Treasury/futures prices and margin estimates. Permissioned: Approved clearing member calculator outputs, hedge and margin histories (not in public repository).
Batch 14 clearing access/duplicate margin and Batch 18 attribution differ: time-varying cross-product offset erosion under roll stress.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
