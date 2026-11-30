# WORKFLOW — Australia Iron-Ore Export Revisions and AUD/Mining Equity Exposure
**QMG-20261130-16 | B — Domestic/global quant markets | Australia iron ore, AUD/USD and Australian listed miners | priority 91/100 | proposed design**

1. **Data:** Check abs provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Do quantity-based first-release export surprises improve 20-day AUD and mining-equity relative returns beyond global iron-ore price changes? Outcome and decision are measured after ABS observation month is not release day; react after ABS release and open quotes; freeze first-published trade table.
3. **Baseline:** Replay Iron-ore price-only hedge using only as-of fields and constraints: Unit and export-revision controls, FX and equity trading hours, market/sector neutrality for equity leg.
4. **Candidate:** Try price/quantity decomposition in matched release windows; use Bayesian multi-output cross-asset exposure model only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if quantity coefficient CI spans zero or no hedging improvement across three release-year splits.) and negative test (Replace first-published ABS quantities with revisions: performance lift must not survive production vintage audit.).
6. **Review:** Independent finance and data-rights review examines Use post-release ASX/AUD quotes; subtract broker spread, FX hedge and stock turnover. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.
