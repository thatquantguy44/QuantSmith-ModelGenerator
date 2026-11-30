# EVALS — FICC Intraday Margin Cash Buffer under Settlement Shocks
**QMG-20261130-04 | A — Securities finance | US cleared Treasury and agency repo | priority 94/100 | proposed design**

**Baseline versus candidate:** Fixed historical-peak buffer vs scenario linear program using public methodology proxies on a later untouched US cleared Treasury and agency repo event window. Score Cost of carry, breach probability, missed deadlines, extreme shortfall USD; report units, bootstrap cluster, confidence interval and any null result. Apply Official risk documents describe mechanism, not anyone's member-specific margin history. rather than using mid quotes as fills.

**Falsification / stop:** No-go if >0.5% simulated payment lateness or cost saving <8% after stresses. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Replay missing/inverted notices and 3-sigma price gap; fails closed to larger buffer. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive US cleared Treasury and agency repo instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
