# TOOLING — European LNG Terminal Bottlenecks and TTF Calendar Spreads
**QMG-20261130-12 | B — Domestic/global quant markets | EU LNG import terminals and European natural gas | priority 95/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for EU LNG import terminals and European natural gas event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for regional pipeline/LNG flow residual with storage controls; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_eu_lng_terminal_flow_spreads(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Storage-only calendar spread regression can be a spreadsheet/manual rule for few observations; graph state-space supply routing plus robust hedge sizing requires separate proof of value. licensed TTF futures, vessel AIS and weather ensemble and approved portfolio exposure and execution costs if used for hedging are unavailable in this public design.
