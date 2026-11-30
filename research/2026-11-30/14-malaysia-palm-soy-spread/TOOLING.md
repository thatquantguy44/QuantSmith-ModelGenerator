# TOOLING — Malaysian Palm-Oil Stock Surprise and Soy-Oil Substitution Spread
**QMG-20261130-14 | B — Domestic/global quant markets | Malaysia palm oil, global soybean oil and edible-oil markets | priority 93/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for Malaysia palm oil, global soybean oil and edible-oil markets event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for inventory surprise with season and India-import controls; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_malaysia_palm_soy_spread(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Production-only release surprise can be a spreadsheet/manual rule for few observations; sparse regime-switching substitution elasticity and constrained hedge requires separate proof of value. licensed Bursa Malaysia and CBOT settlement history plus consensus and approved trading access and actual slippage if execution evaluated are unavailable in this public design.
