---
name: transaction-coding
description: Categorises everyday transactions from bank feeds, card statements and receipts into the right accounts, with consistent bank rules, split lines, transfers matched and unclear items parked with a question instead of guessed. Use when someone says "categorise my bank transactions", "code these expenses", "what account does this go to", "what category is this expense", "clear my bank feed", "record these receipts", or pastes a list of payments and wants them booked.
license: MIT
---

# Categorise Bank Transactions

Most bookkeeping hours go into one task: taking each line from a bank or card feed and saying what it was. Done well, the reports mean something. Done fast and carelessly, the books look complete and are wrong in ways nobody sees until the accountant or a tax inspector does. This skill codes transactions with evidence, applies the same answer to the same thing every time, and refuses to guess.

## Before coding anything

- Get the chart of accounts with the "what goes here" notes. If there are none, write them first with the user; coding without them drifts.
- Ask for the business type and whether the business is registered for sales tax, VAT or GST. Registered businesses need the tax amount split out on every eligible line.
- Ask which accounts are business-only and whether any personal spending runs through them.
- Find out the period, and whether earlier periods are closed. Do not code into a closed period.
- Ask for existing bank rules or a past coded month. Copying the established treatment beats inventing a better one mid-year.

## The order of work

1. **Transfers first.** Movements between the business's own accounts (bank to savings, bank paying the credit card, cash withdrawn to petty cash) are not income or expense. Match both sides so they cancel. An unmatched transfer is the most common reason a profit figure is wrong.
2. **Matches to open documents.** A customer receipt that pays an open invoice is applied to that invoice, not coded to income again. A payment that settles an entered bill is applied to the bill, not coded to expense again. Double counting starts here.
3. **Recurring known items.** Rent, payroll transfers, loan payments, subscriptions. Use or create rules, and check the amount against last month.
4. **Everything else, one by one**, with a source document where one exists.
5. **Parked items.** Anything still unclear goes to a clearly named holding account ("Uncategorised, ask owner") with a question attached. Never into a real expense account as a placeholder.

## How to decide the account

Ask what the business got for the money, not who was paid. One vendor can sell many things: a large online store may supply stationery, a laptop and a gift for a client in the same week. Each needs a different account.

- Look at the receipt or invoice, not just the bank description. Bank text is short and often names the payment processor rather than the seller.
- Check the amount against the capitalisation policy. Equipment above the threshold is an asset, not an expense.
- Check whether it is really a balance sheet item: a deposit paid, a loan repayment, a prepayment for next year, tax paid to the authority, an owner drawing.
- Split lines when one payment covers different things. A hotel bill may hold room, meals and parking. A loan payment holds principal and interest.

## Common lines that get coded wrong

| Looks like | Usually is | Why |
| --- | --- | --- |
| Payment to the tax authority | Tax payable (liability), owner drawings, or the company's own income tax | Paying a tax already recorded (VAT, payroll tax) reduces the liability; a sole trader's personal income tax is usually drawings; a company's income tax goes to the accounts the accountant sets |
| Loan payment | Loan principal plus interest expense | Only interest is an expense |
| Payment processor deposit | Gross sales less fees | Record the full sale and the fee separately so income is not understated |
| Refund from a supplier | Reduction of the original expense | Not income |
| Transfer to owner | Drawings, salary or a loan | Depends on legal form; ask |
| Large purchase from an electronics store | Possibly equipment | Check the policy threshold |
| Deposit on a lease | Asset (deposit paid) | It comes back at the end |

## Processor and marketplace deposits

A deposit from a card processor or marketplace is usually net: sales minus fees, refunds and sometimes reserves held back. Coding the net amount straight to income understates both sales and fees, and the sales-tax figures will not match.

Ask for the payout report for each deposit. Record gross sales, then fees as an expense, refunds as a reduction of income, and any reserve as an asset owed to the business. The lines must add up to the amount that hit the bank.

## Rules that save time and how they go wrong

Bank rules in accounting software auto-code future lines that match a pattern. They are useful for genuinely fixed items. They are dangerous for vendors that sell many kinds of thing.

- Make rules match on a specific description and, where possible, an amount range.
- Never auto-approve a rule for a general retailer, a marketplace or a cash withdrawal.
- Review what each rule coded at month-end. A rule written for a monthly subscription will happily code a one-off annual renewal at ten times the price.

## Ask the user

Collect questions in one list instead of one at a time. For each, give the date, amount, bank text and your best guess with the reason, so the owner can answer "yes" or "no, it was X" quickly.

```text
Date        Amount   Bank text           Best guess            Question
2025-03-04  420.00   ONLINE STORE 8831   Equipment (monitor?)  What was this, and is there a receipt?
2025-03-11  150.00   TRANSFER TO J.SMITH Owner drawings        Was this personal or a contractor payment?
```

The dates and amounts above are hypothetical.

## Confirm before saving

The agent drafts the coding and shows it. It saves or approves transactions in the books only after the user agrees, and it never deletes a bank feed line; excluding or deleting feed lines is the fastest way to lose a real transaction. Once posted, run a quick check: the bank balance in the books equals the statement balance on the last date coded, and the holding account shows only the items on the question list.
