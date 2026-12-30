---
name: petty-cash-control
description: "Sets up and runs a petty cash float on the imprest system: a fixed float, a voucher for every payment, regular counts, top-ups recorded as transfers and a clear way to handle shortages, so small cash spending is recorded and controlled. Use when someone asks \"how to record petty cash\", \"petty cash journal entry\", \"petty cash doesn't balance\", \"petty cash voucher\", \"top up petty cash\", \"cash expenses with no receipt\", or a shop or office pays small costs from a cash tin."
license: MIT
---

# Petty Cash: Imprest Float, Vouchers and Counts

Petty cash is small, but it is real money in a drawer that anyone can take. Without a routine it becomes a cash expense nobody can explain, or an account in the books that never matches the tin. The standard fix is an imprest float: a fixed amount that is topped up to the same figure each time, with a voucher for every payment out.

## Decide the setup with the user

- **Float amount.** Enough for a few weeks of small spending, not more. The owner chooses.
- **Who holds it.** One named custodian. Shared access means nobody is responsible.
- **What it may be used for** and a maximum per payment. Anything larger goes through normal bills or the business card.
- **Count and top-up frequency.** Weekly or monthly, depending on how busy it is.
- **Where it is kept**: locked, with the key held by the custodian.

## The imprest method

At any moment:

```text
Cash in the tin + vouchers for payments since the last top-up = Float amount
```

If the float is 300, and vouchers since the last top-up total 212.40, there should be 87.60 in the tin. When topping up, the business gives the custodian exactly 212.40, bringing the tin back to 300. These figures are hypothetical.

## Recording it in the books

**Setting up the float.** Debit petty cash (asset) 300, credit bank 300. This is a transfer, not an expense.

**Payments out.** Not posted one by one as they happen. At each top-up, post one entry from the vouchers, split by account:

```text
Debit   Office supplies          64.20
Debit   Postage                  38.00
Debit   Staff refreshments       45.00
Debit   Travel (local)           65.20
Credit  Petty cash                     212.40
```

**Top-up.** Debit petty cash 212.40, credit bank 212.40. The petty cash account goes back to 300.

Some businesses post the expenses and the top-up as one entry straight to the bank. That works too, but keep it consistent so the petty cash account always shows the float.

If the business is registered for sales tax or VAT, split the tax out of each voucher that has a valid tax receipt.

## Vouchers

Every payment needs a voucher, with the receipt stapled or photographed with it:

- Date, amount, what for, account code.
- Who received the cash and who approved it.
- Signature of the person who took the cash.

If there is no receipt, the voucher must say why and be approved by someone other than the person spending. Note that a missing receipt may limit a tax claim.

## Counts and differences

Count the tin at least at each top-up, with a second person present where possible. Record the count on a count sheet: notes and coins by value, total cash, total vouchers, expected float, difference.

- **Small differences** happen with change. Agree a tolerance with the owner. Book within-tolerance differences to a "cash over and short" expense with a memo.
- **Larger or repeated shortages** are a control problem, not a bookkeeping entry. Report them to the owner with the count sheets. The agent does not accuse anyone; it reports the facts.
- **Cash over** (more cash than expected) usually means a voucher was written for money not taken, or personal cash was put in. Find out before booking.

## Shop takings are not petty cash

Cash taken from customers in a till must not be used to pay expenses. Bank the takings in full and pay expenses from a separate float. Mixing them makes both the sales figure and the expense figure unreliable, and in many places tax authorities look closely at cash businesses whose banked takings do not match their sales records.

## Month-end

The petty cash balance in the books must equal the float amount, or the float minus any vouchers not yet posted. If vouchers are outstanding at month-end, either post them or note them on the reconciliation. Keep the count sheet in the close file.

## Permission

The agent can design the routine, the voucher and count sheet, and draft the entries. It posts them, writes off shortages, or changes the float amount only with the owner's approval. It never handles money.
