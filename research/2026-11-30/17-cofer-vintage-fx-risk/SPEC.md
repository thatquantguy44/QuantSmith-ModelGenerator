# SPEC — COFER Methodology Break and Global Currency Allocation Risk
**QMG-20261130-17 | B — Domestic/global quant markets | Global reserve currencies USD, EUR, JPY, GBP | priority 90/100 | proposed design**

## Hypothesis and outcome
Does a release-vintage and valuation-adjusted COFER signal improve quarterly currency risk budgeting over latest-vintage momentum, and does the latter fail a strict first-public replay? The unit of study and decision is Global reserve currencies USD, EUR, JPY, GBP; the proposed action is to prevent spurious reserve-flow narratives in strategic currency allocation. The null is no improvement over Static allocation and latest-vintage trend (tested only as intentionally unsafe comparator).

## Mathematics (proposed, units must be checked)
$\Delta H_{c,q}^{flow}=H_{c,q}^{first}-H_{c,q-1}^{first}-FXVal_{c,q};\quad\min_{\sum_cw_c=1,w_c\ge0}w^\top\Sigma w+\lambda\|w-w_0\|_1$

Variables: H=reported aggregate reserve holdings by currency c at quarterly q; FXVal=valuation effect; w=currency budget; w0=strategic mix. Hard constraints: Aggregate holdings only; country-specific transactions cannot be inferred; max allocation and turnover caps. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-17-1:** Freeze first-public snapshots of IMF COFER dataset and methodology notes, IMF COFER methodology FAQ, IMF technical note on COFER methodology with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-17-2:** Evaluate the decision using Static allocation and latest-vintage trend (tested only as intentionally unsafe comparator) and then reconstructed first-release COFER valuation-adjusted flow with abstention, with Deduct forward carry, rebalance spread and portfolio allocation turnover on quarterly decisions.
- **NFR-17-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Aggregate holdings only; country-specific transactions cannot be inferred; max allocation and turnover caps.
- **AC-17-1:** Stop if no historical first-release archive or after-cost risk reduction <=0; release-vintage integrity itself remains useful.
- **AC-17-2:** Pre-register negative test: Train on post-2025 backcast and test pre-methodology period; reject false foresight by construction.

**Required data / decision clock:** Decision after IMF quarter release, not quarter end; store pre/post-methodology series separately and explicit available_at. Commercial gap: licensed FX returns and forward points for implementable hedges. Permissioned gap: approved strategic portfolio weights, limits and rebalance costs. **Main risk:** Deduct forward carry, rebalance spread and portfolio allocation turnover on quarterly decisions.
