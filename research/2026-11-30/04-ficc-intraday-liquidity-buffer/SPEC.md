# SPEC — FICC Intraday Margin Cash Buffer under Settlement Shocks
**QMG-20261130-04 | A — Securities finance | US cleared Treasury and agency repo | priority 94/100 | proposed design**

## Hypothesis and outcome
Can a cash-flow/clearing-call scenario buffer cut buffer cost >=8% versus a fixed peak buffer while preserving 99.5% on-time simulated payments? The unit of study and decision is US cleared Treasury and agency repo; the proposed action is to size an intraday cash buffer and sequence funding actions for margin calls. The null is no improvement over Fixed historical-peak buffer.

## Mathematics (proposed, units must be checked)
$\min_{b,u_t}\kappa b+\sum_t c_tu_t+\lambda\operatorname{CVaR}_{.995}(D_t^{stress}-b-\sum_{\tau\le t}u_\tau);\quad b+\sum_{\tau\le t}u_\tau\ge D_t^{scheduled}$

Variables: b=pre-positioned cash; u=incremental funding; D^stress=stressed margin and settlement debit; D^scheduled=known due debit; c=funding cost; κ=buffer carry. Hard constraints: Funding lead time, CCP notice rules, authorized credit lines and no negative available cash. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-04-1:** Freeze first-public snapshots of DTCC FICC risk management, DTCC FICC risk-management FAQ with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-04-2:** Evaluate the decision using Fixed historical-peak buffer and then scenario linear program using public methodology proxies, with Official risk documents describe mechanism, not anyone's member-specific margin history.
- **NFR-04-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Funding lead time, CCP notice rules, authorized credit lines and no negative available cash.
- **AC-04-1:** No-go if >0.5% simulated payment lateness or cost saving <8% after stresses.
- **AC-04-2:** Pre-register negative test: Replay missing/inverted notices and 3-sigma price gap; fails closed to larger buffer.

**Required data / decision clock:** Only notices and price snapshots timestamped before funding decision; test 15-minute horizons by FICC calendar. Commercial gap: licensed intraday rate/price and clearing methodology parameters. Permissioned gap: approved clearing notices, positions, account cash and credit line terms. **Main risk:** Official risk documents describe mechanism, not anyone's member-specific margin history.
