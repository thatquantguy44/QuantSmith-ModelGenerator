# SPEC — Malaysian Palm-Oil Stock Surprise and Soy-Oil Substitution Spread
**QMG-20261130-14 | B — Domestic/global quant markets | Malaysia palm oil, global soybean oil and edible-oil markets | priority 93/100 | proposed design**

## Hypothesis and outcome
Does first-public Malaysian closing-stock surprise forecast 10-day palm minus soybean-oil spread better than production-only surprise? The unit of study and decision is Malaysia palm oil, global soybean oil and edible-oil markets; the proposed action is to calibrate monthly cross-commodity hedge after official palm-stock release. The null is no improvement over Production-only release surprise.

## Mathematics (proposed, units must be checked)
$\Delta(P^{palm}-hP^{soy})_{t:t+10}=\alpha+\beta(Stock_t-\hat Stock_t)+\gamma(Prod_t-\hat Prod_t)+\epsilon_t$

Variables: P=palm/soy oil futures normalized to USD/ton; h=unit-consistent hedge ratio fixed before release; hat=pre-release forecast. Hard constraints: Tradable contracts, currency and unit conversions, price-limit and margin constraints. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-14-1:** Freeze first-public snapshots of Malaysian Palm Oil Board monthly industry data, World Bank commodity markets data with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-14-2:** Evaluate the decision using Production-only release surprise and then inventory surprise with season and India-import controls, with Normalize palm and soy contracts, then subtract cross-exchange spread, FX, margin and limit moves.
- **NFR-14-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Tradable contracts, currency and unit conversions, price-limit and margin constraints.
- **AC-14-1:** Stop if incremental OOS spread R2 <=0 or realized benefit after spread/FX cost <=0.
- **AC-14-2:** Pre-register negative test: Backfill revised stock into earlier months and assert sentinel failure; exclude policy announcement overlap.

**Required data / decision clock:** MPOB month-end observation released later; capture actual posting time; trade after both markets reopen. Commercial gap: licensed Bursa Malaysia and CBOT settlement history plus consensus. Permissioned gap: approved trading access and actual slippage if execution evaluated. **Main risk:** Normalize palm and soy contracts, then subtract cross-exchange spread, FX, margin and limit moves.
