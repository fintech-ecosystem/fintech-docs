# Week 03 - Wallet and Ledger

## Goal

Implement wallet lifecycle and double-entry ledger posting.

## Tasks

* Create wallet after KYC approval.
* Create ledger accounts.
* Implement journal entry posting.
* Validate debit and credit balance.
* Implement wallet transfer.
* Add idempotency for transfer and posting.
* Expose account balance and statement APIs.

## Definition of Done

* Wallet transfer produces balanced ledger postings.
* Duplicate transfer requests do not double-post.
* Balance can be recalculated from ledger postings.
