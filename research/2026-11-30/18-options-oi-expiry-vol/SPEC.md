# SPEC — Option Expiry Open Interest and Intraday Hedge-Liquidity Limits
**QMG-20261130-18 | B — Domestic/global quant markets | US listed index options and index futures | priority 89/100 | proposed design**

## Hypothesis and outcome
Does an uncertainty-bounded OI exposure envelope reduce intraday hedge slippage >=5% over volume-only rules without assuming dealer position sign? The unit of study and decision is US listed index options and index futures; the proposed action is to throttle intraday volatility hedge sizing around expiry. The null is no improvement over Volume and realized-volatility fixed sizing.

## Mathematics (proposed, units must be checked)
$G_t\in[-\sum_k OI_k|\Gamma_k|,\sum_kOI_k|\Gamma_k|];\quad\min_{|q_t|\le L_t}\max_{G_t}Loss(q_t,G_t)+c_t|q_t|$

Variables: OI=previously published contracts; Γ=per-contract option gamma; G=unknown dealer net gamma; q=hedge size; L=depth limit. Hard constraints: Respect previous-day OI timing, strike/expiry mapping, option multiplier, exchange halt and margin. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-18-1:** Freeze first-public snapshots of OCC options volume and open-interest reports with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-18-2:** Evaluate the decision using Volume and realized-volatility fixed sizing and then robust gamma-exposure envelope and risk cap, with Use executable index future bid/ask and options surface with conservative inventory direction.
- **NFR-18-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Respect previous-day OI timing, strike/expiry mapping, option multiplier, exchange halt and margin.
- **AC-18-1:** Stop if post-cost slippage improvement <5% or tail shortfall exceeds volume-only rule.
- **AC-18-2:** Pre-register negative test: Invert assumed dealer gamma sign and replay expiries; robust sizing must remain feasible.

**Required data / decision clock:** Do not use same-day final OI before its publication; decide after open with as-of option surface. Commercial gap: licensed intraday option/futures quotes and order-book depth. Permissioned gap: approved hedging book and realized execution cost. **Main risk:** Use executable index future bid/ask and options surface with conservative inventory direction.
