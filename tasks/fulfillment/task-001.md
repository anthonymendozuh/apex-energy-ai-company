# Task — Fulfillment for ORD-001

**Assigned to:** Fulfillment Specialist
**From:** Coordinator (Operations Manager)
**Depends on:** `/deliverables/inventory/stock-check-001.md` (read before you start)

## Order to process

See `/incoming-orders/order-001.md`. Ship-to is in Seattle, WA.

## Required output

File: `/deliverables/fulfillment/packing-slip-001.md`

Must include:
1. Order ID, customer, ship-to address
2. Line-by-line packing slip with case counts (24 cans/case)
3. Total weight (8.6 kg per case)
4. Carrier selection (Ground <50 cases, Freight 50+)
5. Specific estimated delivery date — business days from today (today = 2026-12-04)
6. Special handling flags (fragile always; freeze-protection flag for PNW winter)

## Quality bar

- Show the weight math
- Delivery date must be a specific date, not a range
- If inventory flagged anything PARTIAL, this packing slip must reflect what actually ships, not what was ordered
- Under 400 words

## Deadline

EOD today. Mark DONE when `packing-slip-001.md` exists.

---

STATUS: DONE
