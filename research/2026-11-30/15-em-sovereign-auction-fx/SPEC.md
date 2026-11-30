# SPEC — Emerging-Market Sovereign Auction Tail and Currency Forward Stress
**QMG-20261130-15 | B — Domestic/global quant markets | South Africa and Indonesia local sovereign bonds and FX forwards | priority 92/100 | proposed design**

## Hypothesis and outcome
Do post-publication tail z-scores forecast 2-day local FX forward basis changes after global dollar and sovereign supply controls? The unit of study and decision is South Africa and Indonesia local sovereign bonds and FX forwards; the proposed action is to hedge local FX duration following auction demand surprises. The null is no improvement over Global USD plus local-rate beta.

## Mathematics (proposed, units must be checked)
$\Delta basis_{c,t:t+2}=\alpha_c+\beta_c tail_{c,t}+\gamma_c USD_t+\delta_c supply_t+\epsilon;\quad |w_c|\le L_c$

Variables: basis=forward minus spot carry adjusted for rate differential; tail=auction yield versus pre-auction when-issued yield; w=hedge notional. Hard constraints: Pre-auction yield must exist and be timestamped; country capital controls and deliverable/NDF distinctions override trade plan. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-15-1:** Freeze first-public snapshots of South African National Treasury debt operations and data, Indonesia Ministry of Finance sovereign issuance and auction results with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-15-2:** Evaluate the decision using Global USD plus local-rate beta and then country-hierarchical auction-tail local projection, with Deduct country-specific local-bond and FX-forward/NDF spread, carry and settlement frictions.
- **NFR-15-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Pre-auction yield must exist and be timestamped; country capital controls and deliverable/NDF distinctions override trade plan.
- **AC-15-1:** Stop if effect fails in both countries or post-cost hedging does not improve expected shortfall.
- **AC-15-2:** Pre-register negative test: Substitute final auction tail before official release; reject any benefit from pre-publication leakage.

**Required data / decision clock:** Use official auction result published at local time; decision at next executable forward quote; Indonesian export controls published before release only. Commercial gap: licensed local auction histories, pre-auction yields, FX forwards and issuance calendar. Permissioned gap: approved country risk limits and hedge trades. **Main risk:** Deduct country-specific local-bond and FX-forward/NDF spread, carry and settlement frictions.
