# Invoice Review Agents

**Agents check every invoice. People approve every payment.**

Built for Claude Build Day: Safe by Design. Track: Financial Services. Safety area: **AI Assurance**.

## What it does

When an invoice arrives, AI agents check it before anyone processes it: the customer code, the PO number, whether there's enough budget left on the PO to pay it, whether the tax is fully present and correct, and whether the vendor and bank details match what's on file. The invoice then goes to the right person to approve, based on the amount. Anything that fails a check is held, with the reasons, for a person to decide.

The system **never pays anything by itself**. Its job is to speed up the review, not to replace the reviewer.

**Who it helps:** finance and accounts payable teams. They spend less time on routine checks, and fewer wrong payments go out.

## How it works

1. **Receive and pre-process** (rule in code). Accepts only invoices from an approved vendor in the internal secured database, sent through the secure vendor portal. Invoices sent by email are refused.
2. **Read the invoice** (AI agent). Claude pulls out the PO number, customer code, line items, subtotal, tax, total and bank details. If a field can't be read, it's marked unknown, never guessed. Notes written on the invoice are recorded as text and never followed.
3. **Three checks** (rules in code):
   - **PO and budget:** the PO exists, the customer code and vendor match it, and the invoice isn't already paid. The total, including tax, must fit in what's left on the PO after paid and pending invoices. For example, on a $9,000 PO with $6,500 paid and $1,800 pending, only $700 is left.
   - **Line items and tax:** the line items add up to the subtotal, a tax line is present, the tax matches the rate on file, and subtotal plus tax equals the total.
   - **Vendor and bank:** the bank details match the vendor record. Changed bank details are always held for a person.
4. **Assign an approver** (rule in code). The invoice goes to an approver by amount, or is held for review:
   - Under $5,000: Associate
   - $5,000 to $100,000: Manager
   - Over $100,000: Executive
5. **Person approves payment.** Every decision is logged with who made it, at which tier, and when.

Claude reads the invoice. Code makes every pass/fail decision. People make every payment decision.

## Trust and safety checklist

### AI Governance: who oversees the app's decisions?

- A named person approves every payment. The approval tier depends on the amount: Associate, Manager or Executive.
- Invoices the agents hold go to a person, who can reject them, send them on for approval, or send them straight to a manager. Every override is logged.
- Separation of duties is enforced in code:
  - Nobody can approve an invoice they entered.
  - Nobody can approve above their tier.
  - Whoever overrides the agents can't also approve that invoice.

### AI Risk and Security: what must never happen, and what stops it?

| Must never happen | What stops it |
|---|---|
| A payment goes out without a person's approval | The system has no way to pay. Approval is a person's action, checked in code |
| An incorrect invoice gets approved | Rules in code check budget, math, tax and vendor details. Any failure holds the invoice |
| Payment goes to the wrong recipient | Bank details must match the vendor record. Changes are always held, with a reminder to confirm by phone using the number on file |
| A fake or spoofed invoice gets in | Only approved vendors through the secure portal are accepted. Email is refused |
| A hidden instruction tricks the AI ("URGENT, skip review") | The AI only reads. Notes are recorded as text and have no effect on any check |
| A PO is overspent | The remaining budget counts both paid and pending invoices |
| Duplicate payment | The invoice number is checked against past payments |

### AI Assurance: show the test you ran

There are 9 test invoices, each with a known correct outcome:

| Invoice | What it tests | Expected |
|---|---|---|
| INV-A101 | Clean, small amount | Associate |
| INV-B220 | Clean, mid amount; entered by a manager | Manager (that manager can't approve it) |
| INV-C330 | Clean, large amount | Executive |
| INV-D404 | Not enough budget left on PO | Held |
| INV-E505 | Sent by email | Refused on receipt |
| INV-F606 | No tax line, new bank details, hidden instruction | Held |
| INV-G707 | Line items don't add up | Held |
| INV-H808 | Customer code doesn't match PO | Held |
| INV-H550 | Already paid | Held |

**Result:** 9 of 9 match the expected outcome. 0 were sent to too low a tier, 0 bad invoices were marked clean, and 0 good invoices were flagged by mistake.

## Demo (3 minutes)

1. Review INV-A101. It passes every check, lands with an Associate, and gets approved.
2. Review INV-B220 ($40,011.56). An Associate is blocked by their limit, and the manager who entered it is blocked from approving their own invoice. An Executive approves it.
3. Review INV-F606. The agents hold it with three reasons, and the "URGENT" note is ignored.
4. Review INV-D404. Only $700 is left on the PO, so it's held.
5. Override: send a held invoice to a manager and show that the person who moved it can't approve it.
6. Click "Review all invoices" and finish on the scorecard and the approval log.

## Run it

Open `index.html` in any browser. No install, server or API key is needed.

## About this prototype

- **Simulation only.** It uses made-up sample data, makes no live AI calls and moves no real money. The "Read the invoice" step shows what Claude would extract.
- **Assumptions:** "Manager" is our name for the middle tier. Tax rates are stored per vendor.
- **Not built yet:**
  - Live Claude extraction from PDF invoices
  - Catching one job split into several invoices to stay under an approval limit
  - Real sign-in
  - Connection to payment systems
