# TOOLING — Option Expiry Open Interest and Intraday Hedge-Liquidity Limits
**QMG-20261130-18 | B — Domestic/global quant markets | US listed index options and index futures | priority 89/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US listed index options and index futures event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for robust gamma-exposure envelope and risk cap; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_options_oi_expiry_vol(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Volume and realized-volatility fixed sizing can be a spreadsheet/manual rule for few observations; partially observed inventory filter with independent direction evidence requires separate proof of value. licensed intraday option/futures quotes and order-book depth and approved hedging book and realized execution cost are unavailable in this public design.
