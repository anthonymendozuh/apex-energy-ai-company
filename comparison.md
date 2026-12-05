# Comparison — Multi-Agent Team vs Single AI

Same input (ORD-001 from Checkpoint LAN Co.). Same business rules. Different execution.

---

## Side-by-side on the five key errors

| # | Issue | Single AI | 5-agent team |
|---|-------|-----------|---------------|
| 1 | AE-ALPHA-16 short-fill | Promised 480 to customer — would ship 390 and look like a broken promise | Inventory flagged PARTIAL at top of its report. Comms told the customer up front (390 of 480). Fulfillment v1 initially ignored it; QA caught it and sent Fulfillment back. |
| 2 | Vague ETA | "4–7 business days (Dec 10–15)" — a window that ends the same day as the tournament | Freight transit + buffer + explicit calendar date: Dec 11. Customer has 3 days of buffer before their Dec 14 event. |
| 3 | Reorder flags | Not produced | Inventory emitted reorder triggers for AE-LION-12 and AE-ALPHA-16 |
| 4 | Weight calc | "~817 kg" (approximate) | 92 cases × 8.6 kg = 791.2 kg (shown math) |
| 5 | Review step | None | Explicit QA pass; v1 of fulfillment rejected; v2 approved. Nothing shipped without sign-off. |

## Where the team structure helped

- **Separation of concerns.** Inventory's job was to notice PARTIAL. Fulfillment's job was to turn Inventory's output into shipping paperwork. When Fulfillment missed the PARTIAL, QA — a dedicated reviewer role — caught it by cross-checking the two files. A single AI sees one giant prompt, not two separate deliverables that disagree.
- **Review loop.** Because QA is a distinct role with its own instructions ("be willing to reject"), it actually rejected. A single AI model asked to self-review often rubber-stamps its own output.
- **Specialized tone.** Comms writes in brand voice; Fulfillment writes for a warehouse team; QA writes in a terse review format. One AI blurs these.
- **Different AI tools catch different things.** Claude Code runs Coordinator/Inventory/QA (deliberate, careful roles). Codex runs Fulfillment/Comms (production work). Diversity of models reduces the chance of all agents making the same mistake.
- **Freeze-protection flag.** The single AI shipped to Seattle in December with no cold-weather handling. Fulfillment's instruction file forces it to add that flag; the team didn't miss it.

## Where the single AI held up

- Structure. The baseline did produce roughly the right types of documents.
- Carrier choice. Picked Freight correctly (95 cases > 50 threshold).
- Response time. One prompt, one response — faster if correctness wasn't a concern.

## Where the team was worse

- **More overhead per order.** 5 agents, 4 task files, 2 QA passes to fulfill one order. If every order were simple, this would be wasteful.
- **Interdependence can stall.** Comms is downstream of Fulfillment; if Fulfillment stalls, Comms stalls. A single AI has no such dependency.
- **Instruction-file maintenance.** 5 files to keep in sync as the business changes. Single AI has 1 prompt.

## Bottom line

The team structure is overkill for a trivial order but pays off exactly when the single AI fails: cross-document consistency, catching a short-fill before it becomes a customer complaint, and formal sign-off before anything leaves the warehouse. For a scenario where errors cost real money (promising 480 cans you don't have, missing a grand-opening tournament), the review loop and role separation are the whole point.
