# SOMA Small-Value Exercise Demand Decontamination
**A — Securities finance | US Treasury lending | 94/100 | proposal only**

Decision/problem: Separate test exercises from ordinary auction scarcity features.

H1 / preregistered proposed gate: Cut false scarcity alerts on exercises 20% and improve next-session pinball loss 5%.

Mathematical design: s_it=Q_bid,ordinary/max(Q_available,ε); tag ordinary only if known by t, never infer from low volume. Forecast conditional qτ(s_i,t+1).

Data and availability: operation_id,CUSIP,submission,acceptance,availability,type,announcement and result time; version amended dates; abstain on unknown type. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: pool operations by date. Candidate: tagged quantile forecast. Advanced: hierarchical censored-demand model.

Evaluation: alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule. Risk: voluntary participants not whole market; public availability may be incomplete.

Economics: Illustrative only, not measured: 24-month project expenditure $95k (engineering, data, maintenance); annual operating benefit $75k net of incremental execution costs, assumed after 4 months. Driver: 750 avoided alert reviews × $100 annually. ROI=(B*(24-d)/12−C)/C=+31.6%; 50% benefit=-34.2%; zero benefit=−100%; break-even annual benefit $57.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High; public measurement-bias research. Difficulty medium (editorial assumption). Novelty relative to archive: Prior specials relative value and benchmark outage do not separate operational exercises.

Public source starting points checked December 18, 2026:
- [NY Fed exercise policy](https://www.newyorkfed.org/markets/opolicy/operating_policy_261124) — November 24 announcement updated to reschedule exercise to December 17.
- [NY Fed dashboard](https://www.newyorkfed.org/markets/data-hub?form=MG0AV3) — December 17 ordinary auction $34,637m submitted/$34,566m accepted; separate exercise $63m submitted/accepted. Preserve archived releases.

Licensed: CUSIP repo/borrow depth. Permissioned: approved alert dispositions if available; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, DuckDB, statsmodels, scikit-learn.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
