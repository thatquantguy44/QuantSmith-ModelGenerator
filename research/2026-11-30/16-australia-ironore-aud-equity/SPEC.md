# SPEC — Australia Iron-Ore Export Revisions and AUD/Mining Equity Exposure
**QMG-20261130-16 | B — Domestic/global quant markets | Australia iron ore, AUD/USD and Australian listed miners | priority 91/100 | proposed design**

## Hypothesis and outcome
Do quantity-based first-release export surprises improve 20-day AUD and mining-equity relative returns beyond global iron-ore price changes? The unit of study and decision is Australia iron ore, AUD/USD and Australian listed miners; the proposed action is to shift cross-asset hedge when physical exports revise. The null is no improvement over Iron-ore price-only hedge.

## Mathematics (proposed, units must be checked)
$\hat r_{t:t+20}^{AUD,miner}=\alpha+\beta(Q_t-EQ_t)+\gamma(P_t-EP_t)+\delta C_t;\quad |w^{AUD}|+|w^{eq}|\le K$

Variables: Q=first-published export tonnes; P=iron-ore USD/ton; C=pre-known China demand; w=approved hedge weights. Hard constraints: Unit and export-revision controls, FX and equity trading hours, market/sector neutrality for equity leg. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-16-1:** Freeze first-public snapshots of Australian Bureau of Statistics iron ore export release example, World Bank commodity markets data with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-16-2:** Evaluate the decision using Iron-ore price-only hedge and then price/quantity decomposition in matched release windows, with Use post-release ASX/AUD quotes; subtract broker spread, FX hedge and stock turnover.
- **NFR-16-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Unit and export-revision controls, FX and equity trading hours, market/sector neutrality for equity leg.
- **AC-16-1:** Stop if quantity coefficient CI spans zero or no hedging improvement across three release-year splits.
- **AC-16-2:** Pre-register negative test: Replace first-published ABS quantities with revisions: performance lift must not survive production vintage audit.

**Required data / decision clock:** ABS observation month is not release day; react after ABS release and open quotes; freeze first-published trade table. Commercial gap: licensed ASX, AUD and iron-ore price/consensus forecasts. Permissioned gap: approved benchmark exposures and trading costs. **Main risk:** Use post-release ASX/AUD quotes; subtract broker spread, FX hedge and stock turnover.
