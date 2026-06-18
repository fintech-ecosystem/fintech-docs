
---

# ADR 0004 — Use Double-Entry Ledger

## Status

Accepted

## Date

2026-06-18

## Context

The FinTech Core Platform handles simulated money movement across wallets, payments, loans, settlement, and reconciliation.

A naive implementation might store wallet balance as a mutable column:

```sql
UPDATE wallets
SET balance = balance - 100000
WHERE wallet_id = 'A';

UPDATE wallets
SET balance = balance + 100000
WHERE wallet_id = 'B';
```

This approach is dangerous for financial systems because:

```txt
updates can fail halfway
concurrent requests can corrupt balance
money movement is hard to audit
historical explanation is weak
reversal is difficult
reconciliation is harder
duplicate requests may double charge users
```

Financial systems need to explain every unit of money:

```txt
where it came from
where it went
why it moved
when it moved
who initiated it
which transaction caused it
whether it was reversed
```

## Decision

Use double-entry ledger as the source of truth for all financial balance.

All money movement must be recorded as journal entries with debit and credit postings.

A valid journal entry must satisfy:

```txt
total debit = total credit
```

Wallet balance must be derived from ledger postings, not from direct mutation of a wallet balance column.

## Rationale

Double-entry ledger is chosen because it provides:

1. Financial correctness.
2. Auditability.
3. Traceability.
4. Reversal support.
5. Better reconciliation.
6. Clear explanation of money movement.
7. Protection against accidental money creation or disappearance.
8. Better alignment with real banking and FinTech systems.

## Consequences

### Positive Consequences

* Every transaction is explainable.
* Balance can be recalculated from postings.
* Reversal can be represented as a new transaction.
* Ledger can be reconciled with external statement.
* Financial audit trail is stronger.
* Duplicate financial operations can be controlled using idempotency key.
* The project becomes more realistic and impressive for FinTech interviews.

### Negative Consequences

* More complex than direct balance update.
* Requires understanding debit and credit.
* Requires careful account type design.
* Requires more database tables.
* Queries for balance may be more expensive.
* May require balance snapshot or projection for performance later.

## Alternatives Considered

### Alternative 1 — Store Balance Directly in Wallet Table

Example:

```sql
wallets(id, user_id, balance)
```

Pros:

* Simple.
* Easy to query.
* Fast for basic demo.

Cons:

* Weak auditability.
* Easy to corrupt with concurrency.
* Hard to reverse correctly.
* Hard to reconcile.
* Not realistic for serious FinTech systems.

Rejected because this project aims to learn financial correctness.

### Alternative 2 — Single-Entry Transaction Log

Example:

```txt
wallet_transactions(wallet_id, amount, type)
```

Pros:

* Better than direct balance mutation.
* Has some history.
* Easier than double-entry.

Cons:

* Does not enforce debit equals credit.
* Harder to model platform fee, settlement, loan principal, interest.
* Less aligned with accounting.
* Harder to prove money conservation.

Rejected because it is not strong enough for the target learning goal.

### Alternative 3 — Double-Entry Ledger

Pros:

* Strong financial model.
* Realistic.
* Auditable.
* Supports complex flows.
* Better for wallet, payment, lending, settlement, and reconciliation.

Cons:

* More complex.
* Requires careful design.

Accepted.

## Core Ledger Concepts

## Ledger Account

A ledger account represents a financial bucket.

Examples:

```txt
Customer A Wallet Account
Customer B Wallet Account
Platform Clearing Account
Merchant Receivable Account
Fee Revenue Account
Loan Principal Account
Interest Income Account
```

## Journal Entry

A journal entry represents a complete financial transaction.

Example:

```txt
A transfers 100,000 VND to B
```

## Posting

A posting is one debit or credit line inside a journal entry.

Example:

| Account           |   Debit |  Credit |
| ----------------- | ------: | ------: |
| Customer A Wallet | 100,000 |       0 |
| Customer B Wallet |       0 | 100,000 |

Total:

```txt
Debit  = 100,000
Credit = 100,000
```

The entry is balanced.

## Ledger Rules

1. A journal entry must contain at least two postings.
2. Posting amount must be greater than zero.
3. Total debit must equal total credit.
4. Currency must be explicit.
5. Journal entry must be immutable after posting.
6. Reversal must create a new journal entry.
7. Balance must be derived from postings.
8. Financial write must support idempotency key.
9. Every journal entry must have transaction reference.
10. Every journal entry must have correlation ID.

## Example Flows

## Wallet Transfer

A transfers 100,000 VND to B.

| Account          |   Debit |  Credit |
| ---------------- | ------: | ------: |
| A Wallet Account | 100,000 |       0 |
| B Wallet Account |       0 | 100,000 |

Meaning:

```txt
A's wallet balance decreases.
B's wallet balance increases.
```

## Payment With Platform Fee

Customer pays merchant 100,000 VND. Platform fee is 2,000 VND.

Possible simplified postings:

| Account                      |   Debit | Credit |
| ---------------------------- | ------: | -----: |
| Customer Wallet Account      | 100,000 |      0 |
| Merchant Receivable Account  |       0 | 98,000 |
| Platform Fee Revenue Account |       0 |  2,000 |

Total:

```txt
Debit  = 100,000
Credit = 100,000
```

## Refund

Refund 100,000 VND back to customer.

| Account                      |  Debit |  Credit |
| ---------------------------- | -----: | ------: |
| Merchant Receivable Account  | 98,000 |       0 |
| Platform Fee Revenue Account |  2,000 |       0 |
| Customer Wallet Account      |      0 | 100,000 |

Total:

```txt
Debit  = 100,000
Credit = 100,000
```

## Loan Disbursement

Platform disburses 1,000,000 VND loan to borrower.

| Account                   |     Debit |    Credit |
| ------------------------- | --------: | --------: |
| Loan Principal Receivable | 1,000,000 |         0 |
| Borrower Wallet Account   |         0 | 1,000,000 |

Total:

```txt
Debit  = 1,000,000
Credit = 1,000,000
```

## Loan Repayment

Borrower repays 110,000 VND, including 100,000 principal and 10,000 interest.

| Account                   |   Debit |  Credit |
| ------------------------- | ------: | ------: |
| Borrower Wallet Account   | 110,000 |       0 |
| Loan Principal Receivable |       0 | 100,000 |
| Interest Income Account   |       0 |  10,000 |

Total:

```txt
Debit  = 110,000
Credit = 110,000
```

## Database Design

Recommended tables:

```txt
ledger_accounts
journal_entries
postings
idempotency_keys
outbox_events
```

## ledger_accounts

Stores ledger account metadata.

Important fields:

```txt
id
account_code
account_name
account_type
normal_balance
currency
owner_type
owner_id
status
created_at
updated_at
```

## journal_entries

Stores financial transaction header.

Important fields:

```txt
id
transaction_ref
transaction_type
description
currency
status
idempotency_key
correlation_id
created_at
posted_at
```

## postings

Stores debit/credit lines.

Important fields:

```txt
id
journal_entry_id
account_id
direction
amount_minor
currency
created_at
```

## Balance Calculation

Simple version:

```txt
balance = total_credit - total_debit
```

For some account types, normal balance interpretation may differ.

For portfolio version, keep one clear convention and document it:

```txt
For customer wallet liability accounts:
balance = credits - debits
```

## Idempotency

Financial posting API must require:

```txt
Idempotency-Key
```

If the same idempotency key is submitted again:

```txt
do not create new journal entry
return the original result
```

## Reversal

Posted journal entries must not be modified.

To reverse a transaction:

```txt
create a new journal entry
swap debit and credit postings
link reversal entry to original entry
```

## Implementation Rules

1. Only ledger-service can write ledger tables.
2. Other services must request ledger posting through ledger-service API.
3. Wallet service must not update balance directly.
4. Payment service must not write ledger tables directly.
5. Loan service must not write ledger tables directly.
6. Journal entries must be immutable after posting.
7. Reversal must create a separate journal entry.
8. Ledger posting must be inside a database transaction.
9. Ledger event should be published through transactional outbox.
10. Ledger tests must cover balanced, unbalanced, duplicate, and reversal cases.

## Required Tests

```txt
[ ] Can post balanced journal entry.
[ ] Cannot post unbalanced journal entry.
[ ] Cannot post posting with zero amount.
[ ] Cannot post posting with negative amount.
[ ] Duplicate idempotency key returns original result.
[ ] Can calculate account balance.
[ ] Can reverse posted transaction.
[ ] Reversal creates a new journal entry.
[ ] Payment posting is balanced.
[ ] Loan disbursement posting is balanced.
[ ] Loan repayment posting is balanced.
```

## Validation

This decision is valid if:

```txt
[ ] No wallet balance is updated directly as source of truth.
[ ] All money movement goes through ledger-service.
[ ] Every journal entry has balanced debit and credit.
[ ] Every posting has amount greater than zero.
[ ] Posted entries are immutable.
[ ] Reversal creates new entries.
[ ] Idempotency prevents duplicate posting.
[ ] Ledger can produce account statement.
[ ] Ledger can support reconciliation use cases.
```

## Summary

The platform will use double-entry ledger because financial systems must be able to explain every movement of money.

The core principle is:

```txt
No money movement without ledger posting.
No ledger posting unless debit equals credit.
No financial write without idempotency.
No correction by update/delete; use reversal.
```
