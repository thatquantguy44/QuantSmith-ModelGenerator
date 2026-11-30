# ROADMAP — Agency MBS Factor-Release Repo Coverage Shock
**QMG-20261130-06 | A — Securities finance | US Fannie Mae agency MBS pools | priority 92/100 | proposed design**

1. **Gate 0, evidence:** Validate official fannie page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, Factor revision vintage and publication time; no price or agreement term after next-day decision. and Replace first-release factors with revisions and ensure later corrections cannot improve historical decisions. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze US Fannie Mae agency MBS pools event windows; compare Prior-month factor with fixed prepayment rate with pool-level factor surprise model plus deterministic coverage calculator. Stop: Stop if fewer than 10% simulated shortfalls prevented or buffer rises relative to baseline.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor Top-up forecast MAE USD, simulated shortfalls and excess cash, false alarms in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed pool price/quotes and prepayment factors; approved repo outstanding balances, margins and top-up procedures; actual executable liquidity and distinct event sample sizes.
