# Research skill — Convertible Delta-Hedge Rebalance Borrow Demand
**QMG-20261130-07 | A — Securities finance | US convertible issuers and listed common equity | priority 91/100 | proposed design**

1. State the market decision (forecast borrow demand after conversion-price and corporate-action changes) and freeze hypothesis: Does contract-adjusted convertible delta exposure improve 5-day borrow-demand ranking >=5% NDCG over short-interest and issuance-size controls?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US convertible issuers and listed common equity cases including Remove convertible term updates published after test decision; hold out issuers and restructurings. Validate constraints: Issuance date and conversion adjustment effective dates; hedge sizing bounded by public issue outstanding.
4. Fit Short interest plus new issue notional rank on training vintages. Hold out later events and compare convertible terms parser + transparent delta approximation; consider joint latent demand state-space model with issuance and unwind hazard only on demonstrable need.
5. Deduct No inference that all hedgers borrow; synthetic exposure is an upper bound, not actual client behavior. Apply falsification: Stop if NDCG lift <5% or realized net financing benefit <=0 in untouched issuers.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US convertible issuers and listed common equity events only after revalidation of clocks and rights.
