# SPEC — South African Fiscal Surprise and Inflation-Linked Bond Breakevens
**QMG-20261130-19 | B — Domestic/global quant markets | South Africa nominal and inflation-linked sovereign bonds and ZAR | priority 88/100 | proposed design**

## Hypothesis and outcome
Do first-public budget borrowing and debt-service revisions explain 5-day real-versus-nominal yield changes beyond global rates and inflation releases? The unit of study and decision is South Africa nominal and inflation-linked sovereign bonds and ZAR; the proposed action is to separate inflation compensation from credit/fiscal premium at budget release. The null is no improvement over Global-rate beta and prior inflation breakeven.

## Mathematics (proposed, units must be checked)
$\Delta BE_{n,t}=\Delta y_{n,t}^{nom}-\Delta y_{n,t}^{real}=\alpha+\beta FiscalSurp_t+\gamma Liq_t+\delta Global_t+\epsilon$

Variables: BE=nominal minus matched-duration real yield; FiscalSurp=budget revision versus pre-budget forecast; Liq=bid/ask proxy. Hard constraints: Match duration and tax treatment; nominal/linker price quotes must both be executable; FX hedge if foreign investor. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-19-1:** Freeze first-public snapshots of South African National Treasury 2026 budget data, South African National Treasury debt operations and data with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-19-2:** Evaluate the decision using Global-rate beta and prior inflation breakeven and then matched-duration budget event study with liquidity controls, with Subtract thin linker bid/ask, duration hedge cost, tax difference and FX hedge where relevant.
- **NFR-19-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Match duration and tax treatment; nominal/linker price quotes must both be executable; FX hedge if foreign investor.
- **AC-19-1:** No-go if fiscal coefficient not robust to matched global shocks or net hedge value <=0.
- **AC-19-2:** Pre-register negative test: Swap budget final annex for initial release; exclude late appendix fields from as-of features.

**Required data / decision clock:** Budget document posting time is event; do not use Excel revisions uploaded after initial speech as contemporaneous. Commercial gap: licensed nominal/linker bid-ask and FX hedge rates. Permissioned gap: approved duration/FX risk limits and executed quotes. **Main risk:** Subtract thin linker bid/ask, duration hedge cost, tax difference and FX hedge where relevant.
