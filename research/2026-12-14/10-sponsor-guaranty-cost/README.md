# README — Sponsored Repo Contingent Guaranty Cost Allocation
A — Securities finance | US centrally cleared Treasury repo | ID 10
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**10 · Sponsored Repo Contingent Guaranty Cost Allocation** (A — Securities finance; US centrally cleared Treasury repo; priority 88/100)

Problem: Sponsor obligations can generate contingent costs absent from ordinary client financing fees. Decision/value: Estimate attributable contingent guarantee cost for pricing, not legal exposure recognition. H1: Scenario-based charge reduces stress-cost forecast error 10% relative to flat notional surcharge.

Formulation: K_i=E[L(S)−L(S\i)]+λ[ES(L(S))−ES(L(S\i))]; S=portfolio, L=USD contractual sponsor loss; charge attribution separately reconcile total, only approved scope.

Data/time: sponsor agreement, member rules, positions, stress loss and approved resource costs; decision before pricing from then-current terms. Baseline: flat basis-point surcharge. Candidate: marginal scenario expected loss. Advanced: cooperative-game allocation of nonlinear contingent liquidity cost. Gate: ≥10% lower heldout stress cost MAE; reconciled portfolio charge within 1%. Risk: rare stress and rule interpretation; no assumed guarantee scope. Difficulty/feasibility: high/medium. Publication direction: Contingent sponsorship economics. Novelty: Different from initial margin/default fund attribution: sponsor-specific contractual contingent cost.

Hypothetical 24-month total project expenditure $160k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 8 months. Driver: $500m average eligible client financing × 2 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-16.7%; at half benefit -58.3%; at zero benefit −100%; annual break-even $120.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [DTCC Sponsored Service](https://www.dtcc.com/products-and-services/clearing-settlement-services/fixed-income-clearing-corporation-ficc/government-securities-division-gsd/sponsored-service). Licensed: approved clearing rule and market cost history. Permissioned: authorized sponsor agreements and stress exposures. Tools (proposed): numpy,scipy,cvxpy.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
