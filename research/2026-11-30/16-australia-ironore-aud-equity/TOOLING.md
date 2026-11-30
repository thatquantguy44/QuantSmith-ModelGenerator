# TOOLING — Australia Iron-Ore Export Revisions and AUD/Mining Equity Exposure
**QMG-20261130-16 | B — Domestic/global quant markets | Australia iron ore, AUD/USD and Australian listed miners | priority 91/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for Australia iron ore, AUD/USD and Australian listed miners event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for price/quantity decomposition in matched release windows; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_australia_ironore_aud_equity(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Iron-ore price-only hedge can be a spreadsheet/manual rule for few observations; Bayesian multi-output cross-asset exposure model requires separate proof of value. licensed ASX, AUD and iron-ore price/consensus forecasts and approved benchmark exposures and trading costs are unavailable in this public design.
