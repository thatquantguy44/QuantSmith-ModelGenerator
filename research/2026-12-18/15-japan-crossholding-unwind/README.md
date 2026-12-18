# Japanese Cross-Shareholding Unwind and Free-Float Supply
**B — Domestic/global quantitative research | Japan equities | 93/100 | proposal only**

Decision/problem: Separate announced strategic stake reductions from realized float changes.

H1 / preregistered proposed gate: Improve next-quarter turnover MAE 10% beyond announcements, ≥98% verified edge precision.

Mathematical design: U_i=Σ_j max(0,H_ji,t−1−H_ji,t)/Float_i,t−1; H split-adjusted strategic stake, only verified disposals, ambiguous changes interval-valued.

Data and availability: issuer,holder,report,share count,classification,release,split; freeze ownership and listing universe at decision. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: lagged turnover + announcement flag. Candidate: bitemporal ownership graph panel. Advanced: matched staggered event analysis with pretrends.

Evaluation: MAE, edge precision; merger/split/placebo. Risk: transfer/reclassification not necessarily sale.

Economics: Illustrative only, not measured: 24-month project expenditure $135k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 6 months. Driver: $190m monitored exposure × 5bp assumed annual value. ROI=(B*(24-d)/12−C)/C=+5.6%; 50% benefit=-47.2%; zero benefit=−100%; break-even annual benefit $90.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; governance/ownership microstructure. Difficulty medium-high (editorial assumption). Novelty relative to archive: Prior board independence and buyback studies are not strategic ownership divestment.

Public source starting points checked December 18, 2026:
- [JPX governance reports](https://www.jpx.co.jp/english/equities/listing/cg/01.html) — Governance reports; not complete historical ownership graphs.

Licensed: historical ownership, float, prices. Permissioned: optional approved equity exposure; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, networkx, lxml, linearmodels.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
