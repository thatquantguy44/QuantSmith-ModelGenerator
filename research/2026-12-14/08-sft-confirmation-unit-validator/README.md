# README — SFT Confirmation Unit and Quotation Semantics Validator
A — Securities finance | US and international SFT | ID 08
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**08 · SFT Confirmation Unit and Quotation Semantics Validator** (A — Securities finance; US and international SFT; priority 90/100)

Problem: Equivalent confirmations encode rates, price units, haircut conventions and day basis differently. Decision/value: Reject ambiguous units before downstream valuation or matching. H1: Typed financial semantics catch every seeded unit mismatch and cut false breaks 25%.

Formulation: N_cash=N_face·p/u·(1−h); p=quoted price in units u per par; h=approved fractional haircut; r_bps=r_decimal×10^4; reject incompatible currencies/conventions; use Decimal.

Data/time: paired confirmation fields and versioned schema plus approved convention definitions; validate at receipt before booking. Baseline: string/field equality. Candidate: typed units and dimensional normalization. Advanced: SMT equivalence plus evidence-assisted schema mapping. Gate: 100% seeded unit error detection; ≥25% lower false breaks. Risk: normalization cannot override ambiguous legal terms. Difficulty/feasibility: medium/very high synthetic. Publication direction: Dimensional correctness of financial data contracts. Novelty: Different from identity reconciliation, invoice accrual and rate amendments: prebooking semantic validation.

Hypothetical 24-month total project expenditure $85k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 3 months. Driver: 900 manual breaks × $100 net each/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+85.3%; at half benefit -7.4%; at zero benefit −100%; annual break-even $48.6k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [ICMA collateral management FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/20-how-do-repo-parties-ensure-they-have-enough-collateral/rss); [DTCC Sponsored Service](https://www.dtcc.com/products-and-services/clearing-settlement-services/fixed-income-clearing-corporation-ficc/government-securities-division-gsd/sponsored-service). Licensed: message schemas and standard definitions where licensed. Permissioned: approved synthetic-to-real confirmation mappings. Tools (proposed): pydantic,pint,z3-solver,hypothesis.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
