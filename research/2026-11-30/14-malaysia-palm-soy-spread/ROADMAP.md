# ROADMAP — Malaysian Palm-Oil Stock Surprise and Soy-Oil Substitution Spread
**QMG-20261130-14 | B — Domestic/global quant markets | Malaysia palm oil, global soybean oil and edible-oil markets | priority 93/100 | proposed design**

1. **Gate 0, evidence:** Validate official palm page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, Tradable contracts, currency and unit conversions, price-limit and margin constraints. and Backfill revised stock into earlier months and assert sentinel failure; exclude policy announcement overlap. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze Malaysia palm oil, global soybean oil and edible-oil markets event windows; compare Production-only release surprise with inventory surprise with season and India-import controls. Stop: Stop if incremental OOS spread R2 <=0 or realized benefit after spread/FX cost <=0.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor 10-day spread MAE, net hedge P&L, sensitivity to import-policy events in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed Bursa Malaysia and CBOT settlement history plus consensus; approved trading access and actual slippage if execution evaluated; actual executable liquidity and distinct event sample sizes.
