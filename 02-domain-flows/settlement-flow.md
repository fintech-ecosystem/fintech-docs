# Settlement Flow

## Goal

Group successful payments into settlement batches and calculate final merchant receivables.

## Flow

```txt
Collect successful payments
-> Create settlement batch
-> Calculate gross amount
-> Calculate fees
-> Calculate net amount
-> Mark batch ready
-> Complete settlement
-> Publish settlement event
```

## Services Involved

* payment-service
* settlement-service
* ledger-service
* report-service
* audit-service

## Business Rules

* Only successful and unsettled payments can enter a settlement batch.
* A payment can belong to only one settlement batch.
* Settlement batch totals must match payment totals.
* Completed settlement batches must be immutable except for operational notes.
