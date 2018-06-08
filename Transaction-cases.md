The transaction model in byro is … not quite done yet, this is how it currently works.

#  Accounts

byro has the traditional four account types, plus the special "fees" and "donations" types for a simplified booking system for groups using byro only for their membership tracking.
A byro instance is expected to have one fees account, and one or several donations accounts. More complex account systems aren't implemented/supported yet, although the data model is capable of supporting them.

This page describes the transactions as they are now, and as they could be once we switch to proper bookkeeping. We'd now have two additional accounts, `fees_asset_account` and `bank_account`, which is are asset accounts, while the previous `fees_account` and `donation_account` are income accounts.

# Transactions

This is how the following common transaction scenarios are currently handled:

## 1. Peter should pay fees

- **old**: `VirtualTransaction(source=fees_account, destination=None, member=Peter)`
- **new**: `VirtualTransaction(source=fees_asset_account, destination=fees_account, member=Peter)`

## 2. Peter pays fees

- **old**: `VirtualTransaction(source=None, destination=fees_account, member=Peter)`
- **new**: `VirtualTransaction(source=bank_account, destination=fees_asset_account, member=Peter)`

## 3. Peter sends a donation

- **old**: `VirtualTransaction(source=None, destination=donation_account, member=Peter)`
- **new**: `VirtualTransaction(source=bank_account, destination=donation_account, member=Peter)`

## 4. Peter pays "100€ fees, remainder donation"

- Two `VirtualTransactions` as in 2 and 3 with the same member and the same `RealTransaction`

## 5. Peter pays "fees for myself and my daughter"

- Two `VirtualTransaction`s as in 2, with different members

## 6. Expenses for rent/…

- **old**: nope
- **new**: `VirtualTransaction(source=rent_liabilities, destination=rent_expenses)`, then `VirtualTransaction(source=bank_account, destination=rent_liabilities)`

## 7. Direct Debit is tried and bounces

- **old**: Two `Virtualtransactions`, first as in 2. + `VirtualTransaction(source=fees_account, destination=None, member=Peter, reverses=the_first_transaction)`, making Peter's balance neutral (or negative if this action incurred additional fees).
- **new**: We are annoyed.
  - Peter owes us: `VirtualTransaction(source=fees_asset_account, destination=fees_account, member=Peter)`
  - We get the money: `VirtualTransaction(source=bank_account, destination=fees_asset_account, member=Peter)`
  - Damn, it bounces, and we incur a charge. We split: `VirtualTransaction(source=fees_expenses_account, destination=bank_account, member=Peter, amount=member_fee)`, `VirtualTransaction(source=charges_expenses, destination=bank_account, member=Peter, amount=charges_incurred)`
  - We want Peter to pay the charges (optional): `VirtualTransaction(source=charges_assets, destination=member_charges)`, basically like a fee that is due.

## 8. It turns out Peter hasn't paid for his last month and shouldn't

- **old**: Tinker in the database
- **new**: `VirtualTransaction(source=fees_account, destination=fees_expenses_account, member=Peter)` (STORNOSCHLÜSSEL)

## 9. Peter has paid for his last month, but shouldn't have, and doesn't want to be a gracious donator

- **old**: Dude, Peter, c'mon
