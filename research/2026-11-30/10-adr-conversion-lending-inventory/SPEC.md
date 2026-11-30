# SPEC — ADR Conversion Latency and Lending Inventory Mobility
**QMG-20261130-10 | A — Securities finance | US ADRs and home-market underlying shares (Japan, UK examples) | priority 88/100 | proposed design**

## Hypothesis and outcome
Can a time-safe conversion decision raise executable borrow fill by >=4 pp while keeping settlement fails <= baseline? The unit of study and decision is US ADRs and home-market underlying shares (Japan, UK examples); the proposed action is to decide whether ADR cancellation/deposit can release useful borrow inventory. The null is no improvement over Zero conversion; serve ADR borrows from existing ADR inventory.

## Mathematics (proposed, units must be checked)
$\max_{x_i}\sum_i x_i(f_iT_i-c_i^{FX}-c_i^{dep}-c_i^{sett});\quad x_i\le \min(A_i,R_iB_i)$

Variables: x=local shares converted; f=incremental fee in USD per share-day; T=loan days; c=FX, depositary and settlement costs in USD per share; A=local eligible shares; R=local shares per ADR; B=requestable ADR shares. Hard constraints: Depositary agreement, local holidays, FX settlement and custody ownership must all permit conversion. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-10-1:** Freeze first-public snapshots of SEC filed example of depositary share agreement, SEC public EDGAR API documentation with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-10-2:** Evaluate the decision using Zero conversion; serve ADR borrows from existing ADR inventory and then cost-and-time threshold with hard calendar filter, with Filed ADR agreements show possible terms, not currently executable conversion capacity.
- **NFR-10-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Depositary agreement, local holidays, FX settlement and custody ownership must all permit conversion.
- **AC-10-1:** Stop if fill improvement <4 pp or fails exceed existing ADR lending baseline.
- **AC-10-2:** Pre-register negative test: Inject reverse split ratio change and holiday mismatch; must reject stale ratio conversion.

**Required data / decision clock:** Read effective dated ADR ratio and agreement before order; decision before local-market/depositary cutoff. Commercial gap: licensed ADR/local prices, conversion quote and availability. Permissioned gap: approved inventory, depositary instruction, local custodian settlement evidence. **Main risk:** Filed ADR agreements show possible terms, not currently executable conversion capacity.
