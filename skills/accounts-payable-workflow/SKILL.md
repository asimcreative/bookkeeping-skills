---
name: accounts-payable-workflow
description: "Runs accounts payable for a small business: entering supplier bills with the right date and account, catching duplicate and fake invoices, applying payments, reconciling supplier statements and keeping the AP aging report equal to the balance sheet. Use when someone says \"enter these bills\", \"what do we owe suppliers\", \"supplier statement doesn't match\", \"accounts payable aging report\", \"duplicate invoice\", \"supplier changed bank details\", \"prepare a pay run\", or wants a clean payables process."
license: MIT
---

# Accounts Payable Process for a Small Business

Accounts payable is the list of what the business owes its suppliers right now. If bills are entered on time and payments are applied to them, the aging report tells the owner exactly what is due and when. If bills are skipped and payments are coded straight to expense, there is no list, late fees appear, and the month's expenses depend on when the owner happened to pay.

## First questions

- Does the business enter bills when they arrive (accrual basis) or record expenses only when paid (cash basis)? Small businesses can often use either for management reports, but tax rules on which basis is allowed differ by country and size. Ask the accountant. This skill assumes bills are entered.
- Who approves bills, and up to what amount? Who can release payments? These should not be the same person where the team is big enough to split them.
- How are bills received: email inbox, paper, supplier portal? Where are they stored?
- Payment methods and the usual pay-run day.

## Entering a bill

For each bill check, in this order:

1. **Is it real and for us?** Supplier name, the business's own name, a bill number, a date. Fake invoices for services never ordered are a known fraud. Be wary of new suppliers, changed bank details and urgent tone.
2. **Is it a duplicate?** Search by supplier and bill number, then by supplier and amount. Statements, reminders and copies get entered as new bills often.
3. **Does it match what was ordered and received?** Where there is a purchase order or delivery note, compare quantity and price. Note any difference instead of fixing the amount yourself.
4. **Date it with the bill date**, not the date entered. The due date comes from the supplier's terms.
5. **Code each line** to the right expense, asset or inventory account. Split tax out on the right tax code if the business is registered.
6. **Attach the document** to the bill in the software.

## Payments

- Apply each payment to the specific bill or bills it pays. A payment that is coded to expense while the bill is also open doubles the expense and leaves the bill showing as unpaid.
- Part payments leave the balance open on the bill. Credit notes from the supplier are entered as credits and applied to bills, not deleted.
- Before any pay run, list what is due, any disputed bills to hold back, and the cash available. The owner decides what to pay.

## Changed bank details

Any request to change a supplier's bank details is a fraud risk. The safe routine is to confirm the change by phoning the supplier on a number already on file or from their website, not the number in the request. Record who confirmed it and when. The agent flags every such request and never updates bank details itself.

## Supplier statement reconciliation

Suppliers send statements listing what they think is owed. Comparing it with the payables ledger catches missing bills, payments the supplier has not applied and duplicate charges.

```text
Supplier balance per their statement            2,340.00
Less: invoices on statement, not in our books    (480.00)   INV 7712, not received; request copy
Less: payment we sent, not on their statement    (300.00)   Paid 2025-05-30, in transit
Less: credit note we hold, not on statement        (60.00)   CN 0091, ask them to apply it
Balance per our payables ledger                 1,500.00
```

Figures are hypothetical. Every reconciling line needs an action: get a copy, chase application of a payment, ask for a credit.

## The aging report

Review it monthly. Look for:

- Bills past due. Why? Disputed, forgotten or cash shortage?
- Old small balances. Often a short payment or a bank fee on a foreign transfer. Clear them with the supplier's agreement, not with a write-off by default.
- Debit balances (the business has overpaid, or a payment was not applied). Chase a refund or apply it to a new bill.
- Suppliers with an open bill and an unapplied payment of the same amount. Apply the payment.

The total of the aging report must equal the accounts payable balance on the balance sheet. If not, something was posted to the control account by journal; find it.

## Year-end and month-end cut-off

A service received in the month whose bill arrives after month-end still belongs to the month. Either enter the bill with its service date, if it arrives before the books are closed, or accrue it. See the accruals skill.

## Ask before acting

The agent enters, edits or deletes bills, applies payments, writes off balances or emails suppliers only with the user's approval. It never schedules, releases or sends a payment. It prepares the list and the user pays.
