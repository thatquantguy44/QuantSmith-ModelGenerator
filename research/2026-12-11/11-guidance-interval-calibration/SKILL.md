---
name: guidance-interval-calibration
description: "Research workflow for US Earnings Guidance Interval Calibration; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Management guidance ranges are not necessarily calibrated probabilistic intervals; comparing midpoints loses information.
1. Read SPEC and SOURCES; verify issuer × metric × filing accession: guidance range, basis, fiscal period, release time, subsequent first reported outcome. 2. Apply clock: After first verified public guidance; corrections become new events; outcome never input. 3. Build deterministic fixture and Unadjusted guidance endpoints with stated nominal calibration assumption. 4. Run proposed Hierarchical conformal calibration stratified by metric and horizon only after baseline parity. 5. Challenge Non-GAAP definition changes, selective guidance and withdrawn guidance, fiscal periods; include delistings. 6. Evaluate Interval score, empirical coverage, extraction precision ≥98%; ≥10% score improvement at ≥70% eligible coverage. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Distributional regression with selective prediction and revision hazard. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
