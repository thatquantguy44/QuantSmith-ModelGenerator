# WORKFLOW — Option Expiry Open Interest and Intraday Hedge-Liquidity Limits
**QMG-20261130-18 | B — Domestic/global quant markets | US listed index options and index futures | priority 89/100 | proposed design**

1. **Data:** Check occ provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Does an uncertainty-bounded OI exposure envelope reduce intraday hedge slippage >=5% over volume-only rules without assuming dealer position sign? Outcome and decision are measured after Do not use same-day final OI before its publication; decide after open with as-of option surface.
3. **Baseline:** Replay Volume and realized-volatility fixed sizing using only as-of fields and constraints: Respect previous-day OI timing, strike/expiry mapping, option multiplier, exchange halt and margin.
4. **Candidate:** Try robust gamma-exposure envelope and risk cap; use partially observed inventory filter with independent direction evidence only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if post-cost slippage improvement <5% or tail shortfall exceeds volume-only rule.) and negative test (Invert assumed dealer gamma sign and replay expiries; robust sizing must remain feasible.).
6. **Review:** Independent finance and data-rights review examines Use executable index future bid/ask and options surface with conservative inventory direction. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.
