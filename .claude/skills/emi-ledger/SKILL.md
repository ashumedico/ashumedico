---
name: emi-ledger
description: How EMIs are counted in Aashish's private money ledger (Paisa Manager) — every EMI is treated as paid, on its due month, and nothing is counted twice. Use whenever logging, projecting or charting spending that involves a loan EMI or a credit-card EMI (a trip, a hotel, a phone bought on EMI), during the daily money-manager check, and before building any estimate-vs-actual view. All amounts, cards and accounts live only in the private ledger (meta/ref STANDING_NOTES), never in this public repo.
---

# EMI LEDGER: every EMI is paid, and each one is counted once

> His rule, 13 Dec 2026: *"EMI pakda kar, hamesha, mein pakka bharta hu."*
> EMIs are not a forecast to confirm. They are a fact that happens on the due date.

## 1. The rule
- **Every EMI is paid.** Log it as an expense (`cat: "EMI"`, `src: "S"`) in its month, on its due date or bill-payment date.
- **Do not wait** for a bank alert, and **never ask him to confirm** an EMI.
- **The one exception is a shortfall warning.** If the account that funds an EMI may be short, warn ahead (two days before the due date). Never warn after the date has passed.

## 2. Two kinds of EMI, two ways to log them

| Kind | Where it goes out | How to log |
|---|---|---|
| **Loan EMI** (home loan, top-up) | A bank account, by NACH or by a manual transfer | One expense per share on the due date, on the account that pays the bank. If one partner funds their share by sending money to the other's account, log that as a **transfer**, not a second expense. |
| **Card EMI** (a trip, a hotel, a phone) | Inside a credit-card bill | Log the installment as an expense **on that card** on the date its bill is paid. The bill payment itself stays a **transfer**. Any non-itemised remainder of the bill gets its own "Card spend (not itemised)" twin. |

## 3. Never count a purchase twice
- When a big purchase is converted to EMI, the **original purchase** stays in the ledger, but as `type: "transfer"`, `cat: "EMI purchase"`.
- From then on, only the monthly installments are expenses.
- Before adding installments for a new EMI, check that the original purchase has been changed this way. If it hasn't, every installment double-counts.

## 4. Card cap
- EMI installments are **not swipes**. Keep them out of the monthly card-swipe cap and its pace warning.

## 5. Where the numbers live
- Amounts, cards, accounts, tenors and the plan figures all live in the private ledger: `meta/ref` STANDING_NOTES (EMI note) and `meta/budget`.
- This file holds only the method.
- Per CLAUDE.md, no rupee figure about his finances is ever written into this repository.

## 6. Check before reporting
1. Each EMI that was due this month has exactly one expense per share.
2. No original EMI purchase is still `type: "expense"`.
3. Bank balances still reconcile: transfers move money, expenses leave it.
4. The estimate-vs-actual chart footnote says that actuals include EMIs.
