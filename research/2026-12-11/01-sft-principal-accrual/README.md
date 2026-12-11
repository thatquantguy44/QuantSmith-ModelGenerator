# Settlement-Aware SFT Principal Accrual Reconstruction
**Category:** A — Securities finance · **Market:** US/EU repo and equity lending · **Priority:** 97/100 (editorial) · **Status:** proposal, implementation BLOCKED.

**Problem:** Accrued balances may follow booked quantities rather than contract-defined settled principal during partial starts and returns.

**Hypothesis and decision:** Replaying settled principal under approved accrual terms reduces adjudicated dollar errors by 25% versus booked-notional billing, with no missed seeded exceptions.

**Mathematics:** A=Σ_d P_d r_d Δ_d; P_d is contract-eligible principal in dollars, r_d annual rate, Δ_d day-count fraction; P_d≥0 and no duplicate cash movements.

**Data contract:** trade ID × settlement leg × day: signed cash, quantities, contractual accrual start/end basis, correction versions, rate and invoice.

**Availability and decision time:** At daily close use confirmed events and approved terms recorded before close; later correction produces a new version.

**Baseline:** Booked notional times daily rate. **Candidate:** Event-sourced decimal accrual ledger. **Advanced:** SMT-checked conservation and independent reference calculator.

**Evaluation and falsification:** Dollar MAE and exception precision; ≥25% lower adjudicated absolute error and 100% seeded principal errors detected.

**Risk and negative fixtures:** Partial start, reversed payment, failed end leg, contractual trade-date exception; do not assume settled basis always applies.

**Capacity, economic value and illustrative ROI:** Illustrative only: total 24-month project cost $110k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $150k after 4 months. Lever: 1,000 adjudicated exceptions/year × $150 average avoidable loss net of review = $150k/year; no double-count with rate amendment auditor. Base ROI 127.3%, 50% benefit ROI 13.6%, zero benefit −100%; break-even annual benefit $66.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.

**Difficulty / production feasibility:** Medium; high synthetic feasibility. **Publication potential:** test Replaying settled principal under approved accrual terms reduces adjudicated dollar errors by 25% versus booked-notional billing, with no missed seeded exceptions. using reproducible synthetic or licensed evidence, report null outcomes; novelty not established by literature review.

**Public first:**
- [OFR non-centrally cleared bilateral repo collection](https://www.financialresearch.gov/data/collections/non-centrally-cleared-bilateral-repo-data/) — Reporting documentation and context; transaction-level regulatory collection is not an open microdataset.
- [NY Fed SOFR data](https://www.newyorkfed.org/markets/reference-rates/sofr) — Published aggregate benchmark; not executable individual repo quotes.

**Licensed:** Approved historical reference-rate data where required. **Permissioned private:** Sanitized settlement and invoice histories; contract accrual basis. Do not commit datasets or private records.

**Proposed reusable stack:** decimal,polars,duckdb,hypothesis,z3. **Novelty versus archive:** Different from rate amendments and coupon netting: principal state and contractual accrual start/end only.

Research: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md). AI: [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md).
