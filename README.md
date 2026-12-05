# Apex Energy — One-Person AI Company

**Course:** CS 4680 Prompt Engineering, Assignment 5
**Author:** Anthony Mendoza

A one-person e-commerce energy drink company where an AI team of five agents processes incoming orders end-to-end.

---

## The pitch

Apex Energy is a small e-commerce energy drink brand with three products — **Tiger Stripe** (classic), **Lion's Pride** (zero sugar), and **Alpha** (the max 16 oz). When an order comes in, five specialized AI agents handle it:

- **Coordinator (Operations Manager)** — the only agent the owner talks to; splits the work.
- **Inventory Specialist** — checks stock, reserves units, flags reorders.
- **Fulfillment Specialist** — packing slip, shipping details, ETA.
- **Customer Communications Writer** — order confirmation and shipping emails.
- **QA Reviewer** — checks every deliverable; sends work back when wrong.

Each agent has its own instruction file in `agents/`. Agents don't talk to each other directly — they pass work by writing files into shared folders (`tasks/`, `deliverables/`, `qa-review/`). Nothing ships without QA sign-off.

Two AI tools are used across the team:

- **Claude Code**: Coordinator, Inventory Specialist, QA Reviewer
- **Codex**: Fulfillment Specialist, Customer Communications Writer

The workspace is managed with [Herdr](https://herdr.dev) — one terminal pane per agent.

---

## Repo structure

```
apex-energy/
├── README.md
├── agents/
│   ├── 00-coordinator.md
│   ├── 01-inventory-specialist.md
│   ├── 02-fulfillment-specialist.md
│   ├── 03-customer-comms-writer.md
│   └── 04-qa-reviewer.md
├── incoming-orders/
│   └── order-001.md
├── tasks/
│   ├── inventory/task-001.md
│   ├── fulfillment/task-001.md
│   ├── comms/task-001.md
│   └── qa/task-001.md
├── deliverables/
│   ├── inventory/stock-check-001.md
│   ├── fulfillment/packing-slip-001.md       (v1 — REJECTED by QA)
│   ├── fulfillment/packing-slip-001-v2.md    (v2 — APPROVED)
│   ├── comms/customer-emails-001.md
│   └── final/order-001-complete.md
├── qa-review/
│   ├── review-001.md                         (pass 1 — HOLD)
│   └── review-001-v2.md                      (pass 2 — RELEASE)
├── baseline/
│   ├── prompt.md
│   └── single-ai-output.md
├── comparison.md
└── .herdr/
    └── config.yaml
```

---

## The scenario

`incoming-orders/order-001.md` is a bulk order from Checkpoint LAN Co. — a six-location esports venue chain — for their grand-opening tournament on Dec 14. They need 2,280 cans across three SKUs delivered to Seattle by Dec 12.

**What happens:**

1. Inventory flags one SKU (Alpha 16 oz) as PARTIAL — 390 of 480 available.
2. Fulfillment v1 misses the PARTIAL and produces a packing slip for the full 480 cans.
3. QA rejects Fulfillment v1 with specific notes on the mismatch and the downstream math errors.
4. Fulfillment produces v2 with the corrected 390 cans, back-order callout, and recomputed weight.
5. QA approves everything.
6. Coordinator assembles the final packet.

The review loop fires exactly once. Trace the full flow by reading the files in this order:

1. `incoming-orders/order-001.md`
2. `deliverables/inventory/stock-check-001.md`
3. `deliverables/fulfillment/packing-slip-001.md` (v1)
4. `deliverables/comms/customer-emails-001.md`
5. `qa-review/review-001.md` (REJECTS Fulfillment v1)
6. `deliverables/fulfillment/packing-slip-001-v2.md` (the revision)
7. `qa-review/review-001-v2.md` (APPROVES)
8. `deliverables/final/order-001-complete.md`

---

## Baseline comparison

`baseline/` contains the same order given to a single AI in one prompt. `comparison.md` lays out the differences: the single AI promised the customer 480 cans the company didn't have, gave a five-day ETA window instead of a committed date, skipped the reorder triggers, and missed the freeze-protection flag for a December Seattle shipment. The five-agent team caught all of it through role separation and QA review.
