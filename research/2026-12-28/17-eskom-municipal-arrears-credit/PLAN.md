# South Africa municipal arrears-to-sovereign contingent risk

Q27-17 | B — Domestic & Global Markets | South Africa utility credit and sovereign rates

## Architecture and contract
Adapter eskom_municipal_arrears_credit.ingest maps Government Dec 14 announcement reports arrears at September 30; not guarantee calls or municipal-level payment history. into timestamped records; separate licensed adapter for Eskom and sovereign executable bond spreads, issuer financial history; permissioned Optional approved credit exposures and guarantee terms stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: A_t=A_(t-1)+Bill_t-Cash_t-Writeoff_t+u_t; L_s=max(0,OperatingNeed_s-Cash_s-verified funding_s); contingent sovereign draw G_s<=min(L_s,eligible guarantees_s) only with trigger. A arrears, all cash flows in ZAR.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At official release or issuer filing; separate arrears reference date from announcement date.
Implement baseline Lagged Eskom debt and sovereign spread first, then Evidence-backed arrears bridge and scenario cash deficit. Challenger Hierarchical municipal collection transition and partial-ID guarantee draw only after simple model survives holdout; otherwise stop. Domain-specific failure: Debt relief writeoff changes arrears but produces no immediate cash receipt.
Data acquisition, schema validation and real runtime remain BLOCKED.
