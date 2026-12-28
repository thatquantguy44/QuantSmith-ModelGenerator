---
name: loan-rights-subscription-funding
description: Evaluate loaned-share rights subscription funding optimizer with point-in-time inputs and explicit falsification.
---

# Loaned-share rights subscription funding optimizer

Q27-02 | A — Securities Finance | US equities / transferable and nontransferable rights

1. Resolve decision and units: max sum_s p_s [x(P_s-K)+z R_s]-costs; b*x+z<=Q; K*x<=C; x,z integer nonnegative, x shares subscribed, b rights/share, z rights sold, Q confirmed rights, K subscription price, C approved funding, R_s right sale value, P_s resulting share value. Only owner-authorized actions; uncertain oversubscription not available.
2. Load public references; document Public terms and DTC workflow do not establish borrower obligations or owner elections. and never substitute aggregates for missing granular labels.
3. Freeze cutoff: After announcement version and owner instruction are received, before applicable rights cutoff; later allotment excluded.
4. Build Manual exercise/sale workflow using announced deadline, then Integer allocation with rights and cash conservation; optional Scenario model with oversubscription uncertainty and late delivery risk.
5. Replay Nontransferable rights and oversubscription rejected when not explicitly approved. and check Lookahead via final subscription allotment; invalid transferable-right assumption.
6. Apply gate 10% lower weighted missed authorized election value; zero unauthorized actions; cash and rights reconcile exactly. Return evidence manifest, metrics, costs, failed tests and abstentions. Do not declare deployment or benefits. BLOCKED: implementation and rights.
