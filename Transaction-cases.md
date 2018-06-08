The transaction model in byro is … not quite done yet, this is how it currently works.

#  Accounts

byro has the traditional four account types, plus the special "fees" and "donations" types for a simplified booking system for groups using byro only for their membership tracking.
A byro instance is expected to have one fees account, and one or several donations accounts. More complex account systems aren't implemented/supported yet, although the data model is capable of supporting them.


# Transactions

This is how the following common transaction scenarios are currently handled:

## 1. Peter should pay fees

- `VirtualTransaction(source=fees_account, destination=None, member=Peter)`

## 2. Peter pays fees

- `VirtualTransaction(source=None, destination=fees_account, member=Peter)`

## 3. Peter sends a donation

- `VirtualTransaction(source=None, destination=donation_account, member=Peter)`

## 4. Peter pays "100€ fees, remainder donation"

- Two `VirtualTransactions` as in 2 and 3 with the same member and the same `RealTransaction`

## 5. Peter pays "fees for myself and my daughter"

- Two `VirtualTransaction`s as in 2, with different members

## 6. Expenses for rent/…

- …

## 7. Direct Debit is tried and bounces

- Two `Virtualtransactions`, first as in 2. + `VirtualTransaction(source=fees_account, destination=None, member=Peter, reverses=the_first_transaction)`, making Peter's balance neutral (or negative if this action incurred additional fees).