---
name: balance-sheet-review
description: Reviews a balance sheet or trial balance account by account, tying each balance to a statement, schedule or count and flagging wrong signs, balances that never move, suspense and opening balance equity, with a findings list and proposed fixes. Use when someone asks "review my balance sheet", "check the trial balance", "what is this balance", "how to clear a suspense account", "opening balance equity", "negative balance in an asset account", or wants to know whether the books are right before reporting.
license: MIT
---

# Balance Sheet Review: Tie Every Account to Evidence

The profit and loss tells a story; the balance sheet tells you whether the story is true. Every error in the books leaves a mark on some balance sheet account: an expense coded to an asset, a payment never applied, a loan that never shrinks. Reviewing each balance against independent evidence is the check that finds errors the profit figure hides.

## The one rule

Every balance sheet account must be supported by something outside the ledger: a bank statement, a lender statement, a supplier or customer list, a schedule, a count, a tax report. If you cannot say what supports a balance, that balance is unverified, however reasonable it looks.

## Get these

- The trial balance or balance sheet at the review date, and at the same date last month and last year-end.
- Reconciliations and schedules already done (bank, cards, loans, aging reports, prepayments, assets).
- The year-end figures signed off by the accountant, if any. The opening balances this year should match those exactly.

## Work through it account by account

Use a review sheet like this. One row per account.

```text
Account                 Balance    Support                       Ties?  Note
1010 Operating bank     12,820.55  Bank rec May                  Yes
1200 Receivables         8,450.00  Aging report                  Yes
1300 Prepaid expenses    1,150.00  Prepayment schedule           Yes
1400 Equipment           4,200.00  Asset register                No     Register cost 3,800; a purchase is missing from it
2100 Card payable          -95.00  Card statement 1,240          No     Debit balance; payment recorded twice?
2300 Sales tax payable   2,980.00  Tax report Q2 to date         Yes
2900 Suspense              640.00  None                          No     Clear before reporting
3900 Opening bal equity  1,500.00  None                          No     Left over from setup; ask accountant
```

The figures are hypothetical.

## What to look for

- **Wrong sign.** An asset with a credit balance or a liability with a debit balance is usually an error. Know the honest exceptions before flagging one. Contra accounts carry the opposite balance by design: accumulated depreciation and an allowance for doubtful debts are credits among the assets, and owner drawings or dividends are debits within equity. An overdrawn bank is a credit balance that should be shown as a liability in reports. A card or supplier account in debit is real only if the business overpaid or is owed a refund; otherwise look for a payment recorded twice.
- **Balances that never move.** A loan balance the same every month means payments are going to expense. A "deposit paid" from three years ago may have been refunded already.
- **Clearing and holding accounts not at zero.** Suspense, uncategorised, undeposited funds, processor clearing, payroll clearing. They exist to be emptied.
- **Opening balance equity or similar.** Many packages create an account like this when balances are entered at setup. It should be closed into the proper equity accounts once setup is complete, as the accountant directs. A balance that keeps changing means someone is still entering opening balances.
- **Retained earnings that changed during the year.** Most software rolls the year's profit into it at year-end. Otherwise it should only move for entries the accountant directs, such as a prior-year adjustment or, in some setups, dividends. An unexplained change mid-year means someone posted to a closed year or directly to retained earnings.
- **Owner or related-party balances** that are large or growing. Check they are classified as intended (drawings, loan to or from the owner), because tax treatment can differ a lot.
- **Tax accounts that do not tie** to the tax reports or filed returns.
- **Round numbers with no support.** "10,000.00" in an accrual or a loan with no document is a guess someone forgot about.

## Year-end ties

At the first review after a year-end, compare every opening balance with the final figures from the accountant. If the accountant made adjustments that never got posted to the books, the books disagree with the filed accounts. Ask the accountant for their adjusting journal list and post it, with the user's approval, dated in the prior year if that year is still open in the software, or as they direct.

## Write up findings

For each account that does not tie, give: the difference, the likely cause, the evidence needed, and a proposed fix. Group them:

1. Errors with a clear fix (a duplicate, a wrong account).
2. Items needing an answer from the owner.
3. Items needing the accountant's decision (prior years, equity, tax).

## Permission

The review itself changes nothing. Every correcting entry is proposed, not posted, until the user approves. Anything touching a closed or filed year goes to the accountant first. The agent never clears a difference by posting it to suspense, equity or a write-off account without explicit approval and a memo.
