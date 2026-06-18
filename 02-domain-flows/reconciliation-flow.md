# Reconciliation Flow

## Goal

Compare internal financial records with external statements and detect mismatches.

## Flow

```txt
Import external statement
-> Normalize statement records
-> Load internal transactions
-> Match by reference, amount, currency, and date
-> Detect missing internal records
-> Detect missing external records
-> Detect amount mismatches
-> Create reconciliation report
-> Resolve exceptions
```

## Services Involved

* reconciliation-service
* payment-service
* ledger-service
* settlement-service
* report-service
* audit-service

## Mismatch Types

* Missing internal transaction
* Missing external statement record
* Duplicate internal transaction
* Duplicate external record
* Amount mismatch
* Currency mismatch
* Date mismatch

## Business Rules

* Imported statement files must be traceable.
* Matching must be repeatable and idempotent.
* Manual resolutions must be audited.
