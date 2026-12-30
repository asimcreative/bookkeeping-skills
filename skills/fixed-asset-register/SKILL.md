---
name: fixed-asset-register
description: "Builds and keeps a fixed asset register: deciding whether to capitalise or expense under the business's policy, recording cost and useful life, running straight-line depreciation each month, and recording disposals, write-offs and assets bought on finance so the balance sheet matches the register. Use when someone asks \"should I expense or capitalise this\", \"depreciation schedule\", \"fixed asset register template\", \"how to record a laptop purchase\", \"sold a company car\", \"gain or loss on disposal\", or the equipment balance cannot be explained."
license: MIT
---

# Fixed Asset Register and Depreciation Schedule

A fixed asset is something the business buys to use for more than a year: a laptop, machinery, a vehicle, furniture, a fit-out. Its cost goes on the balance sheet and is spread over its useful life by depreciation. The register is the list that proves the equipment and accumulated depreciation balances. Without one, nobody knows what the numbers are made of, and disposals are recorded wrong.

## Settle the policy first

Get these from the user, and have the accountant confirm them. They are choices with tax consequences, and tax rules on asset write-offs differ widely by country.

- **Capitalisation threshold.** Items costing less than this are expensed. The figure is a policy choice; some tax systems have their own thresholds or immediate write-off rules. Do not quote one from memory.
- **Asset classes** and the useful life for each (for example computers, furniture, vehicles, machinery, leasehold improvements).
- **Method.** Straight line is the most common for the books: the same amount each period. Some businesses use reducing balance. Book depreciation and tax depreciation are often different; the accountant handles the tax side.
- **Residual value**, if any, for assets expected to be sold at the end.
- **When depreciation starts**: the month the asset is ready for use, or a simpler convention such as the following month. Pick one and apply it every time.

## What goes into cost

Cost is the purchase price plus what it took to get the asset working: delivery, installation, set-up fees. It excludes recoverable sales tax or VAT if the business reclaims it, ongoing maintenance, extended warranties that are really a service (often prepaid), and training.

Repairs that keep an asset working are expenses. Improvements that extend its life or add capability may be capitalised. When unsure, ask the accountant.

## The register

Keep one line per asset, or per group for many identical cheap items if the policy allows.

```text
ID     Description        Class      Date in use  Cost   Life (m)  Monthly  Accum dep  Net book  Location  Serial
FA-07  Laptop, design     Computers  2025-02-01   1,800  36        50.00    200.00     1,600.00  Office    ABC123
FA-08  Office desks (x4)  Furniture  2025-03-01   2,400  60        40.00    120.00     2,280.00  Office    -
```

Figures are hypothetical, shown at the end of May using the "month in use" convention. Straight-line monthly depreciation = (cost - residual value) / useful life in months.

## Monthly routine

1. Add new assets from purchases coded to the asset accounts. Check that no capital item was coded to an expense, and that small items below the threshold were not capitalised.
2. Post one depreciation journal: debit depreciation expense, credit accumulated depreciation, by class if the chart has separate accounts.
3. Reconcile: total cost in the register equals the asset cost accounts; total accumulated depreciation equals the accumulated depreciation accounts.

## Disposals

When an asset is sold, scrapped, lost or given away:

1. Depreciate it up to the disposal date under the policy.
2. Remove its cost (credit the asset account) and its accumulated depreciation (debit accumulated depreciation).
3. Record any money received (debit bank or receivable).
4. The balancing figure is a gain or loss on disposal.

```text
Hypothetical: cost 1,800, accumulated depreciation 1,350, sold for 300.
Debit  Bank                         300
Debit  Accumulated depreciation   1,350
Debit  Loss on disposal             150
Credit Equipment at cost                  1,800
```

Net book value was 450, sale price 300, so a loss of 150. Sales tax or VAT may be due on the sale of a business asset in some countries; ask the accountant.

## Assets bought on finance or lease

A vehicle on a loan is an asset bought with borrowed money: the asset goes in the register at full cost, the loan goes in liabilities. Leases and hire purchase are treated in different ways depending on the agreement and the accounting standards the business follows. Collect the agreement and ask the accountant how to record it before entering anything.

## Annual check

Once a year, check the register against reality. Is each asset still there and in use? Anything lost, broken or given to an employee needs a disposal. Fully depreciated assets still in use stay on the register at zero net book value (or at their residual value) until they are disposed of. Do not keep depreciating them below that.

## Approval

The agent can build the register and propose capitalisation decisions, journals and disposals. It posts entries, changes the policy, or writes off an asset only after the user agrees, and refers policy and tax questions to the accountant.
