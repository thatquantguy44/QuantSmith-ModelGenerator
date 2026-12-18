# Margin Minimum Transfer Amount Residual Risk
**A — Securities finance | US/EU bilateral SFT | 92/100 | proposal only**

Decision/problem: Manage approved call timing under thresholds and rounding.

H1 / preregistered proposed gate: Reduce margin processing expense 10% without increased tail uncovered exposure.

Mathematical design: m_t=Round_l(G_t)1{|Round_l(G_t)|≥M}; G contractual signed gap, l rounding increment, M minimum transfer; ES95(max(G−settled_m,0))≤ approved risk budget. Mandatory calls forced.

Data and availability: agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: call whenever eligible threshold reached. Candidate: discrete-event residual ledger. Advanced: constrained MDP with settlement lag.

Evaluation: cost, uncovered ES, reconciliation; threshold equality, negative return, rounding to zero. Risk: contract rules differ; no discretionary delay of required calls.

Economics: Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 5 months. Driver: 950 net avoided discretionary manual actions × $100 annually. ROI=(B*(24-d)/12−C)/C=+25.3%; 50% benefit=-37.3%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High synthetic; friction/protection study. Difficulty medium (editorial assumption). Novelty relative to archive: Not haircut hysteresis or quotation semantics: exposure residual discretization.

Public source starting points checked December 18, 2026:
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate data, preliminary 15:00 ET; cleared one-business-day and tri-party two-business-day lag generally.

Licensed: marks and margin services. Permissioned: approved agreement/call events; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Decimal, SimPy, numpy, Hypothesis.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
