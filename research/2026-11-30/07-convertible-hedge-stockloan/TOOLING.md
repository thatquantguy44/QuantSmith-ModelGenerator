# TOOLING — Convertible Delta-Hedge Rebalance Borrow Demand
**QMG-20261130-07 | A — Securities finance | US convertible issuers and listed common equity | priority 91/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US convertible issuers and listed common equity event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for convertible terms parser + transparent delta approximation; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_convertible_hedge_stockloan(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Short interest plus new issue notional rank can be a spreadsheet/manual rule for few observations; joint latent demand state-space model with issuance and unwind hazard requires separate proof of value. licensed convert terms, option surfaces, lendable inventory/fees and approved borrow locates, observed hedge flow and inventory are unavailable in this public design.
