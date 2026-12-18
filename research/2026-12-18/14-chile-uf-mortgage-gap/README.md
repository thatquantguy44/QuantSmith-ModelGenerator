# Chile UF Mortgage Indexation Asset-Liability Gap
**B — Domestic/global quantitative research | Chile bank credit and CLP rates | 94/100 | proposal only**

Decision/problem: Separate indexed mortgage exposures and UF funding mismatch from nominal rates.

H1 / preregistered proposed gate: Improve next-quarter bank NII MAE 10% over nominal-rate model.

Mathematical design: G=A_UF−L_UF; ΔV_index≈G ΔUF/UF, A,L CLP-equivalent indexed balances. Separate principal accretion, fair value and coupon income; not NII identity.

Data and availability: bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: nominal rates and loan growth. Candidate: indexation-aware distributed lag. Advanced: partial identification with derivatives bounds.

Evaluation: NII MAE and stress calibration; unpublished UF schedule test. Risk: hedges, repricing and accounting detail may be missing.

Economics: Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $90k net of incremental execution costs, assumed after 6 months. Driver: $180m monitoring exposure × 5bp assumed annual risk value. ROI=(B*(24-d)/12−C)/C=+3.8%; 50% benefit=-48.1%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; inflation-linked balance sheet. Difficulty medium-high (editorial assumption). Novelty relative to archive: Canada renewals and J-REIT rate reset differ from UF asset/liability mismatch.

Public source starting points checked December 18, 2026:
- [Chile statistics FAQ](https://www.bcentral.cl/en/areas/statistics/faq) — UF schedule published by ninth, effective tenth through ninth of following month.
- [Chile daily indicators](https://si3.bcentral.cl/Indicadoressiete/secure/Indicadoresdiarios.aspx) — Daily UF and rates, preserve vintages.

Licensed: Chile security and curve history. Permissioned: optional approved bank exposure; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, statsmodels, scipy.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
