# SPEC — Convertible Delta-Hedge Rebalance Borrow Demand
**QMG-20261130-07 | A — Securities finance | US convertible issuers and listed common equity | priority 91/100 | proposed design**

## Hypothesis and outcome
Does contract-adjusted convertible delta exposure improve 5-day borrow-demand ranking >=5% NDCG over short-interest and issuance-size controls? The unit of study and decision is US convertible issuers and listed common equity; the proposed action is to forecast borrow demand after conversion-price and corporate-action changes. The null is no improvement over Short interest plus new issue notional rank.

## Mathematics (proposed, units must be checked)
$\widehat{D}_{it}=\sum_b N_{bt}\,\Delta_{bt}/CR_{bt};\quad z_{it}=D_{it}/A_{it}$

Variables: N=convertible principal; Δ=estimated bond-to-equity hedge delta; CR=USD per underlying share conversion ratio; D=estimated shares; A=available shares. Hard constraints: Issuance date and conversion adjustment effective dates; hedge sizing bounded by public issue outstanding. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-07-1:** Freeze first-public snapshots of FINRA TRACE market data overview, SEC public EDGAR API documentation, Federal Reserve FEDS securities-lending market-liquidity paper with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-07-2:** Evaluate the decision using Short interest plus new issue notional rank and then convertible terms parser + transparent delta approximation, with No inference that all hedgers borrow; synthetic exposure is an upper bound, not actual client behavior.
- **NFR-07-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Issuance date and conversion adjustment effective dates; hedge sizing bounded by public issue outstanding.
- **AC-07-1:** Stop if NDCG lift <5% or realized net financing benefit <=0 in untouched issuers.
- **AC-07-2:** Pre-register negative test: Remove convertible term updates published after test decision; hold out issuers and restructurings.

**Required data / decision clock:** Read dated indenture and as-of option inputs; decide after filing and before daily stock-loan pricing cutoff. Commercial gap: licensed convert terms, option surfaces, lendable inventory/fees. Permissioned gap: approved borrow locates, observed hedge flow and inventory. **Main risk:** No inference that all hedgers borrow; synthetic exposure is an upper bound, not actual client behavior.
