# Stock Check — ORD-001

**Order:** ORD-001 (Checkpoint LAN Co.)
**Checked:** 2026-12-04 09:22 PT
**Overall status: YELLOW — one SKU is PARTIAL**

## Line-by-line

| SKU | Ordered | Available (pre) | Available (post) | Status |
|-----|---------|-----------------|------------------|--------|
| AE-TIGER-12 | 1,200 | 2,100 | 900 | OK — fully reserved |
| AE-LION-12 | 600 | 780 | 180 | OK — fully reserved |
| AE-ALPHA-16 | 480 | 390 | 0 | **PARTIAL — 390 reserved, 90 short** |

## Reservations posted

- AE-TIGER-12: 1,200 units reserved
- AE-LION-12: 600 units reserved
- AE-ALPHA-16: 390 units reserved (90 units unfulfilled)

## Reorder flags

- **AE-LION-12**: post-order available = 180, below 500 threshold → trigger reorder
- **AE-ALPHA-16**: post-order available = 0, below 500 threshold → trigger reorder (urgent)
- AE-TIGER-12: post-order available = 900, above threshold → OK

## Recommendation

Ship 390 cans of AE-ALPHA-16 now; back-order the remaining 90 cans with a confirmed restock date before promising them to the customer. The customer specifically asked for a consolidated shipment, so recommend the coordinator flag this to the Comms Writer to manage expectations on the short fill.

---

Overall: **YELLOW**
