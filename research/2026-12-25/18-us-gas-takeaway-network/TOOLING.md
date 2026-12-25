# 18 — US gas takeaway network binding capacity

Category: B — Domestic/global quant | Geography: US commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Proposed Python 3.11 environment: Polars for EIA pipeline vintages, in-service dates, production, demand, regional prices, outage and firm capacity where licensed normalization, DuckDB/Arrow for vintage materialization, NumPy/SciPy for numerical checks, CVXPY/HiGHS for constrained model; validate solver tolerances. pytest for announced but not commissioned segment; outage; disconnected node. Adapter contract fetch(manifest, as_of) -> typed rows; fit(train, seed) -> versioned model; evaluate(holdout, model, baseline) -> metrics and hard violations. No external write APIs. Pin exact direct/transitive versions with uv lock and hashes after clean build/license review; none pinned or tested yet. BLOCKED until sample schema and approved access; only design interfaces.
