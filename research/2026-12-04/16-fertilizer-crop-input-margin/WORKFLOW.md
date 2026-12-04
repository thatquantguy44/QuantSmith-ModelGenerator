# WORKFLOW — Cross-Border Fertilizer Cost Shock and Crop Input Margin
1. Define Quantify fertilizer-sensitive crop margins and hedge input/output exposure jointly. and freeze H1/metric threshold.
2. Capture source snapshots for World Bank fertilizer and crop price series, historical crop input coefficients, harvest/yield, FX, local basis and transport costs; validate timing: Monthly public price vintage after release; pre-season nutrient weights; annual USDA values not current foreign application rates.
3. Run synthetic negative cases (Zero fertilizer exposure, outdated price survey rejected, exchange conversion, yield drought); quarantine missing/invalid observations.
4. Generate feasible baseline (Crop-price-only margin proxy) and cost ledger.
5. Train or construct Structural input-output margin scenario with lagged procurement; compare advanced alternative on validation only.
6. Replay same frozen holdout with Margin MAE, hedge ES, sensitivity to input price, FX and yield; stress World Bank benchmark differs from farmgate cost; annual weights, subsidies and currency distort pass-through; compute actual capacity and costs only with evidence.
7. Gate: 10% improvement with pre-season data; zero invented foreign nutrient quantities; no trading claim absent executable inputs. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
