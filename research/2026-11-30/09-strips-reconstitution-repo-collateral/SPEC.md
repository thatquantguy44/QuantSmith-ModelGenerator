# SPEC — STRIPS Reconstitution and Coupon-Collateral Scarcity
**QMG-20261130-09 | A — Securities finance | US Treasury stripped principal/coupon securities | priority 89/100 | proposed design**

## Hypothesis and outcome
Does cost-aware strip reconstitution improve collateral-covered funding value >=3 bp versus holding the strip basket, after all fees and settlement latency? The unit of study and decision is US Treasury stripped principal/coupon securities; the proposed action is to evaluate reconstitution as a collateral availability option. The null is no improvement over Do nothing; finance each strip independently.

## Mathematics (proposed, units must be checked)
$\max_{z_i\in\{0,1\}}\sum_i z_i[(V_i^{whole}-\sum_kV_{ik}^{strip})+F_i-C_i];\quad z_iN_i\le\min_k A_{ik}$

Variables: z=reconstitute flag; V=marked value; F=whole-security financing advantage; C=conversion, transfer and carry cost; A=available matched coupon/principal legs. Hard constraints: All required legs and legal eligibility present; transformation and financing both settle before liability deadline. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-09-1:** Freeze first-public snapshots of US Treasury STRIPS program, US Treasury STRIPS monthly activity example with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-09-2:** Evaluate the decision using Do nothing; finance each strip independently and then deterministic conversion cost and eligibility screen, with Public monthly STRIPS totals do not identify who holds legs or prove transformation capacity.
- **NFR-09-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: All required legs and legal eligibility present; transformation and financing both settle before liability deadline.
- **AC-09-1:** Stop if verified executable improvement <3 bp or coverage breach occurs in stress.
- **AC-09-2:** Pre-register negative test: Remove one coupon leg; candidate must abstain rather than invent a reconstitution.

**Required data / decision clock:** Monthly Treasury activity is aggregate and lagged; live decision uses current dated eligible lot and executable quoted prices. Commercial gap: licensed bid/ask quotes and collateral eligibility feeds. Permissioned gap: approved STRIPS positions, transformation rights, repo funding quotes. **Main risk:** Public monthly STRIPS totals do not identify who holds legs or prove transformation capacity.
