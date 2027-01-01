# Bookkeeping Skills: 20 agent skills for small business bookkeeping, bank reconciliation, journal entries and a month-end close your accountant can trust

**Bookkeeping Skills is a free, open-source collection of 20 agent skills for small business bookkeeping: categorising bank transactions, bank reconciliation, journal entries, accruals, payroll entries, sales tax and VAT records, and a month-end close checklist. Each skill is a SKILL.md file that teaches an AI agent one bookkeeping job step by step, with checks, worked examples and the questions to ask before changing anything. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/bookkeeping-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/bookkeeping-skills/actions/workflows/ci.yml) [![Skills: 20](https://img.shields.io/badge/skills-20-0c6b4e.svg)](#all-20-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/bookkeeping-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills are for bookkeeping process and education. They are not tax, legal or accounting advice. Tax rules, rates and record-keeping duties differ by country and change over time, so confirm them with the official source or a qualified accountant.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/bookkeeping-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/bookkeeping-skills --skill bank-reconciliation
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/bookkeeping-skills
/plugin install bookkeeping-skills@bookkeeping-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 20 skills

| Skill | What it does |
| --- | --- |
| [accountant-handoff-pack](skills/accountant-handoff-pack/SKILL.md) | Builds a year-end bookkeeping pack for the outside accountant: reconciled books, a trial balance, schedules that prove every balance sheet account, a document index and a short list of unusual items and open questions. |
| [accounts-payable-workflow](skills/accounts-payable-workflow/SKILL.md) | Runs accounts payable for a small business: entering supplier bills with the right date and account, catching duplicate and fake invoices, applying payments, reconciling supplier statements and keeping the AP aging report equal to the balance sheet. |
| [accounts-receivable-tracking](skills/accounts-receivable-tracking/SKILL.md) | Keeps accounts receivable right: customer payments applied to the right invoice, credit notes instead of deleted invoices, unapplied cash and processor payouts cleared, an AR aging report that matches the balance sheet, and a careful route for writing off bad debts. |
| [accruals-and-prepayments](skills/accruals-and-prepayments/SKILL.md) | Puts income and costs in the month they belong to: accrued expenses for costs not yet billed, prepaid expenses for costs paid in advance, accrued income and deferred revenue, with schedules, monthly journal entries and reversals. |
| [balance-sheet-review](skills/balance-sheet-review/SKILL.md) | Reviews a balance sheet or trial balance account by account, tying each balance to a statement, schedule or count and flagging wrong signs, balances that never move, suspense and opening balance equity, with a findings list and proposed fixes. |
| [bank-reconciliation](skills/bank-reconciliation/SKILL.md) | Reconciles a bank account to its statement step by step, finding missing, duplicated and wrong-amount entries, explaining every difference to the cent and producing a bank reconciliation report a reviewer can tick. |
| [books-cleanup](skills/books-cleanup/SKILL.md) | Plans and runs catch-up bookkeeping or a cleanup of messy books: scoping the damage, anchoring to the last filed year, rebuilding month by month from statements, clearing suspense and duplicates and keeping a change log, without rewriting filed periods. |
| [chart-of-accounts-setup](skills/chart-of-accounts-setup/SKILL.md) | Designs or tidies a small business chart of accounts so every transaction has one obvious home, the reports answer the owner's questions and the accountant can map it to the tax return: numbering, account types, accounts versus tags, and merging or retiring accounts safely. |
| [credit-card-and-loan-reconciliation](skills/credit-card-and-loan-reconciliation/SKILL.md) | Reconciles business credit cards, lines of credit and loans to lender statements, splitting loan payments into principal and interest, recording card payments as transfers and catching personal charges, interest and fees never booked. |
| [fixed-asset-register](skills/fixed-asset-register/SKILL.md) | Builds and keeps a fixed asset register: deciding whether to capitalise or expense under the business's policy, recording cost and useful life, running straight-line depreciation each month, and recording disposals, write-offs and assets bought on finance so the balance sheet matches the register. |
| [foreign-currency-transactions](skills/foreign-currency-transactions/SKILL.md) | Records foreign currency invoices, bills, payments and bank accounts in the home currency: choosing a rate source, booking realised exchange gains and losses on payment, separating transfer fees, and revaluing open foreign balances at period end. |
| [inventory-cost-of-sales](skills/inventory-cost-of-sales/SKILL.md) | Records inventory and cost of goods sold for a small product business: choosing periodic or perpetual tracking, putting freight and duties into stock cost, adjusting to the stock count, writing down damaged or obsolete stock and checking gross margin. |
| [journal-entry-writer](skills/journal-entry-writer/SKILL.md) | Writes correct double-entry journal entries with debits, credits, dates, memos and support, including adjusting, correcting and reversing entries, and explains each one in plain words. |
| [month-end-close](skills/month-end-close/SKILL.md) | Runs a small business month-end close as an ordered checklist with owners and days: cut-off, reconciliations, accruals and other adjustments, balance sheet review, reports, a short commentary and locking the period, so each month ends with numbers the owner can trust. |
| [owner-equity-transactions](skills/owner-equity-transactions/SKILL.md) | Records money moving between owners and the business the right way for the legal form: owner contributions, owner draws, director loan accounts, dividends, personal expenses paid by the business and business costs paid personally. |
| [payroll-journal-entries](skills/payroll-journal-entries/SKILL.md) | Records payroll in the books from the payroll report: gross wages, employee deductions, employer taxes and contributions, net pay, and the later payments to staff, tax authorities and pension providers, so payroll liability accounts clear to zero. |
| [petty-cash-control](skills/petty-cash-control/SKILL.md) | Sets up and runs a petty cash float on the imprest system: a fixed float, a voucher for every payment, regular counts, top-ups recorded as transfers and a clear way to handle shortages, so small cash spending is recorded and controlled. |
| [receipt-and-document-filing](skills/receipt-and-document-filing/SKILL.md) | Sets up a simple system for collecting, naming, storing and linking receipts, bills, invoices and statements so every transaction has its source document, missing receipts are chased each month, and records are kept as long as local law requires. |
| [sales-tax-tracking](skills/sales-tax-tracking/SKILL.md) | Keeps sales tax, VAT or GST records ready for the return: the right tax code on every sale and purchase, a tax control account that ties to the tax report, payments to the authority booked against the liability, and a pre-filing checklist. |
| [transaction-coding](skills/transaction-coding/SKILL.md) | Categorises everyday transactions from bank feeds, card statements and receipts into the right accounts, with consistent bank rules, split lines, transfers matched and unclear items parked with a question instead of guessed. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| My books do not match the bank and I cannot find the difference | [bank-reconciliation](skills/bank-reconciliation/SKILL.md) |
| I have hundreds of bank transactions and do not know which category each one goes in | [transaction-coding](skills/transaction-coding/SKILL.md) |
| I am a year behind on my bookkeeping and the accountant wants clean books | [books-cleanup](skills/books-cleanup/SKILL.md) |
| I need a checklist so every month closes the same way | [month-end-close](skills/month-end-close/SKILL.md) |
| I paid a business bill with my personal card and do not know how to record it | [owner-equity-transactions](skills/owner-equity-transactions/SKILL.md) |
| Tax season is coming and I do not know what to send my accountant | [accountant-handoff-pack](skills/accountant-handoff-pack/SKILL.md) |

## Who it is for

For small business owners who keep their own books, freelance and in-house bookkeepers, and anyone catching up on months of uncoded transactions. You get a chart of accounts that fits the business, bank and card reconciliations that balance to the cent, accruals, payroll and asset entries done the standard way, a repeatable month-end checklist and a year-end pack your accountant can use without redoing the work.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the bank-reconciliation skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is the difference between bookkeeping and accounting?

Bookkeeping is recording and checking the day-to-day transactions so the ledger is complete and reconciled. Accounting builds on that: financial statements, judgement calls on adjustments, tax returns and advice. These skills cover the bookkeeping side and tell you when to ask an accountant.

### How do I do a bank reconciliation?

Start from the closing balance on the bank statement, add deposits in your books that the bank has not shown yet and subtract payments that have not cleared. Then adjust the book balance for fees, interest and other statement items missing from the books. The two adjusted balances must agree to the cent; if they do not, look for a missing, duplicated or wrong-amount entry.

### How often should I reconcile my bank account?

At least once a month, against each statement, and before any report or tax return is prepared. Busy accounts are easier to keep right if transactions are coded weekly and reconciled monthly.

### What is the difference between cash and accrual accounting?

Cash basis records income and costs when money moves; accrual basis records them when they are earned or incurred, using invoices, bills and adjustments. Which basis a business may use for tax depends on the country and the size of the business, so ask your accountant. Many owners use accrual for monthly reports because it shows results more fairly.

### What is a suspense account in bookkeeping?

A suspense account holds amounts that cannot be coded yet. It is fine as a short-term holding place, but it should be empty or fully explained at every month-end. A growing suspense balance usually hides errors.

### Can AI do my bookkeeping?

An AI agent can draft transaction coding, reconciliations and journal entries, but it should not post them unchecked. These skills have the agent wait for your approval before posting or changing anything. You stay responsible for the books, and your accountant should review anything that affects tax.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/bookkeeping-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
