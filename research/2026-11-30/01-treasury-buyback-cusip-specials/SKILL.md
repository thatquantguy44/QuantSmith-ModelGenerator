# Research skill — Treasury Buyback Acceptance and CUSIP Repo Specialness
**QMG-20261130-01 | A — Securities finance | US off-the-run Treasury notes and bonds | priority 97/100 | proposed design**

1. State the market decision (reserve CUSIP-specific borrow inventory before buyback settlement) and freeze hypothesis: Do CUSIPs accepted in a buyback display at least 2 bp more subsequent repo specialness than maturity-matched unaccepted eligible CUSIPs, after announcement information is held fixed?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US off-the-run Treasury notes and bonds cases including Shift buyback acceptance dates +20 trading days and compare unaccepted CUSIPs; no positive placebo. Validate constraints: Cash, authorized CUSIP and concentration ceilings; no inventory commitment without live quote and settlement confirmation.
4. Fit Maturity-matched prior-day GC-minus-special spread on training vintages. Hold out later events and compare matched difference-in-differences with announcement-time controls; consider hierarchical event response plus constrained CVaR reservation only on demonstrable need.
5. Deduct Issue liquidity, repo quote depth, fail fees and concentration limits may overwhelm a few bp. Apply falsification: Falsify if matched lower confidence bound for incremental spread is <=0 bp or cost-inclusive gain is <=0 on holdout.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US off-the-run Treasury notes and bonds events only after revalidation of clocks and rights.
