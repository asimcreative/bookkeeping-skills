---
name: foreign-currency-transactions
description: "Records foreign currency invoices, bills, payments and bank accounts in the home currency: choosing a rate source, booking realised exchange gains and losses on payment, separating transfer fees, and revaluing open foreign balances at period end. Use when someone asks \"how to record a foreign currency invoice\", \"exchange rate difference\", \"realised vs unrealised gain\", \"USD bank account in a GBP business\", \"the payment from abroad was short\", \"currency revaluation\", or works with overseas customers or suppliers."
license: MIT
---

# Foreign Currency Transactions and Exchange Gains or Losses

A business keeps its books in one home currency, but it may invoice customers abroad, pay foreign suppliers or hold a bank account in another currency. Every foreign amount has to be translated at some exchange rate, and the rate on the invoice date is rarely the rate on the payment date. That difference is a real gain or loss and has to be recorded, not buried in a fee account or left as a balance nobody can clear.

## Settle these first

- The home (functional) currency of the books. Usually the currency of the country where the business operates. The accountant confirms it.
- The rate source: the software's built-in feed, a central bank published rate, or the bank's own rate. Pick one and use it consistently. Some tax authorities publish or require specific rates for some purposes; ask the accountant.
- Whether the software supports multi-currency. If it does, it will hold the foreign amount and calculate differences; if not, everything is done by hand in home currency.
- Which foreign bank accounts, cards and payment wallets exist.

## Invoice and payment: the realised difference

Hypothetical example. Home currency is A. The business invoices a customer 1,000 in currency B.

```text
Invoice date rate: 1 B = 1.20 A     Invoice recorded at 1,200 A
Payment date rate: 1 B = 1.15 A     Customer pays 1,000 B, worth 1,150 A

On payment:
Debit   Bank (or foreign bank)              1,150 A
Debit   Realised exchange loss                 50 A
Credit  Accounts receivable                         1,200 A
```

The receivable is cleared at the amount it was booked at; the difference goes to an exchange gain or loss account. If the rate had moved the other way, it would be a gain. Bills to foreign suppliers work the same way in reverse.

## Fees are not exchange differences

When a foreign payment arrives short, part of the gap is often a bank or intermediary fee, not the rate. Look at the bank's advice for the payment. Record the fee as a bank charge and only the rate effect as the exchange difference. If a customer was meant to pay the fees under the contract terms, the short amount may be theirs to settle; leave it open and ask the user.

## Foreign bank accounts

Reconcile a foreign bank account in its own currency against its statement. The foreign balance must match to the cent. The home-currency value will move as rates move; that is handled by revaluation, not by adjusting the foreign figures.

Transfers between a home and a foreign account are not income or expense. Record the amount sent and received in each currency; any difference between the transfer's implied rate and the book rate is an exchange difference.

## Period-end revaluation

Foreign balances still open at month-end (unpaid invoices, unpaid bills, foreign bank balances, foreign loans) are often restated to the period-end rate. The difference is an unrealised gain or loss.

- Many multi-currency packages have a revaluation feature. Run it on the last day of the period and check the rate it used.
- If done by hand, post a journal per balance type, and reverse it on the first day of the next period so realised differences are calculated from the original rates.
- Whether and how often to revalue, and how unrealised differences are treated for tax, are questions for the accountant.

## Traps

- **Recording the foreign number as if it were home currency.** 1,000 of B entered as 1,000 of A. The most common and most damaging error.
- **Changing the rate on an old invoice** to make the payment match. That hides the gain or loss and changes a past period.
- **Mixing realised and unrealised** in one account. Use separate accounts or at least clear memos, so the accountant can see which is which.
- **Foreign purchases on a home-currency card.** The card statement shows the home amount charged, sometimes with a separate foreign transaction fee. Code the home amount and the fee separately; no revaluation is needed, because the card balance is already in home currency. A card billed in a foreign currency is a foreign balance and is treated like a foreign bank account.
- **Marketplace payouts** converted by the platform at its own rate. Record the gross sale and fees from the payout report in the currency paid out, and note the platform's conversion.

## Check the result

At month-end: foreign bank balances match statements in their currency; customer and supplier balances in foreign currency match their statements in that currency; the exchange gain and loss accounts show movements you can explain by invoice.

## Permission

The agent can calculate differences, propose the rate source and draft revaluation and payment entries. It posts entries, changes rates in the software, or alters past invoices only with the user's approval, and it never converts or moves money.
