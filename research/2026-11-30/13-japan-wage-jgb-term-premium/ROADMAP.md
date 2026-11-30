# ROADMAP — Japan Wage-Release Surprise and JGB Term Premium
**QMG-20261130-13 | B — Domestic/global quant markets | Japan wages, nominal JGBs and yen | priority 94/100 | proposed design**

1. **Gate 0, evidence:** Validate official wages page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, All control series use pre-release snapshots; hedge FX if comparing USD returns; no same-second fill assumed. and Use revisions as fake initial wages and verify inflated result is excluded; placebo on prior trading day. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze Japan wages, nominal JGBs and yen event windows; compare Tankan-only JGB duration neutral with local projections by wage surprise and inflation regime. Stop: Stop if out-of-sample beta intervals include zero across most maturities or post-fee gain <=0.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor OOS yield forecast bp, DV01-adjusted net return, drawdown, regime stability in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed JGB futures/yield ticks and pre-release economist forecasts; approved duration limits and execution history if implemented; actual executable liquidity and distinct event sample sizes.
