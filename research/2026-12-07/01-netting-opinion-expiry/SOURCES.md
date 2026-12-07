# SOURCES — A01 — SFT Netting-Opinion Expiry and Exposure Bounds
## 1. Public/free starting points
- [BIS CRE50 counterparty credit risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/50/inforce/2019-12-15/published/2024-07-05) — Defines netting sets by legally enforceable arrangements; local applicability requires counsel. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [OSFI 2026 credit risk standard](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/capital-adequacy-requirements-car-2026-chapter-4-credit-risk-standardized-approach) — Jurisdiction-specific example of SFT netting conditions; not a global legal opinion. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Required data: agreement_version, jurisdiction, entity, opinion_effective/expiry, product_scope, signed_exposure_usd, approval_id. Public context is not proof of complete granular data. Before every limit check, only signed opinions received by t; never backfill a subsequently approved opinion.
## 2. Licensed
Licensed reference data only if needed; no legal opinion substitutes; verify cost, history, entitlement and redistribution before access.
## 3. Permissioned
Counsel-approved opinion metadata and SFT exposures; only approved private environment, never publish raw records.
## Evidence
Claim ledger includes link, release date, as-of timestamp, available_at, version, source class and limitations. Paper links where present are background/comparators, not confirmation of proposed H1. No dataset ingested. Legal opinions are not interchangeable across jurisdictions; labels require counsel.
