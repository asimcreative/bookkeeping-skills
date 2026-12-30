---
name: bank-reconciliation
description: Reconciles a bank account to its statement step by step, finding missing, duplicated and wrong-amount entries, explaining every difference to the cent and producing a bank reconciliation report a reviewer can tick. Use when someone says "reconcile my bank account", "how to do a bank reconciliation", "my books don't match the bank", "the reconciliation is off by", "outstanding cheques and deposits in transit", "bank rec", or needs the month-end bank reconciliation done.
license: MIT
---

# Bank Reconciliation, Step by Step

A bank reconciliation proves that the bank balance in the books agrees with the bank's own record on a given date, and explains every item that differs. It is the single check that catches the most errors: missed transactions, duplicates, wrong amounts and payments that never cleared. A reconciliation that is "close enough" is not done.

## What you need

- The bank statement for the period, with opening and closing balances. A downloaded transaction list is fine if it shows a running or closing balance; a list with no balance cannot prove anything.
- The ledger for the bank account in the books for the same period, including the opening balance.
- Last period's reconciliation report and its list of uncleared items.
- Confirmation that last period's reconciliation was finished and has not been changed since. If the opening balance in the books differs from the closing reconciled balance last time, something in a past period was edited. Fix that first.

## The core equation

```text
Balance per bank statement (closing date)
  + deposits in the books, not yet on the statement   (deposits in transit)
  - payments in the books, not yet on the statement   (outstanding cheques and payments)
  +/- bank errors, if any (rare)
  = Adjusted bank balance

Balance per books (same date)
  + money in on the statement, not yet in the books   (interest earned, customer receipts not recorded)
  - money out on the statement, not yet in the books  (bank fees, direct debits, returned payments)
  +/- book errors (wrong amount, duplicate)
  = Adjusted book balance

Adjusted bank balance must equal adjusted book balance, to the cent.
```

## Order of work

1. **Check the opening balance.** Statement opening balance must equal last period's statement closing balance. Book opening must equal last period's reconciled book balance.
2. **Clear last period's outstanding items first.** Most should now appear on this statement. Any still outstanding after two or three months needs a reason (see "Old items").
3. **Tick matches.** Match each statement line to a book line by amount and date. Watch for one statement line paying several invoices, or one book entry split into several statement lines.
4. **List statement lines with no book entry.** Usually fees, interest, direct debits and card payments not coded yet. These get entered in the books (with the user's approval) using the statement date.
5. **List book entries with no statement line.** Usually recent cheques or payments still in transit. Check that each one is real: a payment recorded twice, or a receipt entered both from the invoice and from the feed, shows up here.
6. **Fill in the equation.** If the two adjusted balances agree, the reconciliation is complete.

## When it does not balance

Work through these in order. Most differences are found by the first three.

- **Difference divisible by 9.** Often a transposition (54 typed as 45, a difference of 9) or a slipped decimal point (500.00 typed as 50.00, a difference of 450). Look for amounts with swapped digits or a misplaced decimal.
- **Difference equals one transaction.** Search for that exact amount in both lists. It is a missing or extra item.
- **Difference equals twice one transaction.** Something is entered on the wrong side, such as a receipt recorded as a payment. Halve the difference and search for that amount.
- **Opening balance moved.** Someone edited, deleted or back-dated an entry in a reconciled period. Compare this period's opening to the last report.
- **Date cut-off.** A book entry dated the day after the statement end, or the other way round.
- **Duplicates from the feed.** Bank feeds sometimes import a line twice, or a manually entered transaction and the feed line are both kept.
- **Currency.** For foreign-currency accounts, reconcile in the account's own currency, not the home currency.

Never post a balancing entry to "Reconciliation difference" or "Suspense" to force a match. It hides a real error and the difference usually grows. If after a careful search the difference is tiny and the user decides to write it off, that is their decision, recorded with a memo and the user's name.

## Old items

| Item | Age | Action |
| --- | --- | --- |
| Outstanding cheque | Past the normal clearing time | Ask whether the payee received it; consider voiding and reissuing, with user approval |
| Deposit in transit | More than a few days | Very suspicious. Check whether the money really arrived, or the receipt was recorded in error |
| Uncashed cheque, very old | Long-dormant | Many places have unclaimed property rules for these. Ask the user to check the local rule with their accountant; do not just write it back to income |

## The report

Produce a reconciliation report the user can file:

```text
Account: Operating account ending 1234      Period: 2025-05-01 to 2025-05-31
Statement closing balance                          12,480.55
Add deposits in transit
  2025-05-31  Customer receipt INV-1042               650.00
Less outstanding payments
  2025-05-29  Cheque 1188 to supplier                (310.00)
Adjusted bank balance                              12,820.55
Book balance at 2025-05-31                         12,820.55
Difference                                              0.00
Prepared by: [name]  Date: [date]   Reviewed by: [name]  Date: [date]
```

The figures are hypothetical. Attach the list of book entries made during the reconciliation, each with the statement line it came from.

## Permission

The agent can list matches, missing items and suggested entries without asking. Entering, editing, excluding or deleting any transaction, and marking the reconciliation as finished in the software, needs the user's OK first. Marking a reconciliation complete locks the ticked items in many packages, so be sure before doing it.
