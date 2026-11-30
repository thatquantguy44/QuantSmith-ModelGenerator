# TOOLING — Concurrent Locate Queue Fairness and Capacity Allocation
**QMG-20261130-03 | A — Securities finance | US equity stock-loan locates | priority 95/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US equity stock-loan locates event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for min-cost flow with calibrated conversion probabilities; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_locate_queue_fairness(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Timestamp FIFO with hard capacity check can be a spreadsheet/manual rule for few observations; online constrained bandit with conservative off-policy evaluation requires separate proof of value. licensed stock-loan indicative fee, quote and short interest and approved timestamped locate, actual fill, revocation and inventory logs are unavailable in this public design.
