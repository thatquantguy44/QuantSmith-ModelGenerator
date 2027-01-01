# SKILL — Asset retirement obligation discount-rate unwind
B — Domestic/global quant | US energy and industrial credit | 11 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: aro-bridge-research
description: Research Asset retirement obligation discount-rate unwind with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: SEC EDGAR disclosures and XBRL; footnotes needed.
2. Freeze CIK, accession, ARO rollforward items, forecast horizon, cash settlement, filing_acceptance; At filing dissemination; original filings not restated retrospectively; targets from future filings.
3. Manually solve one synthetic example using A_t=A_{t−1}+Acc_t+New_t+Rev_t−Cash_t+u_t; A liability, Acc accretion, New new obligations, Rev estimate revisions, Cash settlements, u unexplained residual. Forecast cash with nonnegative hazard weights; liability is not undiscounted cash.; include zero/missing and boundary cases.
4. Fit/replay Lagged total ARO and capital expenditure, then Accession-aware liability bridge and panel regression; compare at identical capacity and friction.
5. Attack Mergers, disposals, classification changes and missing closed issuers; accretion not cash; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower next-year cash settlement MAE; ≥98% audited extraction precision, ≥60% issuer coverage.
