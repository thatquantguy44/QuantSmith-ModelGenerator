# Tax-Aware Multi-Account Equity Rebalancing Under Wash-Sale Constraints
**Category:** B — Domestic/global quant · **Market:** US taxable portfolios with global equity exposures · **Priority:** 91/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Tracking error, transaction cost and cross-account tax-loss restrictions are often optimized independently.

**Hypothesis and decision:** Tax-aware lot optimization reduces discounted after-tax implementation cost 10% versus periodic rebalancing at comparable tracking error.

**Mathematics:** min_x (w(x)−w*)'Σ(w(x)−w*)+λ C(x)+η T(x); x lot trades, Σ covariance, C dollars trading cost, T discounted incremental tax dollars; scale λ,η to risk units, enforce turnover and approved wash-sale policy.

**Data contract:** account × lot × daily trade: basis, holdings, purchases within review window, exposure mapping, tax assumptions.

**Availability and decision time:** Before proposed rebalance using approved current and prior trades; future purchases controlled by explicit policy, not known future prices.

**Baseline:** Periodic rebalance + separate loss harvesting. **Candidate:** Mixed-integer multi-account optimizer. **Advanced:** Multi-period stochastic tax deferral valuation with tracking-risk budget.

**Evaluation and falsification:** After-tax terminal liquidation value, tracking error, violations; ≥10% cost improvement and zero seeded prohibited cases.

**Risk and negative fixtures:** Substantially identical classification legally uncertain; household/account scope incomplete; deferred tax not permanent alpha.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $165k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $150k after 7 months. Lever: $100m illustrative eligible AUM × 15bp annual net tax/implementation value = $150k/year. Base ROI 28.8%, 50% benefit ROI -35.6%, zero benefit −100%; break-even annual benefit $116.5k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** High; medium, legal and full-account coverage necessary. **Publication potential:** test Tax-aware lot optimization reduces discounted after-tax implementation cost 10% versus periodic rebalancing at comparable tracking error. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [IRS Publication 550](https://www.irs.gov/publications/p550) — US investment tax background including wash sales; not legal or tax advice or a determination for any account.

**Licensed:** Point-in-time total return and transaction-cost data. **Permissioned private:** Approved full account/lots and tax-policy review. Do not commit datasets or private records.

**Proposed reusable stack:** cvxpy,ortools,polars,decimal. **Novelty versus archive:** Prior global pension rebalancing is contribution-based; this optimizes tax-lot deferral across accounts.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
