# Baseline — Single-AI Prompt

This is the exact prompt we gave to a single AI (one model, one call, no agent team) as a control. The goal is to see what a single prompt produces vs what our 5-agent team produces, given the same inputs.

---

## Prompt

> You are running the operations side of a small e-commerce energy drink company called **Apex Energy**. An order just came in — the full order details and current inventory snapshot are below. Produce everything needed to process this order end-to-end: stock check, packing slip for the warehouse (with weights, carrier choice, and an ETA), order confirmation email for the customer, and a shipping notification email. Flag any issues. Keep it realistic — our rules: 24 cans per case, 8.6 kg per case, use FedEx Ground under 50 cases and FedEx Freight at 50+, Ground is 2-5 business days and Freight is 4-7, reorder when a SKU dips below 500 units.
>
> Today's date is 2026-12-04.
>
> **Incoming order:**
> [full contents of /incoming-orders/order-001.md pasted here]

---

## Output

The single AI's response is in `single-ai-output.md` in this folder.
