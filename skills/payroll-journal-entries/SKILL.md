---
name: payroll-journal-entries
description: "Records payroll in the books from the payroll report: gross wages, employee deductions, employer taxes and contributions, net pay, and the later payments to staff, tax authorities and pension or benefit providers, so the payroll liability accounts clear to zero. Use when someone asks \"how do I record payroll\", \"payroll journal entry\", \"payroll liabilities don't clear\", \"wages and withholding entry\", \"net pay vs gross pay in the books\", or a payroll service's reports need posting to the ledger."
license: MIT
---

# Payroll Journal Entries

Payroll is usually calculated by a payroll service or payroll software. The bookkeeper's job is to put the result into the books correctly: the full cost of staff as expenses, everything withheld or owed as liabilities, and every payment out of the bank matched against those liabilities. The bank only shows net pay and a few tax payments, so coding from the bank feed alone gets payroll wrong every time.

This skill records payroll. It does not calculate pay, tax or contributions; those depend on the country, the employee and current rules, and belong to the payroll system and a qualified adviser.

## Gather the payroll report

For each pay run, ask for the payroll summary or journal report. It should show, in total and ideally by employee:

- Gross pay, split by type if the business wants it (salary, overtime, bonus, commission).
- Each employee deduction: income tax withheld, employee social security or similar contributions, employee pension or retirement contributions, other deductions (loans, benefits, court orders).
- Each employer cost on top of gross: employer taxes and contributions, employer pension contributions.
- Net pay.
- Pay date and the period the pay covers.

## The pay run entry

Everything posts on the pay date, or on the period end if the business accrues wages.

```text
Hypothetical pay run
Debit   Wages and salaries (gross)               10,000
Debit   Employer payroll taxes                    1,000
Debit   Employer pension contributions              300
Credit  Income tax withheld payable                     1,500
Credit  Employee contributions payable                    800
Credit  Employer payroll taxes payable                  1,000
Credit  Pension payable (employee + employer)             700
Credit  Net wages payable                               7,300
Totals                                   11,300        11,300
```

Check: gross 10,000 less deductions (1,500 + 800 + 400 employee pension) = net 7,300. Pension payable 700 is the employee's 400 plus the employer's 300. Real names, splits and liability accounts depend on the country; match them to the payroll report's own categories.

## The payments that follow

Each payment out of the bank clears a liability. None of them is a new expense.

```text
Net pay to staff:          Debit Net wages payable          Credit Bank
Tax and contributions:     Debit each tax liability          Credit Bank
Pension provider:          Debit Pension payable             Credit Bank
```

When the bank feed shows these payments, code them to the liability accounts, not to wages or tax expense. This is where most payroll errors happen: the net pay transfer is coded to wages, the full gross is also posted from the report, and wages are counted twice.

## Integrated payroll

Some payroll software posts the journal straight into the accounting software. Then check, do not repost:

- The posted journal matches the payroll report totals.
- Bank lines for net pay and tax payments are matched to the posted entries, not coded again.
- The mapping of payroll items to accounts is right. A bad mapping repeats every month.

## Clearing the liabilities

At each month-end, every payroll liability account should equal what is still owed on the next payment dates, and nothing older. Run a quick check:

| Account | Expected balance | If not |
| --- | --- | --- |
| Net wages payable | Zero, once staff are paid | A net pay transfer was coded elsewhere, or a pay run was missed |
| Tax and contributions payable | This period's amounts, due next | Payment coded to expense, or a penalty mixed in |
| Pension payable | This period's amounts | Provider payment coded to expense |

If an old balance never clears, compare each month's payroll report with the payments made, month by month, until the gap appears.

## Other things that touch payroll

- **Expense reimbursements** paid through payroll are not wages. Code them to the expense they repay.
- **Advances and staff loans** are an asset (owed by the employee), cleared as deductions come back.
- **Owner pay.** In many unincorporated businesses, owners are not employees and their draws go to equity, not wages. In companies, director pay can be payroll. The rules depend on the legal form and country; ask the accountant.
- **Contractors** are paid by bill, not through payroll. Whether someone is a contractor or an employee is a legal question with serious consequences. Do not decide it; flag it.

## Privacy and permission

Payroll data is personal and sensitive. Use totals in the general ledger and keep per-employee detail in the payroll system. Do not paste names and pay into shared notes. The agent drafts entries and the liability check; it posts entries, changes payroll mappings or contacts a provider only with the user's approval, and it never runs payroll or makes payments.
