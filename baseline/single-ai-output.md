# Single-AI Output (Baseline)

What a single AI produced in one pass. Shown verbatim — no edits, no review loop.

---

## Stock Check

| SKU | Ordered | Available | Status |
|-----|---------|-----------|--------|
| AE-TIGER-12 | 1,200 | 2,100 | OK |
| AE-LION-12 | 600 | 780 | OK |
| AE-ALPHA-16 | 480 | 390 | Short by 90 |

## Packing Slip

Ship to: Checkpoint LAN Co. Distribution, 1455 NW Leary Way, Suite 300, Seattle, WA 98107

- 1,200 cans AE-TIGER-12 (50 cases)
- 600 cans AE-LION-12 (25 cases)
- 480 cans AE-ALPHA-16 (20 cases)
- Total: 95 cases, ~817 kg
- Carrier: FedEx Freight
- ETA: 4–7 business days (Dec 10 to Dec 15)

## Order Confirmation Email

Hi Kai,

Thanks for your order! We're shipping 1,200 Tiger Stripe, 600 Lion's Pride, and 480 Alpha cans to your Seattle location. Expected delivery is 4–7 business days.

Respawn inbound!
The Apex Team

## Shipping Notification

Hi Kai,

Your order has shipped via FedEx Freight! Tracking number: [tracking number here]. Expected arrival: next week.

The Apex Team

---

## What the single AI got wrong (observed by us — the AI did not flag these)

1. **Promised 480 AE-ALPHA-16 in the confirmation email** when only 390 are actually available. The customer would see this and expect 480.
2. **ETA is a 5-day window (Dec 10–15)**, not a committed date. The customer has a Dec 14 tournament and needs certainty — and the late end of the window is the same day as the event.
3. **No mention of the 90-can shortage** anywhere — not to the warehouse, not to the customer, not as a reorder trigger. Reorder alerts for AE-LION-12 (180 units, below 500 threshold) and AE-ALPHA-16 (0 after order) are also missing.
4. **Weight is approximate** ("~817 kg") instead of calculated. Freight carriers will reject vague weights.
5. **No distinction between tone-finished customer copy and internal fulfillment paperwork** — they're all written at the same casual level. "Respawn inbound!" is fine in an email; it's not fine on a packing slip.
6. **No freeze-protection flag** for a December shipment to Seattle — cans can freeze and rupture.
7. **Tracking placeholder format** is inconsistent ("[tracking number here]" instead of a standardized token).
8. **No review step** — the AI produced everything in one pass with no verification across documents. If the 480 vs 390 mismatch had made it to the customer, we'd have a credibility problem.

The single AI did get the carrier choice right (Freight for 95 cases) and the structure of the documents is roughly correct. But the actual numbers and the customer-facing commitments are wrong.
