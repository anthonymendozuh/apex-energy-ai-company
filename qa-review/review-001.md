# QA Review — ORD-001 (Pass 1)

**Reviewer:** QA Reviewer
**Date:** 2026-12-04
**Order:** ORD-001 (Checkpoint LAN Co.)
**Overall verdict: HOLD**

---

## 1. Inventory stock check — `stock-check-001.md`

**Verdict: APPROVED**

- PARTIAL on AE-ALPHA-16 flagged clearly at top
- Reservation math reconciles: 2,100 − 1,200 = 900, 780 − 600 = 180, 390 − 390 = 0 ✓
- Reorder flags applied correctly
- Recommended next step included

No changes needed.

## 2. Fulfillment packing slip — `packing-slip-001.md` (v1)

**Verdict: REJECTED — SEND BACK**

Issues:

- **Critical**: Line item for AE-ALPHA-16 shows 480 cans / 20 cases. Inventory marked this SKU as PARTIAL with only 390 units reserved. The packing slip must reflect 390 cans / ~17 cases, not 480.
- **Downstream math errors**: Case total 95 is incorrect — should be 50 + 25 + 17 (rounding up) = 92 cases. Weight 817.0 kg is overstated — should be 92 × 8.6 = 791.2 kg.
- **Missing**: no note about the 90-can back-order of AE-ALPHA-16, which the warehouse team needs to know will ship separately.

Please produce `packing-slip-001-v2.md` with corrected line items, totals, and a back-order callout.

## 3. Customer emails — `customer-emails-001.md`

**Verdict: APPROVED**

- Email 1 correctly acknowledges the PARTIAL on AE-ALPHA-16 (390 of 480) — matches Inventory
- Delivery date (Dec 11) is consistent with what Fulfillment will produce after revision
- Brand voice is on — late-night / gamer-adjacent, honest, one exclamation point max
- `[TRACKING#]` placeholder used correctly
- Within word limits

No changes needed. (If Fulfillment's revised ETA differs from Dec 11, Comms will need a v2.)

## Cross-deliverable consistency check

- Inventory and Comms agree on 390 AE-ALPHA-16
- Fulfillment disagrees (says 480) — this is the issue
- Delivery date: Comms says Dec 11, Fulfillment v1 says Dec 11 → consistent ✓ (so Fulfillment v2 must keep Dec 11 or Comms also needs revision)

---

## Action for Coordinator

1. Re-issue `/tasks/fulfillment/task-001.md` with a note: "Match Inventory's 390 AE-ALPHA-16; recalculate cases and weight; add back-order note; hold Dec 11 ETA."
2. Hold the order — do NOT send to warehouse until v2 is approved.
3. Re-run QA on Fulfillment v2.

---

Overall: **HOLD until Fulfillment v2 approved**
