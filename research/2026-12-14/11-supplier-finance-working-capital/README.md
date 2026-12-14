# README — Supplier-Finance Adjusted Working-Capital Quality
B — Domestic/global quant | US equities and credit | ID 11
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**11 · Supplier-Finance Adjusted Working-Capital Quality** (B — Domestic/global quant; US equities and credit; priority 97/100)

Problem: Reported payable days can rise because suppliers are financed through intermediaries, not operating efficiency. Decision/value: Flag cash conversion improvement that depends on supplier finance. H1: Obligation-adjusted payable measures improve next-year cash-flow downside Brier score 10%.

Formulation: AP*=AP−S where S=disclosed supplier-finance obligations included in AP; DPO*=365 AP*/COGS; classify unknown overlap as interval; USD units; COGS>0.

Data/time: filings/accession, AP, COGS, disclosed obligations and classification, cash flows; first dissemination then next session. Baseline: reported DPO and cash flow trend. Candidate: evidence-backed adjustment with logistic panel. Advanced: partial identification and survival model for financing unwind. Gate: ≥10% lower Brier; ≥98% extraction precision on adjudicated spans. Risk: disclosure classification and accounting overlap; do not subtract unknown balances. Difficulty/feasibility: medium/high public prototype. Publication direction: Working capital measurement and disclosure NLP. Novelty: Not XBRL cash conversion reversal: specifically supplier-finance classification and unwind.

Hypothetical 24-month total project expenditure $115k (engineering, data, maintenance); annual incremental benefit $126k net of direct implementation/execution frictions; launch delay 4 months. Driver: 700 analyst reviews × $180 net saved/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+82.6%; at half benefit -8.7%; at zero benefit −100%; annual break-even $69.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: point-in-time equity/credit histories. Permissioned: approved analyst labels and cost model. Tools (proposed): duckdb,polars,statsmodels,pydantic.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
