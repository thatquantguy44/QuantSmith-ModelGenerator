# SPEC — Cyber Incident 8-K Amendments and Equity/Credit Liquidity
**QMG-20261130-11 | B — Domestic/global quant markets | US listed equities and corporate credit | priority 96/100 | proposed design**

## Hypothesis and outcome
Do first-public amendment details forecast 5-day credit-spread widening or equity spread persistence beyond the initial 8-K and sector matched events? The unit of study and decision is US listed equities and corporate credit; the proposed action is to allocate event-risk and credit exposure after newly filed or amended material-incident disclosures. The null is no improvement over Sector-matched average five-day reaction from original 8-K.

## Mathematics (proposed, units must be checked)
$\Delta y_{i,t:t+5}=\alpha_{sector,t}+\beta\Delta M_{it}+\gamma X_{it}+\epsilon_{it};\quad \max_{|w_i|\le L_i} \sum_i w_i\hat\mu_i-\lambda w^\top\Sigma w-C(w)$

Variables: y=credit OAS or equity spread; M=hand-audited incremental material-impact text; w=bounded exposure; L=liquidity limit; C=transaction costs. Hard constraints: Fit credit OAS and equity liquidity in separate unit-consistent models; only post-acceptance filings, risk/issuer and borrow limits. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-11-1:** Freeze first-public snapshots of SEC public-company cybersecurity disclosure guide, SEC public EDGAR API documentation with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-11-2:** Evaluate the decision using Sector-matched average five-day reaction from original 8-K and then structured filing-delta event study with issuer clustering, with Use post-filing executable bond/equity quotes and include bid/ask, gap risk, borrow and event-halt costs.
- **NFR-11-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Fit credit OAS and equity liquidity in separate unit-consistent models; only post-acceptance filings, risk/issuer and borrow limits.
- **AC-11-1:** No-go if incremental information coefficient <=0 or cost-adjusted risk reduction <=0 versus sector event baseline.
- **AC-11-2:** Pre-register negative test: Pretend amendments are known at initial filing: any improvement flags leakage; exclude issuer from train when testing issuer.

**Required data / decision clock:** SEC acceptance timestamp sets earliest available_at; decide next executable market window. Commercial gap: licensed bond and equity quotes, TRACE historical package. Permissioned gap: approved risk limits and execution records only if moving beyond public event research. **Main risk:** Use post-filing executable bond/equity quotes and include bid/ask, gap risk, borrow and event-halt costs.
