# SPEC — European LNG Terminal Bottlenecks and TTF Calendar Spreads
**QMG-20261130-12 | B — Domestic/global quant markets | EU LNG import terminals and European natural gas | priority 95/100 | proposed design**

## Hypothesis and outcome
Do first-public terminal flow shortfalls predict next-week TTF calendar-spread changes beyond storage and weather baselines? The unit of study and decision is EU LNG import terminals and European natural gas; the proposed action is to hedge TTF front/next-month spread exposure to observable terminal flow congestion. The null is no improvement over Storage-only calendar spread regression.

## Mathematics (proposed, units must be checked)
$\Delta(F_{1}-F_{2})_{t:t+5}=\alpha+\beta (\hat Q_t-Q_t)/K_t+\gamma W_t+\delta S_t+\epsilon_t$

Variables: F1,F2=TTF front/next futures EUR/MWh; Q=public gas inflow; K=terminal capacity; W=as-known weather; S=published storage. Hard constraints: No physical shipment inferred from delayed aggregate dashboard; trade only exchange-open tradable lots with margin limits. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-12-1:** Freeze first-public snapshots of IEA gas trade flow data product, ENTSO-G European Gas Flow dashboard with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-12-2:** Evaluate the decision using Storage-only calendar spread regression and then regional pipeline/LNG flow residual with storage controls, with Deduct TTF futures bid/ask, margin, roll and cross-border gas transmission limits.
- **NFR-12-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: No physical shipment inferred from delayed aggregate dashboard; trade only exchange-open tradable lots with margin limits.
- **AC-12-1:** Reject if holdout CVaR not improved or net hedge costs exceed avoided loss.
- **AC-12-2:** Pre-register negative test: Move flow release times one day earlier; leakage sentinel should raise estimated performance then fail audit.

**Required data / decision clock:** Capture ENTSOG/IEA feed update and corrections; decision after publication, not flow observation timestamp. Commercial gap: licensed TTF futures, vessel AIS and weather ensemble. Permissioned gap: approved portfolio exposure and execution costs if used for hedging. **Main risk:** Deduct TTF futures bid/ask, margin, roll and cross-border gas transmission limits.
