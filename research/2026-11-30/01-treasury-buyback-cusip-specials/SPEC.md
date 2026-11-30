# SPEC — Treasury Buyback Acceptance and CUSIP Repo Specialness
**QMG-20261130-01 | A — Securities finance | US off-the-run Treasury notes and bonds | priority 97/100 | proposed design**

## Hypothesis and outcome
Do CUSIPs accepted in a buyback display at least 2 bp more subsequent repo specialness than maturity-matched unaccepted eligible CUSIPs, after announcement information is held fixed? The unit of study and decision is US off-the-run Treasury notes and bonds; the proposed action is to reserve CUSIP-specific borrow inventory before buyback settlement. The null is no improvement over Maturity-matched prior-day GC-minus-special spread.

## Mathematics (proposed, units must be checked)
$\Delta s_i=\alpha_{m(i),t}+\beta A_i/O_i+\gamma X_i+\epsilon_i;\quad \max_{0\le q_i\le Q_i}\sum_i q_i(\widehat{\Delta s}_i-c_i)/10^4-\lambda\operatorname{CVaR}_{.95}(L(q))$

Variables: s=GC minus issue repo rate in bp; A=accepted par; O=outstanding par; q=USD notional reserved; c=carry+fail cost in bp; Q=authorized USD ceiling; m=maturity bucket; L=USD shortfall. Hard constraints: Cash, authorized CUSIP and concentration ceilings; no inventory commitment without live quote and settlement confirmation. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-01-1:** Freeze first-public snapshots of US Treasury buyback announcements/results, New York Fed primary dealer financing and fails statistics with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-01-2:** Evaluate the decision using Maturity-matched prior-day GC-minus-special spread and then matched difference-in-differences with announcement-time controls, with Issue liquidity, repo quote depth, fail fees and concentration limits may overwhelm a few bp.
- **NFR-01-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Cash, authorized CUSIP and concentration ceilings; no inventory commitment without live quote and settlement confirmation.
- **AC-01-1:** Falsify if matched lower confidence bound for incremental spread is <=0 bp or cost-inclusive gain is <=0 on holdout.
- **AC-01-2:** Pre-register negative test: Shift buyback acceptance dates +20 trading days and compare unaccepted CUSIPs; no positive placebo.

**Required data / decision clock:** Buyback acceptance publication timestamp; decide only after that release and before next executable repo quote. Commercial gap: licensed issue-level repo quotes and issue float. Permissioned gap: approved CUSIP positions, available borrow and funding limits. **Main risk:** Issue liquidity, repo quote depth, fail fees and concentration limits may overwhelm a few bp.
