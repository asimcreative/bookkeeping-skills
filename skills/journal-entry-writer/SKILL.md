---
name: journal-entry-writer
description: Writes correct double-entry journal entries with debits, credits, dates, memos and support, including adjusting, correcting and reversing entries, and explains each one in plain words. Use when someone asks "what is the journal entry for", "is this a debit or a credit", "how do I record this transaction", "fix a wrong journal entry", "reverse a journal", "adjusting entries", or needs a manual entry for something the bank feed cannot capture.
license: MIT
---

# Journal Entries: Debits, Credits and Corrections

A journal entry is the basic unit of the books: at least two lines, debits equal credits, a date and a reason. Most transactions are created by the software from invoices, bills and bank lines. Manual journals are for everything else: accruals, depreciation, corrections, reclassifications and opening balances. They are also where most bookkeeping errors and most audit questions come from, so each one needs to be right and explained.

## Debit and credit in one table

| Account type | Increase | Decrease | Normal balance |
| --- | --- | --- | --- |
| Asset | Debit | Credit | Debit |
| Expense | Debit | Credit | Debit |
| Liability | Credit | Debit | Credit |
| Equity | Credit | Debit | Credit |
| Income | Credit | Debit | Credit |

Contra accounts run the other way on purpose: accumulated depreciation sits with the assets but carries a credit balance, and owner drawings or dividends sit in equity with a debit balance.

A quick test: cash coming in is a debit to the bank. Ask "where did it come from?" and that is the credit. Cash going out is a credit to the bank; "what did we get?" is the debit.

## What to collect before writing

- What happened, in the user's words, and the document that shows it (invoice, contract, statement, payroll report, schedule).
- The date the event belongs to. The entry date sets the period it lands in, so a correction for March dated in April changes April's report.
- Whether the period is still open. If it is closed or the accounts have been filed, the user's accountant decides how to correct it.
- Tax treatment, if sales tax, VAT or GST applies to the item.
- Any tracking fields the business uses (class, location, project, customer).

## The format

Write every entry like this so it can be pasted, reviewed or keyed in.

```text
Date:   2025-06-30
Memo:   Accrue June electricity, bill expected mid-July. Estimate from May bill. Reverse 2025-07-01.
Support: May electricity bill, meter reading note

Account                     Debit     Credit
6120 Utilities             210.00
2150 Accrued expenses                 210.00
                           ------     ------
Totals                     210.00     210.00
```

The figures are hypothetical. The memo answers three questions a reviewer will ask: what is this, how was the amount worked out, and what happens next.

## Worked entries

All numbers are hypothetical.

**Owner puts money in (unincorporated business).** Debit bank 5,000; credit owner contributions 5,000.

**Buy equipment on a card.** Debit equipment (asset) 1,800; credit credit card liability 1,800. Not an expense, if the amount is above the capitalisation policy.

**Monthly depreciation of that equipment** over 36 months, straight line, no residual value. Debit depreciation expense 50; credit accumulated depreciation 50.

**Annual insurance paid in advance**, 1,200 for twelve months. On payment: debit prepaid expenses 1,200; credit bank 1,200. Each month: debit insurance expense 100; credit prepaid expenses 100.

**Loan payment** of 600, of which the lender's statement shows 85 interest. Debit loan liability 515; debit interest expense 85; credit bank 600.

**Reclassify an expense** booked to the wrong account. Debit the right account; credit the wrong account; same amount, memo naming the original transaction.

## Corrections: reverse, then redo

When an entry is wrong, the clean fix is usually a reversing entry that mirrors the original exactly, followed by a new correct entry. Editing the original in place hides what happened and can change a period that was already reported.

- If the period is open and nothing was reported from it, editing may be acceptable. Ask the user what their accountant prefers.
- If the period is closed, post the correction in the current open period and note the original date in the memo, unless the accountant says to reopen.
- Never delete a posted journal to "make it go away". Keep the trail.

## Reversing entries for accruals

An accrual at month-end is often set to reverse automatically on the first day of the next month. Then the real bill, when it arrives and is entered normally, lands in the new month against the reversal, and only the difference between estimate and actual shows up. Check the software actually created the reversal; a missed reversal doubles the expense.

## Checks before posting

- Debits equal credits. If they do not, the software will refuse, but a spreadsheet will not.
- Each line uses an account of the right type. A debit to an income account is unusual; say why in the memo if it is intended.
- The entry does not touch the bank or card account unless money really moved. Bank lines should come from the feed and the reconciliation.
- It does not touch receivables or payables directly unless the software allows it for that purpose. Many packages need an invoice, a credit note or a bill to keep customer and vendor balances right; a journal to the control account can leave the aging report out of step with the ledger.
- Tax lines are on the right tax code.

## Approval

The agent drafts the entry with its memo and support list and shows it to the user. It posts nothing until the user approves. For entries that change a closed or filed period, it asks the user to confirm with their accountant first.
