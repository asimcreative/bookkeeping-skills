---
name: books-cleanup
description: "Plans and runs a catch-up or cleanup of books that are months behind or full of errors: scoping the damage, fixing opening balances, rebuilding from statements month by month, clearing suspense and duplicates, and handing back books that reconcile, without rewriting periods already filed. Use when someone says \"my books are a mess\", \"I'm a year behind on bookkeeping\", \"catch-up bookkeeping\", \"clean up my accounting file\", \"fix the previous bookkeeper's work\", \"nothing reconciles\", or the accountant has refused to use the books as they are."
license: MIT
---

# Books Cleanup

Messy books are common: a year of uncoded bank lines, reconciliations that were forced, a previous bookkeeper's shortcuts, two people entering the same bills. The temptation is to start fixing the first wrong thing you see. That creates new errors. A cleanup needs a scope, a fixed starting point that everyone trusts, and then a steady rebuild one month at a time.

## Scope it before touching anything

Ask the user and gather:

- The last period that was filed with a tax authority or signed off by an accountant. That period is the anchor. Its closing balances are what the books must start from, unless the accountant says otherwise.
- Every bank, card, loan and payment processor account the business has used in the period, including closed ones. Missing accounts are the most common reason a cleanup never balances.
- Statements for every one of those accounts for every month.
- Payroll reports, sales tax returns filed, loan agreements, the asset list.
- What the user needs at the end and by when: books ready for a tax return, a loan application, a sale of the business, or just to start fresh.

Then take a snapshot. Export the current trial balance, aging reports and the general ledger before changing anything. If the cleanup goes wrong, this is how you compare.

## Choose the approach

| Situation | Approach |
| --- | --- |
| Mostly right, some errors | Fix in place, month by month, from the anchor forward |
| Badly wrong, few months | Fix in place, but reconcile every account each month before moving on |
| Badly wrong across years, unfiled | Discuss with the accountant: sometimes a fresh file with agreed opening balances is cleaner |
| Prior years already filed | Never rewrite them; corrections go in the current period as the accountant directs |

The agent presents the options and the trade-offs. The user and accountant choose.

## The rebuild, month by month

Work oldest month first. Do not move to the next month until the current one reconciles.

1. Confirm opening balances for the month equal the closing balances of the month before.
2. Code every bank and card line. Match transfers between accounts first.
3. Remove duplicates: the same transaction from the feed and from manual entry, bills entered twice, invoices recorded and their payments also coded to income.
4. Reconcile each bank, card and loan to its statement to the cent.
5. Tie receivables and payables to their aging reports; apply unapplied payments.
6. Post payroll from the reports if missing.
7. Note anything you cannot resolve on an open-items list, and move on only once the month reconciles with those items listed.

## Suspense and forced reconciliations

Old books often have a suspense, "reconciliation discrepancies" or "ask my accountant" account with a large balance. Do not write it off. Break it down into its transactions. Each one is either a real item that belongs somewhere, a duplicate, or one side of an error elsewhere. A forced reconciliation from a past bookkeeper usually shows as an adjustment entry in the bank account; find the date and redo that reconciliation.

## Keep a log

Every change made in a cleanup goes in a log. This protects the user and lets the accountant check the work.

```text
Date done   Period    Account          Change                                    Reason                       Approved by
2025-07-02  2024-03   Office supplies  Recoded 4 lines to Equipment, 2,150 total  Laptops, above policy          Owner
2025-07-02  2024-03   Bank             Deleted duplicate manual entry, 380        Same as feed line 2024-03-14  Owner
```

Entries are hypothetical.

## Traps

- **Editing a filed year.** Even if the software allows it, the books then disagree with the return. Check the lock date and the filed periods every time.
- **Fixing totals instead of transactions.** A journal that "corrects" a whole year's expenses in one line cannot be explained later.
- **Accepting a bank feed as complete.** Feeds sometimes miss months or start late. Always compare with the statements.
- **Mixing personal accounts.** If personal spending ran through business accounts, agree with the owner and accountant how to treat it, then treat it the same way every month.
- **Cleanup that changes tax already paid.** If the cleanup shows a filed tax return was wrong, stop and tell the user to speak to their accountant. Amending returns is their decision.

## Hand back

Deliver: books reconciled for every month, the change log, the open-items list with questions, and a short note on what caused the mess and the routine that will stop it recurring.

## Permission

Agree the plan in writing with the user before starting. The agent does not delete, merge, edit or recode any transaction, or change a lock date, without the user's approval for that batch of changes. Anything affecting filed periods goes to the accountant first.
