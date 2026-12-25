# 15 — Vietnam domestic value-added export exposure

Category: B — Domestic/global quant | Geography: Vietnam/Asian macro and equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Proposed Python 3.11 environment: Polars for OECD TiVA vintages, Vietnam sector exports and production, FX and issuer geography normalization, DuckDB/Arrow for vintage materialization, NumPy/SciPy for numerical checks, statsmodels/scikit-learn for baseline and candidate; Hypothesis for negative fixtures. pytest for gross exports rise with lower domestic share; missing sector mapping. Adapter contract fetch(manifest, as_of) -> typed rows; fit(train, seed) -> versioned model; evaluate(holdout, model, baseline) -> metrics and hard violations. No external write APIs. Pin exact direct/transitive versions with uv lock and hashes after clean build/license review; none pinned or tested yet. BLOCKED until sample schema and approved access; only design interfaces.
