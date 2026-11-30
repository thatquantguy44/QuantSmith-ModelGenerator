# Research skill — Option Expiry Open Interest and Intraday Hedge-Liquidity Limits
**QMG-20261130-18 | B — Domestic/global quant markets | US listed index options and index futures | priority 89/100 | proposed design**

1. State the market decision (throttle intraday volatility hedge sizing around expiry) and freeze hypothesis: Does an uncertainty-bounded OI exposure envelope reduce intraday hedge slippage >=5% over volume-only rules without assuming dealer position sign?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US listed index options and index futures cases including Invert assumed dealer gamma sign and replay expiries; robust sizing must remain feasible. Validate constraints: Respect previous-day OI timing, strike/expiry mapping, option multiplier, exchange halt and margin.
4. Fit Volume and realized-volatility fixed sizing on training vintages. Hold out later events and compare robust gamma-exposure envelope and risk cap; consider partially observed inventory filter with independent direction evidence only on demonstrable need.
5. Deduct Use executable index future bid/ask and options surface with conservative inventory direction. Apply falsification: Stop if post-cost slippage improvement <5% or tail shortfall exceeds volume-only rule.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US listed index options and index futures events only after revalidation of clocks and rights.
