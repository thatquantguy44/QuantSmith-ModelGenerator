# WORKFLOW — Treasury Buyback Acceptance and CUSIP Repo Specialness
**QMG-20261130-01 | A — Securities finance | US off-the-run Treasury notes and bonds | priority 97/100 | proposed design**

1. **Data:** Check buybacks provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Do CUSIPs accepted in a buyback display at least 2 bp more subsequent repo specialness than maturity-matched unaccepted eligible CUSIPs, after announcement information is held fixed? Outcome and decision are measured after Buyback acceptance publication timestamp; decide only after that release and before next executable repo quote.
3. **Baseline:** Replay Maturity-matched prior-day GC-minus-special spread using only as-of fields and constraints: Cash, authorized CUSIP and concentration ceilings; no inventory commitment without live quote and settlement confirmation.
4. **Candidate:** Try matched difference-in-differences with announcement-time controls; use hierarchical event response plus constrained CVaR reservation only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Falsify if matched lower confidence bound for incremental spread is <=0 bp or cost-inclusive gain is <=0 on holdout.) and negative test (Shift buyback acceptance dates +20 trading days and compare unaccepted CUSIPs; no positive placebo.).
6. **Review:** Independent finance and data-rights review examines Issue liquidity, repo quote depth, fail fees and concentration limits may overwhelm a few bp. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.
