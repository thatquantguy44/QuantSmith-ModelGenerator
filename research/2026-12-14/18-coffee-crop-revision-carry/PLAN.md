# PLAN — Coffee Crop-Year Revision and Calendar Carry
B — Domestic/global quant | Brazil/Vietnam/global coffee | ID 18
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed coffee_crop_revision_carry features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: USDA report prior and current released vintages, crop year, export and inventory, futures quotes; December 16 release unavailable today; use actual release clock.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline seasonal spread and lagged inventories; candidate release-event local projections; advanced state-space marketed supply with crop-year scenarios. Compare same decision universe, costs and constraints. Z=(Q_rev−Q_prev)/Use_prev; Q=tonnes crop-year production, Use=tonnes prior known usage; S=F_near−F_far USD/unit; constrain contract grade/currency and no roll leakage.
## Controls
Stress Brazil/Vietnam grades differ, two reports/year limits effective n. Fixture: unreleased report and revised crop-year mapping. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium-high/medium; sample size gate.
