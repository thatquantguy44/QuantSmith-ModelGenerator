# Research skill — Agency MBS Factor-Release Repo Coverage Shock
**QMG-20261130-06 | A — Securities finance | US Fannie Mae agency MBS pools | priority 92/100 | proposed design**

1. State the market decision (precompute expected margin and principal-cash needs when factor files publish) and freeze hypothesis: Does a first-release factor model lower next-day coverage shortfalls >=10% versus prior-month roll-forward with no larger cash buffer?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US Fannie Mae agency MBS pools cases including Replace first-release factors with revisions and ensure later corrections cannot improve historical decisions. Validate constraints: Factor revision vintage and publication time; no price or agreement term after next-day decision.
4. Fit Prior-month factor with fixed prepayment rate on training vintages. Hold out later events and compare pool-level factor surprise model plus deterministic coverage calculator; consider hierarchical prepayment state model and robust liquidity buffer only on demonstrable need.
5. Deduct Published factor is public; repo balances and eligible pool agreements are private. Apply falsification: Stop if fewer than 10% simulated shortfalls prevented or buffer rises relative to baseline.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US Fannie Mae agency MBS pools events only after revalidation of clocks and rights.
