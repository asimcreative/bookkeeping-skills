---
name: accruals-and-prepayments
description: "Puts income and costs in the month they belong to: accrued expenses for costs not yet billed, prepaid expenses for costs paid in advance, accrued income and deferred revenue, with schedules, monthly journal entries and reversals. Use when someone asks \"how to accrue an expense\", \"prepaid insurance journal entry\", \"annual subscription paid upfront\", \"deferred revenue\", \"unbilled work\", \"accrual adjustments at month end\", or monthly profit jumps around for no real reason."
license: MIT
---

# Accruals, Prepaid Expenses and Deferred Revenue

On cash basis, a year's insurance paid in January makes January look terrible and the other eleven months look great. Accrual adjustments fix that by putting each cost and each sale in the period it relates to. They only matter if the business reports on accrual basis, or the owner wants monthly results that mean something. This skill sets up the four common adjustments and the schedules that keep them under control.

## Is this needed?

Ask first. Many very small businesses report on cash basis and only the accountant makes adjustments at year-end. Find out:

- Which basis the business uses for management reports and for tax. They can differ. Tax rules on which basis is allowed depend on the country and the size of the business; the accountant decides.
- Whether anyone reads monthly reports. If not, quarterly or year-end adjustments may be enough.
- What the materiality level is: below what amount is an adjustment not worth the effort? Agree a figure with the user so small items are not chased.

## The four adjustments

| Situation | Name | Entry when booked | What happens later |
| --- | --- | --- | --- |
| Cost incurred, no bill yet | Accrued expense | Debit expense, credit accrued liabilities | Reverse next month; real bill posts normally |
| Cost paid for future periods | Prepaid expense | Debit prepaid asset, credit bank or payable | Release a slice to expense each month |
| Work done, not yet invoiced | Accrued income | Debit accrued income asset, credit income | Reverse when the invoice is raised |
| Money received for future work | Deferred income | Debit bank or receivable, credit deferred income liability | Release to income as the work is delivered |

## Prepayment schedule

Keep one schedule for all prepayments. It is the support for the prepaid balance on the balance sheet.

```text
Item              Paid        Amount  Months  Start    Monthly  Released  Balance
Insurance policy  2025-01-05  1,200   12      2025-01  100      500       700
Software annual   2025-03-15    600   12      2025-03   50      150       450
Total prepaid                                                             1,150
```

Figures are hypothetical, shown at the end of May. Each month post one journal: debit each expense account with its monthly figure, credit prepaid expenses. The balance column must agree with the prepaid account on the balance sheet.

## Accrual list

Accruals are estimates, so each needs a basis.

- **Recurring bills that arrive late** (utilities, phone, contractor timesheets): use last month's bill or a meter reading, or the contract rate.
- **Work done by a supplier, not billed**: ask the user or the supplier for the value of work done to date.
- **Interest on a loan** between the last statement and month-end, if material: use the lender's figure if available.
- **Staff costs earned but not paid** (wages for the last days of the month, holiday pay earned): these follow payroll and local employment rules; the accountant often handles them at year-end.

Set accruals to reverse on the first day of the next month. When the real bill arrives, it is posted normally, and the difference between the estimate and the actual falls into the new month.

## Deferred income

Subscriptions, retainers, deposits and annual plans paid in advance are a liability until delivered. Keep a schedule by customer, like the prepayment schedule, and release income each month as service is given. Revenue recognition for complex contracts (bundles, milestones, refunds rights) has detailed rules under the applicable accounting standards; for those, ask the accountant how they want it done.

## Traps

- **Accrual not reversed**, then the real bill posted too: the cost is counted twice.
- **Prepayment schedule not updated** for a cancelled policy or a refund: the prepaid balance never clears.
- **Accruing everything.** Small, regular items that hit every month anyway do not need accruing; they cancel out. Use the materiality level.
- **Accrued income with no evidence.** Booking income for work "nearly done" flatters the month. Accrue only for work completed and billable, with a record.
- **Tax timing.** Adjustments change profit by period, and tax rules on when income and costs count may differ from the books. Do not assume they match.

## Each month

1. Update the prepayment and deferred income schedules for anything new.
2. Post the monthly release journals.
3. List accruals needed, with basis, and post them dated the last day of the month, set to reverse.
4. Check last month's reversals posted.
5. Agree the balance sheet accounts (prepaid, accrued liabilities, accrued income, deferred income) to their schedules.

## Approval

The agent builds the schedules and drafts the journals with memos. Posting them, changing amounts or deciding a basis for an estimate needs the user's agreement first; policy questions go to the accountant.
