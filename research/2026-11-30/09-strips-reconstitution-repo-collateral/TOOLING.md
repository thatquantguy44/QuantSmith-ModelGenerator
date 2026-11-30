# TOOLING — STRIPS Reconstitution and Coupon-Collateral Scarcity
**QMG-20261130-09 | A — Securities finance | US Treasury stripped principal/coupon securities | priority 89/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US Treasury stripped principal/coupon securities event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for deterministic conversion cost and eligibility screen; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_strips_reconstitution_repo_collateral(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Do nothing; finance each strip independently can be a spreadsheet/manual rule for few observations; integer matching with time-window and stressed execution constraints requires separate proof of value. licensed bid/ask quotes and collateral eligibility feeds and approved STRIPS positions, transformation rights, repo funding quotes are unavailable in this public design.
