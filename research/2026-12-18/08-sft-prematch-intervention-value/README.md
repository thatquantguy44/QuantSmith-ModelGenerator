# Pre-Match Settlement Exception Intervention Value
**A — Securities finance | US/EU settlements | 90/100 | proposal only**

Decision/problem: Prioritize unmatched instruction reviews by incremental preventable loss.

H1 / preregistered proposed gate: Improve timely resolutions per analyst hour 10% without missing mandatory cases.

Mathematical design: max Σ_i x_i(τ_i L_i−c_i), Σ_i x_i t_i≤T; τ incremental resolution probability, L avoidable loss, c cost, t minutes, T staff budget; mandatory x=1.

Data and availability: instruction,status,reason,arrival,cutoff,action,duration,outcome; freeze at triage; randomize eligible review or log propensities. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: oldest unmatched first. Candidate: randomized cost-weighted intervention study. Advanced: doubly robust uplift + assignment.

Evaluation: timely resolutions/hour, net cost; randomized holdout; mandatory and fairness fixtures. Risk: selection bias; CTM source does not establish SFT coverage.

Economics: Illustrative only, not measured: 24-month project expenditure $125k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 5 months. Driver: 1,100 extra timely resolutions × $100 net annually. ROI=(B*(24-d)/12−C)/C=+39.3%; 50% benefit=-30.3%; zero benefit=−100%; break-even annual benefit $78.9k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; treatment-effect-aware operations. Difficulty medium (editorial assumption). Novelty relative to archive: Not contagion or state replay; estimates causal intervention value.

Public source starting points checked December 18, 2026:
- [DTCC matching](https://www.dtcc.com/products-and-services/trade-processing-solutions/ctm) — Matching workflow context; SFT coverage and access not established.
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.

Licensed: settlement reference data if applicable. Permissioned: matching and randomized review outcomes; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: scikit-learn, statsmodels, OR-Tools, Polars.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
