# Lendable Tax-Lot Sale Conflict Allocator
**Category:** A — Securities finance · **Market:** US taxable institutional portfolios · **Priority:** 92/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Selling an on-loan tax lot may impose recall or replacement friction absent from tax-lot selection.

**Hypothesis and decision:** Joint lot selection reduces modeled tax-plus-delivery cost by 5% versus highest-basis selection while preserving mandate and settlement obligations.

**Mathematics:** min_x Σ_l x_l[τ_l(P−b_l)+c_l]; x_l shares sold, b_l basis, P price, τ approved marginal tax factor, c expected delivery/recall cost per share; Σx=Q, 0≤x≤eligible lot shares.

**Data contract:** account × lot × security: cost basis, holding period, on-loan quantity, availability, sale instruction, approved tax policy.

**Availability and decision time:** At approved sale instruction; use only predecision lot and loan states; no future gains or final recall confirmation.

**Baseline:** Highest eligible basis lot first. **Candidate:** Mixed-integer cost-aware lot selector. **Advanced:** Scenario stochastic recourse for return timing, tax consequences and replacement.

**Evaluation and falsification:** Net modeled cost, settlement misses, tax-rule violations; ≥5% reduction and zero seeded eligibility breaches.

**Risk and negative fixtures:** Wash-sale interaction, unobserved other accounts, fungible securities versus bookkeeping lot assignment; no automatic tax certification.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $135k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $110k after 6 months. Lever: 2,000 eligible sales × $55 net avoided costs = $110k/year. Base ROI 22.2%, 50% benefit ROI -38.9%, zero benefit −100%; break-even annual benefit $90.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; conditional on tax and custody approval. **Publication potential:** test Joint lot selection reduces modeled tax-plus-delivery cost by 5% versus highest-basis selection while preserving mandate and settlement obligations. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [IRS Publication 550](https://www.irs.gov/publications/p550) — US investment tax background including wash sales; not legal or tax advice or a determination for any account.

**Licensed:** Historical market prices and corporate-action adjusted basis feeds. **Permissioned private:** Approved lots, actual instructions and tax counsel rules. Do not commit datasets or private records.

**Proposed reusable stack:** ortools,highspy,polars,decimal. **Novelty versus archive:** Unlike recall stopping, sale is exogenous and choice is tax lot/delivery path.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
