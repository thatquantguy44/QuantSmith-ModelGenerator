# TASKS — Option Expiry Open Interest and Intraday Hedge-Liquidity Limits
**QMG-20261130-18 | B — Domestic/global quant markets | US listed index options and index futures | priority 89/100 | proposed design**

- [ ] **T-18-01 / REQ-18-1:** Verify file-level occ schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-18-02 / REQ-18-1:** Make a synthetic US listed index options and index futures fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-18-03 / REQ-18-2:** Implement Volume and realized-volatility fixed sizing; done when deterministic replay yields unit-checked Hedge slippage bp, 99% shortfall, direction errors, opportunity cost.
- [ ] **T-18-04 / REQ-18-2:** Implement robust gamma-exposure envelope and risk cap and conservative abstention; done when limits enforce Respect previous-day OI timing, strike/expiry mapping, option multiplier, exchange halt and margin.
- [ ] **T-18-05 / AC-18-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if post-cost slippage improvement <5% or tail shortfall exceeds volume-only rule.
- [ ] **T-18-06 / AC-18-2:** Inject: Invert assumed dealer gamma sign and replay expiries; robust sizing must remain feasible. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-18-07 / NFR-18-1:** Obtain entitlement and human decision on approved hedging book and realized execution cost; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
