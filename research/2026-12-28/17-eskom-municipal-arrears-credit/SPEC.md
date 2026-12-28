# South Africa municipal arrears-to-sovereign contingent risk

Q27-17 | B — Domestic & Global Markets | South Africa utility credit and sovereign rates

## Hypothesis
10% lower next-report liquidity shortfall MAE; no unsupported guarantee recognition; sparse labels inconclusive.

## Formulation
A_t=A_(t-1)+Bill_t-Cash_t-Writeoff_t+u_t; L_s=max(0,OperatingNeed_s-Cash_s-verified funding_s); contingent sovereign draw G_s<=min(L_s,eligible guarantees_s) only with trigger. A arrears, all cash flows in ZAR.

REQ-Q27-17-01: implement Evidence-backed arrears bridge and scenario cash deficit against Lagged Eskom debt and sovereign spread.
REQ-Q27-17-02: enforce At official release or issuer filing; separate arrears reference date from announcement date.
REQ-Q27-17-03: reproduce Debt relief writeoff changes arrears but produces no immediate cash receipt.
NFR-Q27-17-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-17-01: 10% lower next-report liquidity shortfall MAE; no unsupported guarantee recognition; sparse labels inconclusive.
AC-Q27-17-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: Government Dec 14 announcement reports arrears at September 30; not guarantee calls or municipal-level payment history. Licensed: Eskom and sovereign executable bond spreads, issuer financial history. Permissioned: Optional approved credit exposures and guarantee terms.
Risks: Assuming writeoffs are cash receipts, conflating utility arrears with sovereign liabilities.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 130; annual benefit 85 net of incremental execution frictions, launch delay 6 months; driver $170m monitored credit exposure x 5 bp assumed decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = -1.9%; at 50% benefit -51.0%; zero benefit -100%; break-even annual benefit 86.7k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
