# ROADMAP — Option Expiry Open Interest and Intraday Hedge-Liquidity Limits
**QMG-20261130-18 | B — Domestic/global quant markets | US listed index options and index futures | priority 89/100 | proposed design**

1. **Gate 0, evidence:** Validate official occ page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, Respect previous-day OI timing, strike/expiry mapping, option multiplier, exchange halt and margin. and Invert assumed dealer gamma sign and replay expiries; robust sizing must remain feasible. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze US listed index options and index futures event windows; compare Volume and realized-volatility fixed sizing with robust gamma-exposure envelope and risk cap. Stop: Stop if post-cost slippage improvement <5% or tail shortfall exceeds volume-only rule.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor Hedge slippage bp, 99% shortfall, direction errors, opportunity cost in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed intraday option/futures quotes and order-book depth; approved hedging book and realized execution cost; actual executable liquidity and distinct event sample sizes.
