# Counterparty Credit-Line Capacity Allocation under Loan Demand
**A10 · Securities finance · Global institutional securities lending · 88/100 · design only**
## Research question
High-fee transactions can consume scarce approved credit capacity and crowd out better risk-adjusted opportunities. Decision hypothesis: A credit-line shadow-price allocation increases realized net fee contribution by 5% at fixed approved exposure limits.
## Mathematical specification
max_x Σ_i (f_i−c_i)x_i; x_i eligible USD notional, f_i,c_i annualized margin/cost; Σ_i a_ci x_i≤L_c for approved stressed credit consumption a_ci; inventory caps and contractual minimums; no limit relaxation.
## Design
Data: loan request, available inventory, fee, stressed marginal exposure coefficient, approved line and usage, response outcome. Availability: At request arrival only approved current limits and observed quote; include rejects, cancellations and future-demand uncertainty.
Baseline: Highest net fee per security then hard credit cap. Candidate: Constrained LP/MILP with dual credit shadow prices. Advanced: Stochastic lookahead with robust line usage and acceptance probabilities.
Metrics: net contribution USD, credit usage, fill rate, opportunity regret. Go/no-go: ≥5% higher cost-adjusted contribution with zero incremental limit breaches; noninferior fill rate.
Risk: Marginal exposure not always additive; conservative approved approximation then exact check.. Capacity: One approved counterparty cohort; capacity bounded by limits/stock; include capital, lost fills and relationship costs.
Difficulty: High. Production feasibility: Medium-high conditional on approved risk inputs. Publication potential: Credit-resource opportunity-cost formulation.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $150k (development, data and maintenance); launch after 6 months; annual operating benefit net of direct incremental execution costs $125k, assumed from $250m eligible annualized equivalent notional × 5 bps net contribution. Gross 24-month benefit $187.5k; net ROI +25.0% = (benefit−cost)/cost. At 50% benefit realization ROI -37.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $100.0k.
## Sources and novelty
- [BIS CRE50 counterparty credit risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/50/inforce/2019-12-15/published/2024-07-05) — Defines netting sets by legally enforceable arrangements; local applicability requires counsel. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [OSFI 2026 credit risk standard](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/capital-adequacy-requirements-car-2026-chapter-4-credit-risk-standardized-approach) — Jurisdiction-specific example of SFT netting conditions; not a global legal opinion. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed lending fees and stress reference data. Permissioned: Approved credit limits/exposure and request histories (not in public repository).
Batch 13 auction scarcity allocates shares; here scarce resource is approved credit-line consumption, not changing auction pricing or limits.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
