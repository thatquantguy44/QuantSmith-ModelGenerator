# README — US Hospital Reimbursement Exposure and Credit Margins
B — Domestic/global quant | US healthcare credit/equities | ID 19
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**19 · US Hospital Reimbursement Exposure and Credit Margins** (B — Domestic/global quant; US healthcare credit/equities; priority 89/100)

Problem: System-level financials hide variation in Medicare outpatient exposure across hospitals. Decision/value: Map reimbursement sensitivity to issuer downside and bond watchlists. H1: Facility-weighted exposure improves next-year issuer operating margin MAE 10% versus consolidated payer mix.

Formulation: ΔM_i≈Σ_h w_ih s_h Δp_h; w=issuer revenue share, s=eligible outpatient reimbursement share, Δp=approved effective fractional rate change; no double counting facilities.

Data/time: CMS cost report publication, facility-to-issuer history, rule effective dates and releases, financials; freeze exposure prior to rule announcement. Baseline: consolidated payer mix and trailing margin. Candidate: facility exposure panel and scenario regression. Advanced: hierarchical measurement-error panel with ownership changes. Gate: ≥10% margin MAE improvement; ≥98% mapping precision. Risk: CMS annual reports lag, payment mix and case severity; actual rule tables unverified. Difficulty/feasibility: medium-high/high for public prototype. Publication direction: Facility-to-issuer regulated price transmission. Novelty: Unlike Taiwan electricity tariff or healthcare FDA events: hospital payment policy exposure.

Hypothetical 24-month total project expenditure $130k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 6 months. Driver: 600 research reviews × $150 annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+3.8%; at half benefit -48.1%; at zero benefit −100%; annual break-even $86.7k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [CMS hospital cost reports](https://data.cms.gov/provider-compliance/cost-reports/hospital-provider-cost-report); [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: licensed issuer credit pricing and facility ownership history. Permissioned: approved risk mapping and outcome labels. Tools (proposed): duckdb,polars,statsmodels.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
