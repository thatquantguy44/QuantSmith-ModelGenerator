# TOOLING — Treasury Fail-Charge Pass-Through Chain Ledger
**QMG-20261130-05 | A — Securities finance | US Treasury delivery chains | priority 93/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US Treasury delivery chains event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for deterministic event-sourced leg matching with tolerance windows; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_fails_charge_chain_ledger(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Weekly net fails by issue and counterparty can be a spreadsheet/manual rule for few observations; graph-based chain diagnosis and calibrated claim-review queue requires separate proof of value. licensed settlement status confirmations and approved settlements, contract terms, dispute and charge ledger are unavailable in this public design.
