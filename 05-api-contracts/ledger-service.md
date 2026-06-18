# Ledger Service Contract Notes

## Purpose

Ledger service is the financial source of truth for accounts, journal entries, postings, balances, and reversals.

## Main APIs

| Method | Path | Purpose |
|---|---|---|
| POST | `/ledger/accounts` | Create ledger account |
| POST | `/ledger/journal-entries` | Post balanced journal entry |
| POST | `/ledger/journal-entries/{entryId}/reverse` | Reverse journal entry |
| GET | `/ledger/accounts/{accountId}/balance` | Get account balance |
| GET | `/ledger/accounts/{accountId}/statement` | Get account statement |

## Main Events

* ledger.account_created.v1
* ledger.transaction_posted.v1
* ledger.transaction_reversed.v1

## Posting Rules

* Total debits must equal total credits.
* Amount must be positive.
* Currency must be consistent per journal entry.
* Reversal must be explicit and traceable.
* Posting command must be idempotent.
