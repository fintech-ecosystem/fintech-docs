# ADR 0004 - Use Double-Entry Ledger

## Status

Accepted

## Context

Financial systems must provide accurate, auditable, and explainable money movement. Directly mutating wallet balances is risky and hard to audit.

## Decision

All financial balance must be derived from double-entry ledger postings. Every journal entry must have total debits equal to total credits.

## Consequences

### Positive

* Strong financial correctness model.
* Easier audit and traceability.
* Reversal can be modeled explicitly.
* Wallet balance can be recalculated from postings.

### Negative

* More complex implementation than a balance column.
* Requires careful account modeling.
* Requires strong tests around posting rules.
