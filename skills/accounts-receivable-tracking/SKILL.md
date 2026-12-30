---
name: accounts-receivable-tracking
description: "Keeps accounts receivable right: customer payments applied to the right invoice, credit notes instead of deleted invoices, unapplied cash and processor payouts cleared, an AR aging report that matches the balance sheet, and a careful route for writing off bad debts. Use when someone asks \"who owes us money\", \"accounts receivable aging report\", \"how to apply a customer payment\", \"unapplied payments\", \"write off a bad debt\", \"customer paid twice\", or the receivables balance looks wrong."
license: MIT
---

# Accounts Receivable Tracking and Aging Review

Accounts receivable is the money customers owe the business. In good books, the total on the balance sheet equals the sum of open invoices on the aging report, and each customer's balance is something you could send them without embarrassment. This skill is about the ledger, not about collection emails; it keeps the record right so any chasing is based on facts.

## What to know first

- How invoices are created: in the accounting software, in a separate billing or point-of-sale system that syncs, or by hand.
- How customers pay: bank transfer, card through a processor, cheque, cash, marketplace payout.
- Whether the business is on accrual basis for its reports (income when invoiced) or cash basis (income when paid). Ask the accountant if unsure; tax rules differ by place.
- Whether sales tax, VAT or GST is charged on invoices.

## Recording receipts

1. **Find the invoice first.** A customer payment should be applied to the invoice it pays. Coding the receipt straight to income, while the invoice stays open, counts the sale twice and leaves a false debt on the customer.
2. **Match by reference, then by amount.** Customers often pay several invoices in one transfer, or pay part, or pay the wrong one. Ask when the reference does not match.
3. **Processor payouts** come in net of fees and may combine many customers. Apply each customer's gross payment to their invoice through a clearing account, then record the fee. The clearing account should return to zero once each payout is fully allocated.
4. **Short payments.** If a customer paid less because of a bank charge on a foreign transfer, a discount they took, or a dispute, leave the balance open and ask the user how to treat it. Do not write it off without approval.
5. **Overpayments and payments with no invoice** go to the customer as an unapplied credit or a deposit liability, never to income. Customer deposits for work not yet done are a liability until the work is delivered.

## Fixing invoices

- Never delete or edit an invoice that was sent to the customer and is in a past period. Issue a credit note for the wrong part and a new invoice if needed. The trail matters to the customer, the accountant and the tax authority.
- Many VAT and GST systems require unique, sequential invoice numbers and specific content on tax invoices. Check the local rule with the tax authority; never reuse or skip numbers to cover a mistake.
- Voiding an invoice in the current open period is usually fine if it was never sent. Confirm with the user.

## The monthly aging review

Run the aging report at month-end and walk through it.

| Look for | Usually means | Action |
| --- | --- | --- |
| Open invoice and an unapplied credit for the same customer | Payment was not applied | Apply it |
| Negative customer balance | Paid twice, or a credit note not used | Confirm with customer before refunding or holding as credit |
| Many old small balances | Bank charges or rounding on foreign payments | Agree a policy with the user and accountant |
| Large invoice past due | Dispute, wrong contact, or cash trouble | Flag for the owner; collection is their call |
| Receivables total not equal to balance sheet | A journal posted to the control account | Find and reverse it, redo through invoices or credit notes |

## Bad debts

When an amount will not be collected, the usual route is:

1. The owner decides, after collection attempts, that it is unrecoverable. The agent does not decide this.
2. Record the write-off through the software's bad debt or credit note feature, against a bad debt expense account, so the customer's balance and the aging report both update.
3. If sales tax or VAT was paid on the invoice, some countries allow it to be reclaimed on a bad debt, under conditions. Ask the accountant before claiming.
4. Keep the evidence of collection attempts with the write-off.

Some businesses also keep a general allowance for doubtful debts at year-end. That is an estimate the accountant should set or approve.

## Check the result

- Receivables total on the aging report equals the receivables balance on the balance sheet, at the same date.
- The clearing account for processor payouts is zero, or every balance in it is explained.
- Unapplied customer credits are listed with a plan for each.

## Do not act alone

The agent prepares the aging review, matches and proposed entries. It applies receipts, issues credit notes, writes off debts or sends anything to a customer only after the user says yes. It never refunds money.
