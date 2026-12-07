# SFT Netting-Opinion Expiry and Exposure Bounds
**A01 · Securities finance · US / Canada / cross-border · 97/100 · design only**
## Research question
Net exposure can be understated when a legal opinion expires or entity scope changes while positions remain open. Decision hypothesis: A versioned legal-scope engine detects all seeded unsupported offsets and cuts adjudicated false escalations by 20% versus static netting flags.
## Mathematical specification
For scenario s, E_s=Σ_g max(Σ_{i∈g(s)} v_i,0); v_i is signed collateral-adjusted replacement value in USD, g(s) is a counsel-approved netting partition. Report [min_s E_s,max_s E_s]; unknown opinions force singleton treatment; no netting across entities without approval.
## Design
Data: agreement_version, jurisdiction, entity, opinion_effective/expiry, product_scope, signed_exposure_usd, approval_id. Availability: Before every limit check, only signed opinions received by t; never backfill a subsequently approved opinion.
Baseline: Static counterparty netting flag. Candidate: Bitemporal scope evaluator with conservative scenario partitions. Advanced: SMT-backed satisfiability and robust exposure bounds.
Metrics: unsupported-offset recall, false escalation rate, exposure bound width. Go/no-go: 100% seeded invalid offsets caught; ≥20% fewer false escalations on adjudicated holdout; zero unauthorized netting.
Risk: Legal opinions are not interchangeable across jurisdictions; labels require counsel.. Capacity: Synthetic 10k trades/500 sets; cap reviewer queue; no automatic capital recognition.
Difficulty: Medium. Production feasibility: High synthetic; legal approval essential. Publication potential: Formal risk-bound method and audit reproducibility.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $110k (development, data and maintenance); launch after 4 months; annual operating benefit net of direct incremental execution costs $120k, assumed from 600 reviewer hours × $150 plus $30k avoided rework per year, illustrative. Gross 24-month benefit $200.0k; net ROI +81.8% = (benefit−cost)/cost. At 50% benefit realization ROI -9.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $66.0k.
## Sources and novelty
- [BIS CRE50 counterparty credit risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/50/inforce/2019-12-15/published/2024-07-05) — Defines netting sets by legally enforceable arrangements; local applicability requires counsel. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [OSFI 2026 credit risk standard](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/capital-adequacy-requirements-car-2026-chapter-4-credit-risk-standardized-approach) — Jurisdiction-specific example of SFT netting conditions; not a global legal opinion. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed reference data only if needed; no legal opinion substitutes. Permissioned: Counsel-approved opinion metadata and SFT exposures (not in public repository).
Batch 20 legal-parent limits aggregate group concentration; this tests legal partition validity, not ownership or trade compression.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
