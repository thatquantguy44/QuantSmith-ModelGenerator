# SPEC — Japan Wage-Release Surprise and JGB Term Premium
**QMG-20261130-13 | B — Domestic/global quant markets | Japan wages, nominal JGBs and yen | priority 94/100 | proposed design**

## Hypothesis and outcome
Does contractual-earnings surprise improve 2- to 10-year JGB curve move forecasting beyond Tankan and inflation consensus? The unit of study and decision is Japan wages, nominal JGBs and yen; the proposed action is to adjust Japanese duration risk on dated wage releases. The null is no improvement over Tankan-only JGB duration neutral.

## Mathematics (proposed, units must be checked)
$\Delta y_{n,t}=a_n+b_n(w_t-E_{t^-}w_t)+c_n\Delta\pi_t+d_n\Delta r_t+\epsilon_{n,t};\quad |DV01(w)|\le D$

Variables: y_n=JGB n-year yield; w=published earnings; E=pre-release forecast; π=inflation expectation; r=global rates control; D=approved DV01. Hard constraints: All control series use pre-release snapshots; hedge FX if comparing USD returns; no same-second fill assumed. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-13-1:** Freeze first-public snapshots of Japan Ministry of Health, Labour and Welfare monthly labour survey, Bank of Japan Tankan data, Japan Ministry of Finance JGB issuance guide with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-13-2:** Evaluate the decision using Tankan-only JGB duration neutral and then local projections by wage surprise and inflation regime, with Subtract JGB futures spread, DV01 slippage, FX hedge carry and release-time fill latency.
- **NFR-13-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: All control series use pre-release snapshots; hedge FX if comparing USD returns; no same-second fill assumed.
- **AC-13-1:** Stop if out-of-sample beta intervals include zero across most maturities or post-fee gain <=0.
- **AC-13-2:** Pre-register negative test: Use revisions as fake initial wages and verify inflated result is excluded; placebo on prior trading day.

**Required data / decision clock:** Japan release timestamp (JST) followed by first available JGB quote; first reported wage vintage only. Commercial gap: licensed JGB futures/yield ticks and pre-release economist forecasts. Permissioned gap: approved duration limits and execution history if implemented. **Main risk:** Subtract JGB futures spread, DV01 slippage, FX hedge carry and release-time fill latency.
