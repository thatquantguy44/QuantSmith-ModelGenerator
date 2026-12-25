# 20 — Panama Canal advance-slot option and freight exposure

Category: B — Domestic/global quant | Geography: Global shipping and commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Proposed Python 3.11 environment: Polars for Canal program announcements, booking availability, vessel classes, water restrictions, historical voyage and freight quotes normalization, DuckDB/Arrow for vintage materialization, NumPy/SciPy for numerical checks, statsmodels/scikit-learn for baseline and candidate; Hypothesis for negative fixtures. pytest for unavailable slot, drought restriction, missed arrival window. Adapter contract fetch(manifest, as_of) -> typed rows; fit(train, seed) -> versioned model; evaluate(holdout, model, baseline) -> metrics and hard violations. No external write APIs. Pin exact direct/transitive versions with uv lock and hashes after clean build/license review; none pinned or tested yet. BLOCKED until sample schema and approved access; only design interfaces.
