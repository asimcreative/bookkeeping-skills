---
name: chart-of-accounts-setup
description: "Designs or tidies a small business chart of accounts so every transaction has one obvious home, the reports answer the owner's questions and the accountant can map it to the tax return: numbering, account types, accounts versus tags, and merging or retiring accounts safely. Use when someone asks \"set up my chart of accounts\", \"chart of accounts for a small business\", \"what accounts do I need\", \"my chart of accounts is a mess\", \"should this be a separate account\", or is starting books for a new business."
license: MIT
---

# Chart of Accounts Setup for a Small Business

The chart of accounts is the list of buckets every transaction lands in. A good one is short, boring and stable. A bad one has three accounts for the same thing, no home for common items, and a pile of entries in "Miscellaneous". This skill builds a chart that fits the business, not a generic template with two hundred lines nobody uses.

## Find out first

Ask these before proposing a single account. The answers change the design.

- What does the business do, and how does it earn money? (Services, products, subscriptions, rentals, a mix.)
- Legal form: sole trader, partnership, company, nonprofit. This decides the equity section.
- Country or state. Tax forms differ, and the accountant usually wants expense accounts that map cleanly to the lines on the local return. Ask the user to get that mapping from their accountant or the tax authority's form; do not guess the lines.
- Does it charge sales tax, VAT or GST? Does it run payroll? Does it hold stock? Each needs its own control accounts.
- What software do they use? Many packages create a default chart and lock some system accounts (receivables, payables, tax control, retained earnings). Work with those, do not duplicate them.
- What questions does the owner want the reports to answer? "Which service line makes money" is a reason for separate income accounts or a tracking tag. "How much do we spend on software" is a reason for one software account.
- Is there an existing chart with history in it? If so, this is a tidy-up, and the rules in "Changing a chart that has history" apply.

## The five account types

Every chart is built from the same five types: assets, liabilities, equity, income and expenses. Cost of sales and other income or expense are parts of income and expenses that many charts give their own number range. Keep them in this order and in separate number ranges so a person can tell the type from the number.

```text
1000-1999  Assets        what the business owns or is owed
2000-2999  Liabilities   what it owes others
3000-3999  Equity        the owners' stake and accumulated profit
4000-4999  Income        money earned from customers
5000-5999  Cost of sales direct costs of what was sold (optional)
6000-7999  Expenses      the cost of running the business
8000-8999  Other         interest, gains, losses, unusual items
```

The ranges are a common convention, not a rule. If the software or the accountant uses a different scheme, follow theirs. Leave gaps between numbers (1010, 1020, 1030) so new accounts fit without renumbering.

## A lean starting chart

For a small service business, something close to this covers most months. Adjust names to local terms.

- Assets: one account per real bank account, a clearing account for each card processor or payment wallet, petty cash if it exists, accounts receivable, prepaid expenses, equipment, accumulated depreciation.
- Liabilities: accounts payable, one account per credit card, sales tax or VAT payable, payroll liabilities if staff are paid, each loan by lender, accrued expenses.
- Equity: owner contributions and owner drawings for unincorporated businesses; share capital and dividends for companies; retained earnings (usually a system account).
- Income: one account per real revenue stream the owner wants to see, plus a refunds or discounts account if they are common.
- Expenses: rent, utilities, software and subscriptions, professional fees, advertising, travel, meals (kept apart because tax treatment often differs), insurance, bank and payment fees, office supplies, wages, payroll taxes, repairs, depreciation, interest.

Aim for roughly 30 to 60 accounts for a small business. Past that, check whether some should be tags, classes or locations instead.

## Account or tag?

Create a new account when the item has a different meaning on the balance sheet or the tax return. Use a tag, class, project or location when the item is the same kind of money split by who, where or which job.

- "Advertising" versus "Wages": different accounts.
- "Advertising for shop A" versus "Advertising for shop B": one account, tagged by location.
- "Client X income" versus "Client Y income": one account, use the customer field. Never an account per customer.
- "Software" split into twenty accounts, one per subscription: too many. One account; the vendor field already tells you which.

## Traps

- **Miscellaneous or Other expense as a real account.** It becomes a dumping ground. If it must exist, review it every month and move anything that recurs to a proper account.
- **Personal items as expenses.** An owner's personal spending paid from the business account goes to drawings or a loan to the owner, not to an expense. See the owner equity skill.
- **Loan repayments as an expense.** The principal reduces the loan liability. Only interest is an expense.
- **Equipment as an expense.** Items above the business's capitalisation policy go to a fixed asset account and are depreciated. The threshold is a policy choice and has tax rules behind it in most countries; ask the accountant.
- **Duplicate names.** "Telephone", "Phone" and "Mobile" in the same chart guarantee split totals. Pick one.
- **Using the customer or vendor name in an account name.** It ages badly and hides the real type of spend.

## Changing a chart that has history

Never delete an account that has transactions. Most software blocks it, and the ones that do not can damage past reports.

1. List every account with its balance and transaction count for the current and prior year.
2. Mark each as keep, rename, merge into another, or retire.
3. Agree the list with the user and, if the books have been filed or reviewed, with their accountant. Changing accounts in a closed year changes reports that were already used for tax.
4. For a merge, use the software's merge feature if it has one, or move the transactions with a journal dated in the current open period. Note the reason in the memo.
5. Mark retired accounts inactive rather than deleting them.
6. Rerun the profit and loss and balance sheet for the prior period and confirm the totals did not move.

The agent proposes the list. It makes no change in the software until the user has approved it line by line.

## Deliver

Give the chart as a table with number, name, type, a one-line "what goes here" note and, if known, the tax line it maps to. Add a short list of accounts deliberately left out and why. The "what goes here" column is the part a bookkeeper actually uses every day, so make it specific: "Monthly software subscriptions and app stores. Not hardware." is useful; "Software expenses" is not.
