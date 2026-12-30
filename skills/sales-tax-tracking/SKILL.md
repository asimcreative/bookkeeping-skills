---
name: sales-tax-tracking
description: "Keeps sales tax, VAT or GST records ready for the return: the right tax code on every sale and purchase, a tax control account that ties to the tax report, payments to the authority booked against the liability, and a pre-filing checklist. Gives no rates or rules from memory; it points to the official source. Use when someone asks \"how do I record VAT\", \"sales tax payable doesn't match\", \"GST on purchases\", \"VAT return checklist\", \"tax codes\", or the tax control account looks wrong."
license: MIT
---

# Sales Tax, VAT and GST Tracking

Sales tax, VAT and GST are money the business collects or pays on behalf of the tax authority. For a registered business, most of it should never touch profit at all. It sits in a control account until the return is filed and paid. This skill keeps that account clean so the return is built from the books and can be explained line by line. It does not give tax advice, rates or deadlines, because those depend on the country, the state or province, the product and the date.

## What to confirm before touching anything

- Where the business is registered and for which tax (sales tax by state, VAT, GST, a mix). Ask the user, then point them to the official tax authority site for the rules. Do not state a rate, threshold, deadline or exemption from memory.
- The filing frequency and the period dates of the next return.
- The accounting scheme the business uses for this tax, if the country offers choices (for example invoice basis versus cash basis, or a simplified flat-rate scheme). The scheme changes what goes on the return.
- Who prepares and files the return: the owner, a bookkeeper, or the accountant. This skill prepares records for whoever files.
- Whether the business sells online into other places, which can bring other registration rules. Flag it for the accountant.

## How it should flow

```text
Sale invoiced:    Debit receivable (gross)   Credit income (net)   Credit tax control (tax)
Purchase billed:  Debit expense (net)        Debit tax control (reclaimable tax)   Credit payable (gross)
Return filed:     the tax control balance for the period = amount due (or refund due)
Payment made:     Debit tax control          Credit bank
```

In VAT and GST systems, tax on purchases is often reclaimable and reduces the amount due. In most US-style sales tax systems, tax paid on purchases is part of the cost and is not reclaimed. In those systems, goods bought for resale are usually bought without tax under a resale or exemption certificate, and a taxable purchase where the seller charged no sales tax may owe use tax instead. Confirm which applies, and ask the accountant how resale purchases and use tax are handled where the business is.

## Tax codes

Every sale and purchase line needs the right tax code. The software uses the code to build the return. Common codes cover standard rate, reduced rates, zero rate, exempt, outside the scope, and reverse charge. Names and meanings vary by country.

- Set up codes from the authority's own guidance or with the accountant, not by guessing.
- Bank fees, wages, loan repayments, owner drawings and transfers are usually outside the scope; they should not carry a reclaim code.
- Imports and cross-border services often have special treatment. Ask.
- A purchase with no valid tax invoice may not allow a reclaim, even if tax was paid. Many authorities require specific invoice details. Check the local rule.

## Pre-filing checks

Before the return is prepared:

1. The bank, card and payables reconciliations for every month in the period are finished. A missing bill is a missing reclaim; a missing sale is under-declared tax.
2. Run the tax report for the period. Total tax on sales and total tax on purchases.
3. The tax control account balance, for transactions in the period, equals the net figure on the report. If not, look for journals posted straight to the tax account without a tax code, or transactions dated outside the period.
4. Scan lines coded as exempt or zero-rated for anything that looks taxable, and lines with a reclaim code for anything personal or non-business.
5. Look for back-dated transactions entered into a period already filed. Most software flags these, but they change a filed figure and need the accountant's view on correcting them in the next return.
6. Large or unusual items get a note with the document attached.

## After filing

- Lock the filed period in the software if it has a lock date, so nobody changes filed figures.
- Post the payment to the authority against the tax control account, not to an expense. Penalties and interest, if any, go to their own expense account; their tax treatment varies.
- Keep the filed return, the report it was built from, and the reconciliation of the control account together.

## Traps

- **Payment to the tax authority coded to expense.** Profit drops and the control account never clears.
- **Gross amounts coded to income.** Sales are overstated by the tax and the liability is missing.
- **Processor and marketplace sales.** Some marketplaces collect and pay the tax themselves in some places. Check the payout report and the local rules before recording tax on those sales.
- **Mixed-use purchases.** Partly personal items may allow only a partial reclaim. Ask the accountant.

## The line the agent does not cross

The agent prepares records, reports and a reconciliation. It never files a return, submits anything to a tax authority, pays tax, or changes a filed period. It says plainly that the person filing should confirm the figures and rules with the tax authority or a qualified adviser.
