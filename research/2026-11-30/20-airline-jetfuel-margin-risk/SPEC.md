# SPEC — Airline Jet-Fuel Exposure and Refinery-Supply Margin Risk
**QMG-20261130-20 | B — Domestic/global quant markets | US airlines, Gulf Coast jet fuel and energy equities | priority 87/100 | proposed design**

## Hypothesis and outcome
Do jet-fuel minus crude shocks and pre-filed airline hedge ratios predict next-quarter airline relative earnings revisions better than oil-price beta alone? The unit of study and decision is US airlines, Gulf Coast jet fuel and energy equities; the proposed action is to size airline-versus-refinery equity risk around jet fuel spread shocks. The null is no improvement over Crude oil beta only.

## Mathematics (proposed, units must be checked)
$\widehat{\Delta EPS}_{i,q}= -V_{i,q}(1-h_{i,q})\Delta P^{jet-crude}/Shares_i+\gamma\Delta Yield_i;\quad |w_i|\le L_i$

Variables: V=pre-known fuel gallons; h=publicly disclosed hedge coverage (else missing); P=jet fuel minus crude in comparable $/gal; w=equity exposure. Hard constraints: Avoid invented current hedge book; if disclosure lacks numeric hedge ratio, abstain from security-specific signal. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-20-1:** Freeze first-public snapshots of EIA US Gulf Coast jet-fuel spot-price series, SEC public EDGAR API documentation with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-20-2:** Evaluate the decision using Crude oil beta only and then hand-audited disclosure plus jet-crude margin sensitivity, with Deduct issuer equity spread, pair hedge cost, borrow, and holiday/earnings gap risk.
- **NFR-20-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Avoid invented current hedge book; if disclosure lacks numeric hedge ratio, abstain from security-specific signal.
- **AC-20-1:** Stop if earnings error fails to beat crude-beta baseline by 5% or net strategy return <=0.
- **AC-20-2:** Pre-register negative test: Use updated 10-Q hedge schedule before its filing as sentinel; candidate must abstain when ratio absent.

**Required data / decision clock:** EIA market observation ≠ EIA publication; latest airline 10-K/10-Q acceptance before decision only. Commercial gap: licensed airline pricing/earnings forecasts and energy-equity quotes. Permissioned gap: approved portfolio risk budgets and execution cost evidence. **Main risk:** Deduct issuer equity spread, pair hedge cost, borrow, and holiday/earnings gap risk.
