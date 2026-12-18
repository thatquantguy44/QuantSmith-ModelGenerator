# Floating Repo Reset Exposure Hedge
**A — Securities finance | US dollar repo | 95/100 | proposal only**

Decision/problem: Size hedges to reset-sensitive cash flows rather than choose financing tenor.

H1 / preregistered proposed gate: Reduce 20-day financing cash-flow RMSE 10% at same liquidity budget.

Mathematical design: min_x Σ_s p_s(Σ_i N_i Δ_i Δr_{b(i),s}−Σ_k x_k H_ks)^2+λΣ_k c_k|x_k|; N financed dollars, Δ year fraction, Δr reset shock, H hedge payoff dollars; margin/DV01 limits.

Data and availability: reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: static notional hedge. Candidate: constrained least squares reset buckets. Advanced: distributionally robust hedge with basis and margin scenarios.

Evaluation: cash-flow RMSE, ES95, margin; sign reversal and basis shocks. Risk: benchmark not equivalent to book funding; hedge may worsen tail.

Economics: Illustrative only, not measured: 24-month project expenditure $150k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 6 months. Driver: $1bn eligible average funding × 1.1bp net annual risk-cost assumption. ROI=(B*(24-d)/12−C)/C=+10.0%; 50% benefit=-45.0%; zero benefit=−100%; break-even annual benefit $100.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; basis-sensitive cash-flow hedging. Difficulty medium-high (editorial assumption). Novelty relative to archive: Prior term structure selects tenor; reset convention audits accrual, not risk hedge.

Public source starting points checked December 18, 2026:
- [NY Fed rate methodology](https://www.newyorkfed.org/markets/reference-rates/additional-information-about-reference-rates) — Rate methodology; not individual funding exposures.
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate data, preliminary 15:00 ET; cleared one-business-day and tri-party two-business-day lag generally.

Licensed: executable OIS/futures historical quotes. Permissioned: approved contracts and hedge budgets; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: numpy, cvxpy, scipy, QuantLib.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
