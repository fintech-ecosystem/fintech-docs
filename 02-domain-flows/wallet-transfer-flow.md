# Wallet Transfer Flow

## Goal

Transfer money from one wallet to another using double-entry ledger posting.

## Flow

```txt
Customer requests transfer
-> wallet-service validates wallets
-> risk-service evaluates transfer
-> ledger-service posts journal entry
-> wallet-service receives result
-> notification-service sends notification
-> audit-service records event
```

## Services Involved

* wallet-service
* risk-service
* ledger-service
* notification-service
* audit-service

## Business Rules

* Source wallet must be active.
* Destination wallet must be active.
* Amount must be greater than zero.
* Source wallet must have sufficient available balance.
* Ledger posting must be balanced.
* Request must be idempotent.

## Ledger Posting Example

| Account | Debit | Credit |
|---|---:|---:|
| Customer A wallet liability | 100.00 | 0.00 |
| Customer B wallet liability | 0.00 | 100.00 |
