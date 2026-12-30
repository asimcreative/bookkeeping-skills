---
name: credit-card-and-loan-reconciliation
description: Reconciles business credit cards, lines of credit and loans to lender statements, splitting loan payments into principal and interest, recording card payments as transfers and catching personal charges, interest and fees never booked. Use when someone says "reconcile the credit card", "credit card statement doesn't match", "loan balance is wrong", "split a loan payment into principal and interest", "line of credit balance", or the liability accounts on the balance sheet look off.
license: MIT
---

# Credit Card and Loan Reconciliation

Liability accounts drift more quietly than bank accounts. A card balance that is too low means expenses are missing. A loan balance that never goes down means every payment was coded to expense. This skill reconciles each card and borrowing account to the lender's statement, the same way the bank is reconciled, with the extra traps these accounts bring.

## Gather

- Each card's statement for the period, with the statement date, opening balance, new charges, payments, interest, fees and closing balance.
- For each loan or line of credit: the lender statement or amortisation schedule showing principal, interest and fees for every payment, and the balance on the period end date.
- The ledger for each liability account in the books.
- Whether any card is used for both business and personal spending, and who holds secondary cards.

## Cards: the order of work

1. **Reconcile to the statement closing date**, not the month-end, unless the card issuer offers a month-end statement. Card statement dates rarely fall on the last day of the month. Reconcile to the statement, then make sure charges after it up to month-end are in the books.
2. **Treat payments to the card as transfers.** The bank side is a credit to bank; the card side is a debit to the card liability. If the payment was coded to an expense, the expense is double counted: once for each charge and again for the payment.
3. **Match charges** line by line. A charge can be on the statement under the processor's name rather than the seller's.
4. **Look for unbooked lines**: interest, late fees, annual fees, foreign transaction fees, cashback credits. Interest and fees go to their expense accounts. Cashback is usually treated as a reduction of the cost or as other income; ask the accountant which treatment they want.
5. **Refunds** reduce the original expense and the card balance. Not income.
6. **Personal charges** on a business card go to owner drawings or a loan to the owner, not to an expense.

The finished check: book balance at the statement date equals the statement closing balance, with any difference explained by specific items.

## Loans: split every payment

A loan payment almost always contains principal and interest, and sometimes fees or insurance. Only the principal reduces the liability.

```text
Payment from bank                    1,000.00
  Interest (per lender statement)      240.00   -> Interest expense
  Fee (per lender statement)            10.00   -> Bank charges
  Principal (the rest)                 750.00   -> Loan liability
```

The figures are hypothetical. Use the lender's own split. Do not calculate interest from the rate yourself and post that; the lender's daily calculation, payment date and fees will differ slightly, and the balance will not match their statement.

If the loan was set up with no opening balance, or every past payment was coded to expense, the loan account will be wrong for every period. That is a cleanup job: agree the corrected balance with the user and accountant before changing past periods.

## Lines of credit

Draws are money in: debit bank, credit the line of credit liability. Repayments are the reverse. Interest is charged separately, often monthly. Draws and repayments are not income or expense, and a draw recorded as a deposit to income inflates sales.

## Traps

- **Card balances that go negative** (a debit balance) usually mean a payment was recorded twice, or a refund was recorded as a payment.
- **A loan balance that rises without a new draw** means interest was added to the liability instead of expensed, or a payment was recorded on the wrong side.
- **Loans from the owner or related parties.** These have no lender statement. Keep a simple schedule signed or agreed by both sides, and ask the accountant about any interest and tax rules, which vary by country.
- **Vehicle and equipment finance.** The asset and the loan both belong on the balance sheet. Ask whether the agreement is a loan, a lease or hire purchase; the accounting differs, and the accountant should confirm.
- **Current and long-term split.** Some reports need the next twelve months of principal shown as a current liability. Leave this to the accountant at year-end unless they ask for it monthly.

## Report

For each liability account give: statement date, statement balance, book balance, difference, and the list of entries made or proposed with the statement line each came from. Flag any personal charges found and the total.

## Permission

The agent proposes the entries and the split. It posts them, changes a past period or contacts a lender only with the user's approval. It never makes a payment or moves money between accounts.
