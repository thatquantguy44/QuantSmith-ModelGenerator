# TOOLING — ADR Conversion Latency and Lending Inventory Mobility
**QMG-20261130-10 | A — Securities finance | US ADRs and home-market underlying shares (Japan, UK examples) | priority 88/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US ADRs and home-market underlying shares (Japan, UK examples) event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for cost-and-time threshold with hard calendar filter; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_adr_conversion_lending_inventory(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Zero conversion; serve ADR borrows from existing ADR inventory can be a spreadsheet/manual rule for few observations; stochastic network flow with FX and custody failure scenarios requires separate proof of value. licensed ADR/local prices, conversion quote and availability and approved inventory, depositary instruction, local custodian settlement evidence are unavailable in this public design.
