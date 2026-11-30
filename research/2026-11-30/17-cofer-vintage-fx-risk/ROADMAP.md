# ROADMAP — COFER Methodology Break and Global Currency Allocation Risk
**QMG-20261130-17 | B — Domestic/global quant markets | Global reserve currencies USD, EUR, JPY, GBP | priority 90/100 | proposed design**

1. **Gate 0, evidence:** Validate official cofer page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, Aggregate holdings only; country-specific transactions cannot be inferred; max allocation and turnover caps. and Train on post-2025 backcast and test pre-methodology period; reject false foresight by construction. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze Global reserve currencies USD, EUR, JPY, GBP event windows; compare Static allocation and latest-vintage trend (tested only as intentionally unsafe comparator) with reconstructed first-release COFER valuation-adjusted flow with abstention. Stop: Stop if no historical first-release archive or after-cost risk reduction <=0; release-vintage integrity itself remains useful.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor Vintage-replay leakage rate, quarterly turnover, expected shortfall and post-cost allocation benefit in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed FX returns and forward points for implementable hedges; approved strategic portfolio weights, limits and rebalance costs; actual executable liquidity and distinct event sample sizes.
